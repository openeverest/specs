# Instance Defaulting: Who Owns a Missing Value

*   **Status:** Draft
*   **Authors:** @recharte
*   **Created:** 2026-12-23
*   **Last Updated:** 2026-12-24
*   **Related Issues:** openeverest/openeverest#4075 (tracking), openeverest/openeverest#3988, openeverest/openeverest#3546, openeverest/openeverest#3480, openeverest/openeverest#3359, openeverest/openeverest#3362, openeverest/openeverest#3996, openeverest/provider-sdk#95, openeverest/provider-percona-server-mysql#14

---

## 1. Summary

When an Instance leaves a value unset, the value comes from exactly one place: a **default the provider declares in its Provider CR**, which **core writes into the Instance at admission** so every reader sees it. Providers own the *values*; core owns *one function, one webhook, one backstop, one precedence and one written doctrine*. Private Go fallbacks, `firstTopology` guessing and duplicated uiSchema size defaults go away. On update, a value is never silently changed: defaults fill only paths that were never set, server-filled values survive replace/PUT, and removing a value a user set is rejected with a message that says what to write. This fixes `everestctl instance create --provider X` (#3988), gives every Instance an explicit topology (#3546), and removes a class of bugs where the UI, the CLI, `kubectl` and the provider each picked a different "default" database. Delivery is split (§4.12): the changes that shape the GA API, and the alignment of every provider's values on one number per field following v1 (§4.13), land **before v2.0.0 GA**; the admission machinery lands in **v2.1**.

## 2. Motivation

**The status quo is "providers handle missing values themselves", and it has measurably failed** (all verified on `main`, 2026-12-21):

| Value | Where the "default" lives today | Result |
|---|---|---|
| PSMDB `numShards` | schema `default: 2`, Go `defaultNumShards = 2`, uiSchema `defaultValue: 1` | UI-created sharded cluster gets 1 shard, `kubectl`-created gets 2 |
| PSMDB engine storage | Go fallback 10Gi, uiSchema/preset 25Gi, `Validate` requires it anyway | three answers, one of them unreachable |
| Percona PostgreSQL storage | Go fallback 1Gi, UI 25Gi | `kubectl` minimal manifest silently gets 1Gi |
| PXC engine storage | Go fallback 6Gi, UI 100Gi | same |
| Valkey topology | runtime treats anything but `cluster` as `replication`; CLI picks `cluster` (alphabetical) | CLI and runtime disagree (#3546) |
| Valkey `tls.mode` | schema default, uiSchema, Go | "immutable after create" is unenforceable on an absent value |
| Required components | nothing fills them; `checkCatalog` rejects when topology is set | every provider fails `everestctl instance create --provider X` (#3988) |

Further harms from #3546: validation is skipped without a topology; mistakes like `topology.type: replicaset` were silently accepted; the UI edit modal writes wrong values without a known topology; a provider release changing an implicit default silently moves running Instances. Implicit defaults also cannot be previewed (`--dry-run`), cannot be shown by the UI overview, and drift across provider releases — for a database, where storage cannot shrink and replicas are data-bearing members, that drift is dangerous.

## 3. Goals & Non-Goals

**Goals**
* One doctrine for every value that changes what runs: declared default, required, or documented absence. No hidden numbers.
* A minimal Instance (`providerRef` and nothing else) works for every provider that declares complete defaults, through every path: CLI, UI, `kubectl`, Argo CD, Flux, HTTP API, presets.
* Defaults are visible before (server dry run) and after (persisted in `spec`) creation.
* A provider release never changes a running Instance through a default.
* No user-set value is ever changed or dropped silently on update.
* GitOps-safe: re-applying a minimal manifest (SSA, client-side apply, replace) never conflicts, drifts or fails.
* One place for provider authors to declare defaults; clients derive from it.

**Non-Goals**
* Computed defaults that depend on other values or on the cluster (a provider Go `Default()` hook) — deferred until a provider needs one; the mechanism leaves room for it.
* Namespaced / LimitRange-style admin defaults — deferred.
* MutatingAdmissionPolicy as the mechanism — target once the supported Kubernetes floor reaches 1.36 (GA there; the core chart supports `>= 1.32`).
* Version-bundle-specific defaults (a version that needs more memory expresses a validation minimum).

## 4. Proposed Solution / Design

### 4.1 Doctrine — "no hidden numbers"

For each provider and topology, every field that changes what runs is exactly one of:

1. **Declared default** — published in the Provider CR, persisted into the Instance by admission.
2. **Required** — no default; an Instance without it is rejected.
3. **Documented absence** — absence has one stable meaning that never changes between provider releases. No default, never persisted. **Declared, not inferred,** and only for **parameter** paths: the Provider lists them in the typed field `ProviderSpec.defaulting.absence: [{scope, path, meaning}]` (`scope` is `instance`, `topology` or `component:<name>`), compiled by provider-sdk from `topology.yaml` and linted for a written meaning. (A schema extension such as `x-openeverest-absence` does not work: `ParametersSchema.OpenAPIV3Schema` decodes into `apiextensionsv1.JSONSchemaProps`, whose only `x-` fields are the `x-kubernetes-*` ones, so every typed reader — core's informer, provider-runtime — silently drops it.)

**Core-typed groups** `storage`, `resources` and `schedulingPolicy` have no documented absence. Each group is classified per provider and component (§4.9). A **follows-absence** group is never defaulted, and the provider must treat `{}` exactly like absence (conformance: `Sync({}) == Sync(bare)`; PSMDB already does — `hiddenStorage`/`hiddenResources` fill every unset leaf from the engine, `internal/provider/hidden.go:118-145`, and `backupAgentResources`, `backup.go:192-214`), so "follow the engine" is written `{}`. For an **atomic defaultable** group (`resources`, `schedulingPolicy`), with or without a declared default yet, `{}` is a value ("none") that the default never overrides. The **per-leaf** group `storage` given as `{}` still receives its leaf defaults (structural defaulting fills a leaf under an existing parent), so `storage: {}` means "default size", and a set `storage.size` is changed, never cleared. Turning a component off is done by removing the component, or by `replicas: 0` where the provider supports it.

**`service` is different:** its absence already has a provider-defined meaning (PS MySQL: not exposed, `engine_config.go:59-68`), and its children are values. Providers never declare defaults under `service` (provider-sdk rejects them, as for `storageClass`); the only default there is the CRD's static `serviceType: ClusterIP`, which is the same in every release.

Once a provider declares its defaults, its private Go fallbacks are removed (on the schedule in §4.9). `Sync` reads only `spec`.

### 4.2 Provider contract (core `api/core/v1alpha1`)

* **`ProviderSpec.defaultTopology`** (string), with CEL `!has(self.defaultTopology) || self.defaultTopology in self.topologies`. provider-sdk requires it when a provider has more than one topology.
* **Component defaults are JSON-Schema `default` keywords inside `topologies[t].components[c].supportedFields`** (the per-component schema over `ComponentSpec` that providers already publish). **Parameter defaults are the `default` keywords already present in the three `parametersSchema`s** (instance, topology, component) — today published and ignored. No `ComponentDefaults` Go type; the `// TODO: Do we need defaults?` is deleted.
* **Granularity is fixed by core, not chosen per author:**

  | Field | Default applies |
  |---|---|
  | `resources`, `schedulingPolicy` | atomic (object-level `default`): a user's `limits` never meets a default `requests` |
  | `storage` | per leaf; provider-sdk injects every sibling property as `{}` so a leaf default never narrows what `supportedFields` declares supported |
  | `service` | **never defaulted by providers** (only the CRD's static `serviceType: ClusterIP`) |
  | `type`, `replicas`, scalar parameters | scalar |
  | `storage.storageClass` | **never defaulted** (cluster-specific) |

* **`Storage.Size` becomes `*resource.Quantity`** (today a typed Go client serialises `"size":"0"`, which blocks any default).
* **Provider status (computed by core):** condition `DefaultsValid` (declared defaults validate against the full Instance schema) and, per topology, `minimalInstance: Supported | RequiresInput` with the list of paths a user must supply (e.g. KServe's model). Computed in status, not by provider-sdk, so it stays correct under admin overrides (§4.8).

Authoring stays readable: `topology.yaml` keeps a `defaults:` block (a partial `ComponentSpec`, no `version`/`image`), which provider-sdk compiles into the schema `default`s above and lints (complete for every required field of every topology, or the path listed as user-supplied; no `storageClass`; dev-floor sizing — §4.7).

### 4.3 Instance contract

* **`spec.topology.type` is immutable once set**, rule on `InstanceSpec` (so removing the whole `spec.topology` is caught too): `!has(oldSelf.topology) || (has(self.topology) && self.topology.type == oldSelf.topology.type)`.
* CEL for identity fields: `components[*].type` may not be removed once set; `spec.components` may not be removed once set; `spec.version` may not be removed once set (phase 2, with §4.10). Verified: transition rules work on values of the `components` map (correlated by key) and pass the CRD cost estimator.
* **Removal of a core-typed property is banned in the CRD**, by CEL transition rules on `ComponentSpec` and its nested types: `replicas`, `storage`, `storage.size`, `storage.storageClass`, `resources` and `schedulingPolicy` may not be removed once set (`!has(oldSelf.x) || has(self.x)`). CEL runs inside the apiserver, so this guard is never down and gives the same answer whether core is up or not. It needs no Provider data, because these groups have no documented absence (§4.1): "follow the engine" is written `{}`. `service` is **not** covered: its absence has a provider-defined meaning, its children are values, and nothing under it is ever refilled by a provider default (§4.1). Only schema property nodes are covered: map keys (`nodeSelector`) and list items (`tolerations`) are values and can be removed freely. Verified in an apiextensions v0.37.4 harness: the rules correlate by key inside the `components` map, fire on removal and not on a scale-up, and pass the CRD cost estimator.
* **Messages are static** (`messageExpression` with `string(oldSelf.replicas)` exceeds the CRD cost budget by more than 100×), generated per path: atomic groups "may not be removed; set it explicitly, or set {} to clear it"; `storage`, its leaves and `replicas` "may not be removed; set it explicitly"; all add "If you never set it, retry: the server default could not be carried over." When the mutator chooses *leave absent*, it adds an admission warning that quotes the old value (`spec.components[engine].replicas: current value 5`), so the old value is shown whenever core is up.
* Parameters are `x-kubernetes-preserve-unknown-fields`, which CEL cannot read, and component-key removal needs the Provider (required vs optional). Both are guarded by the core validating webhook (§4.6).

### 4.4 One pure function

`Default(new, old *unstructured.Unstructured, provider *ProviderSpec) (patch, warnings, denials)` lives in core (next to the API types; imported by core and provider-runtime). It works on **unstructured JSON** (unknown fields from a newer core survive; typed zero values don't block defaults) and applies the apiextensions **structural defaulting** algorithm already linked in core (`internal/v1tov2/convert/backup/validate.go`), with types injected via core's existing `withTypes`. Tested on partial `supportedFields` schemas: works (null gets the default, object-level defaults are atomic, a leaf default applies only under an existing parent).

Order: topology → required components added as `{}` → component fields → the three `parameters` payloads. It never overwrites a set value. It returns one warning per component, e.g. `engine: defaulted replicas=3, storage.size=10Gi (percona-server-mongodb 0.7.0)`.

### 4.5 Create and update semantics

Kubernetes runs mutating admission → CRD schema + CEL validation → validating admission (verified in `k8s.io/apiserver@v0.37.4`: `registry/generic/registry/store.go:721` → `:825` → `:839`; create `:569` → `:575`). So a webhook that refills on every write would hide a removal from CEL.

**Filling** applies to every path **P that has a declared default** for this Instance's provider, topology and component. **Removal** is checked at defaulting granularity (§4.2 table) for every schema property present in `oldObject` — `components[*].{replicas,storage,storage.size,storage.storageClass,resources,schedulingPolicy}` and every leaf of the three `parameters` payloads (`service` is excluded, §4.1) — *not* only for declared-default paths. Denial is the default; a parameter path the Provider declares in `defaulting.absence` is the only exception. (Guarding only declared-default paths would let a removal slip through on a required field, or while the Provider is unknown, and be refilled later when a default appears.) Edits *inside* an atomic group (`resources.limits.cpu`) are not removals: the group is still present, so nothing can refill them.

Two components share the work. The **mutating webhook** fills and carries over; it never denies. The **validators** — CRD CEL for core-typed properties (§4.3) and the core validating webhook for component keys and parameters (§4.6) — judge the *final* object against `oldObject`, after every mutator has run.

| Operation | P in request | P in `oldObject` | managedFields owner of P (or of any path below it) in `oldObject` | Mutator | Validators (final object) |
|---|---|---|---|---|---|
| CREATE | absent | — | — | **fill** if P has a declared default | — |
| UPDATE | absent | absent | — | **fill** if P has a declared default (P was never set: Instance predates the feature, missed admission, or P's default is new) | pass |
| UPDATE | absent | present | **none** (server default) | **carry the old value over**, warn — covers `kubectl replace`, Argo CD `Replace=true`, HTTP API PUT of a manifest that never contained P; needs no Provider data, so it also runs when the Provider is not found; applies whether or not P still has a declared default; skipped for documented-absence paths | pass (value present) |
| UPDATE | absent | present | a manager | leave absent | **deny** with the per-path message (§4.3); the mutator's warning quotes the old value. Allowed only for a documented-absence parameter path |
| UPDATE, Provider not found | absent | present | a manager | leave absent | **deny** (no exception can be proven) |
| UPDATE, mutator down | absent | present | any | — | **deny** (carry-over did not run); the message's last sentence applies; retry |
| any | present | any | any | untouched | pass |

Removing a required component is denied by the core validating webhook. Removing an optional component (map key) is always honoured; a component added on update gets its defaults. "Owner of P" means any manager owns P or any path below it: atomic defaults such as `resources` are owned leaf by leaf in `FieldsV1`. managedFields are read only by the mutator, to choose between *carry over* and *leave absent*; the validators use a plain old/new diff.

**Why managedFields:** managedFields are computed *before* mutating admission on create, update, patch and apply (verified: `handlers/create.go:199-203`, `update.go:160-182`, `patch.go:525/708`), so admission-filled values are owned by no manager. They stay unowned through re-applies of a minimal manifest (SSA prunes only the applier's previous set; client-side apply leaves fields absent from last-applied alone), through updates that don't change them (an Update claims only the fields it changes), through CSA→SSA upgrades (`csaupgrade` transfers only the CSA manager's fields), and through manager capping (`ancient-changes`). A user who sets the field takes ownership. So "unowned" means "server default", with no new annotation or status. managedFields only ever choose between *carry over* and *leave absent* (then denied) for a value that is present; they never decide a *fill*. A wrong reading therefore yields an extra carry-over (warned) or an extra denial (loud), never a silent change. Two cases worth knowing: a client can send its own managedFields (ownership is advisory, not a trust boundary — worst case a carry-over instead of a denial); and a re-create such as a Velero restore makes the creator own every field in the body, so removals after a restore are denied, which is safe. Once a second API version exists, managedFields paths must be decoded through the same conversion structured-merge-diff uses.

**GitOps outcomes:**

| Action | Result |
|---|---|
| Minimal manifest, first apply (SSA, CSA, Argo CD, Flux, API) | defaults persisted, unowned; no OutOfSync (Argo CD server-side diff excludes webhook mutations by default) |
| Same manifest re-applied, or replaced | no change |
| User adds `replicas: 5` | user owns it |
| User deletes that line from Git | sync **rejected** with the message above; never a scale-down |
| Provider release changes default 3 → 5 | existing Instances unchanged (value persisted); new Instances get 5 |
| Provider release declares a default for a path that had none | backfilled by the nudge (§4.6), behaviour-equal by the conformance gate (§4.9) |

`everestctl instance update` help text ("`--set path=null` lets server-side defaulting reapply") changes: to return to a default, set the value.

### 4.6 Where it runs, failure policy, backstop

* **One core mutating webhook** on `instances`, served by the core controller (2 replicas), registered by the core chart. Not one per provider: defaults are data core already reads, one webhook works for every provider on day one, and it avoids 18 chart changes and a release train per fix. PR #3996's provider-served webhook is not merged; there is exactly one mutator on `instances` (Kubernetes does not order mutators, and #3996's RFC 7386 merge, where `null` deletes, contradicts carry-over). Core warns in its status when a second mutating webhook matching `instances` appears (it already enumerates webhook configurations in `internal/v1tov2/apihealth`).
* **Mutating webhook — fails open.** Three entries, all `failurePolicy: Ignore`, `sideEffects: None` (dry run works), `reinvocationPolicy: IfNeeded`, matchCondition "not terminating": CREATE; UPDATE with `object.spec != oldObject.spec`; UPDATE with `object.spec == oldObject.spec` (the nudge, metadata-only writes and finalizers). Fill-only and idempotent as Kubernetes' good-practices page requires ("Let your mutating webhooks 'fail open' … Use a validating controller to check the state of requests"). Verified: Instance has only the `status` subresource, so no `scale` write can bypass it; PATCH and apply arrive as UPDATE.
* **Core validating webhook `instance-removals.core.openeverest.io` — fails closed, but only where it matters.** UPDATE only, `failurePolicy: Fail`, `sideEffects: None`, short timeout, served from the same pods and the same Provider informer as the mutator (so they agree on `defaulting.absence`). Its matchConditions are "not terminating" plus a narrowing expression that matches only when a **component key** present in `oldObject` is missing from `object`, or a **`parameters` payload** changed (instance, topology or component; CEL cannot recurse into `preserve-unknown-fields` content, so this is a coarse superset — lab check whether key loss to a fixed depth can be matched instead). The handler diffs `oldObject` against the final `object`: it denies removal of a required component, denies removal of a parameter leaf unless declared in `defaulting.absence`, and denies such removals when the Provider is not found. Its message says whether the value was user-owned ("set it explicitly") or server-filled ("core defaulting did not run; retry").
  * The narrowing expression is **generated** from the §4.2 granularity table, with a unit test that fails when a `ComponentSpec` field is added without being classified. Every access is `has()`/`in`-guarded and the rule is UPDATE-only: under `Fail`, a matchCondition *evaluation error* rejects the write without calling the webhook (`webhook/matchconditions/matcher.go`). Tested in cel-go: removals match, scale/add/optional-component-removal/CREATE/no-components/toleration-removal do not; cost 6–69 against the 2.5M budget (apiserver environment still to be lab-checked).
  * A ValidatingAdmissionPolicy cannot replace it: with `paramRef.selector` over all Providers it evaluates once per Provider and cannot express "this Instance's Provider is missing ⇒ deny", and per-provider bindings disappear on uninstall.
* **While core is down** (maintainer decision D-1):

  | Write | Result |
  |---|---|
  | Spec edit that removes nothing, parameters unchanged (resize, scale, add a component, change version) | admitted; Sync waits for the nudge only if the Instance now lacks a default (gate below) |
  | Removal of a core-typed value | rejected by CRD CEL — the same answer as when core is up |
  | `kubectl replace` / Argo CD `Replace=true` of a minimal manifest | rejected by CRD CEL (carry-over did not run); retry when core is back |
  | Component removal, or any parameters change | rejected (`failed calling webhook "instance-removals.core.openeverest.io"`); the CLI translates this to "OpenEverest core is unavailable: removals and parameter changes are paused, other changes work" |

  This narrows the instance-validation rule "an outage of a provider or of core never blocks an Instance write" (provider admission webhook, openeverest/openeverest#3362, `failurePolicy: Ignore`); the exception shrinks from *every spec edit* to *component removal and parameter changes*.
* **provider-runtime** applies `Default()` in memory inside its validating webhook before `Validate`, on the raw `req.Object` and `req.OldObject` (managedFields and unknown fields need the raw JSON): `Default(in, old)` and `Default(old, nil)`, so its ratchet (`check(in, old)` against `check(old, nil)`, `reconciler/admission.go`) compares like with like. When `Default(in, old)` adds paths that `Default(old, nil)` does not, it warns: "defaults for spec.components[proxy] are pending: OpenEverest core is unavailable". Validating webhooks and their matchConditions see the mutated object (verified, `store.go:721` → `:839`; `webhook/generic/webhook.go:364-372`), so a nudge that core fills does match the provider's `spec-changed` condition and the filled values are validated; a nudge while core is down changes nothing and is skipped (etcd skips byte-identical writes, `etcd3/store.go:562`).
* **Backstop — the nudge.** Core's Instance controller re-sends an Instance unchanged whenever `Default(stored) != stored` (on Instance events, and when a Provider's declared-defaults hash changes). A spec-unchanged Update still runs mutating admission and is persisted when admission changes the bytes (verified: `store.go:709-721`, `etcd3/store.go:562`), and the requester gains no ownership (structured-merge-diff drops empty managers). Because the webhook is co-located with the nudger, the nudge fails only when the Provider doesn't exist yet; a watch on Providers re-enqueues. Rate-limited; `resourceVersion` preconditions; skips terminating Instances (the webhook doesn't fill them, so the nudge would loop); condition `Defaulted` with `observedGeneration` (`False`: `ProviderNotFound` / `Rejected` + message) and an Event. **No "defaulted once" latch**: removals fail closed (§4.5), so "absent in both" can only mean "never set", and the nudge can always fill.
* **Sync gate (replaces the first-Sync gate).** provider-runtime records the generation of its last successful `Sync` (`observedGeneration` of its `Provisioned` condition; not `status.observedGeneration`, which moves on every status write). It holds `Sync` while `Default(stored, nil)` would change the stored spec (the nudge's predicate; a leaf default under an absent optional parent, or an absent optional component, never counts) **and** either the Instance has never been synced or its `metadata.generation` is newer than the last synced generation. Core's `Defaulted=True` for the current generation overrides the local check (version skew: a provider's copy of `Default()` can lag core's by a release). A held Instance keeps its last synced state and reports reason `DefaultsPending` on provider-runtime's own sync condition, copying core's `Defaulted=False` reason (e.g. `Rejected`) when there is one (core's `Defaulted` condition stays core's; separate field managers). `Ready` changes only once the Instance's progress deadline expires (the Instance status design reports an unnamed wait as stalled after a deadline, not at once).
  * An edit made during a core outage that adds an absent path (e.g. a new `proxy: {}`) waits until the nudge fills it, instead of syncing on Go zero values. No database is ever built on in-memory defaults.
  * Rare and conservative: if core is down after a provider release added a default and before the nudge backfilled it, an unrelated edit (an emergency resize) is held until core returns, although that release's legacy fallback would have made it safe. Documented in the outage table.
  * A provider release that declares a new default does not change `metadata.generation`, so provisioned Instances keep syncing on their stored spec with that release's legacy fallback (§4.9) until the nudge backfills them. The fleet never goes Not Ready.
* Rejected backstops: writing defaults via SSA under a dedicated field manager (it prunes its own earlier fields on the next apply and makes it an owner, so a user's later `kubectl apply --server-side` conflicts) and via merge patch (makes an owner).
* Status hygiene: core and provider-runtime patch their own conditions with separate field managers.

### 4.7 Capacity defaults (decided: permissive)

Any path may carry a declared default; no default means required. Providers **may** declare `storage.size` and `resources` defaults. **Sizing follows v1** wherever v1 had the engine (§4.13), so a user moving from v1 gets the database they know; where v1 had no equivalent, the default is a **development floor**: the smallest configuration that keeps the topology's guarantees (e.g. three voting members) and schedules on the reference dev cluster. A provider that wants strictness (PSMDB today: `required: [storage]`) declares no default. Production sizing is the job of presets. Guard rails: per-component admission warnings, the CLI cost summary, UI "default" badges (§4.11), `minimalInstance` in Provider status, and a scaffolded minimal-manifest chainsaw test per topology. Rationale: today is already permissive — minimal manifests silently get 1Gi/6Gi hidden fallbacks — so the strict option would break those manifests now; the permissive option makes the same behaviour visible.

### 4.8 Admin overrides

Precedence: **user value > preset (applied by the client, so it arrives as user values) > admin override > provider-shipped default**.

Phase 2 (maintainer decision D-3): provider-sdk renders an admin overlay from chart values into a separate Provider field (e.g. `spec.defaultOverrides`), keeping the provider-shipped `default`s intact. The webhook uses overlay ⊕ shipped **only on CREATE**, and **only shipped values** whenever it fills on UPDATE (backfill, nudge) — so an admin raising PXC storage to 100Gi never grows running 6Gi volumes, and no "provisioned" signal is needed to decide. Core publishes the effective defaults in Provider status for clients.

### 4.9 Migration and provider releases

* **Before GA** (§4.12 G3), each provider aligns its Go fallbacks, schema `default`s, uiSchema and presets on one value per field (§4.13). Those values are frozen from GA until release N.
* **Release N** (2.1) of each provider declares defaults **equal to its GA Go fallbacks** and **keeps** the fallbacks. A conformance invariant in `provider-runtime/conformance` enforces `Sync(bare) == Sync(Default(bare))` per topology, parameters included, and `Sync({}) == Sync(bare)` for every follows-absence group (comparing `Sync` output, not warnings: Peat warns "unsupported" on `{}`, `validate.go:283`). Known cases to fix before their release N: KServe (`schedulingPolicy: {}` materialises an empty pod template, `llminferenceservice.go:720`). The nudge backfills existing Instances.
* **Release N+1** deletes the fallbacks (values do not change: they were aligned before GA; a later change affects new Instances only, since existing ones hold persisted values), turns on the uiSchema-derivation lint (so the wizard doesn't regress to 1Gi in N), and sets `Release.minUpgradableFrom: N` (spec 009) with a preflight requiring `Defaulted=True` on every Instance.
* **Every later release** that declares a default for a path that had none must pass the same conformance invariant for that path.
* **v1→v2 converter** emits every value explicitly or refuses adoption. No limits ⇒ `resources: {}` only where the topology declares a `resources` default (there `{}` means "none"); where it declares none, `{}` means the provider's absence behaviour (PSMDB `hidden`: follow the engine), so the converter emits the explicit v1 values or refuses.
* **A core-typed group whose `{}` means "like absence" must never gain a declared default:** stored `{}` values would silently change meaning to "none" (PSMDB `hidden.resources` would lose its memory limit, and "a hidden member without a memory limit would size its cache from the whole node"). Each provider therefore classifies every core-typed group of every component as either **defaultable** (`{}` means "none"; absent means today's fallback, later the declared default) or **follows absence** (`{}` means the same as absent; never defaulted). The classification is published with the provider and checked by the conformance invariant (`Sync({}) == Sync(bare)` only for follows-absence groups); provider-sdk fails `generate` when a follows-absence group gains a default or a group changes class. Today's code already matches for engine groups: PXC and PG overwrite resources with `{}` (none) and keep the template's values when absent (`provider.go:208`, `:174`). Leaf defaults inside `storage` are allowed.
* **Parameter defaults** are switched on per provider only after an audit of its `+default` markers.

### 4.10 Version (phase 2)

`spec.version` is persisted at CREATE from `defaultVersion`, carried over like any declared default, and may not be removed (CEL). `status.version` becomes observation only. Amend spec 009. Rationale: one rule ("what runs is in spec"); `status` is excluded from GitOps and from most restores, so today an Instance without `spec.version` restored from backup silently resolves the current default.

### 4.11 Clients

* **CLI:** drop `firstTopology`; send what the user gave (plus preset / `-f` / `--set`); run a server dry run first and print a per-component summary (`engine: 3 × 1 CPU / 4Gi, 10Gi`), confirm only on a TTY (`--yes` skips; non-TTY never blocks); if the dry run carries no defaulting warnings, say "defaults pending: core webhook unavailable"; if `minimalInstance` is `RequiresInput`, prompt on a TTY or fail naming the exact `--set` paths and the available presets. `--dry-run=server -o yaml` is the documented way to get a complete manifest for Git, and strips server-populated fields (`metadata.managedFields`, `uid`, `resourceVersion`, `creationTimestamp`, `generation`, `status`) — today `pkg/cli/instance/create.go` prints the server response as is, and a committed `managedFields` breaks the next server-side apply.
* **UI:** the wizard starts from the Provider's effective defaults but **submits only the values the user changed**, so the server fills the rest and UI-created Instances behave exactly like CLI- and `kubectl`-created ones (otherwise the API server's field manager would own every prefilled value). A review step shows the server dry run; the overview shows "default" badges for unowned values (managedFields). uiSchema `defaultValue`s for sizes are derived by provider-sdk, never authored (uiSchema contract, openeverest/specs#28 / openeverest/openeverest#3480).
* **GitOps docs:** the outage table (§4.6); recommend `syncPolicy.retry` (component removals, parameter changes and minimal `Replace=true` syncs fail while core is down, and Argo CD auto-sync does not retry a failed SHA without it); the `{}` convention for clearing an atomic group, and per provider what `{}` means for each group; that deleting `serviceType` from Git returns it to the CRD's `ClusterIP` (a static Kubernetes-style default); explain that a value someone set by hand (e.g. in the UI) must be declared in Git before a `Replace=true` sync of a manifest without it is accepted.

### 4.12 Delivery: before GA and v2.1

The machinery (§4.4–§4.6) can arrive after GA: §4.9 already retrofits it onto Instances created before it exists. What cannot wait is anything that changes what the GA API *means*, because changing it after GA breaks users. Issues for the first group carry the core `v2.0.0-ga` milestone.

**Before GA**

| Step | Content | Why before GA |
|---|---|---|
| **G1 — default topology (#3996, narrowed)** | `ProviderSpec.defaultTopology` + CEL that it names one of `topologies`; `spec.topology.type` immutable once set (rule on `InstanceSpec`); CLI uses `defaultTopology` instead of `firstTopology`, and when a topology needs values that have no default it fails naming the `--set` paths and the presets (no auto-pick). provider-sdk#95 trimmed to the `defaultTopology` passthrough (released after the core tag that contains the field). Every provider with more than one topology declares one (Valkey: `replication`). | fixes #3988 and the CLI/runtime disagreement in #3546; immutability added after GA would reject writes GA accepted |
| **G2 — CRD hardening** | `Storage.Size` becomes `*resource.Quantity`; the CRD removal rules of §4.3 (static messages) and the identity rules | every provider compiles against `Storage`; typed clients store `"size":"0"` today, which a later default can never fill; removal rules added after GA would reject manifests GA accepted |
| **G3 — provider value alignment** (§4.13) | per provider: one value per field across Go fallback, schema `default`, uiSchema and presets, following v1; each core-typed group classified *defaultable* or *follows absence* and `{}` made to behave accordingly | GA values become the legacy values that 2.1 must reproduce exactly; after GA a changed fallback silently resizes running databases |
| **G4 — freeze, wording, migration** | Go fallback values are frozen from GA until the provider's 2.1 release N; the instance-validation docs do not promise "core never blocks an Instance write"; the v1→v2 converter emits explicit values (§4.9); `everestctl instance update` help no longer says `--set path=null` reapplies a server default | each would otherwise be a broken GA promise or a GA-stored value with an ambiguous meaning |

**v2.1**

| Step | Content |
|---|---|
| **B0 — lab checks** | §7; gate B1 |
| **B1 — core admission** | `ProviderSpec.defaulting.absence`; `Default()`; mutating webhook (three `Ignore` entries, managedFields carry-over, warnings); `instance-removals` validating webhook with its generated matchCondition and classification test; CLI outage-error translation |
| **B2 — core backstop and status** | the nudge; `Defaulted` condition; Provider status (`DefaultsValid`, `minimalInstance`) |
| **B3 — provider-runtime** | Sync gate; `Default()` on both sides of the admission ratchet; pending-defaults warning |
| **C — provider-sdk** | compile `defaults:` into schema `default`s with fixed granularity and sibling injection; `defaulting.absence`; lints (no `default` under `service` or on `storageClass`, group classification unchanged across releases, uiSchema sizes derived); minimal-manifest chainsaw scaffold; conformance invariants |
| **Providers** | release N declares the GA values as defaults and keeps the fallbacks; release N+1 deletes them (§4.9) |
| **Clients and docs** | CLI dry-run summary and `-o yaml` stripping; UI submits only changed values and shows "default" badges; docs at openeverest.io/docs (doctrine, precedence, outage table, `{}` convention, complete manifest for Git) |

**Phase 2 (after 2.1):** admin overrides (§4.8, D-3); `spec.version` (§4.10, D-4).

**Spec amendments:** 006 (precedence: user > preset > admin > shipped); 009 (phase 2, version); the uiSchema contract in openeverest/specs#28 (size `defaultValue`s are derived, never authored). The instance-validation and Instance-status designs, when published here, record the D-1 exception and the `DefaultsPending` hold.

### 4.13 Provider value alignment (before GA)

Today each provider keeps a "default" in up to five places that disagree:

- Go fallbacks;
- `supportedFields` and `parametersSchema` `default`s;
- the uiSchema `defaultValue`;
- presets;
- the `config.components.*.defaults:` blocks in `topology.yaml`. These blocks are dead: provider-sdk drops them (`internal/generate/assemble.go:261`) and the field is commented out in core.

Inventory on `main`, 2026-12-23: PSMDB 86dc924, PXC 4b21a1e, PG 174693a, PS f3b263a, Valkey 735cbd7.

**Rules for G3**

- **One value per field.** Before GA, every provider picks one value per field. The Go fallback, the uiSchema `defaultValue` and the `topology.yaml` `defaults:` block all carry it. The `defaults:` block becomes the authoring source that provider-sdk compiles in 2.1.
- **Presets are named sizes and may differ.** No preset may present itself as "the default" with other values.
- **Follow v1.** For engines v1 had (MySQL/PXC, MongoDB/PSMDB, PostgreSQL), the value is what a v1 user got from the wizard's pre-selected `small` size, with requests equal to limits. Where v1 had no equivalent, the value is a development floor (§4.7). Memory is written in `Gi` (v1 sent decimal `G`).
- **Make defaulted fields optional.** A field that gets a value here is no longer required by `Validate` (D-2); validation minimums stay.
- **No default for follows-absence groups,** in the UI either: the form leaves them empty.
- **Values are frozen** from GA until release N (§4.9).

**v1 baseline**

Sources: `openeverest@v1.x` `ui/.../cluster-form/resources/constants.ts` and the everest-operator.

| Item | MySQL | MongoDB | PostgreSQL |
|---|---|---|---|
| Engine replicas | 3 | 3 | 2 |
| Engine CPU / memory / storage | 1 / 2G (3G for 8.4) / 25Gi | 1 / 4G / 25Gi | 1 / 2G / 25Gi |
| Proxy | HAProxy | mongos (sharded only) | PgBouncer |
| Proxy replicas | engine replicas | engine replicas | engine replicas |
| Proxy CPU / memory | HAProxy 200m / 200M; ProxySQL 600m / 1G + 2Gi volume | mongos 1 / 2G | PgBouncer 200m / 128Mi (operator); the v1 UI's 1 CPU / 30M is a mix-up and is not copied |
| Sharding | — | 2 shards, 3 config servers | — |
| Expose | ClusterIP | ClusterIP | ClusterIP |

**GA values (✗ = changes on `main`)**

| Provider | Field | Today (Go / UI) | GA value | Basis |
|---|---|---|---|---|
| PSMDB | default topology | replicaSet / replicaSet | `replicaSet` | all agree |
| | engine replicas | 3 / 3 | 3 | v1 |
| | engine CPU / memory | — / 1, 4Gi, required | 1 / 4Gi ✗ Go fallback, not required | v1 |
| | engine storage | 10Gi / 25Gi, required | 25Gi ✗ | v1 |
| | `numShards` | 2 / **1** | 2 ✗ UI | v1 |
| | configServer replicas | 3 / 3 | 3 | v1 |
| | configServer CPU / memory | — / 1, 2Gi | 1 / 2Gi ✗ Go fallback | no v1 value (operator default); keep the UI's |
| | configServer storage | 10Gi / 10Gi | 25Gi ✗ | v1 (same as engine) |
| | mongos replicas | 3 / 3 | 3 | v1 |
| | mongos CPU / memory | — / 1, 2Gi | 1 / 2Gi ✗ Go fallback | v1 |
| | hidden resources / storage | follows engine / 1, 4Gi, 25Gi | follows absence ✗ UI must not pre-fill | follows the engine |
| PXC | engine replicas | 3 / 3 | 3 | v1 |
| | engine CPU / memory | — / 4, 8Gi | 1 / 3Gi ✗ | v1 small for 8.4, the default version |
| | engine storage | 6Gi / 100Gi | 25Gi ✗ | v1 |
| | proxy type | none, required / haproxy | `haproxy` ✗ Go fallback, not required | v1 |
| | proxy replicas | 2 / 2 | 3 ✗ | v1 (= engine replicas) |
| | HAProxy CPU / memory | 200m, 256Mi / 0.2, 0.25Gi | 200m / 200Mi ✗ | v1 |
| | ProxySQL CPU / memory, storage | 200m, 256Mi, 2Gi | no own default: the proxy default is HAProxy's; `Validate` requires limits ≥ 600m / 1Gi when `proxy.type: proxysql` ✗; storage 2Gi | v1 sizes; one default per component |
| PG | engine replicas | none, required / 2 | 2 ✗ Go fallback, not required | v1 UI |
| | engine CPU / memory | — / — | 1 / 2Gi ✗ | v1 |
| | engine storage | 1Gi / 25Gi | 25Gi ✗ | v1 |
| | proxy replicas | none, required / 2 | 2 ✗ Go fallback, not required | v1 (= engine replicas) |
| | PgBouncer CPU / memory | 200m, 128Mi / same | 200m / 128Mi | v1 operator |
| PS (MySQL; no v1, follows v1 MySQL) | default topology | groupReplication (Go) / async (CLI, UI) | `groupReplication` ✗ | Go and Percona recommendation |
| | engine replicas | none, fails at Sync / 3 | 3 ✗ Go fallback; `Validate` checks it | v1 MySQL |
| | engine CPU / memory | — / — | 1 / 3Gi ✗ | v1 MySQL 8.4 |
| | engine storage | none (operator) / 25Gi | 25Gi ✗ | v1 MySQL |
| | proxy type, async / GR | haproxy / haproxy; **router** / **haproxy** | `haproxy` / `router` ✗ GR UI | v1 / Go and MySQL's native router for GR |
| | proxy replicas | 2 / 2 | 3 ✗ | v1 MySQL (= engine replicas) |
| | proxy CPU / memory | — / — | per topology, the default type's value: async 200m / 200Mi (HAProxy), groupReplication 200m / 256Mi (Router) ✗; `Validate` requires memory ≥ 256Mi when `proxy.type: router` | v1 MySQL / Percona sample CR; one default per component |
| | orchestrator replicas | 3 / 3 | 3 | — |
| Valkey (no v1) | default topology | replication (Go) / cluster (CLI, UI) | `replication` ✗ | Go, simplest shape |
| | engine replicas (per shard) | **0** / **1** | 1 ✗ Go | development floor with one replica |
| | engine CPU / memory | — / 1, 2Gi | 1 / 2Gi ✗ Go fallback | UI |
| | engine storage | **none: ephemeral** / 10Gi | 10Gi ✗ | an unset value must not lose data on restart |
| | `numShards` (cluster) | 3 / 3 | 3 (+ schema `default`) | — |

**No default depends on another field.** A component has one `resources` default per topology, whatever its proxy type or version; a variant that needs more is a `Validate` minimum (decided 2026-12-24). Type- or size-dependent Go fallbacks could not be reproduced by 2.1's declared defaults.

**Existing Instances pick up the GA values** on upgrade where they left a field unset (decided 2026-12-24: acceptable before GA, announced in each provider's release notes, with "set the value explicitly before upgrading to keep it"). Exceptions where the change cannot be applied: a larger PVC needs a StorageClass with `allowVolumeExpansion`; Valkey Instances created without storage keep running without a volume, because the operator refuses to add persistence to an existing cluster (v2.1 needs a plan for them).

**Also part of G3, per provider**

- Fix the dead `defaults:` blocks to the values above, for example PS GR `router` and Valkey `replicas: 1`.
- Delete Go fallbacks that `Validate` makes unreachable.
- Adapt to `Storage.Size` becoming a pointer (G2).
- Declare `defaultTopology` (G1).
- Publish the defaultable or follows-absence class of each group, and make `{}` behave accordingly (§4.9).
- Clean up stale schema comments and examples (PXC's HAProxy-storage comment, PS `values.yaml` preset example).
- Add a chainsaw test that creates a minimal Instance per topology and asserts the values above.

## 5. Definition of Done

* **Before GA:** every provider has one value per field across Go, schema, uiSchema and presets, matching v1 where v1 had the engine; `defaultTopology` is declared and used by the CLI; `Storage.Size` is a pointer; the CRD removal rules are in place.
* `everestctl instance create --provider X` (no flags) creates a Ready Instance for every provider whose `minimalInstance` is `Supported`, and fails naming the missing paths otherwise.
* A minimal manifest applied with `kubectl apply` (CSA and `--server-side`), `kubectl replace`, Argo CD (CSA, ServerSideApply, ServerSideDiff, `Replace=true`) and Flux produces the same Instance as the UI and the CLI, with no drift and no conflicts on re-apply (k3d e2e).
* Deleting a user-set `replicas` from Git is rejected, with core up (the old value shown in a warning) and with core down (static message) (e2e).
* With core down, a resize and a new component are admitted, the new component waits in `DefaultsPending`, and both converge when core returns (e2e).
* The `instance-removals` matchCondition is generated, and a unit test fails on any unclassified `ComponentSpec` field.
* No provider has a private Go fallback for a field that has a declared default (lint + conformance).
* envtest covers: SSA re-apply, CSA, replace/PUT carry-over, nudge persistence and ownership, the mutator entries, the validating webhook and the CRD removal rules.
* Docs: the outage table, the `{}` convention, "why was my change rejected?".
* Docs at openeverest.io/docs: the doctrine, the precedence, "getting a complete manifest for Git".

## 6. Alternatives Considered

* **Providers handle missing values in `Sync`** (status quo). Rejected: produces the contradictions in §2, invisible to every reader, and moves running databases on provider upgrade.
* **Client-only defaults (CLI/UI fill; API/GitOps must be complete).** Rejected: breaks the API/GitOps parity principle, loses the dry-run preview; today's hidden fallbacks mean the API is already permissive.
* **"A preset is the default" / capacity only from presets.** Considered seriously (reversibility: strict→lenient is non-breaking). Rejected for phase 1 because today is already lenient; presets remain the production-sizing tool.
* **CRD structural `default:` markers.** Impossible: one `Instance` CRD for all providers; also applied on read without being persisted, so a change moves every stored object.
* **Typed `ComponentDefaults{Replicas, Storage, Resources}` + RFC 7386 merge (PR #3996).** Rejected: too narrow (can't carry PXC `proxy.type` or parameters), `null` deletes defaults, deep merge of `resources` yields requests > limits, `"size":"0"` blocks defaults.
* **Default on CREATE only (PR #3996).** Rejected: provider webhooks fail open, so Instances admitted during an outage or a one-shot GitOps bootstrap are never defaulted.
* **Default on every write, Kubernetes-style (removal resets to default).** Rejected: for a database, deleting `replicas: 5` from Git must not scale down; provider defaults change between releases, unlike built-in defaults within an API version.
* **"Sticky" update (absent ⇒ keep old value).** Rejected: silent (Git and cluster diverge), and fails when the webhook is down.
* **Removal ban inside a fail-closed mutating webhook (`Fail` on every spec-changing update).** Considered first and replaced: it contradicts Kubernetes' guidance ("Let your mutating webhooks 'fail open' … Use a validating controller"), blocks every Instance edit while core is down — incidents are exactly when databases get edited — and a mutator cannot see what a later mutator does, so a value dropped by a foreign mutator after ours would slip through. The split denies on the final object. Its one new risk is a gap in the narrowing matchCondition (fail-open by omission), which is why the expression is generated and its classification tested.
* **Documented absence on core-typed groups** (e.g. `hidden.resources` absent = follow the engine). Replaced by the `{}` convention (§4.1) so the core-typed removal ban can live in the CRD, never down and needing no Provider data. PSMDB's code already treats `{}` like absence.
* **Bringing `service` under the `{}` convention** by dropping the CRD's `serviceType: ClusterIP` default and changing PS MySQL to test `ServiceType == ""` Not chosen: it changes a public CRD default and a provider for no gain once nothing under `service` is ever provider-defaulted; excluding `service` from the removal ban is the smaller fix. Residual: deleting `serviceType` from Git returns it to `ClusterIP`, a static default identical in every release, documented.
* **A per-release `backfill` list of newly defaulted paths exempted from the Sync gate.** Not needed: the gate keys on `metadata.generation`, which a provider release does not change.
* **Removal denial only for declared-default paths.** Rejected in the final review: a removal of a required field, or one made while the Provider is unknown, would slip through and be refilled when a default later appears. Denial is the default; documented absence is the declared exception.
* **A per-path record of defaulted paths in an annotation or status.** Rejected in favour of managedFields, which already record exactly which values no one set, survive PUT (an omitted `managedFields` is preserved), and need no new state.
* **A "fully defaulted once" latch.** Rejected: turns the whole fleet Not Ready when a release adds a default; unnecessary once removals fail closed.
* **ValidatingAdmissionPolicies for the component and parameter removal bans.** In-apiserver, never down, GA since 1.30. Not chosen for phase 1: `paramRef` is static per binding, a selector over all Providers cannot express "Provider not found ⇒ deny", and per-provider bindings disappear on uninstall. Phase-2 option (open question): one core-maintained binding per Provider with `parameterNotFoundAction: Deny` plus a catch-all, reading absence lists core publishes in Provider status.
* **Provider-served defaulting webhook.** Rejected: 18 chart changes, provider pods are not HA, release train per fix.
* **Backstop writing defaults via SSA/merge patch.** Rejected: creates owners and conflicts.
* **MutatingAdmissionPolicy.** Future target at k8s ≥ 1.36.

## 7. Open Questions

**Maintainer decisions (taken 2026-12-23)**
* **D-1 — accepted.** The core `instance-removals` validating webhook uses `failurePolicy: Fail`; it is called only for Instance updates that remove a component or change a parameters payload. The instance-validation rule "never blocks an Instance write" gains this narrowed exception.
* **D-2 — accepted.** Providers may declare capacity defaults (§4.7), sized as in v1 wherever v1 had the engine, otherwise as a development floor.
* **D-3 — deferred to phase 2.** Admin overrides (§4.8).
* **D-4 — deferred to phase 2.** `spec.version` persistence with a spec 009 amendment (§4.10).

**Lab checks (gate B1, §4.12)**
* envtest: ownership of admission-filled fields across SSA, CSA, Update, replace; nudge persistence; that the webhook's `oldObject` carries `metadata.managedFields` and unowned detection works (including descendant ownership); reinvocation behaviour of the mutator entries; a mutator timeout during a minimal `Replace` (denied, then accepted on retry); a foreign mutator dropping a value after ours (denied).
* `matchConditions` on a CR with `x-kubernetes-preserve-unknown-fields` payloads: `object.spec != oldObject.spec`, the generated `instance-removals` expression (cost in the apiserver's environment; no evaluation error on CREATE, on an Instance without components, or without parameters), and whether parameter key loss to a fixed depth can be matched instead of any payload change.
* CRD removal rules: verified in a harness (correlation, cost with static messages); still to check: whether admission warnings reach the client on a request the CRD then denies (kubectl, Argo CD, Flux).
* Argo CD (CSA, ServerSideApply, ServerSideDiff, `Replace=true`, self-heal) and Flux: no drift, no conflicts; whether either surfaces admission warnings.
* Structural defaulting against every provider's real `supportedFields` and `parametersSchema`.
* Restore paths (Velero and our own): confirm that a restored Instance ends up with removals denied (creator owns every field), as reasoned in §4.5.

## 8. References

* v1 sizing: `openeverest@v1.x` `ui/apps/everest/src/components/cluster-form/resources/constants.ts`, `pages/database-form/database-form.utils.ts`; everest-operator `providers/{pxc,psmdb,pg}/applier.go`
* Kubernetes API conventions, Defaulting: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md
* Server-Side Apply: https://kubernetes.io/docs/reference/using-api/server-side-apply/
* CRD defaulting: https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#defaulting
* KEP-3962 MutatingAdmissionPolicy: https://www.kubernetes.dev/resources/keps/3962/
* Argo CD diff strategies: https://argo-cd.readthedocs.io/en/stable/user-guide/diff-strategies/
* Cluster API: core Cluster webhook persisting ClusterClass variable defaults (`core/webhooks/admission/cluster.go`, `internal/topology/variables/cluster_variable_defaulting.go`)
* CloudNativePG: defaulting webhook on create/update plus reconciler fallback (`internal/webhook/v1/cluster_webhook.go`, `internal/controller/cluster_controller.go`)
* `k8s.io/apiserver@v0.37.4`: `endpoints/handlers/{create,update,patch}.go`, `registry/generic/registry/store.go`, `storage/etcd3/store.go`
* Kubernetes admission webhook good practices: https://kubernetes.io/docs/concepts/cluster-administration/admission-webhooks-good-practices/
