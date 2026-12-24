# Instance Defaulting: Who Owns a Missing Value

*   **Status:** Draft
*   **Authors:** @recharte
*   **Created:** 2026-12-23
*   **Last Updated:** 2026-12-24
*   **Related Issues:** openeverest/openeverest#4075 (tracking), openeverest/openeverest#3988, openeverest/openeverest#3546, openeverest/openeverest#3480, openeverest/openeverest#3359, openeverest/openeverest#3362, openeverest/openeverest#3996, openeverest/provider-sdk#95, openeverest/provider-percona-server-mysql#14

---

## 1. Summary

When an Instance leaves a value unset, the value comes from exactly one place: a **default the provider declares in its Provider CR**, which **core writes into the Instance at admission** so every reader sees it. Providers own the *values*; core owns *one function, one webhook, one backstop, one precedence and one written doctrine*. Private Go fallbacks, `firstTopology` guessing and duplicated uiSchema size defaults go away. On update, a value is never silently changed: defaults fill only paths that were never set, server-filled values survive replace/PUT, and removing a value a user set is rejected with a message that says what to write. The atomic groups `resources` and `schedulingPolicy` are the exception: removing one returns it to the default, with a warning. This fixes `everestctl instance create --provider X` (#3988), gives every Instance an explicit topology (#3546), and removes a class of bugs where the UI, the CLI, `kubectl` and the provider each picked a different "default" database. Delivery is split (§4.12): the changes that shape the GA API, and the alignment of every provider's values on one number per field following v1 (§4.13), land **before v2.0.0 GA**; the admission machinery lands in **v2.1**.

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
* A minimal Instance (`providerRef` and nothing else) works for every provider that declares complete defaults, through every path: CLI, UI, `kubectl`, Argo CD, Flux, HTTP API, presets. It schedules on the reference dev cluster (§4.7) and gets every component whose absence the operator treats as unsafe (§4.1).
* A provider release never rejects a stored Instance that the previous release accepted (§4.12, G5).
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

**Core-typed groups** `storage`, `resources` and `schedulingPolicy` have no documented absence. `schedulingPolicy` is **defaultable** for every provider and component, classified here once (phase-2 admin overrides need it); `resources` is classified per provider and component (§4.9). A **follows-absence** group is never defaulted, and the provider must treat `{}` exactly like absence (conformance: `Sync({}) == Sync(bare)`; PSMDB already does — `hiddenStorage`/`hiddenResources` fill every unset leaf from the engine, `internal/provider/hidden.go:118-145`), so "follow the engine" is written `{}`. For an **atomic defaultable** group (`resources`, `schedulingPolicy`), with or without a declared default yet, `{}` is a value ("none") that the default never overrides, and removing the group returns it to the default (§4.5). The **per-leaf** group `storage` given as `{}` still receives its leaf defaults (structural defaulting fills a leaf under an existing parent), so `storage: {}` means "default size", and a set `storage.size` is changed, never cleared. Turning an optional component off is done by removing the component, or by `replicas: 0` where the provider supports it.

**Which components a minimal Instance gets.** A component is optional only if leaving it out is a safe, documented configuration. When an operator treats a component's absence as unsafe, the component is deployed when absent, with its defaults, as if `{}`; opting out needs an explicit `replicas: 0`, which gets an admission warning. At GA the provider treats absence as `{}`; in 2.1 core fills `{}` (§4.4). Today only PS MySQL is affected: `proxy` in both topologies and `orchestrator` in async. Percona's `unsafeFlags.proxy` / `unsafeFlags.orchestrator` are set only for the explicit opt-out.

**`service` is different:** its absence already has a provider-defined meaning (PS MySQL: not exposed, `engine_config.go:59-68`), and its children are values. Providers never declare defaults under `service` (provider-sdk rejects them, as for `storageClass`); the only default there is the CRD's static `serviceType: ClusterIP`, which is the same in every release.

Once a provider declares its defaults, its private Go fallbacks are removed (on the schedule in §4.9). `Sync` reads only `spec`.

### 4.2 Provider contract (core `api/core/v1alpha1`)

* **`ProviderSpec.defaultTopology`** (string), with CEL `!has(self.defaultTopology) || self.defaultTopology in self.topologies`. provider-sdk requires it when a provider has more than one topology.
* **Component defaults are JSON-Schema `default` keywords inside `topologies[t].components[c].supportedFields`** (the per-component schema over `ComponentSpec` that providers already publish). **Parameter defaults are the `default` keywords already present in the three `parametersSchema`s** (instance, topology, component) — today published and ignored. No `ComponentDefaults` Go type; the `// TODO: Do we need defaults?` is deleted.
* **Granularity is fixed by core, not chosen per author:**

  | Field | Default applies |
  |---|---|
  | `resources`, `schedulingPolicy` | atomic (object-level `default`, and `+structType=atomic` in the CRD): a user's `limits` never meets a default `requests` |
  | `storage` | per leaf; provider-sdk injects every sibling property as `{}` so a leaf default never narrows what `supportedFields` declares supported |
  | `service` | **never defaulted by providers** (only the CRD's static `serviceType: ClusterIP`) |
  | `type`, `replicas`, scalar parameters | scalar |
  | `storage.storageClass` | **never defaulted** (cluster-specific) |

* **`Storage.Size` becomes `*resource.Quantity`** (today a typed Go client serialises `"size":"0"`, which blocks any default).
* **Provider status (computed by core):** condition `DefaultsValid` (declared defaults validate against the full Instance schema) and, per topology, `minimalInstance: Supported | RequiresInput` with the list of paths a user must supply (e.g. KServe's model). Computed in status, not by provider-sdk, so it stays correct under admin overrides (§4.8).

Authoring stays readable: `topology.yaml` keeps a `defaults:` block (a partial `ComponentSpec`, no `version`/`image`), which provider-sdk compiles into the schema `default`s above and lints (complete for every required field of every topology, or the path listed as user-supplied; no `storageClass`; `resources` defaults set `limits` only; every default source agrees; dev-floor sizing — §4.7, §4.13).

### 4.3 Instance contract

* **`spec.topology.type` is immutable once set**, rule on `InstanceSpec` (so removing the whole `spec.topology` is caught too): `!has(oldSelf.topology) || (has(self.topology) && self.topology.type == oldSelf.topology.type)`.
* CEL for identity fields: `components[*].type` may not be removed once set, and has `MinLength=1`; `spec.version` may not be removed once set (phase 2, with §4.10). There is no rule on `spec.components`: removing the keys one by one already reaches `components: {}`, so such a rule protects nothing, and it made typed updates fail (below). Verified: transition rules work on values of the `components` map (correlated by key) and pass the CRD cost estimator.
* **Removal of a core-typed property is banned in the CRD** where removal could scale down members or lose a volume, by CEL transition rules on `ComponentSpec` and its nested types: `replicas`, `storage`, `storage.size` and `storage.storageClass` may not be removed once set (`!has(oldSelf.x) || has(self.x)`). CEL runs inside the apiserver, so this guard is never down and gives the same answer whether core is up or not. It needs no Provider data, because these groups have no documented absence (§4.1). `resources` and `schedulingPolicy` are **not** banned: removing one costs a restart, not data (lowering `limits.memory` from 64Gi to 1Gi is allowed anyway), and the ban broke server-side apply, `helm upgrade` of chart-shipped presets and the UI section edit. Removing either group means the default applies (§4.5); `{}` still means "none". `service` is **not** covered: its absence has a provider-defined meaning, its children are values, and nothing under it is ever refilled by a provider default (§4.1). Only schema property nodes are covered: map keys (`nodeSelector`) and list items (`tolerations`) are values and can be removed freely. Verified in an apiextensions v0.37.4 harness: the rules correlate by key inside the `components` map, fire on removal and not on a scale-up, and pass the CRD cost estimator.
* **`resources` and `schedulingPolicy` are marked `+structType=atomic`**, so server-side apply owns each group as a unit, and `{}` and a replacement survive apply (without the marker, re-applying `{}` after owning its children is stored as null). envtest covers every rule under Update, server-side apply and merge patch.
* **`storage.storageClass` is immutable once set**, not only non-removable: a PVC's class cannot change, so a change is more dangerous than a removal, and tightening the rule after GA would break manifests that GA accepted.
* **A write that changes a component's `type` is exempt from the storage rules**, so a proxy switch from ProxySQL to HAProxy can drop the dead `proxy.storage`, and a provider that forbids a field for one type cannot deadlock a switch. The storage rules therefore sit on `ComponentSpec`, where they can see `type`.
* **Typed-client traps.** A typed Go client omits empty strings and zero values on a round trip, and the API server's own update path is typed. So the `size` rule lets a stored zero (`"0"`, written by every typed client before `Storage.Size` became a pointer) be removed, and a stored `type: ""` counts as unset, so it never makes a typed update fail.
* **Presets carry no transition rules.** `InstancePreset` and `ClusterInstancePreset` embed `InstanceSpec`, but a preset is applied by the client (§4.8), has nothing running to protect, and Helm removes fields from it on upgrade. `make gen` strips every `oldSelf` rule from the two preset CRDs (including the `dataSource` and `userSecretRef` immutability rules), and a test asserts that none remains.
* **Messages are static and neutral** (`messageExpression` with `string(oldSelf.replicas)` exceeds the CRD cost budget by more than 100×), generated per path: "may not be removed; set it explicitly", and for `storageClass` "may not be changed once set". They do not suggest `{}` (on PXC and PG `{}` gives BestEffort pods) and do not ask for a retry (before 2.1 nothing carries a server default over). When the mutator chooses *leave absent*, it adds an admission warning that quotes the old value (`spec.components[engine].replicas: current value 5`), so the old value is shown whenever core is up.
* Parameters are `x-kubernetes-preserve-unknown-fields`, which CEL cannot read, and component-key removal needs the Provider (required vs optional). Both are guarded by the core validating webhook (§4.6).

### 4.4 One pure function

`Default(new, old *unstructured.Unstructured, provider *ProviderSpec) (patch, warnings, denials)` lives in core (next to the API types; imported by core and provider-runtime). It works on **unstructured JSON** (unknown fields from a newer core survive; typed zero values don't block defaults) and applies the apiextensions **structural defaulting** algorithm already linked in core (`internal/v1tov2/convert/backup/validate.go`), with types injected via core's existing `withTypes`. Tested on partial `supportedFields` schemas: works (null gets the default, object-level defaults are atomic, a leaf default applies only under an existing parent).

Order: topology → required components, and components whose absence the operator treats as unsafe (§4.1), added as `{}` → component fields → the three `parameters` payloads. It never overwrites a set value. It returns one warning per component, e.g. `engine: defaulted replicas=3, storage.size=10Gi (percona-server-mongodb 0.7.0)`.

### 4.5 Create and update semantics

Kubernetes runs mutating admission → CRD schema + CEL validation → validating admission (verified in `k8s.io/apiserver@v0.37.4`: `registry/generic/registry/store.go:721` → `:825` → `:839`; create `:569` → `:575`). So a webhook that refills on every write would hide a removal from CEL.

**Filling** applies to every path **P that has a declared default** for this Instance's provider, topology and component. **Removal** is checked at defaulting granularity (§4.2 table) for every schema property present in `oldObject` — `components[*].{replicas,storage,storage.size,storage.storageClass}` and every leaf of the three `parameters` payloads (`service` is excluded, §4.1) — *not* only for declared-default paths. Denial is the default; a parameter path the Provider declares in `defaulting.absence` is the only exception. (Guarding only declared-default paths would let a removal slip through on a required field, or while the Provider is unknown, and be refilled later when a default appears.) Edits *inside* an atomic group (`resources.limits.cpu`) are not removals: the group is still present, so nothing can refill them.

**Removing an atomic group** (`resources`, `schedulingPolicy`) is never denied. In 2.1, when a manager owns the group in `oldObject`, the mutator refills the *current* declared default and warns with the old value (`spec.components[engine].resources removed: the default applies; was limits cpu=4, memory=16Gi`); with no declared default, or for a follows-absence group, the group stays absent. An unowned (server-filled) group is carried over as for any path, so a `kubectl replace` after a provider release never resizes the database. At GA, before the mutator exists, removal means the provider's fallback applies, and provider-runtime's admission warning says so (§4.6).

Two components share the work. The **mutating webhook** fills and carries over; it never denies. The **validators** — CRD CEL for core-typed properties (§4.3) and the core validating webhook for component keys and parameters (§4.6) — judge the *final* object against `oldObject`, after every mutator has run.

| Operation | P in request | P in `oldObject` | managedFields owner of P (or of any path below it) in `oldObject` | Mutator | Validators (final object) |
|---|---|---|---|---|---|
| CREATE | absent | — | — | **fill** if P has a declared default | — |
| UPDATE | absent | absent | — | **fill** if P has a declared default (P was never set: Instance predates the feature, missed admission, or P's default is new) | pass |
| UPDATE | absent | present | **none** (server default) | **carry the old value over**, warn — covers `kubectl replace`, Argo CD `Replace=true`, HTTP API PUT of a manifest that never contained P; needs no Provider data, so it also runs when the Provider is not found; applies whether or not P still has a declared default; skipped for documented-absence paths | pass (value present) |
| UPDATE | absent | present | a manager | leave absent | **deny** with the per-path message (§4.3); the mutator's warning quotes the old value. Allowed only for a documented-absence parameter path |
| UPDATE, P an atomic group | absent | present | a manager | **fill** the current declared default (none, or follows absence: leave absent), warn with the old value | pass |
| UPDATE, Provider not found | absent | present | a manager | leave absent | **deny** (no exception can be proven); an atomic group passes and is filled by the nudge |
| UPDATE, mutator down | absent | present | any | — | **deny** (carry-over did not run); retry when core is back. An atomic group passes, and Sync waits for the nudge (§4.6) |
| any | present | any | any | untouched | pass |

Removing a required component is denied by the core validating webhook. Removing an optional component (map key) is always honoured; a component added on update gets its defaults. "Owner of P" means any manager owns P or any path below it; with `+structType=atomic`, `resources` and `schedulingPolicy` are owned as a unit. managedFields are read only by the mutator, to choose between *carry over* and *leave absent*; the validators use a plain old/new diff.

**Why managedFields:** managedFields are computed *before* mutating admission on create, update, patch and apply (verified: `handlers/create.go:199-203`, `update.go:160-182`, `patch.go:525/708`), so admission-filled values are owned by no manager. They stay unowned through re-applies of a minimal manifest (SSA prunes only the applier's previous set; client-side apply leaves fields absent from last-applied alone), through updates that don't change them (an Update claims only the fields it changes), through CSA→SSA upgrades (`csaupgrade` transfers only the CSA manager's fields), and through manager capping (`ancient-changes`). A user who sets the field takes ownership. So "unowned" means "server default", with no new annotation or status. managedFields only ever choose between *carry over* and *leave absent* (then denied) for a value that is present; they never decide a *fill*. A wrong reading therefore yields an extra carry-over (warned) or an extra denial (loud), never a silent change. Two cases worth knowing: a client can send its own managedFields (ownership is advisory, not a trust boundary — worst case a carry-over instead of a denial); and a re-create such as a Velero restore makes the creator own every field in the body, so removals after a restore are denied, which is safe. Once a second API version exists, managedFields paths must be decoded through the same conversion structured-merge-diff uses.

**GitOps outcomes:**

| Action | Result |
|---|---|
| Minimal manifest, first apply (SSA, CSA, Argo CD, Flux, API) | defaults persisted, unowned; no OutOfSync (Argo CD server-side diff excludes webhook mutations by default) |
| Same manifest re-applied, or replaced | no change |
| User adds `replicas: 5` | user owns it |
| User deletes that line from Git | sync **rejected** with the message above; never a scale-down |
| User deletes `resources` from Git | admitted with a warning; the default applies (a restart); `resources: {}` means none |
| Provider release changes default 3 → 5 | existing Instances unchanged (value persisted); new Instances get 5 |
| Provider release declares a default for a path that had none | backfilled by the nudge (§4.6), behaviour-equal by the conformance gate (§4.9) |

`everestctl instance update` help (openeverest/openeverest#4090) no longer says that `--set path=null` lets server-side defaulting reapply, nor that removing a field never brings back its default. It says: to return to a default, set the value; removing `replicas`, `storage`, its leaves or a component's `type` is rejected; removing `resources` or `schedulingPolicy` means the provider's default applies, and `{}` means none.

### 4.6 Where it runs, failure policy, backstop

* **One core mutating webhook** on `instances`, served by the core controller (2 replicas), registered by the core chart. Not one per provider: defaults are data core already reads, one webhook works for every provider on day one, and it avoids 18 chart changes and a release train per fix. PR #3996's provider-served webhook is not merged; there is exactly one mutator on `instances` (Kubernetes does not order mutators, and #3996's RFC 7386 merge, where `null` deletes, contradicts carry-over). Core warns in its status when a second mutating webhook matching `instances` appears (it already enumerates webhook configurations in `internal/v1tov2/apihealth`).
* **Mutating webhook — fails open.** Three entries, all `failurePolicy: Ignore`, `sideEffects: None` (dry run works), `reinvocationPolicy: IfNeeded`, matchCondition "not terminating": CREATE; UPDATE with `object.spec != oldObject.spec`; UPDATE with `object.spec == oldObject.spec` (the nudge, metadata-only writes and finalizers). Fill-only and idempotent as Kubernetes' good-practices page requires ("Let your mutating webhooks 'fail open' … Use a validating controller to check the state of requests"). Verified: Instance has only the `status` subresource, so no `scale` write can bypass it; PATCH and apply arrive as UPDATE.
* **Core validating webhook `instance-removals.core.openeverest.io` — fails closed, but only where it matters.** UPDATE only, `failurePolicy: Fail`, `sideEffects: None`, short timeout, served from the same pods and the same Provider informer as the mutator (so they agree on `defaulting.absence`). Its matchConditions are "not terminating" plus a narrowing expression that matches only when a **component key** present in `oldObject` is missing from `object`, or a **`parameters` payload** changed (instance, topology or component; CEL cannot recurse into `preserve-unknown-fields` content, so this is a coarse superset — lab check whether key loss to a fixed depth can be matched instead). The handler diffs `oldObject` against the final `object`: it denies removal of a required component, denies removal of a parameter leaf unless declared in `defaulting.absence`, and denies such removals when the Provider is not found. Its message says whether the value was user-owned ("set it explicitly") or server-filled ("core defaulting did not run; retry").
  * The webhook does not cover `resources` or `schedulingPolicy`: their removal is never denied (§4.5), and the classification lists them as not banned.
  * The narrowing expression is **generated** from the §4.2 granularity table, with a unit test that fails when a `ComponentSpec` field is added without being classified. Every access is `has()`/`in`-guarded and the rule is UPDATE-only: under `Fail`, a matchCondition *evaluation error* rejects the write without calling the webhook (`webhook/matchconditions/matcher.go`). Tested in cel-go: removals match, scale/add/optional-component-removal/CREATE/no-components/toleration-removal do not; cost 6–69 against the 2.5M budget (apiserver environment still to be lab-checked).
  * A ValidatingAdmissionPolicy cannot replace it: with `paramRef.selector` over all Providers it evaluates once per Provider and cannot express "this Instance's Provider is missing ⇒ deny", and per-provider bindings disappear on uninstall.
* **While core is down** (maintainer decision D-1):

  | Write | Result |
  |---|---|
  | Spec edit that removes nothing, parameters unchanged (resize, scale, add a component, change version) | admitted; Sync waits for the nudge only if the Instance now lacks a default (gate below) |
  | Removal of `replicas`, `storage`, a `storage` leaf or a component's `type`, or a `storageClass` change | rejected by CRD CEL — the same answer as when core is up |
  | Removal of `resources` or `schedulingPolicy` | admitted; Sync waits for the nudge, which fills the current default |
  | `kubectl replace` / Argo CD `Replace=true` of a minimal manifest | rejected by CRD CEL (carry-over did not run); retry when core is back |
  | Component removal, or any parameters change | rejected (`failed calling webhook "instance-removals.core.openeverest.io"`); the CLI translates this to "OpenEverest core is unavailable: removals and parameter changes are paused, other changes work" |

  The instance-validation rule of openeverest/openeverest#3362 is that a provider that is down, rolling out or broken never blocks an Instance write (the provider admission webhook is `failurePolicy: Ignore`). It concerns provider outages only, and stays as it is; core's own webhooks on Backup, Restore and BackupImport already fail closed. A core outage blocks only component removal and parameter changes.
* **provider-runtime** applies `Default()` in memory inside its validating webhook before `Validate`, on the raw `req.Object` and `req.OldObject` (managedFields and unknown fields need the raw JSON): `Default(in, old)` and `Default(old, nil)`, so its ratchet (`check(in, old)` against `check(old, nil)`, `reconciler/admission.go`) compares like with like. When `Default(in, old)` adds paths that `Default(old, nil)` does not, it warns: "defaults for spec.components[proxy] are pending: OpenEverest core is unavailable". Validating webhooks and their matchConditions see the mutated object (verified, `store.go:721` → `:839`; `webhook/generic/webhook.go:364-372`), so a nudge that core fills does match the provider's `spec-changed` condition and the filled values are validated; a nudge while core is down changes nothing and is skipped (etcd skips byte-identical writes, `etcd3/store.go:562`).
* **Reconcile-time validation never stalls a stored Instance** (before GA, G5). `checkSpec` (`provider-runtime/reconciler/provider.go:663`) re-runs `Validate` on every reconcile with no ratchet, so any new minimum would stall existing Instances on upgrade. Rule: a release must not reject a stored Instance that the previous release accepted. When validation fails at reconcile for an Instance whose current generation was already synced successfully, provider-runtime keeps syncing it and reports a non-stalling condition or warning instead of `ValidationFailed`. Admission still rejects new violating writes.
* **Removal warning** (before GA, G5). provider-runtime's admission handler warns when an update removes `resources` or `schedulingPolicy`, saying that the provider default now applies. In 2.1 core's mutator warns with the old value instead (§4.5).
* **Backstop — the nudge.** Core's Instance controller re-sends an Instance unchanged whenever `Default(stored) != stored` (on Instance events, and when a Provider's declared-defaults hash changes). A spec-unchanged Update still runs mutating admission and is persisted when admission changes the bytes (verified: `store.go:709-721`, `etcd3/store.go:562`), and the requester gains no ownership (structured-merge-diff drops empty managers). Because the webhook is co-located with the nudger, the nudge fails only when the Provider doesn't exist yet; a watch on Providers re-enqueues. Rate-limited; `resourceVersion` preconditions; skips terminating Instances (the webhook doesn't fill them, so the nudge would loop); condition `Defaulted` with `observedGeneration` (`False`: `ProviderNotFound` / `Rejected` + message) and an Event. **No "defaulted once" latch**: removals fail closed (§4.5), so "absent in both" can only mean "never set", and the nudge can always fill.
* **Sync gate (replaces the first-Sync gate).** provider-runtime records the generation of its last successful `Sync` (`observedGeneration` of its `Provisioned` condition; not `status.observedGeneration`, which moves on every status write). It holds `Sync` while `Default(stored, nil)` would change the stored spec (the nudge's predicate; a leaf default under an absent optional parent, or an absent optional component, never counts) **and** either the Instance has never been synced or its `metadata.generation` is newer than the last synced generation. Core's `Defaulted=True` for the current generation overrides the local check (version skew: a provider's copy of `Default()` can lag core's by a release). A held Instance keeps its last synced state and reports reason `DefaultsPending` on provider-runtime's own sync condition, copying core's `Defaulted=False` reason (e.g. `Rejected`) when there is one (core's `Defaulted` condition stays core's; separate field managers). `Ready` changes only once the Instance's progress deadline expires (the Instance status design reports an unnamed wait as stalled after a deadline, not at once).
  * An edit made during a core outage that adds an absent path (e.g. a new `proxy: {}`) waits until the nudge fills it, instead of syncing on Go zero values. No database is ever built on in-memory defaults.
  * Rare and conservative: if core is down after a provider release added a default and before the nudge backfilled it, an unrelated edit (an emergency resize) is held until core returns, although that release's legacy fallback would have made it safe. Documented in the outage table.
  * A provider release that declares a new default does not change `metadata.generation`, so provisioned Instances keep syncing on their stored spec with that release's legacy fallback (§4.9) until the nudge backfills them. The fleet never goes Not Ready.
* Rejected backstops: writing defaults via SSA under a dedicated field manager (it prunes its own earlier fields on the next apply and makes it an owner, so a user's later `kubectl apply --server-side` conflicts) and via merge patch (makes an owner).
* Status hygiene: core and provider-runtime patch their own conditions with separate field managers.

### 4.7 Capacity defaults (decided: permissive)

Any path may carry a declared default; no default means required. Providers **may** declare `storage.size` and `resources` defaults. **Sizing follows v1** wherever v1 had the engine (§4.13), so a user moving from v1 gets the database they know; where v1 had no equivalent, the default is a **development floor**: the smallest configuration that keeps the topology's guarantees (e.g. three voting members) and schedules on the reference dev cluster. The **reference dev cluster** is a single-node k3d or kind cluster, and minimal Instances of every provider must schedule on it: default anti-affinity follows v1 (preferred, not required, where v1 used preferred), and the presets' anti-affinity term gets the `labelSelector` it lacks today (without one it matches nothing). A provider that wants strictness (PSMDB today: `required: [storage]`) declares no default. Production sizing is the job of presets. Guard rails: per-component admission warnings, the CLI cost summary, UI "default" badges (§4.11), `minimalInstance` in Provider status, and a scaffolded minimal-manifest chainsaw test per topology. Rationale: today is already permissive — minimal manifests silently get 1Gi/6Gi hidden fallbacks — so the strict option would break those manifests now; the permissive option makes the same behaviour visible.

### 4.8 Admin overrides

Precedence: **user value > preset (applied by the client, so it arrives as user values) > admin override > provider-shipped default**.

Phase 2 (maintainer decision D-3): provider-sdk renders an admin overlay from chart values into a separate Provider field (e.g. `spec.defaultOverrides`), keeping the provider-shipped `default`s intact. The webhook uses overlay ⊕ shipped **only on CREATE**, and **only shipped values** whenever it fills on UPDATE (backfill, nudge) — so an admin raising PXC storage to 100Gi never grows running 6Gi volumes, and no "provisioned" signal is needed to decide. Core publishes the effective defaults in Provider status for clients.

### 4.9 Migration and provider releases

* **Before GA** (§4.12 G3), each provider aligns its Go fallbacks, schema `default`s, uiSchema and presets on one value per field (§4.13). Those values are frozen from the provider's first release built for v2.0.0 until release N (freeze rule, §4.13).
* **Release N** (2.1) of each provider declares defaults **equal to its GA Go fallbacks** and **keeps** the fallbacks. A conformance invariant in `provider-runtime/conformance` enforces `Sync(bare) == Sync(Default(bare))` per topology, parameters included, and `Sync({}) == Sync(bare)` for every follows-absence group (comparing `Sync` output, not warnings: Peat warns "unsupported" on `{}`, `validate.go:283`). Known cases to fix before their release N: KServe (`schedulingPolicy: {}` materialises an empty pod template, `llminferenceservice.go:720`; `{}` must mean "no policy"). The nudge backfills existing Instances.
* **Release N+1** deletes the fallbacks (values do not change: they were aligned before GA; a later change affects new Instances only, since existing ones hold persisted values), turns on the uiSchema-derivation lint (so the wizard doesn't regress to 1Gi in N), and sets `Release.minUpgradableFrom: N` (spec 009) with a preflight requiring `Defaulted=True` on every Instance.
* **Every later release** that declares a default for a path that had none must pass the same conformance invariant for that path.
* **v1→v2 converter** emits every value explicitly or refuses adoption, and writes `{}` according to the group's class, not according to whether a default is declared yet. A v1 cluster without limits gets `resources: {}` where the group is **defaultable** (`{}` means "none", which is what v1 ran; the same holds for `schedulingPolicy`, defaultable everywhere). Where the group **follows absence**, `{}` means the provider's absence behaviour (PSMDB `hidden`: follow the engine), so the converter emits the explicit v1 values or refuses. PSMDB `backupAgent.resources` is defaultable (§4.13) and converted as such. A v1 ProxySQL cluster below the 1G memory floor (§4.13) is raised to 1G, with a `Changed` note, because adoption is a CREATE and would otherwise dead-end.
* **A core-typed group whose `{}` means "like absence" must never gain a declared default:** stored `{}` values would silently change meaning to "none" (PSMDB `hidden.resources` would lose its memory limit, and "a hidden member without a memory limit would size its cache from the whole node"). Each provider therefore classifies every core-typed group of every component as either **defaultable** (`{}` means "none"; absent means today's fallback, later the declared default) or **follows absence** (`{}` means the same as absent; never defaulted). The classification is published with the provider and checked by the conformance invariant (`Sync({}) == Sync(bare)` only for follows-absence groups); provider-sdk fails `generate` when a follows-absence group gains a default or a group changes class. Today's code already matches for engine groups: PXC and PG overwrite resources with `{}` (none) and keep the template's values when absent (`provider.go:208`, `:174`). Leaf defaults inside `storage` are allowed. `schedulingPolicy` is defaultable everywhere (§4.1). PSMDB `backupAgent.resources` filled a private 300m / 1G when absent (`backup.go:192-214`), a hidden number filed as "follows absence"; it is reclassified as defaultable with that value declared before the class freezes (§4.13).
* **Parameter defaults** are switched on per provider only after an audit of its `+default` markers.

### 4.10 Version (phase 2)

`spec.version` is persisted at CREATE from `defaultVersion`, carried over like any declared default, and may not be removed (CEL). `status.version` becomes observation only. Amend spec 009. Rationale: one rule ("what runs is in spec"); `status` is excluded from GitOps and from most restores, so today an Instance without `spec.version` restored from backup silently resolves the current default.

### 4.11 Clients

* **CLI:** drop `firstTopology`; send what the user gave (plus preset / `-f` / `--set`); run a server dry run first and print a per-component summary (`engine: 3 × 1 CPU / 4Gi, 10Gi`), confirm only on a TTY (`--yes` skips; non-TTY never blocks); if the dry run carries no defaulting warnings, say "defaults pending: core webhook unavailable"; if `minimalInstance` is `RequiresInput`, prompt on a TTY or fail naming the exact `--set` paths and the available presets. `--dry-run=server -o yaml` is the documented way to get a complete manifest for Git, and strips server-populated fields (`metadata.managedFields`, `uid`, `resourceVersion`, `creationTimestamp`, `generation`, `status`) — today `pkg/cli/instance/create.go` prints the server response as is, and a committed `managedFields` breaks the next server-side apply.
* **UI:** the wizard starts from the Provider's effective defaults but **submits only the values the user changed**, so the server fills the rest and UI-created Instances behave exactly like CLI- and `kubectl`-created ones (otherwise the API server's field manager would own every prefilled value). A review step shows the server dry run; the overview shows "default" badges for unowned values (managedFields). uiSchema `defaultValue`s for sizes are derived by provider-sdk, never authored (uiSchema contract, openeverest/specs#28 / openeverest/openeverest#3480), and set limits only. Clearing a `resources` or `schedulingPolicy` section removes the group, which means "back to the default"; the UI writes `{}` only for an explicit "none" choice. UI CEL rules guard every optional path with `has()`.
* **GitOps docs:** the outage table (§4.6); recommend `syncPolicy.retry` (component removals, parameter changes and minimal `Replace=true` syncs fail while core is down, and Argo CD auto-sync does not retry a failed SHA without it); the `{}` convention (for an atomic group, `{}` means none and removing the group means the default), and per provider what `{}` means for each group; that deleting `serviceType` from Git returns it to the CRD's `ClusterIP` (a static Kubernetes-style default); explain that a value someone set by hand (e.g. in the UI) must be declared in Git before a `Replace=true` sync of a manifest without it is accepted.

### 4.12 Delivery: before GA and v2.1

The machinery (§4.4–§4.6) can arrive after GA: §4.9 already retrofits it onto Instances created before it exists. What cannot wait is anything that changes what the GA API *means*, because changing it after GA breaks users. Issues for the first group carry the core `v2.0.0-ga` milestone.

**Before GA**

| Step | Content | Why before GA |
|---|---|---|
| **G1 — default topology (#3996, narrowed)** | `ProviderSpec.defaultTopology` + CEL that it names one of `topologies`; `spec.topology.type` immutable once set (rule on `InstanceSpec`); CLI uses `defaultTopology` instead of `firstTopology`, and when a topology needs values that have no default it fails naming the `--set` paths and the presets (no auto-pick). provider-sdk#95 trimmed to the `defaultTopology` passthrough (released after the core tag that contains the field). Every provider with more than one topology declares one (Valkey: `replication`). | fixes #3988 and the CLI/runtime disagreement in #3546; immutability added after GA would reject writes GA accepted |
| **G2 — CRD hardening** | `Storage.Size` becomes `*resource.Quantity`; the CRD rules of §4.3: removal bans on `replicas`, `storage` and its leaves, `storageClass` immutable once set, the type-switch exemption, the typed-client escapes, `MinLength=1` on `type`, `+structType=atomic` on `resources` and `schedulingPolicy`, no rules on presets, neutral static messages; `requests <= limits` as CEL on `ComponentSpec.resources` if the cost estimator allows it (otherwise in G5); envtest for Update, SSA and merge patch | every provider compiles against `Storage`; typed clients store `"size":"0"` today, which a later default can never fill; rules added after GA would reject manifests GA accepted |
| **G3 — provider value alignment** (§4.13) | per provider: one value per field across Go fallback, schema `default`, uiSchema and presets, following v1, with a test; limits-only defaults and the memory-limit rule; the ProxySQL memory floor; storage-resize handling; deleting an Instance deletes its volumes; the components a minimal Instance gets (§4.1); minimal Instances schedule on the reference dev cluster (§4.7); each core-typed group classified *defaultable* or *follows absence* and `{}` made to behave accordingly | GA values become the legacy values that 2.1 must reproduce exactly; after GA a changed fallback silently resizes running databases |
| **G4 — freeze, wording, migration** | the freeze rule (§4.13), mirrored in provider-sdk's "Cutting a Release"; the instance-validation docs quote #3362 as it is (a provider outage never blocks an Instance write) and promise nothing about core outages; the v1→v2 converter emits explicit values and `{}` by class (§4.9); `everestctl instance update` help describes the removal rules (§4.5); release notes say that deleting an Instance deletes its data, and lead with "set `storage.size` to the current size before upgrading" where the StorageClass can't expand volumes; per-provider follow-up issues for the `Storage.Size` pointer adaptation and `defaultTopology`, so that a PR's `Fixes #N` does not close deferred work | each would otherwise be a broken GA promise or a GA-stored value with an ambiguous meaning |
| **G5 — provider-runtime** | the reconcile-time ratchet and the removal warning (§4.6); provider releases for GA pick it up with the core bump they need anyway for the `Storage.Size` pointer | without it, every minimum added for GA stalls stored Instances on upgrade |

**v2.1**

| Step | Content |
|---|---|
| **B0 — lab checks** | §7; gate B1 |
| **B1 — core admission** | `ProviderSpec.defaulting.absence`; `Default()`; mutating webhook (three `Ignore` entries, managedFields carry-over, warnings); `instance-removals` validating webhook with its generated matchCondition and classification test; CLI outage-error translation |
| **B2 — core backstop and status** | the nudge; `Defaulted` condition; Provider status (`DefaultsValid`, `minimalInstance`) |
| **B3 — provider-runtime** | Sync gate; `Default()` on both sides of the admission ratchet; pending-defaults warning |
| **C — provider-sdk** | compile `defaults:` into schema `default`s with fixed granularity and sibling injection; `defaulting.absence`; lints (no `default` under `service` or on `storageClass`, group classification unchanged across releases, uiSchema sizes derived, `resources` defaults limits only, default sources agree); minimal-manifest chainsaw scaffold; conformance invariants |
| **Providers** | release N declares the GA values as defaults and keeps the fallbacks; release N+1 deletes them (§4.9); Valkey's explicit "no persistence" option lands after GA and before 2.1 (§4.13) |
| **Clients and docs** | CLI dry-run summary and `-o yaml` stripping; UI submits only changed values and shows "default" badges; docs at openeverest.io/docs (doctrine, precedence, outage table, `{}` convention, complete manifest for Git) |

**Phase 2 (after 2.1):** admin overrides (§4.8, D-3); `spec.version` (§4.10, D-4).

**Spec amendments:** 006 (precedence: user > preset > admin > shipped); 009 (phase 2, version); the uiSchema contract in openeverest/specs#28 (size `defaultValue`s are derived, never authored). The instance-validation and Instance-status designs, when published here, record that a core outage blocks component removals and parameter changes (D-1), the reconcile-time ratchet (G5) and the `DefaultsPending` hold.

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
- **A test per provider** asserts that every field has one value across Go, uiSchema and the `defaults:` blocks. In 2.1 a provider-sdk lint takes over (§4.12, C).
- **Follow v1.** For engines v1 had (MySQL/PXC, MongoDB/PSMDB, PostgreSQL), the value is what a v1 user got from the wizard's pre-selected `small` size. Where v1 had no equivalent, the value is a development floor (§4.7). Memory is written in `Gi` (v1 sent decimal `G`).
- **Limits only.** Declared defaults, Go fallbacks and uiSchema `defaultValue`s set `limits` only, and the UI's request defaults are removed. Kubernetes copies a missing request from its limit, so pods get what v1's requests-equal-to-limits gave them, and lowering a limit later never leaves a request above it. `requests` are declared only where they must differ.
- **Memory limit on data-bearing components.** When a defaultable `resources` group on a data-bearing component (mongod, PSMDB configServer, mysqld, postgres, valkey) is non-empty, `Validate` requires `limits.memory`, because these engines size their caches from memory and `resources` replaces the default as a whole; the message says so. CPU limits are never required. Proxies and follows-absence groups are exempt. `{}` stays the spelling of "none".
- **`requests <= limits`** on every component, enforced once in core: CRD CEL on `ComponentSpec.resources` if the cost estimator allows it, otherwise provider-runtime validation.
- **Make defaulted fields optional.** A field that gets a value here is no longer required by `Validate` (D-2); validation minimums stay, and the reconcile-time ratchet (§4.6, G5) keeps a new minimum from stalling stored Instances.
- **No default for follows-absence groups,** in the UI either: the form leaves them empty.
- **Deleting an Instance deletes its volumes,** for every provider; backups keep data. Each provider sets its operator's deletion mechanism rather than deleting PVCs by hand.
- **Freeze rule.** Values are frozen from each provider's first release built for v2.0.0 (not the core GA tag) until release N (§4.9). The freeze covers effective values, including the bundled operator's defaults for fields the provider leaves to it. Escape hatch: a GA value found harmful may change, with a release note and an amendment to this spec. provider-sdk's "Cutting a Release" mirrors the rule.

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
| | backupAgent resources | private 300m / 1G, filed as follows absence / — | 300m / 1G limits, declared ✗ defaultable | today's value, no longer hidden |
| PXC | engine replicas | 3 / 3 | 3 | v1 |
| | engine CPU / memory | — / 4, 8Gi | 1 / 3Gi ✗ | v1 small for 8.4, the default version |
| | engine storage | 6Gi / 100Gi | 25Gi ✗ | v1 |
| | proxy type | none, required / haproxy | `haproxy` ✗ Go fallback, not required | v1 |
| | proxy replicas | 2 / 2 | 3 ✗ | v1 (= engine replicas) |
| | HAProxy CPU / memory | 200m, 256Mi / 0.2, 0.25Gi | 200m / 200Mi ✗ | v1 |
| | ProxySQL CPU / memory, storage | 200m, 256Mi, 2Gi | no own default: the proxy default is HAProxy's; when `proxy.type: proxysql`, `Validate` requires memory ≥ 1G (decimal), checked on the limit if set, else the request; no CPU floor; `resources: {}` allowed; the message says the default proxy resources are HAProxy's ✗; storage 2Gi | v1's memory; one default per component |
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
| | proxy CPU / memory | — / — | per topology, the default type's value: async 200m / 200Mi (HAProxy), groupReplication 200m / 256Mi (Router, written as the literal `256Mi`, not derived from a validation constant) ✗; no Router minimum | v1 MySQL / Percona sample CR; one default per component |
| | proxy (both topologies), orchestrator (async) when absent | not deployed; operator `unsafeFlags` set | deployed as `{}` ✗; `unsafeFlags` only for an explicit `replicas: 0`, with an admission warning | the operator treats absence as unsafe (§4.1) |
| | orchestrator replicas | 3 / 3 | 3 | — |
| | orchestrator CPU / memory | — / — | Percona sample CR values, limits only ✗ | Percona sample CR |
| Valkey (no v1) | default topology | replication (Go) / cluster (CLI, UI) | `replication` ✗ | Go, simplest shape |
| | engine replicas (per shard) | **0** / **1** | 1 ✗ Go | development floor with one replica |
| | engine CPU / memory | — / 1, 2Gi | 1 / 2Gi ✗ Go fallback | UI |
| | engine storage | **none: ephemeral** / 10Gi | 10Gi ✗ | an unset value must not lose data on restart |
| | `numShards` (cluster) | 3 / 3 | 3 (+ schema `default`) | — |

**No default depends on another field.** A component has one `resources` default per topology, whatever its proxy type or version; a variant that needs more is a `Validate` minimum (decided 2026-12-24). Type- or size-dependent Go fallbacks could not be reproduced by 2.1's declared defaults.

**Existing Instances pick up the GA values** on upgrade where they left a field unset (decided 2026-12-24: acceptable before GA, announced in each provider's release notes, with "set the value explicitly before upgrading to keep it"). There is no age-dependent default: `Sync` still reads only spec, and a bare Instance always gets the GA value.

**Defaults that cannot be applied to an existing Instance.** When the operator or the cluster refuses a change that a default implies, the provider never fights the operator: it keeps what runs, reports a condition naming the explicit value to write, and backs off instead of re-applying in a loop. Admission rejects an explicit value that the provider knows the operator will refuse. The cases known today:

- **Storage on a StorageClass that can't expand volumes** (local-path on k3d and kind, the common Developer Preview setup). Shrink checks compare a new size against the **provisioned volume**, not against an unset old value, so setting the old size explicitly after the upgrade is accepted, and so is stopping a stuck resize. When the operator rejects or reverts a resize, the provider reports `StorageResizeRejected` naming the size to set, and backs off; this ends the PSMDB revert loop. The release notes lead with the fix: set `storage.size` to the current size before upgrading when the StorageClass can't expand volumes.
- **Valkey Instances created without storage** keep running without a volume, because the operator refuses to add persistence to an existing cluster. Admission rejects adding `storage.size` to such an Instance (`ValidateReferences` reads the live cluster). The explicit "no persistence" option (after GA, before 2.1) gives them a spelling for v2.1.

**Also part of G3, per provider**

- Fix the dead `defaults:` blocks to the values above, for example PS GR `router` and Valkey `replicas: 1`.
- Delete Go fallbacks that `Validate` makes unreachable.
- Adapt to `Storage.Size` becoming a pointer (G2), and declare `defaultTopology` (G1), each tracked in its own per-provider follow-up issue.
- Publish the defaultable or follows-absence class of each group, and make `{}` behave accordingly (§4.9).
- Add `has()` guards to UI CEL rules on every optional path, `proxy.type` included.
- Delete volumes with the Instance: Valkey sets the operator's `PersistenceSpec.ReclaimPolicy: Delete` (no hand-deleting PVCs in `Cleanup`); PS MySQL checks that it sets the operator's PVC-deletion finalizer `percona.com/delete-mysql-pvc`.
- Valkey reports the single-shard manual-takeover state in status (an `AwaitingManualTakeover`-style condition); an action endpoint comes later.
- Clean up stale schema comments and examples (PXC's HAProxy-storage comment, PS `values.yaml` preset example).
- Add a chainsaw test that creates a minimal Instance per topology on the reference dev cluster (§4.7) and asserts the values above.

## 5. Definition of Done

* **Before GA:** every provider has one value per field across Go, schema, uiSchema and presets, matching v1 where v1 had the engine, with a test; defaults set limits only; `defaultTopology` is declared and used by the CLI; `Storage.Size` is a pointer; the CRD rules of §4.3 are in place, and `resources: {}` survives a server-side apply; minimal Instances of every provider schedule on the reference dev cluster; a provider upgrade never moves a previously synced Instance to `ValidationFailed`.
* `everestctl instance create --provider X` (no flags) creates a Ready Instance for every provider whose `minimalInstance` is `Supported`, and fails naming the missing paths otherwise.
* A minimal manifest applied with `kubectl apply` (CSA and `--server-side`), `kubectl replace`, Argo CD (CSA, ServerSideApply, ServerSideDiff, `Replace=true`) and Flux produces the same Instance as the UI and the CLI, with no drift and no conflicts on re-apply (k3d e2e).
* Deleting a user-set `replicas` from Git is rejected, with core up (the old value shown in a warning) and with core down (static message) (e2e). Deleting a user-set `resources` from Git returns it to the default, with a warning (e2e).
* With core down, a resize and a new component are admitted, the new component waits in `DefaultsPending`, and both converge when core returns (e2e).
* The `instance-removals` matchCondition is generated, and a unit test fails on any unclassified `ComponentSpec` field.
* No provider has a private Go fallback for a field that has a declared default (lint + conformance).
* envtest covers: SSA re-apply, CSA, replace/PUT carry-over, nudge persistence and ownership, the mutator entries, the validating webhook and the CRD rules (Update, SSA and merge patch); a test asserts that the preset CRDs carry no `oldSelf` rule.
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
* **CRD removal bans on `resources` and `schedulingPolicy`.** In the design until round 7. Dropped: removing one costs a restart, not data, and the ban did not stop the dangerous change (lowering `limits.memory`). It also broke server-side apply (re-applying `{}` after owning the children was stored as null and denied), `helm upgrade` of chart-shipped presets, and the UI section edit, which deletes emptied parents.
* **Keep the current storage size for existing Instances whose `storage.size` is unset** (only new Instances get 25Gi). Rejected in round 7: the default would depend on the Instance's age, so identical specs give different databases; it breaks "`Sync` reads only spec" and the invariant `Sync(bare) == Sync(Default(bare))`; and it only postpones the resize to 2.1, whose nudge persists 25Gi after GA. It also misses the bug: on PSMDB an explicit size increase on local-path loops the same way. The handling in §4.13 (shrink checks against the provisioned volume, `StorageResizeRejected`, release notes) replaces it.
* **An upgrade preflight that blocks a provider upgrade** when an unset storage size meets a StorageClass that can't expand volumes. Not adopted: the release notes and the `StorageResizeRejected` condition (§4.13) cover the case, and the preflight would need read access to PVCs and StorageClasses.
* **Proxy type as the component key** (`haproxy`, `proxysql`, `router` as separate components, each with its own default). Considered: it would give each proxy type its own `resources` default without a `Validate` minimum. Not chosen: it changes the component model of PXC and PS for one floor, and "one default per component, with type-specific needs as `Validate` minimums" was decided on 2026-12-24.
* **Documented absence on core-typed groups** (e.g. `hidden.resources` absent = follow the engine). Replaced by the `{}` convention (§4.1) so the core-typed removal rules can live in the CRD, never down and needing no Provider data. PSMDB's code already treats `{}` like absence.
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
* **D-1 — accepted.** The core `instance-removals` validating webhook uses `failurePolicy: Fail`; it is called only for Instance updates that remove a component or change a parameters payload. #3362's rule, that a provider outage never blocks an Instance write, is unchanged; a core outage blocks only these writes.
* **D-2 — accepted.** Providers may declare capacity defaults (§4.7), sized as in v1 wherever v1 had the engine, otherwise as a development floor.
* **D-3 — deferred to phase 2.** Admin overrides (§4.8).
* **D-4 — deferred to phase 2.** `spec.version` persistence with a spec 009 amendment (§4.10).

**Round 7 decisions (2026-12-24)**, after code review of the before-GA PRs:
* **D-5 — accepted.**
  * **Removal rules (§4.3, §4.5).** No CRD removal ban on `resources` or `schedulingPolicy`: removal means the provider fallback applies at GA, and in 2.1 the current declared default refills with a warning; `{}` still means none. Both are `+structType=atomic`. The bans on `replicas`, `storage` and its leaves, and `components[*].type` stay; the `spec.components` rule goes. `type` gets `MinLength=1`, a stored `"0"` size may be removed, a stored `type: ""` never fails a typed update. `storageClass` is immutable once set. A `type` change is exempt from the storage rules. Presets carry no `oldSelf` rules. Messages are neutral.
  * **Storage on StorageClasses that can't expand (§4.13).** No age-dependent default. Shrink checks compare against the provisioned volume; a rejected resize reports `StorageResizeRejected` and backs off; release notes lead with the fix; Valkey rejects adding `storage.size` to a cluster without persistence.
  * **Requests and limits (§4.13).** Defaults set limits only. A non-empty defaultable `resources` group on a data-bearing component requires `limits.memory`; `requests <= limits` everywhere, once in core.
  * **Proxy minimums (§4.13).** ProxySQL memory floor 1G, on the limit else the request, no CPU floor, `{}` allowed; no Router minimum; `has()` guards in UI rules; the converter raises v1 ProxySQL below 1G.
  * **Volumes (§4.13).** Deleting an Instance deletes its volumes, for every provider; Valkey through the operator's reclaim policy. "No persistence" comes after GA, before 2.1. Valkey reports the manual-takeover state.
  * **Components (§4.1).** When the operator treats a component's absence as unsafe, it is deployed when absent; opting out is `replicas: 0`, with a warning. PS MySQL `proxy` and async `orchestrator`; Orchestrator gets limits-only resources.
  * **Reconcile-time ratchet (§4.6, G5).** A release must not reject a stored Instance that the previous release accepted; provider-runtime keeps syncing an already-synced generation that fails validation, and warns on removal of an atomic group.
  * **Other (§4.7, §4.9, §4.13).** The freeze starts at each provider's first release built for v2.0.0, covers effective values and has an escape hatch. `schedulingPolicy` and PSMDB `backupAgent.resources` are defaultable. A reference dev cluster and a per-provider one-value test. Follow-up issues so `Fixes #N` does not close deferred work. The #3362 quote is corrected.
* **D-6 — Valkey `maxmemory` (2026-12-24).** When the engine has a memory limit and the user sets no `maxmemory`, the Valkey provider's `Sync` sets `maxmemory` to 75% of the limit and leaves `maxmemory-policy` at `noeviction`; with no memory limit it sets nothing. This is engine tuning derived from `resources` (like PXC's my.cnf), not a declared default; the freeze covers it as an effective value. Reason: without it, a growing dataset or a fork during BGSAVE passes the limit and is OOM-killed; 25% headroom matches ElastiCache's default reserved memory; the operator applies it live, without a restart.
* **Implementation note (2026-12-24).** `requests <= limits` cannot be a CRD rule: the CEL cost estimator rejects it on the unbounded `ResourceRequirements` maps. Each provider's `Validate` enforces it instead.

**Open questions (not decided in round 7)**
* **Group replication 3Gi.** The 1 GiB XCom cache is not set by the operator; load-test the GA value before it freezes, or set a smaller cache in the base configuration.

**Lab checks (gate B1, §4.12)**
* envtest: ownership of admission-filled fields across SSA, CSA, Update, replace; nudge persistence; that the webhook's `oldObject` carries `metadata.managedFields` and unowned detection works (including descendant ownership); reinvocation behaviour of the mutator entries; a mutator timeout during a minimal `Replace` (denied, then accepted on retry); a foreign mutator dropping a value after ours (denied).
* `matchConditions` on a CR with `x-kubernetes-preserve-unknown-fields` payloads: `object.spec != oldObject.spec`, the generated `instance-removals` expression (cost in the apiserver's environment; no evaluation error on CREATE, on an Instance without components, or without parameters), and whether parameter key loss to a fixed depth can be matched instead of any payload change.
* CRD removal rules: verified in a harness (correlation, cost with static messages), and `{}` surviving server-side apply with `+structType=atomic` in envtest; still to check: the cost of the `"0"` size escape, the type-switch exemption and `requests <= limits` as CEL; whether admission warnings reach the client on a request the CRD then denies (kubectl, Argo CD, Flux).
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
