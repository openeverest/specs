# Instance Defaulting: Who Owns a Missing Value

*   **Status:** Draft
*   **Authors:** @recharte
*   **Created:** 2026-12-23
*   **Last Updated:** 2026-12-28
*   **Related Issues:** openeverest/openeverest#4075 (tracking), openeverest/openeverest#3988, openeverest/openeverest#3546, openeverest/openeverest#3480, openeverest/openeverest#3359, openeverest/openeverest#3362, openeverest/openeverest#3996, openeverest/openeverest#4094, openeverest/openeverest#4099, openeverest/openeverest#4110, openeverest/openeverest#4116, openeverest/openeverest#4117, openeverest/provider-sdk#95, openeverest/provider-sdk#100, openeverest/provider-percona-server-mysql#14

---

## 1. Summary

The server defaults a value only if it "works well for most users", in the words of the Kubernetes API conventions. **Shape** passes that test: the topology, replica counts, the proxy type, the shard count and the components that are unsafe to omit get one frozen, documented default per provider. So do internal sizes that don't depend on the workload, such as a sidecar's resources, which are documented provider constants. **Capacity chosen for the user's workload is never server-defaulted** (D-7): the engine's `storage.size` is required (an engine runs without a volume only with an explicit `storage.type: Ephemeral`, D-10), and absent `resources` means no requests or limits, as in v1 and in Kubernetes itself. Zero-config comes from the clients: each provider ships a **default preset** per topology and names it on its Provider (D-8); the CLI and the UI pre-select it and write its values explicitly into the Instance, so what runs is always in `spec`. Private Go fallbacks for capacity, `firstTopology` guessing and duplicated uiSchema size defaults go away. This fixes `everestctl instance create --provider X` (#3988), gives every Instance an explicit topology (#3546), and removes a class of bugs where the UI, the CLI, `kubectl` and the provider each picked a different "default" database. Everything that shapes the GA API lands **before v2.0.0 GA** (§4.12); what remains for **v2.1** is small.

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

Further harms from #3546: validation is skipped without a topology; mistakes like `topology.type: replicaset` were silently accepted; the UI edit modal writes wrong values without a known topology; a provider release changing an implicit default silently moves running Instances. Implicit defaults also cannot be previewed, cannot be shown by the UI overview, and drift across provider releases — for a database, where storage cannot shrink and replicas are data-bearing members, that drift is dangerous.

Rounds 1–7 of this design answered with server-side defaults for everything, capacity included. The code review of the resulting PRs traced nearly every serious finding back to the capacity defaults: resize loops on StorageClasses that can't expand, OOM kills from newly imposed limits, restarts on upgrade, a value freeze forever, and a `Storage.Size` pointer whose nil value panics at 45 provider call sites. D-7 records the reversal.

## 3. Goals & Non-Goals

**Goals**
* One doctrine for every value that changes what runs: required, a frozen shape default, a documented absence, or a client suggestion written into `spec`. No hidden numbers.
* Zero-config through the clients: `everestctl instance create --provider X` and the UI wizard create a working Instance with no input, from the provider's default preset, and show what they chose.
* A bare `kubectl` manifest without `storage.size` is rejected with an error naming the path; with one, it works.
* Capacity is always visible in `spec`, because a person or a client wrote it there.
* A provider release never changes a running Instance through a default, and never rejects a stored Instance that the previous release accepted (§4.6).
* No user-set value is ever changed or dropped silently on update.
* GitOps-safe: re-applying a manifest (SSA, client-side apply, replace) never conflicts, drifts or fails.

**Non-Goals**
* Server-side capacity defaults (D-7).
* Admin-enforced defaults on `kubectl` users: LimitRange or Kyverno serve them today (§4.8).
* Computed defaults that depend on other values or on the cluster.
* MutatingAdmissionPolicy as a mechanism — a possible target once the supported Kubernetes floor reaches 1.36.

## 4. Proposed Solution / Design

### 4.1 Doctrine — "works well for most users"

For each provider and topology, every field that changes what runs is exactly one of:

1. **Required (R)** — an Instance without it is rejected, with a message naming the path.
2. **Shape default** — one frozen value per provider and topology, documented, the same in every source (Go, schema `default`, uiSchema, `defaults:` block). The provider applies it when the field is absent. Whether 2.1 also persists it into the Instance is decided in the 2.1 revision (§4.12).
3. **Documented absence (A)** — absence has one stable meaning that never changes between provider releases. A **documented constant** is the case where that meaning is a fixed internal size.
4. **Client suggestion (C)** — a value the CLI, the UI or a preset proposes and writes explicitly into the Instance. The server never sees it as a default.

The test for 2 and 3 is the Kubernetes API conventions' "works well for most users". Capacity that depends on the user's data or load fails it; shape, and internal sizes that don't depend on the workload, pass it.

**Classification**

| Field | Class | Notes |
|---|---|---|
| Engine `storage.size` | **R** | Required by the CRD, with `> 0`, when `storage.type` is `Persistent`, the default (§4.3). The provider's `Validate` requires the engine to have `storage`. |
| `storage.type` | default `Persistent`, filled in by the CRD and stored | `Ephemeral` only where the provider declares it; a change is refused by provider-runtime (§4.3, D-10) |
| PSMDB configServer `storage.size` | **R** | |
| PSMDB hidden `storage` | **A**, follows the engine | |
| ProxySQL and other internal volumes | **A**, a documented provider constant | PXC ProxySQL: 2Gi |
| Valkey `storage` | **R**, like every engine | no persistence is `storage.type: Ephemeral`, which Valkey declares; absent `storage` never means ephemeral (D-10) |
| `storage.storageClass` | **A**, the cluster default | immutable once set |
| Engine and proxy `resources` | **A**, no requests or limits; `{}` is the same as absent | clients fill sizing from presets (C) |
| Sidecar `resources` (exporter, backup agent) | **A**, a documented provider constant, limits only | PSMDB backup agent: 300m / 1G |
| `replicas`, `numShards`, proxy type, components unsafe to omit | shape default, frozen | the `replicas` removal ban stays |
| `topology.type` | shape default (`defaultTopology`), pinned in `status.topology.type` | no CRD rule; removing it keeps the recorded topology, and a change is refused by provider-runtime (§4.3, D-9) |
| `spec.version` | default, persisted at create (phase 2, §4.10) | |
| `service` | **A** | the CRD's static `serviceType: ClusterIP` stays |
| `schedulingPolicy` | **A**, the provider's documented placement (preferred anti-affinity) | `{}` means none |

**Rules for `resources`** (round 7, kept):
* When `resources` is set on a data-bearing component (mongod, PSMDB configServer, mysqld, postgres, valkey), `Validate` requires `limits.memory`, because these engines size their caches from memory; the message says that `resources` is replaced as a whole. CPU limits are never required. Proxies are exempt. Admission may warn when a data-bearing engine runs with no memory limit.
* `requests <= limits` on every component, in each provider's `Validate`.
* Presets and documented constants set `limits` only; Kubernetes copies a missing request from its limit.

**Which components a minimal Instance gets.** A component is optional only if leaving it out is a safe, documented configuration. When an operator treats a component's absence as unsafe, the component is deployed when absent, as if `{}`; opting out needs an explicit `replicas: 0`, which gets an admission warning. Today only PS MySQL is affected: `proxy` in both topologies and `orchestrator` in async. Percona's `unsafeFlags.proxy` / `unsafeFlags.orchestrator` are set only for the explicit opt-out.

**`service`:** its absence already has a provider-defined meaning (PS MySQL: not exposed, `engine_config.go:59-68`), and its children are values. Providers never default anything under it; the only default there is the CRD's static `serviceType: ClusterIP`, the same in every release.

`Sync` reads only `spec`, plus the frozen shape defaults and documented constants. The one exception is the legacy path for pre-GA Instances without a size (§4.9).

### 4.2 Provider contract (core `api/core/v1alpha1`)

* **`ProviderSpec.defaultTopology`** (string), with CEL `!has(self.defaultTopology) || self.defaultTopology in self.topologies`. provider-sdk requires it, and a form for it, whenever a provider has topologies, a single one included (openeverest/provider-sdk#100), so that Instances that name none stay well-defined if a second topology is added.
* **Shape defaults are published** as JSON-Schema `default` keywords in `topologies[t].components[c].supportedFields` and in the `parametersSchema`s, and authored in the `topology.yaml` `defaults:` block, which carries shape only (no capacity, no `storageClass`, no `version`/`image`). A per-provider test asserts that every source agrees.
* **Documented absences and constants** are written in the provider's README and in the schema descriptions.
* **The default preset.** **`ProviderSpec.topologies.<name>.defaultPreset`** (string, optional; added in openeverest/openeverest#4094) names the `ClusterInstancePreset` that clients (everestctl, the UI) start from for that topology. They copy its values into the Instance; the server never applies it. Each provider ships, in its chart, one default preset per topology, with v1's `small` values (§4.13). `default: true` on an entry of the chart's `presets` values chooses it, at most one per topology, and a default preset must set `spec.topology.type`; the chart fails to render without it, or with two defaults for one topology, and writes the default's name into the Provider. Admins change the default through the provider chart's values. Why a field and not a label: D-8.

### 4.3 Instance contract

* **`storage.type: Persistent | Ephemeral` says how long the data lives** (D-10). `Persistent`, the CRD default, which is stored on the object, keeps the data on a volume of `size` that outlives its pods. `Ephemeral` keeps it only as long as the pod, in an emptyDir or in memory: it is lost when a pod is rescheduled. Absent `storage` still means no storage, which every engine refuses, so leaving a field out never chooses ephemeral.
  * `size` is required and `> 0` when the type is `Persistent`; `size` and `storageClass` are refused when it is `Ephemeral`. `size` is guaranteed capacity, never a cap. Options for ephemeral storage (`sizeLimit`, `medium`) can come later in an `ephemeral` sub-object, and node disk for an emptyDir is reserved through `resources` (`ephemeral-storage`), as in a Pod.
  * **`Ephemeral` is opt-in per provider, by value.** provider-runtime refuses it unless the component's `supportedFields` for the topology list it in the enum of `storage.type`; a `storage: {}` declaration doesn't count. `Persistent` is always allowed, so a future value is refused by every provider that doesn't list it. At GA only Valkey declares `Ephemeral`.
  * **A change of `storage.type` is refused by provider-runtime**, with the shape of the topology guard: at admission against the old object, and at reconcile against the type recorded in status. A write that changes the component's `type` is exempt, and so is a stored `storage` without a size (alpha.2's `storage: {}`, which CRD defaulting reads back as a size-less `Persistent`), which may move to `Ephemeral`. Whether a running engine can switch is the provider's call (valkey-operator refuses both directions, Strimzi migrates through a new node pool, Altinity recreates the StatefulSet), so there is no CRD rule. Transitions declared by the provider come after GA, with the topology's (§4.12).
  * **`Storage.Size` stays a plain `resource.Quantity`**, now `json:"size,omitzero"` and `+optional`, not a pointer: typed clients omit a zero size instead of writing `"0"`, which the `> 0` rule refused. provider-runtime also refuses a non-positive size in Go, which closes the zero spellings the CEL rule misses (`0m`, `0.0`). Per the ratcheting experiment, a stored `storage` without a size stays editable as long as `storage` itself is unchanged; editing `storage` requires adding the size, or `type: Ephemeral` where the provider declares it.
* **`spec.topology.type` has no CRD rule.** Whether a running database can move to another topology depends on the provider, so provider-runtime guards it, below (D-9). Removing the type changes nothing on a running Instance: it resolves to `status.topology.type`, as an absent `spec.version` resolves to `status.version`.
* **provider-runtime pins the running topology** in `status.topology.type`, which has the shape of `spec.topology`, and guards it (openeverest/openeverest#4116):
  1. **Resolution:** `spec.topology.type`, then `status.topology.type`, then `ProviderSpec.defaultTopology`. provider-runtime fills the resolved type into the copy of the Instance that providers receive, in `Sync`, `Status` and `Cleanup` and in admission's `Validate`, so `GetTopologyType()` returns it with no change in the providers. The stored object is never mutated.
  2. **Recorded before the first `Sync`.** When `status.topology.type` is empty and a type resolves, provider-runtime writes it and requeues; `Sync` runs only once it is recorded. That is earlier than `status.version`, which is written only after a successful `Sync` and `Status`: a first `Sync` that fails or waits could provision an engine and record nothing. When the field doesn't persist (an older CRD prunes it), provider-runtime reports a condition instead of looping. When no type resolves (a provider without topologies, or without `defaultTopology`), nothing is recorded, and there is nothing to guard.
  3. **A change of the resolved type away from `status.topology.type` is refused**, by one function used at two points. At admission, it compares with the old object's own topology: its `status.topology.type`, then its `spec.topology.type`, then `defaultTopology` (the first-time case of #4116). Comparing with the old spec first would refuse reverting an edit that got in while the webhook failed open. On an Instance not yet reconciled that was created with a type other than the default, a removal resolves to the default, so the guard refuses it. At reconcile, the authoritative check since the webhook fails open, a generation whose resolved type differs is rejected as a whole, on the `checkSpec` path: it stalls, the provider is not called and the recorded topology keeps running. Nothing is applied in part, because a new type alone doesn't fit the topology's components. Both messages name the recorded topology and the fix: `set it back to "<recorded>", or leave it unset`.
  4. **The default is to refuse**, and no provider can opt in at GA. Transitions declared by the provider come after GA (D-9).

  The first-time case, an Instance stored without a type that is later given one, needs provider-runtime: the new type must match what the provider runs, which is `status.topology.type`, or before the first reconcile the Provider's `defaultTopology`, and CEL cannot read the Provider. **Known gap:** create drops `status`, so a restore or a GitOps re-create of an Instance without a type takes the current `defaultTopology`. That is safe while shape defaults are frozen (§4.13), and persisting the type at create in 2.1 closes it (§4.12). The docs advise committing `topology.type` to Git.
* **`components[*].type`** has `MinLength=1` and may not be removed once set; a stored `type: ""` counts as unset, so typed clients, which omit empty strings, can still update the Instance.
* **Removal bans** by CEL transition rules on `ComponentSpec`: `replicas` and `storage` may not be removed once set (`!has(oldSelf.x) || has(self.x)`), except a stored `storage` without a size that isn't `Ephemeral`. CEL runs inside the apiserver, so the guard is never down. `resources`, `schedulingPolicy`, `service`, map keys (`nodeSelector`) and list items (`tolerations`) can be removed freely.
* **`storage.storageClass` is immutable once set:** a PVC's class cannot change.
* **A write that changes a component's `type` is exempt from the storage rules**, so a proxy switch from ProxySQL to HAProxy can drop the dead `proxy.storage`. The storage rules therefore sit on `ComponentSpec`, where they can see `type`.
* **`resources` and `schedulingPolicy` are `+structType=atomic`**, so server-side apply owns each group as a unit and `{}` survives apply.
* **Presets carry no transition rules.** `InstancePreset` and `ClusterInstancePreset` embed `InstanceSpec`, but a preset has nothing running to protect and Helm removes fields from it on upgrade. `make gen` strips every `oldSelf` rule from the two preset CRDs, and a test asserts that none remains.
* **Messages are static and neutral** (`messageExpression` exceeds the CRD cost budget): "may not be removed once set", and for `storageClass` "may not be changed once set". Each rule sets `fieldPath` (`.replicas`, `.storage`, `.type`, `.storage.storageClass`, `.size`) and `reason: FieldValueForbidden`, so the error names the field and a client can show it on the right input.
* **`status.components[].storage.size`** reports the size the component's volumes actually have: the smallest across its pods, since a resize can be partly done. Providers already read it for the shrink check (§4.13) and publish it through a provider-runtime helper. Clients read it instead of parsing condition messages: the form pre-fills a missing size from it and compares the shrink rule against it, and the overview shows a pending resize ("10Gi, 25Gi requested"). It is an additive status field, but both flows exist at GA, so it lands before GA (G6).
* envtest covers every rule under Update, server-side apply and merge patch.

### 4.4 Superseded: server-side defaulting machinery

Rounds 1–7 designed a core mutating webhook that persisted provider-declared defaults, capacity included: a pure `Default()` function, a granularity table (atomic `resources`, per-leaf `storage`, sibling injection), managedFields carry-over for server-filled values, a nudge backstop, a provider-runtime sync gate (`DefaultsPending`), a defaultable / follows-absence classification of every core-typed group, and a freeze of capacity values. All of it existed to persist *capacity* defaults without silently moving databases. With capacity out (D-7), it is superseded. What may remain in 2.1 is listed in §4.12.

### 4.5 Create and update semantics

| Action | Result |
|---|---|
| Manifest without `storage` on the engine, or with `Persistent` storage (the default) and no `storage.size` | rejected, naming the path (CRD for a missing size; provider `Validate` for a missing `storage`) |
| Manifest with `storage: {type: Ephemeral}` | admitted where the provider declares `Ephemeral` for that component and topology; otherwise refused, naming the provider and the topology |
| Manifest from the CLI, the UI or a default preset | every capacity value explicit; shape defaults applied by the provider |
| Same manifest re-applied, or replaced | no change |
| User deletes `replicas` or `storage` from Git | **rejected** by CRD CEL; never a scale-down or a lost volume |
| User deletes `topology.type` from Git | admitted; the type resolves to `status.topology.type`, so nothing running changes |
| User changes `storage.type`, or deletes `type: Ephemeral` from Git (it defaults back to `Persistent`) | **refused** by provider-runtime, at admission and at reconcile; no provider supports a change at GA |
| User changes `topology.type` | **refused** by provider-runtime, at admission and at reconcile, where the generation stalls and the recorded topology keeps running; no provider supports a change at GA |
| User deletes `resources` from Git | admitted with a warning; the component runs without requests or limits (a restart) |
| User deletes `schedulingPolicy` from Git | admitted with a warning; the provider's documented placement applies |
| Provider release | shape defaults and constants are frozen (§4.13) and capacity is explicit, so nothing running moves |

`everestctl instance update` help (openeverest/openeverest#4090) says: `storage.size` is required unless `storage.type` is `Ephemeral`; removing `replicas`, `storage` or a component's `type` is rejected; removing `resources` means no requests or limits; `{}` and absent `resources` are the same.

### 4.6 Where it runs, failure policy

* **CRD CEL** carries every CEL rule of §4.3. It is never down and gives the same answer whether core is up or not.
* **Provider `Validate`**, in provider-runtime's validating webhook (`failurePolicy: Ignore`), requires the engine's `storage`, checks the `resources` rules of §4.1 and the provider's minimums. The instance-validation rule of openeverest/openeverest#3362 is that a provider that is down, rolling out or broken never blocks an Instance write; it concerns provider outages only, and stays as it is. Core's own webhooks on Backup, Restore and BackupImport already fail closed.
* **Reconcile-time validation never stalls a stored Instance** (openeverest/openeverest#4099). `checkSpec` (`provider-runtime/reconciler/provider.go:663`) re-runs `Validate` on every reconcile. Rule: a release must not reject a stored Instance that the previous release accepted. When validation fails at reconcile for an Instance whose current generation was already synced successfully, provider-runtime keeps syncing it and reports a non-stalling condition instead of `ValidationFailed`. Admission still rejects new violating writes, and its ratchet forgives errors the old object already had.
* **The topology guard** (§4.3) runs in provider-runtime at admission and at reconcile; the reconcile check is the authoritative one, since admission fails open. It is not a validation error the ratchet forgives: it applies only to a generation that changes the topology, which has never been synced.
* **Removal warning.** provider-runtime's admission handler warns when an update removes `resources` (now no requests or limits) or `schedulingPolicy` (the documented placement applies).

### 4.7 Zero-config: default presets, the CLI and `--storage-size`

* **Default presets** (§4.2) carry v1's `small` values per provider and topology, limits only, and schedule on the **reference dev cluster**: a single-node k3d or kind cluster. Default anti-affinity follows v1 (preferred, not required, where v1 used preferred), and the presets' anti-affinity term gets the `labelSelector` it lacks today (without one it matches nothing). PXC and PG ship no presets today and must add them.
* **Finding the default preset.** The CLI and the UI use the same rule:
  1. Resolve the topology: the one the user chose, else as the CLI and the wizard do below, starting at `defaultTopology`.
  2. Read that topology's `defaultPreset` from the Provider, and get the `ClusterInstancePreset` of that name.
  3. If `defaultPreset` is empty, or no preset has that name, there is no default preset: the CLI fails as below, and names the missing preset if one was named; the UI starts with empty required fields, apart from the uiSchema pre-fills (item 2 below). If the preset's `spec.providerRef.name` or `spec.topology.type` doesn't match the provider and the topology, clients don't use it, and say why; the rest is as with no default preset.

  The providers write `defaultPreset` in their follow-ups once a core release has the field (provider-percona-server-mongodb#224, provider-percona-xtradb-cluster#117, provider-percona-postgresql#164, provider-percona-server-mysql#48, provider-valkey#63). Until then, `everestctl instance create` behaves as with no default preset.
* **CLI:** `everestctl instance create --provider X` uses the provider's `defaultTopology` and the default preset for it, unless sizing flags are given; `--storage-size` sets the engine size; it prints what it chose (`engine: 3 × 1 CPU / 4Gi, 25Gi (preset small)`). Without a default preset it fails, asking for `--storage-size` or a preset and naming the `--set` paths. `--dry-run=server -o yaml` gives a complete manifest for Git and strips server-populated fields (`metadata.managedFields`, `uid`, `resourceVersion`, `creationTimestamp`, `generation`, `status`) — today `pkg/cli/instance/create.go` prints the server response as is, and a committed `managedFields` breaks the next server-side apply.
* **UI:** the wizard pre-selects the provider's `defaultTopology` (with none, the first topology that has a form), then that topology's default preset:
  1. The form opens with the default preset's values, and every field stays editable. This is not the one-click preset deploy, whose cards stay as they are.
  2. The values come from the preset in the cluster, so the wizard and the CLI start from the same object, including fields the uiSchema has no pre-fill for, such as the preset's anti-affinity. The uiSchema capacity `defaultValue`s are the fallback when the wizard can't read a default preset (there is none, or the user lacks `cluster-instance-presets:read`); they must equal the default preset, and the drift test guards them.
  3. The wizard writes every value explicitly into the Instance.

  The form pre-fills a missing `storage.size` from `status.components[].storage.size` and checks shrinks against it, not against `spec`. The UI shows admission warnings: before a write it sends the same request with `dryRun=All` (create, update and patch accept it) and asks the user to confirm when warnings come back, such as removing `resources`, removing `schedulingPolicy` or `replicas: 0`. Clearing a `resources` section removes the group, which means no limits. Clearing every field of a group removes the group, never an empty `storage` or `limits` (the CRD rejects `storage` without a size). The uiSchemas follow three rules: a field whose absence is documented is not `required` (resources, PSMDB hidden nodes, Valkey storage); its helper text says what empty means ("Leave empty for no limits", "Leave empty to match the nodes", "Leave empty to keep the data in memory only"); and the §4.1 memory-limit rule is also a uiSchema rule, so the error shows on the field. Valkey's form offers persistence as a choice at creation (D-10). UI CEL rules guard every optional path with `has()`.

  **An Instance without `spec.topology.type`** (openeverest/openeverest#4130). The overview edits it with the form of the topology the provider runs, without writing the topology into the Instance: `status.topology.type` (§4.3), else `defaultTopology`, else the provider's topology if it has a single one; with several and neither field, editing stays blocked with the notice. provider-runtime records the status only when a type resolves, so that case is left only for a provider without `defaultTopology`, which provider-sdk#100 rules out. Reading `status.topology.type` first (openeverest/openeverest#4139) is not needed for GA: while `defaultTopology` is frozen, the two agree. The topology stays read-only in the edit form, since no provider supports a change (§4.3). Only the create wizard falls back to the first topology that has a form, because there nothing exists yet and the user sees the topology and can change it. "First" is alphabetical, since the uiSchema keys come sorted: `async` for PS MySQL, whose provider runs `groupreplication`. On a running Instance, a guessed form could write another topology's fields.
* **UI toggles.** A toggleable group removes only the fields listed under it when it is switched off, and the form removes a component that is left empty. So switching off a component whose other fields are set leaves the component without `replicas`, which §4.3 rejects. In the form this happens only with PSMDB Hidden nodes, whose `schedulingPolicy` lives in the shared scheduling widget. A component list on the scheduling widget (openeverest/openeverest#4109) lets a provider put a component's affinity under its toggle, so every field the form edits for that component is cleared with it (#4108). A field set outside the form, such as Neo4j `read.resources` set with `kubectl`, still keeps the component, and the save is refused with the CRD's message; the user removes the component in YAML. A `path` on the toggle that removes the whole component was rejected: once any field of the component lives outside the toggle, it deletes values the user set elsewhere.
* **`kubectl` and GitOps:** a manifest names its sizes. The docs show a complete minimal manifest per provider, and `--dry-run=server -o yaml` as the way to get one.

### 4.8 Admin defaults

Precedence: **user value > preset**. Both arrive as user values. Admins who want different sizing ship their own `ClusterInstancePreset`s, and change which preset is the default through the provider chart's `presets` values (§4.2); admins who must enforce limits on `kubectl` users use LimitRange or Kyverno. A core admin-override mechanism is not planned (D-7).

### 4.9 Migration and provider releases

* **v1→v2 converter** (openeverest/openeverest#4092) emits every value explicitly or refuses adoption. v1 always has a storage size. A v1 cluster without limits gets `resources: {}`, which means the same as no `resources`. A v1 ProxySQL cluster below the 1G memory floor (§4.13) is raised to 1G, with a `Changed` note, because adoption is a CREATE and would otherwise dead-end.
* **Placement on adoption** (openeverest/openeverest#4427). From PSMDB 0.8.0 and PXC 0.7.0 a component without `schedulingPolicy` gets the provider's preferred anti-affinity (§4.1), not the operator's required one that v1 clusters run with. The converter therefore writes v1's placement explicitly: the operator's required anti-affinity on its topology key, `schedulingPolicy: {}` for v1's `none`, and a v1 PodSchedulingPolicy's affinity as it is. The one change it can't avoid is D-11's.
* **Stored pre-GA Instances without a size.** No volume is resized on upgrade. `Sync` keeps the pre-GA size for an Instance that lacks one (the old Go fallback, or the live volume) and returns a `StorageSizeRequired` validation warning (recorded as a `ValidationWarning` Event), without taking the Instance out of Ready; `status.components[].storage.size` carries the value to write. No new write can create this state, because new Instances must set the size. This legacy fallback lives only for that case, and is removed once `Release.minUpgradableFrom` (spec 009) passes the last pre-GA release; an upgrade preflight names the Instances still affected.
* **Resources on upgrade.** Removing the capacity Go fallbacks restarts components that relied on them, which then run without requests or limits. Acceptable before GA; the release notes say "set `resources` to keep your current limits".
* **Provider releases after GA** keep shape defaults and documented constants frozen (§4.13). Default presets may change between releases: they only affect Instances created afterwards, which carry the values explicitly.

### 4.10 Version (phase 2)

`spec.version` is persisted at CREATE from `defaultVersion` and may not be removed (CEL). `status.version` becomes observation only. Amend spec 009. Rationale: one rule ("what runs is in spec"); `status` is excluded from GitOps and from most restores, so today an Instance without `spec.version` restored from backup silently resolves the current default. Engine version is the field managed services and operators default most often, and CNPG and MariaDB freeze it by persisting it at creation.

### 4.11 Docs

At openeverest.io/docs: the doctrine and the classification (§4.1), per provider the shape defaults, documented absences and constants; the default presets; a complete manifest per provider and how to get one (`--dry-run=server -o yaml`); "why was my change rejected?"; that a change of `topology.type` is refused unless the provider supports it, that an Instance without it, or from whose spec it is removed, keeps the topology it runs, and still to commit it to Git (§4.3); that deleting an Instance deletes its data; that deleting `serviceType` from Git returns it to the CRD's `ClusterIP`.

### 4.12 Delivery: before GA and v2.1

What cannot wait is anything that changes what the GA API *means*, because changing it after GA breaks users. Issues for this group carry the core `v2.0.0-ga` milestone.

**Before GA**

| Step | Content | Why before GA |
|---|---|---|
| **G1 — default topology (#3996, narrowed)** | `ProviderSpec.defaultTopology` + CEL that it names one of `topologies`; #3996's CRD rule that `spec.topology.type` can't change is dropped before any release, and no CRD rule replaces it (D-9); CLI uses `defaultTopology` instead of `firstTopology`; the UI uses it in the wizard and the overview, and without one blocks editing in the overview (#4110, #4130, §4.7). provider-sdk#95 trimmed to the `defaultTopology` passthrough. Every provider with topologies declares one, a single topology included, which provider-sdk#100 enforces (Valkey: `replication`; PXC and PG: `cluster`). | fixes #3988 and the CLI/runtime disagreement in #3546; the change ban, dropped after GA, would leave providers on GA's provider-runtime without a guard (D-9) |
| **G2 — CRD hardening (#4094, revised)** | the rules of §4.3: `storage.type` with its `Persistent` default (D-10); `Storage.Size` a plain `resource.Quantity`, `omitzero`, required with `> 0` when `Persistent`; removal bans on `replicas` and `storage`; `type` `MinLength=1` and not removable; `storageClass` immutable; the type-change exemption; `+structType=atomic` on `resources` and `schedulingPolicy`; no rules on presets; neutral messages; envtest for Update, SSA and merge patch | rules added after GA would reject manifests GA accepted |
| **G3 — provider alignment** (§4.13) | per provider: remove the capacity Go fallbacks (apart from the §4.9 legacy path) and the capacity entries in `defaults:` blocks; require the engine `storage.size` (and PSMDB configServer's) in `Validate`; one value per shape field across every source, with a test; the `resources` rules of §4.1; the ProxySQL memory floor; storage-resize handling; volumes deleted with the Instance; the components a minimal Instance gets; Valkey declares `storage.type: Ephemeral` and requires `storage`, its `dev` presets write `type: Ephemeral`, and its form offers the choice at create (D-10); uiSchemas follow the three rules of §4.7 (no `required` on a field with a documented absence, helper text for empty, the memory-limit rule in the form), with a drift test | shape values freeze at GA; a capacity default shipped at GA could never be removed |
| **G4 — freeze, wording, migration** | the freeze rule (§4.13), mirrored in provider-sdk's "Cutting a Release"; the instance-validation docs quote #3362 as it is; the converter (§4.9); `everestctl instance update` help (§4.5); release notes: deleting an Instance deletes its data, set `resources` to keep current limits; per-provider follow-up issues for `defaultTopology` and `defaultPreset`, so that a PR's `Fixes #N` does not close deferred work | each would otherwise be a broken GA promise |
| **G5 — provider-runtime** | the reconcile-time ratchet (#4099), the removal warning (§4.6), the `Ephemeral` opt-in, the `storage.type` guard and the positive-size check (D-10), and the topology pin and guard: `status.topology.type` recorded before the first `Sync`, the resolved type in the providers' copy, and a change refused at admission and at reconcile (§4.3, #4116, #4117) | without it, every minimum added for GA stalls stored Instances on upgrade, and every provider's first v2.0.0 release must carry the topology guard from the start |
| **G6 — default presets and clients** | `ProviderSpec.topologies.<name>.defaultPreset` (#4094) and a default `ClusterInstancePreset` per provider and topology, named there by the provider's chart (§4.2); CLI default preset, `--storage-size` and the printed summary; uiSchema pre-fills equal to the preset, which the wizard starts from until it reads the preset itself (after GA, below); `status.components[].storage.size` published by every provider and used by the form (§4.3, §4.7) | without it, the required size breaks zero-config, and a rejected resize can't be undone from the form |
| **G7 — uiSchema toggles** | a component list on the scheduling widget (#4109, recorded in the uiSchema contract, specs#28); PSMDB moves hidden-node affinity under the Hidden nodes toggle (provider-percona-server-mongodb#229). A switched-off toggle that leaves its component empty already removes it; its tests (#4108) follow after GA | without it, switching off Hidden nodes saves a component without `replicas`, which G2 rejects |

**After GA, in a v2.0.x release**

UI work that changes no API: what it relies on lands before GA. Until it ships, no save fails because of it, and the form saves nothing the user did not ask for.

* The wizard opens with the default preset's values, read from the cluster (§4.7, openeverest/openeverest#4102). Until then it starts from the uiSchema pre-fills, which therefore stay equal to the preset (G6).
* The UI shows admission warnings, with a dry-run confirm before the write (§4.7, #4112). Until then only the CLI prints them.
* In section edit, clearing an optional field removes it, and clearing a whole group removes the group (§4.7, #4114). Until then a cleared field keeps its saved value. It lands with #4112 or after it, so that clearing `resources` never restarts a database without a warning.
* Tests for switching off a toggle (#4108).

**v2.1** (direction agreed; the scope is fixed in a revision of this spec)

* **Stays:** the CEL bans; the reconcile ratchet; a parameter-removal check (parameters are `x-kubernetes-preserve-unknown-fields`, which CEL cannot read), opt-in per parameter: a provider marks the few parameters whose removal would silently change something, and every other parameter, such as custom configuration or plugin lists, stays freely clearable, since forms clear optional parameters as a normal edit; an upgrade preflight (§4.9); at most a fail-open mutator at CREATE that persists shape scalars (`topology.type`, which closes the restore gap of §4.3, later `spec.version`).
* **Topology transitions, after GA** (D-9): a Provider declares the changes it supports, `spec.topologies.<from>.transitions: [<to>]`, which the UI and the CLI can read, and adds its conditions in its own `Validate`; the provider-runtime guard allows exactly those. PSMDB replica set to sharded is the first candidate. A change of `storage.type` is opted into the same way (openeverest/openeverest#4140).
* **Ephemeral storage, additively:** an `ephemeral` sub-object for `sizeLimit` and `medium`; a CLI flag and a generic UI control for `storage.type` (Valkey's own form offers it at GA).
* **Option to evaluate:** Percona's `crVersion` pattern, a `spec.defaultsRevision` written at create, so that a future shape change applies to new Instances only.
* **Dropped:** managedFields carry-over, the sync gate, the granularity table and the capacity freeze (§4.4).
* openeverest/openeverest#4080, #4081, #4082, #4083, openeverest/provider-sdk#98 and openeverest/docs#58 need rescoping.

**Phase 2:** `spec.version` (§4.10, D-4).

**Spec amendments:** 006 (precedence: user > preset; no server capacity default); 009 (phase 2, version; `minUpgradableFrom` ends the legacy size path); the uiSchema contract in openeverest/specs#28 (capacity `defaultValue`s are pre-fills equal to the default preset). The instance-validation and Instance-status designs, when published here, record the reconcile-time ratchet and `StorageSizeRequired`.

### 4.13 Provider value alignment (before GA)

Today each provider keeps a "default" in up to five places that disagree: Go fallbacks; `supportedFields` and `parametersSchema` `default`s; the uiSchema `defaultValue`; presets; and the `config.components.*.defaults:` blocks in `topology.yaml`, which are dead (provider-sdk drops them, `internal/generate/assemble.go:261`). Inventory on `main`, 2026-12-23: PSMDB 86dc924, PXC 4b21a1e, PG 174693a, PS f3b263a, Valkey 735cbd7.

**Rules for G3**

- **Capacity lives in presets.** The GA sizing values below are the default presets' values, not provider defaults. Presets are named sizes; other presets may differ.
- **Follow v1.** For engines v1 had (MySQL/PXC, MongoDB/PSMDB, PostgreSQL), the default preset carries what a v1 user got from the wizard's pre-selected `small` size, limits only. Where v1 had no equivalent, a development floor that keeps the topology's guarantees and schedules on the reference dev cluster. Memory is written in `Gi` (v1 sent decimal `G`).
- **One value per shape field** across Go, the schema `default`, uiSchema and the `defaults:` block, and uiSchema capacity pre-fills equal to the default preset; a test per provider asserts both.
- **Sync never fights the operator.** Shrink checks compare a new size against the provisioned volume, not against an unset old value. When the operator rejects or reverts a resize, the provider reports `StorageResizeRejected` naming the size to set (also in `status.components[].storage.size`), and backs off instead of re-applying in a loop (the PSMDB revert loop). Admission rejects an explicit value the provider knows the operator will refuse.
- **Deleting an Instance deletes its volumes,** for every provider; backups keep data. Each provider sets its operator's deletion mechanism rather than deleting PVCs by hand.
- **Freeze rule.** Shape defaults and documented constants are frozen from each provider's first release built for v2.0.0 (not the core GA tag), including the bundled operator's values where the provider leaves such a field to it. Capacity is not covered: the server never defaults it, and presets only affect new Instances. Escape hatch: a frozen value found harmful may change, with a release note and an amendment to this spec. provider-sdk's "Cutting a Release" mirrors the rule.

**v1 baseline**

Sources: `openeverest@v1.x` `ui/.../cluster-form/resources/constants.ts` and the everest-operator. In v1's API, `engine.storage.size` was required and unset `resources` meant "limits are not imposed"; `small` was a wizard pre-selection.

| Item | MySQL | MongoDB | PostgreSQL |
|---|---|---|---|
| Engine replicas | 3 | 3 | 2 |
| Engine CPU / memory / storage | 1 / 2G (3G for 8.4) / 25Gi | 1 / 4G / 25Gi | 1 / 2G / 25Gi |
| Proxy | HAProxy | mongos (sharded only) | PgBouncer |
| Proxy replicas | engine replicas | engine replicas | engine replicas |
| Proxy CPU / memory | HAProxy 200m / 200M; ProxySQL 600m / 1G + 2Gi volume | mongos 1 / 2G | PgBouncer 200m / 128Mi (operator); the v1 UI's 1 CPU / 30M is a mix-up and is not copied |
| Sharding | — | 2 shards, 3 config servers | — |
| Expose | ClusterIP | ClusterIP | ClusterIP |

**Shape defaults (frozen; ✗ = changes on `main`)**

| Provider | Field | Today (Go / UI) | GA value | Basis |
|---|---|---|---|---|
| PSMDB | default topology | replicaSet / replicaSet | `replicaSet` | all agree |
| | engine replicas | 3 / 3 | 3 | v1 |
| | `numShards` | 2 / **1** | 2 ✗ UI | v1 |
| | configServer, mongos replicas | 3 / 3 | 3 | v1 |
| PXC | engine replicas | 3 / 3 | 3 | v1 |
| | proxy type | none, required / haproxy | `haproxy` ✗ Go fallback, not required | v1 |
| | proxy replicas | 2 / 2 | 3 ✗ | v1 (= engine replicas) |
| PG | engine replicas | none, required / 2 | 2 ✗ Go fallback, not required | v1 UI |
| | proxy replicas | none, required / 2 | 2 ✗ Go fallback, not required | v1 (= engine replicas) |
| PS (MySQL; no v1, follows v1 MySQL) | default topology | groupReplication (Go) / async (CLI, UI) | `groupReplication` ✗ | Go and Percona recommendation |
| | engine replicas | none, fails at Sync / 3 | 3 ✗ Go fallback; `Validate` checks it | v1 MySQL |
| | proxy type, async / GR | haproxy / haproxy; **router** / **haproxy** | `haproxy` / `router` ✗ GR UI | v1 / MySQL's native router for GR |
| | proxy replicas | 2 / 2 | 3 ✗ | v1 MySQL (= engine replicas) |
| | proxy (both topologies), orchestrator (async) when absent | not deployed; operator `unsafeFlags` set | deployed as `{}` ✗; `unsafeFlags` only for an explicit `replicas: 0`, with a warning | the operator treats absence as unsafe (§4.1) |
| | orchestrator replicas | 3 / 3 | 3 | — |
| Valkey (no v1) | default topology | replication (Go) / cluster (CLI, UI) | `replication` ✗ | Go, simplest shape |
| | engine replicas (per shard) | **0** / **1** | 1 ✗ Go | development floor with one replica |
| | `numShards` (cluster) | 3 / 3 | 3 (+ schema `default`) | — |

**Default preset values (limits only)**

| Provider | Component | CPU / memory / storage | Basis |
|---|---|---|---|
| PSMDB | engine | 1 / 4Gi / 25Gi | v1 |
| | configServer | 1 / 2Gi / 25Gi | UI today; storage as engine |
| | mongos | 1 / 2Gi | v1 |
| PXC | engine | 1 / 3Gi / 25Gi | v1 small for 8.4, the default version |
| | HAProxy | 200m / 200Mi | v1 |
| PG | engine | 1 / 2Gi / 25Gi | v1 |
| | PgBouncer | 200m / 128Mi | v1 operator |
| PS | engine | 1 / 3Gi / 25Gi | v1 MySQL 8.4 |
| | proxy | async HAProxy 200m / 200Mi; GR Router 200m / 256Mi | v1 MySQL / Percona sample CR |
| | orchestrator | Percona sample CR values | Percona sample CR |
| Valkey | engine | 1 / 2Gi; `storage.type: Ephemeral` | the `dev` presets; persistence is chosen at create (D-10) |

**Documented absences and constants (frozen)**

| Provider | Field | Meaning when absent |
|---|---|---|
| PSMDB | hidden `resources` / `storage` | follows the engine; the UI does not pre-fill them |
| | backupAgent `resources` | 300m / 1G limits (today's value, now documented) |
| PXC | ProxySQL `storage` | 2Gi |
| | ProxySQL `resources` | none, like every proxy; when `proxy.type: proxysql` and `resources` is set, `Validate` requires memory ≥ 1G (decimal, v1's value), on the limit if set, else the request; no CPU floor |
| Valkey | `storage` | required, like every engine; `type: Ephemeral` runs without persistence. Stored Instances without `storage`, or with a size-less one, keep running without persistence and stay editable. Adding persistence to a cluster that runs without it, or removing it, is refused (`ValidateReferences` reads the live cluster), because the operator refuses both |
| all | engine and proxy `resources` | no requests or limits |

**Also part of G3, per provider**

- Fix the `defaults:` blocks to the shape values above, with no capacity entries.
- Delete Go fallbacks that `Validate` makes unreachable.
- Declare `defaultTopology` (G1), and mark one default preset per topology with `default: true` so that the chart writes `defaultPreset` (§4.2), once a core release has the field; both are tracked in a per-provider follow-up issue.
- Add `has()` guards to UI CEL rules on every optional path, `proxy.type` included.
- Delete volumes with the Instance: Valkey sets the operator's `PersistenceSpec.ReclaimPolicy: Delete`; PS MySQL checks that it sets the operator's PVC-deletion finalizer `percona.com/delete-mysql-pvc`.
- Valkey: revert the 10Gi storage default; derive `maxmemory` only from a memory limit the user set (D-6); report the single-shard manual-takeover state in status (an `AwaitingManualTakeover`-style condition) when persistence is on.
- Clean up stale schema comments and examples (PXC's HAProxy-storage comment, PS `values.yaml` preset example).
- Add a chainsaw test that creates an Instance from each default preset on the reference dev cluster and asserts the values above.

## 5. Definition of Done

* **Before GA:** every provider has one value per shape field across every source, with a test; no capacity Go fallback remains outside the §4.9 legacy path; `defaultTopology` is declared by every provider with topologies and used by the CLI and the UI; the CRD rules of §4.3 are in place, and `resources: {}` survives a server-side apply; provider-runtime records `status.topology.type` before the first `Sync` and refuses a topology change at admission and at reconcile; provider-runtime refuses `Ephemeral` where a provider doesn't declare it, and a change of `storage.type`; a default preset per provider and topology, named by the Provider's `defaultPreset`, schedules on the reference dev cluster; a provider upgrade never moves a previously synced Instance to `ValidationFailed` and never resizes a volume.
* `everestctl instance create --provider X` (no flags) creates a Ready Instance for every provider that names a default preset, prints what it chose, and otherwise fails naming `--storage-size`.
* A manifest from the CLI or the UI, applied with `kubectl apply` (CSA and `--server-side`), `kubectl replace`, Argo CD (CSA, ServerSideApply, `Replace=true`) and Flux, shows no drift and no conflicts on re-apply (k3d e2e).
* A manifest without the engine's `storage`, or with `Persistent` storage and no `storage.size`, is rejected, naming the path. `storage.type: Ephemeral` is admitted only where the provider declares it, and a change of `storage.type` is refused (envtest and unit tests).
* In the UI, switching off any toggle that stands for a component saves an Instance the CRD accepts, unless a field of that component was set outside the form (§4.7).
* An Instance without a stored size can be edited from the form, pre-filled from `status.components[].storage.size`, and a rejected resize can be undone from the form.
* Deleting a user-set `replicas` from Git is rejected; deleting `resources` is admitted with a warning (e2e).
* Deleting `topology.type` from Git keeps the recorded topology; changing it is refused at admission, and with the webhook down the generation stalls while the recorded topology keeps running; an Instance without a type keeps `status.topology.type` (e2e).
* envtest covers the CRD rules (Update, SSA and merge patch), ratcheting of a stored `storage` without a size, and asserts that the preset CRDs carry no `oldSelf` rule.
* Docs at openeverest.io/docs as in §4.11.

## 6. Alternatives Considered

* **Providers handle missing values in `Sync`** (status quo). Rejected: produces the contradictions in §2, invisible to every reader, and moves running databases on provider upgrade.
* **Server-side capacity defaults sized like v1** (D-2, rounds 1–7). Reversed by D-7: capacity fails "works well for most users"; Kubernetes, v1's API, most operators and most managed services require it or take it from a tier; and the round-7 code review traced its problems to these defaults.
* **A `Storage.Size` pointer** (#4094 as first written). Rejected: needed only for a size default; its nil value panics at 45 provider call sites without a compiler error.
* **A CLI default size instead of a preset.** Held back: the default preset carries the whole v1 `small` shape; a CLI default is the fallback if Developer Preview users drop off at the required-size error (D-7). Never a server default.
* **Keep the live storage size for every Instance whose size is unset** (round 7, P2). Rejected as a general rule: identical specs would give different databases. §4.9 keeps the pre-GA size only for pre-GA Instances, a state no new write can create.
* **CRD structural `default:` markers.** Impossible for shape: one `Instance` CRD for all providers; also applied on read without being persisted, so a change moves every stored object.
* **Typed `ComponentDefaults{Replicas, Storage, Resources}` + RFC 7386 merge (PR #3996).** Rejected: too narrow, `null` deletes defaults, deep merge of `resources` yields requests > limits.
* **Default on every write, Kubernetes-style (removal resets to default).** Rejected for `replicas`: deleting `replicas: 5` from Git must not scale down a database.
* **CRD removal bans on `resources` and `schedulingPolicy`.** Dropped in round 7: removing one costs a restart, not data, and the ban broke server-side apply, `helm upgrade` of chart-shipped presets and the UI section edit.
* **Proxy type as the component key** (`haproxy`, `proxysql`, `router` as separate components). Not chosen: it changes the component model of PXC and PS for one floor; type-specific needs are `Validate` minimums.
* **A label marking the default preset** (`openeverest.io/default-preset: "true"` on a `ClusterInstancePreset`, the committee's round-8 proposal). Replaced by D-8: several presets can claim the default, the schema can't validate it, and its ownership is split between the chart and admins.
* **`spec.topology.type` immutable by CRD rule** (#3996 as merged, never released). Replaced by D-9: whether a running database can change topology depends on the provider, and the PSMDB operator supports one transition. A rule removed after GA would leave providers built on GA's provider-runtime without a guard.
* **A CRD removal ban on `spec.topology.type`** (round 9, 3 of 4). Dropped by the maintainer (D-9): with the pin, a removal resolves to the recorded topology.
* **Default allow in provider-runtime**, with each provider refusing the changes it can't make. Rejected in round 9: refusing by default protects every provider through a provider-runtime bump, with no provider code; relaxing later is compatible, tightening isn't; and no provider needs a change at GA (D-9).
* **Absent `storage` means ephemeral** (Valkey, rounds 8 to 10). Replaced by D-10: an omission would choose the mode that loses data, and on Valkey it can't be undone. A required choice can be relaxed after GA; absent-means-ephemeral can never be tightened, as Kubernetes' implied EmptyDir shows (deprecated in 2014, still there).
* **`storage: {}` or `size: 0` meaning ephemeral.** Rejected: no system in the round-10 research uses an empty object for it; kube-api-linter advises against giving empty and absent different meanings; zero as "off" exists only in RabbitMQ, which later added an explicit field.
* **A provider parameter for Valkey** (`persistence: Disabled`, round 10). Rejected in round 11: every provider would spell it differently, with no common UI control, CLI flag or admin policy, and a core field added after GA is dropped by providers on GA's provider-runtime, so Valkey would end with two spellings.
* **An `emptyDir: {}` member, or one-of members without a discriminator** (Pod volumes, Tekton). Rejected: KEP-1027 asks new unions for a discriminator, `{}` would mean something different from absent, and it moves `storage.size`.
* **`size` under a `persistent` sub-object** (KEP-1027's full form, Gateway API). Not now: it breaks stored alpha Instances and every client before GA, and makes the common case wordier. Flat to nested is a lossless mapping, so it can move in v1beta1 with a conversion if the flat layout grows awkward.
* **Embedding `PersistentVolumeClaimSpec` and `EmptyDirVolumeSource`** (Prometheus Operator). Rejected: providers translate into operators that take a size and a class, so the embedded types would expose fields (`accessModes`, `selector`, `dataSource`, `volumeMode`) that nearly every provider must refuse, forever.
* **A CRD rule freezing `storage.type`.** Rejected by the maintainer (D-10): whether an engine can switch depends on the provider. With the opt-in by value, a provider on GA's provider-runtime that doesn't declare `Ephemeral` can never see a change, so a provider-runtime guard is enough.
* **Provider-served defaulting webhook.** Rejected: 18 chart changes, provider pods are not HA, release train per fix.
* **The persisted-defaults machinery** (§4.4). Superseded by D-7.

## 7. Decisions and Open Questions

**Maintainer decisions (taken 2026-12-23)**
* **D-1 — accepted.** The core `instance-removals` validating webhook uses `failurePolicy: Fail`, called only for updates that remove a component or change a parameters payload. Its scope is re-decided in the 2.1 revision (§4.12). #3362's rule, that a provider outage never blocks an Instance write, is unchanged.
* **D-2 — reversed by D-7.** Providers could declare capacity defaults, sized as in v1.
* **D-3 — deferred to phase 2 (#4084), unchanged.** Admin overrides of provider defaults. With D-7 their scope narrows to shape defaults and to which preset is the default (for now set through the provider chart's values, D-8); for capacity, admins can ship their own presets or use LimitRange or Kyverno (§4.8).
* **D-4 — deferred to phase 2.** `spec.version` persistence with a spec 009 amendment (§4.10).

**Round 7 decisions (2026-12-24)**, after code review of the before-GA PRs:
* **D-5 — accepted; its capacity items are superseded by D-7.** Still in force: no removal ban on `resources` or `schedulingPolicy`, both atomic; the bans on `replicas`, `storage` and `components[*].type`; `storageClass` immutable; the type-change exemption; no rules on presets; neutral messages; the memory-limit and `requests <= limits` rules; the ProxySQL memory floor; resize handling; volumes deleted with the Instance; components unsafe to omit; the reconcile-time ratchet; the freeze start and escape hatch; the reference dev cluster; the #3362 quote corrected.
* **D-6 — Valkey `maxmemory` (2026-12-24).** Applies only when the user sets a memory limit, since none is defaulted (D-7). Then, if the user sets no `maxmemory`, the Valkey provider's `Sync` sets it to 75% of the limit and leaves `maxmemory-policy` at `noeviction`; with no memory limit it sets nothing. This is engine tuning derived from `resources` (like PXC's my.cnf), and the 75% ratio is a documented constant covered by the freeze. Reason: without it, a growing dataset or a fork during BGSAVE passes the limit and is OOM-killed; 25% headroom matches ElastiCache's default reserved memory; the operator applies it live, without a restart.
* **Implementation note (2026-12-24).** `requests <= limits` cannot be a CRD rule: the CEL cost estimator rejects it on the unbounded `ResourceRequirements` maps. Each provider's `Validate` enforces it instead.

**Round 8 (2026-12-24)**
* **D-7 — capacity is not server-defaulted; reverses D-2.** The server defaults a value only if it "works well for most users". Capacity chosen for the user's workload fails that test and is never server-defaulted; shape and workload-independent internal sizes pass it. The classification is §4.1; zero-config comes from default presets (§4.7); the 2.1 machinery shrinks (§4.12). All four committee members reversed their own round-1 positions. Research behind it:
  * *Managed DBaaS:* compute size is almost always required and picked from a named tier; storage is required, derived from the tier or grown with usage, and a fixed server default is rare. Engine version is the field most often defaulted, and existing instances are not moved when that default changes.
  * *Kubernetes operators:* storage size is required almost everywhere (CNPG, Crunchy, Zalando, StackGres, the four Percona operators, MariaDB, Strimzi, Vitess); absent CPU and memory usually mean none; HA is opt-in or enforced by a safety check. CNPG and MariaDB persist a version default at creation; Percona's `crVersion` gates default changes to new clusters.
  * *Cloud-native guidance:* Kubernetes never invents capacity (a PVC requires a size, unset container resources are unbounded, admins default through LimitRange) but does default shape (`replicas: 1`), statically and persisted; a default is a compatibility promise. CRD validation ratcheting forgives a newly required key only while the node that holds it is unchanged, which is why `size` is required inside `Storage` and the engine's `storage` is required in `Validate`.
  * Also v1's own API (size required, resources "not imposed" when unset) and the round-7 findings, which all traced back to D-2.

  The maintainer also decided that absent Valkey storage means ephemeral, the operator's native mode (replaced by D-10). Marking the default preset with the label `openeverest.io/default-preset: "true"` on a `ClusterInstancePreset` was the committee's proposal (consensus E4), not a separate maintainer decision; D-8 replaces it.

  What would change the decision: Developer Preview users dropping off at the required-size error (then a CLI default, never a server one); eviction incidents from engines without limits (then the engine's memory limit becomes required); a real need for admin defaults on `kubectl` that LimitRange or Kyverno can't meet (then a mutator).

**Maintainer decisions (2026-12-26)**
* **D-8 — the default preset is named by a field on the Provider, not marked with a label.** `ProviderSpec.topologies.<name>.defaultPreset` names it (§4.2), and the provider chart writes it from the preset that sets `default: true`. Reasons:
  * The label copied Kubernetes' `is-default-class` annotation pattern (StorageClass, IngressClass), which lets several objects claim the default. Kubernetes resolves that two different ways: StorageClass uses the newest, IngressClass blocks new Ingresses without a class. A field names one preset, so there is no clash to resolve.
  * Metadata isn't validated by the schema: CRD validation rules can't read labels.
  * Ownership was split between the chart, which labelled its presets, and admins, who labelled their own. The chart now owns the field, and admins change it through the chart's values.
  * Kubernetes' API change guide no longer recommends annotations for new behaviour, and prefers a field.
  * A label key that clients rely on is public API anyway, so "no new CRD field before GA" saved nothing.
  * It is consistent with `defaultTopology`: the Provider names its defaults.
* **D-9 — provider-runtime guards the topology and pins it in status; no CRD rule.** It replaces the rule from #3996 that made `spec.topology.type` immutable, which was never released. provider-runtime records the topology an Instance runs in `status.topology.type` before the first `Sync`, resolves the type from spec, then status, then `defaultTopology`, and refuses a change away from the recorded topology at admission and at reconcile (§4.3). Implemented in openeverest/openeverest#4117 (fixes #4116). Reasons:
  * The maintainer challenged the rule's reasons. A silent topology change when the type is removed (#3546) is the provider's job to prevent, and "defaults can change" is already solved by pinning in status, as `status.version` does for the version.
  * The PSMDB operator converts a running replica set to a sharded cluster (one way; back only with a single replica set). A core-wide ban forbids a transition a provider could support. v1 refused both directions (`errShardingEnablingNotSupported`, `errDisableShardingNotSupported`), so GA loses nothing.
  * **Before GA, because of version skew.** The CRD ships with core's chart and provider-runtime inside each provider, so dropping a CRD rule after GA would expose providers still built on GA's provider-runtime, which has no guard. Every provider's first v2.0.0 release carries the guard from the start.
  * **Committee round 9:** 4 of 4 agreed with changes, and 3 of 4 voted to keep a CRD rule that bans removing a set type. The maintainer dropped it:
    * With the pin, a removal resolves to the recorded topology, as for `spec.version`, so it changes nothing on a running Instance.
    * The reconcile guard covers the fail-open webhook.
    * A CRD transition rule never runs on create, so it doesn't help a restore.
    * Version skew with providers built on an alpha-era provider-runtime, which has no guard, affects a type change as much as a removal. It is a matter for the minimum of the contract window, not for a CRD rule.

  **Default refuse, no opt-in at GA.** Adding the opt-in later is compatible. The planned opt-in is `spec.topologies.<from>.transitions: [<to>]` on the Provider, readable by the UI and the CLI, plus conditions in the provider's own `Validate` (§4.12); PSMDB replica set to sharded is the first candidate, and one-way transitions are the norm. Until then PSMDB keeps today's behaviour, with no code.

  **Accepted gap.** Create drops `status`, so a restore or a re-create without a type takes the current `defaultTopology`. That is safe under the freeze of shape defaults (§4.13, openeverest/openeverest#4090), and persisting the type at create in 2.1 closes it. The docs advise committing `topology.type`.
* **D-10 — `storage.type: Persistent | Ephemeral`; absent `storage` never means ephemeral.** It replaces absent-means-ephemeral for Valkey (§4.1, §4.3). In committee round 10, 3 of 4 held that leaving `storage` out must not choose ephemeral for an engine, and split on where the choice lives; in round 11 all four agreed, with changes, on a core discriminator. The maintainer then decided the rest: a change of type is refused by provider-runtime, with no CRD rule, and providers opt into transitions after GA (#4140); `size` stays flat and is refused with `Ephemeral` for now; the value is named `Ephemeral`. Implemented in openeverest/openeverest#4094 (API, the opt-in, the admission guard and the positive-size check), #4117 (the type recorded in status for the reconcile check) and openeverest/provider-valkey#68. Reasons:
  * **An omission is permanent and silent.** valkey-operator can't add persistence later, and the loss shows only when pods are replaced. A required choice can be relaxed after GA; absent-means-ephemeral can't be tightened. Presets and forms protect only UI and CLI users, not GitOps.
  * **Ephemeral is a platform feature, not a Valkey one.** Strimzi, Altinity ClickHouse and OpenSearch, which have providers, support it, as do Dragonfly, RabbitMQ and KubeBlocks. One core field gives one UI control, CLI flag and admin policy (one ValidatingAdmissionPolicy can forbid `Ephemeral` in production namespaces). A core field added after GA is dropped by providers on GA's provider-runtime.
  * **The shape follows Kubernetes.** Its storage docs split Persistent Volumes from Ephemeral Volumes, which cover emptyDir and generic ephemeral volumes, so `Ephemeral` fits whatever backs it. The API conventions want defaults "explicitly represented", which the stored `Persistent` default is; KEP-1027 asks new unions for a discriminator; `Service.type` (flattened fields) and `Deployment.strategy` (a sub-object per value, `Recreate` with none) are the precedents.
  * **Research behind it:** Kubernetes' API conventions and change guide, KEP-1027, core volumes, PVCs and StatefulSets, kube-api-linter; non-database CNCF projects (Prometheus Operator, Tekton, Argo Workflows, KubeVirt, NATS, Tempo, Grafana, Loki, Knative, Strimzi), which split between absent-means-ephemeral, an explicit one-of and an explicit discriminator; and database operators, charts and managed services, where omitting the field means ephemeral, a default-size volume or an error about equally often, and none uses an empty object for ephemeral. Managed services treat durability as an engine mode, often switchable live; operators rarely switch in place.

  **What it costs.** A stored `storage: {}` reads back as a size-less `Persistent`, so the removal rule and the type guard exempt it. Valkey's form must offer the choice before GA, since leaving `storage` out is now refused.

* **D-11 — an adopted MongoDB cluster's selector-less affinity term starts to apply; accepted and reported (taken 2026-12-30).** PSMDB 0.8.0 gives every pod (anti-)affinity term without a label selector the component's pod labels. v1's default PodSchedulingPolicy for MongoDB (`everest-default-mongodb`) has exactly such a term, a preferred anti-affinity on `kubernetes.io/hostname`, which matches no pods in v1 and so has no effect. Adopted with 0.8.0, it spreads each component's pods across nodes, which is what v1's default was written to do. The Instance can't ask for no selector (`labelSelector: {}` matches every pod), so the converter keeps the term and reports the change on the component's affinity in `plan` and `assess`.
  * **Why not change the provider.** Passing user and adopted terms through without a selector would keep a rule that has no effect, for adopted clusters only. A preferred term never evicts or blocks a pod, and the change rides on the restart adoption already causes, because the provider relabels every pod. PXC 0.7.0 passes such terms through unchanged, so v1's PXC default policy converts as it is.

**Open questions**
* **Group replication 3Gi.** The 1 GiB XCom cache is not set by the operator; load-test the default preset's value, or set a smaller cache in the base configuration.
* **2.1 scope** (§4.12): whether shape defaults are persisted at create, and whether `spec.defaultsRevision` replaces per-field persistence.

**Lab checks**
* That CEL `has()` rules ratchet like `required` (KEP-4008) on stored objects, and the cost of the `> 0` rule on an int-or-string quantity.
* Argo CD (CSA, ServerSideApply, ServerSideDiff, `Replace=true`, self-heal) and Flux: no drift, no conflicts; whether either surfaces admission warnings.

## 8. References

* v1 sizing: `openeverest@v1.x` `ui/apps/everest/src/components/cluster-form/resources/constants.ts`, `pages/database-form/database-form.utils.ts`; everest-operator `providers/{pxc,psmdb,pg}/applier.go`, `api/everest/v1alpha1/databasecluster_types.go`
* Kubernetes API conventions, Defaulting: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api-conventions.md
* Kubernetes API changes, alpha fields instead of annotations: https://github.com/kubernetes/community/blob/master/contributors/devel/sig-architecture/api_changes.md
* Default StorageClass: https://kubernetes.io/docs/concepts/storage/storage-classes/#default-storageclass; default IngressClass: https://kubernetes.io/docs/concepts/services-networking/ingress/#default-ingress-class
* CRD validation ratcheting, KEP-4008: https://github.com/kubernetes/enhancements/blob/master/keps/sig-api-machinery/4008-crd-ratcheting/README.md
* Server-Side Apply: https://kubernetes.io/docs/reference/using-api/server-side-apply/
* CRD defaulting: https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/#defaulting
* Argo CD diff strategies: https://argo-cd.readthedocs.io/en/stable/user-guide/diff-strategies/
* CloudNativePG: defaulting webhook on create/update plus reconciler fallback (`internal/webhook/v1/cluster_webhook.go`, `internal/controller/cluster_controller.go`)
* Kubernetes admission webhook good practices: https://kubernetes.io/docs/concepts/cluster-administration/admission-webhooks-good-practices/
* Percona Operator for MongoDB, turning a replica set into a sharded cluster: https://docs.percona.com/percona-operator-for-mongodb/sharding.html
