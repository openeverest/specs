# Multi-Cluster RBAC

*   **Status:** Draft
*   **Authors:** @recharte
*   **Created:** 2026-05-07
*   **Last Updated:** 2026-12-18 (a review answer holds for the revision it carries, so clients compare revisions instead of ordering requests; `NotImplemented` is asked again when the revision changes and `InvalidRequest` never; a plugin backend's 403 starts no revalidation, §4.10)
*   **Related Issues:** [openeverest#3009](https://github.com/openeverest/openeverest/issues/3009), [openeverest#3104](https://github.com/openeverest/openeverest/pull/3104), [openeverest#3718](https://github.com/openeverest/openeverest/issues/3718), [openeverest#3819](https://github.com/openeverest/openeverest/issues/3819), [openeverest#3945](https://github.com/openeverest/openeverest/issues/3945)

---

## 1. Summary

OpenEverest v2 is multi-cluster (`/clusters/{cluster}/...`). This spec makes the Casbin RBAC system cluster-aware by embedding the cluster name in the hierarchical object of the 4-tuple model (`sub, res, act, obj`): objects evolve from `namespace/name` to `cluster/namespace/name`. It is the normative definition of v2 authorization: vocabulary, object arity and validation, enforcement semantics, failure modes, threat model, and the GA audit minimum.

## 2. Motivation

v1 objects have no cluster dimension — a second managed cluster would be implicitly open to every user. The v2 enforcement code predates this spec; its known gaps:

- Restores and the `/events` SSE stream enforce nothing.
- The plugin proxy's GET route is unauthenticated and forwards the caller's `Authorization` header to plugin backends, including arbitrary `externalUrl` hosts. ([#3104](https://github.com/openeverest/openeverest/pull/3104) fixed plugin *discovery*: list/context ride the generated chain with `plugins:read` post-filtering on `cluster/name` objects and a namespace-filtered context; the proxy still enforces the PoC `plugin/<name>` resource-string encoding from [#3009](https://github.com/openeverest/openeverest/issues/3009).)
- `namespaces` is enforced at the wrong arity (namespace lists come back empty under RBAC); `instance-presets` works only via a legacy fallback.
- v1's derived write-side checks were not ported, and v1's separate credentials permission was collapsed into `instances:read`.

### Current Architecture

1. **Casbin model** (`data/rbac/model.conf`) — 4-tuple; `globMatch` on res/act/obj; `g(sub, role)`. Kept, except the effect-expression fix (§4.6).
2. **Policy storage** — ConfigMap `everest-rbac` (`policy.csv`), hot-reloaded. A **pre-GA transitional** format; the GA store is an open decision (§4.11, §7.1).
3. **Handler chain** — Rate Limiting → JWT → **RBAC** → Validation → Kubernetes; enforced for the subject and each OIDC group. RBAC deliberately precedes validation: the validation handler dials request-supplied endpoints with request-supplied credentials.
4. **LIST post-filtering** of items failing `enforce()`.

## 3. Goals & Non-Goals

**Goals:** cluster-aware objects with the model's definitions unchanged; clusters gated as a resource; the complete normative vocabulary and object formats — every endpoint, including restores and `/events`; fail-closed validation and failure modes; v1's credential granularity and derived write checks preserved; threat model; the v1→v2 migration path; a GA audit minimum for privileged events (§4.12).

**Non-Goals:** v1 endpoint compatibility (removed); deny rules (allow-only, §4.6); policy sync to managed clusters; Kubernetes-native RBAC on managed clusters; per-cluster OIDC; full per-decision audit logging (deferred — §4.12 is the GA minimum).

## 4. Design

### 4.1 Object Format and Glob Semantics

The object is a `/`-separated path whose segment count (arity) is fixed by the resource's scope. Casbin's `globMatch` delegates to `doublestar.Match` (**not** Go's `path.Match`), which shares the one property this scheme depends on:

> **A single `*` matches within one path segment and never crosses `/`.**

doublestar's extra forms (`**`, `?`, `[…]`, `{…}`) are rejected in every term position (§4.6) — `**` has no arity and would defeat arity validation and §4.2's reserved-name exclusion. A characterisation test in `pkg/rbac` pins the dialect, so a Casbin upgrade that changes matching fails CI instead of silently rewidening every policy.

| Pattern | Matches | Does NOT match |
|---------|---------|----------------|
| `*` | `prod` | `prod/db`, `prod/ns/db` |
| `*/*` | `prod/db` | `prod`, `prod/ns/db` |
| `*/*/*` | `prod/ns/db` | `prod`, `prod/db` |
| `prod/*/*` | everything on the prod cluster | any 1- or 2-segment object |
| `*/dev/*` | the dev namespace on any cluster | — |

A policy whose object arity does not match its resource's scope **silently never matches** — it grants nothing. Validation therefore rejects arity mismatches (§4.6), and "access to everything" takes one line per tier (§4.9).

Cluster, namespace, and resource names are DNS-1123 Kubernetes names, so they cannot inject separators or patterns into objects — a requirement, not a convention: the OpenAPI declares DNS-1123 `pattern`s on the `cluster`/`namespace`/`name` path parameters, and object construction rejects empty segments (doublestar's `*` matches the empty string, the one non-fail-closed direction).

### 4.2 Resource Scopes

Every v2 resource has exactly one scope. The categorization is exhaustive and machine-enforced: resource-name generation and admin-policy generation MUST fail on an uncategorized resource instead of falling back to a default (§4.7).

| Scope | Object format | Wildcard | Resources |
|-------|--------------|----------|-----------|
| Global | `name` | `*` | `clusters`, `platform-events` |
| Cluster-scoped | `cluster/name` | `*/*` | `namespaces`, `providers`, `backup-classes`, `instance-presets`, `plugins`‡ |
| Cluster+namespace | `cluster/namespace/name` | `*/*/*` | `instances`, `backups`†, `restores`†, `backup-storages`, `monitoring-configs`, `config-maps`, `secrets` |

† `backups` and `restores` use the **owning instance's name** as the last segment, not their own (§4.5).

‡ Cluster-scoped as of [#3104](https://github.com/openeverest/openeverest/pull/3104): plugins are advertised and enabled per managed cluster, so the leading segment has a real referent even though `Plugin` CRs live on the management cluster. The proxy must converge on the same `cluster/name` objects (§4.3).

**The slash convention.** A `/` in a *resource name* means “excluded from resource wildcards”: glob matching applies to the resource term too, so `res: *` never matches a slashed name — only the exact name or `<prefix>/*` does. The convention is normative **now**, ahead of any resource using it: any future resource that gates the security boundary itself (policy-management endpoints, for instance) MUST take a slashed name — an unslashed one would silently widen every existing wildcard policy on the upgrade that introduces it. Never add a slashed name cosmetically. The concrete management resource names are deliberately **not reserved yet**; they are settled together with the policy-store decision (§4.11, §7.1). Adding *any* resource to a tier widens wildcard policies on upgrade, and **re-tiering** one is a breaking policy change ([#3104](https://github.com/openeverest/openeverest/pull/3104) moved `plugins`) — both need release-note treatment.

Endpoints outside the resource model:

| Endpoint | Treatment |
|----------|-----------|
| `/events` (SSE) | Per-event filtering (§4.5) — currently unenforced; must be fixed |
| `/clusters/{cluster}/plugins/{name}/<declared asset>` | `GET`/`HEAD` only, for exactly the URLs the plugin list advertises: the frontend bundle (`spec.frontend.bundlePath`) and the icons the plugin declares. May stay unauthenticated (contents are public by declaration, and `import()`/`<img>` cannot send a bearer token); the query string is dropped. Any other path falls through to the row below, so an unauthenticated caller gets 401 and learns nothing about which plugins exist |
| `/clusters/{cluster}/plugins/{name}/*` | Reverse proxy to the plugin backend: JWT + `plugins:use` on `cluster/name`, **every method, GET included**; inbound `Authorization`, `Cookie` and `X-Everest-User` stripped; the backend gets a delegated user token in `X-Everest-User` (spec 003 §10.2) and, for an `externalUrl` backend, the plugin's own credential in `Authorization` (§4.8). Backend `Set-Cookie` is dropped from responses. *GET is currently unauthenticated with the caller's JWT forwarded — a live vulnerability this spec removes* |
| `/clusters/{cluster}/plugin-context` | Authenticated via the generated chain ([#3104](https://github.com/openeverest/openeverest/pull/3104)); namespaces filtered by `namespaces:read`. Advisory metadata only, never an authorization input (§4.8) |
| `/whoami`, `/self-access-reviews` | Authenticated self-service, no resource grant required (§4.10); delegated plugin tokens cannot read the user's identity details |
| `/permissions` (during migration), `/cluster-info`, `/resources`, `/version` | RBAC skip list — authenticated, self-describing or non-sensitive |
| `/auth/token`, `/auth/revoke`, `/settings` | Unauthenticated by design (login bootstrap); `/settings` exposes only what the login page needs |

### 4.3 Actions

| Action | Meaning |
|--------|---------|
| `read` | GET and LIST; also gates preset `resolve`¹ and `platform-events` |
| `read-events` | Read lifecycle events about a resource; not implied by `read` |
| `create` | POST |
| `update` | PUT / PATCH |
| `delete` | DELETE |
| `create-from-preset` | Create an instance **only as an exact materialization of an `InstancePreset`** (`instances` only)² |
| `read-connection` | GET `/instances/{i}/connection` — returns credentials. **Not implied by `read`**; implied by `*` |
| `use` | Plugin backend invocation through the proxy (`plugins` only)³ |
| `*` | All of the above |

¹ `POST .../instance-presets/{name}/resolve` is a computation, not a mutation: it requires `instance-presets:read` plus `namespaces:read` on the target namespace.

² The governance counterpart to `create`: platform teams publish vetted presets; preset-only users materialize them without the power to craft arbitrary instances. Creating an instance referencing a preset (`openeverest.io/instance-preset` annotation) requires `instance-presets:read`, then `instances:create` (customization allowed) or `create-from-preset` (exact materialization only). `create` is strictly stronger; `*` implies both. Preset *visibility* doubles as *deployability* — scope with name globs (`names: ["small-*"]`). The exact match covers `spec` plus an explicit **allowlist** of metadata keys — any other label or annotation fails the preset-only path (a denylist would miss behavior-bearing metadata). A mismatch 403 names the offending field paths, distinguishably from a missing-permission 403.

³ Every proxied request — every method, GET included — requires `plugins:use` on the plugin's `cluster/name`; `read` gates catalog visibility only ([#3104](https://github.com/openeverest/openeverest/pull/3104)); neither implies the other. **`plugins:use` is a reachability gate, not a data-access boundary**: the proxy forwards opaque plugin-defined paths, so the plugin's own calls back through the Everest API are the data boundary — bounded by the delegated token's intersection of the user's policy and `spec.access.delegated.permissions` (spec 003 §10.2) — and installing a plugin that holds its own credentials is a privileged act (§4.8). Delegated and workload plugin tokens are rejected on the proxy. Docs must state this limitation where data-access plugins are evaluated; per-namespace scoping is post-GA (§7.4). The PoC `plugin/<name>` resource-string encoding — still live in the proxy — is removed; validation (§4.6) rejects it.

**Action terms are exact names or the literal `*` — no globs.** Prefix globs are traps: `read*` silently grants `read-connection`, and `create*` picks up every future `create-…` action on upgrade. Validation (§4.6) rejects anything else; docs show `read` (exact) as the read-only idiom.

`read-connection` restores v1's separate `database-cluster-credentials` permission: seeing an instance must not imply seeing its password. It is an action, not a resource, because both resource encodings are dominated: an unslashed resource is swept up by the ubiquitous `*, read, …` wildcard (v1 genuinely leaked credentials this way), while a slashed name drops out of `res: *`, so every hand-written full-control role would silently *lack* credential access. As an action it composes correctly: `read` never grants it, `act: *` always does.

### 4.4 v1 → v2 Resource Mapping & Migration

| v1 resource | v1 object | v2 resource | v2 object |
|---|---|---|---|
| `database-clusters` | `ns/name` | `instances` | `cluster/ns/name` |
| `database-cluster-backups` | `ns/db-cluster` | `backups` | `cluster/ns/instance` |
| `database-cluster-restores` | `ns/db-cluster` | `restores` | `cluster/ns/instance` |
| `database-cluster-credentials` | `ns/db-cluster` | `instances` with `read-connection` | `cluster/ns/name` |
| `database-engines` | `ns/name` | `providers` | `cluster/name` |
| `monitoring-instances` | `ns/name` | `monitoring-configs` | `cluster/ns/name` |
| `backup-storages` | `ns/name` | `backup-storages` | `cluster/ns/name` |
| `namespaces` | `name` | `namespaces` | `cluster/name` |
| `pod-scheduling-policies`, `load-balancer-configs`, `data-importers`, `data-import-jobs`, `enginefeatures/*` | — | *removed — no v2 endpoints; delete the constants* | — |
| *(new)* | — | `clusters`, `backup-classes`, `instance-presets`, `config-maps`, `secrets`, `plugins` | per §4.2 |

**Migration is a documented manual rewrite.** An automated v1→v2 translator is **out of scope**: v2 is a new deployment (no in-place upgrades), v1 policies are small hand-authored files, and the semantic deltas below mean any generated output would need full human review anyway — revisit only if real migration demand appears. Two safety nets ship instead: the mapping above is a **machine-readable table in `pkg/rbac`** consumed by `everestctl settings rbac validate`, so a v1 resource name produces a targeted error naming its v2 successor and object arity (and a removed resource says so); and the upgrade docs carry this table plus the deltas below, prominently.

**Semantic deltas — a faithful transcription is *wider* than v1 enforced.** Docs must state these where the rewrite is described, since no tool prints them: v1 fanned instance *reads* out to referenced storages/monitoring configs, v2 does not (§4.5); credentials become an action (`instances:read-connection`); the cluster segment is new information the author must supply (never default it to `*`); dropped resources lose their grants.

### 4.5 Enforcement Semantics

*   **Enforce before fetch — on read paths.** Checks run before any backend lookup: uniform 403 whether or not the resource exists — no existence oracle. Two bounded exceptions: the flat `/backups/{name}` and `/restores/{name}` routes are **fetch-then-enforce** (keying by owning instance requires reading the object; the pre-fetch uses the server's identity, is never returned or leaked into the error body, and "not found" = "denied" = 403; the nested `/instances/{i}/backups` routes are canonical), and CREATE's `409 AlreadyExists` is an accepted name-collision side-channel.
*   **LIST post-filtering.** Unauthorized items are silently omitted (no 403). Filtered counts are never returned — a count is a cardinality oracle. An enforce error omits the item (deny-and-continue); single-object paths return 500 (§4.6).
*   **Writes fail loud.** A refused CREATE/UPDATE/DELETE returns a structured 403. Each cause gives a `reason` and, where applicable, the `field` and `required` grants. A cause must not disclose a fetched object the caller cannot see.
*   **`/events` (SSE).** Every event is filtered before delivery — a subscription is not a bypass. Lifecycle events require `read-events` on the related resource and object; `user.*` events (including login failures) require `platform-events:read` on `*`. The envelope gains a `cluster` field; each `events.Type` maps to exactly one `(resource, object)` pair or an explicit non-resource gate, in a table in `pkg/events` with a CI completeness check; backup/restore events carry the owning instance. An unmapped `Type` is **not delivered**. Autonomous plugin principals have the additional ceiling and explicit platform-event grant requirement in [spec 003 §10.4](003-generic-plugins.md#104-daemon-mode).
*   **Backups and restores are keyed by their owning instance** (`cluster/ns/instance`): backup names are typically generated (`generateName`), one grant covers an instance's history, and it matches v1 and the nested routes.
*   **The cluster gate is explicit.** `clusters:read` gates only cluster visibility. Nested checks are self-sufficient — `instances:read` on `prod/dev/*` works without `clusters:read` on `prod` — but UI navigation effectively requires it, so roles should include it (`validate` warns when it's missing, §4.6).
*   **Derived checks run on writes only.** Writing a resource that references others requires read on the referenced resources. The general rule: **every field in `InstanceSpec` that names another resource requires `read` on it**, whether a `*Ref` or a plain name such as `components.*.storage.storageClass`. **An unset field names nothing and needs no check**, even when a default fills it later: a component without a storage class gets the cluster's default from Kubernetes when each volume is created, so nothing in the request names a class to authorize. Current enumeration:

    | Operation | Additional checks |
    |---|---|
    | Create instance | `providers:read` on the provider; `storage-classes:read` on each component's storage class, when set; `backup-storages:read` on each storage; `secrets:read` on `userSecretRef`; `backups:create` (obj = instance) when schedules are declared; `restores:create` + `backups:read` (obj = source instance) when `dataSource` is set |
    | Update instance | Same checks, **delta-only** — only references added or changed by the request (else losing one grant permanently locks the instance). The update path has no derived checks today and must gain them. **PATCH**: compute the post-merge object (dry-run or in-process merge) before checking; if infeasible, reject PATCH for objects with cross-references |
    | Create from preset | `instance-presets:read`, then `instances:create` or `create-from-preset` (§4.3). The waiver covers **only references pinned by the resolved preset** (the preset author's authority — the Service Catalog launch-role pattern); requester-supplied references (e.g. `userSecretRef`) are never waived |
    | Create backup | `backups:create` (obj = instance) + `backup-storages:read` on the target storage + `backup-classes:read` on the referenced class (a class selects an execution identity — §4.8) |
    | Create restore | `restores:create` (obj = target instance) + `backups:read` (obj = source backup's instance) |

    Derived checks authorize the *submitted* object atomically (the Kubernetes `escalate`/`bind` shape) — no TOCTOU. Reads deliberately do **not** fan out to referenced resources: v1 did, making resources invisibly vanish from lists; a reference leaks only a name.
*   **Credentials.** `instances:read` never returns connection secrets; the connection endpoint requires `read-connection` (§4.3). The `secrets` resource gates Secret **metadata** only — the API strips `data`/`stringData` on every path; the only credential-disclosing endpoint is `/instances/{i}/connection`. (Over-restricting `secrets:read` breaks instance creation: it is also the `userSecretRef` derived check.)

### 4.6 Policy Validation & Failure Modes

**The model is allow-only, permanently.** The policy definition has no `eft` column — deny cannot be expressed — and the effect expression drops its inert deny clause: `e = some(where (p.eft == allow))`. Semantically identical, operationally significant: the two-clause form selects Casbin's `AllowAndDenyEffect`, which suppresses first-match short-circuit and forces a full policy scan on **every** `Enforce()`; the single-clause form returns at the first match. (`matchedBy[]` provenance in §4.10 is therefore computed from the resolved permission set, not the enforcer's explain path.) Request/policy/role definitions and the matcher are unchanged. Allow-only keeps “prove X cannot do Y” a *local* question — the absence of a matching allow — where deny makes it whole-policy reasoning (Kubernetes RBAC is additive-only for the same reason). If deny ever becomes necessary, it is a new policy-format major version, not an `eft` column.

**Validation** runs in `everestctl settings rbac validate` and on every ConfigMap (re)load. A policy is rejected when:

*   a `p` line does not have exactly 4 values, or a `g` line exactly 2;
*   a term uses an illegal pattern form. **Legal forms:** the only wildcard is a single `*` — `**`, `?`, `[…]`, `{…}`, `\` are rejected in every position. A resource term is a known v2 name or the literal `*` (slashed names, when introduced per §4.2, are matchable only exactly or as `<prefix>/*`); an action term is a bare action name or `*` (§4.3); an object term has exactly the tier's segment count, each segment a DNS-1123 name or `*`;
*   the object arity does not match the resource's scope — the silent-never-matches trap;
*   a term contains characters outside its position's set. The current pattern `^[/*-_:a-zA-Z0-9]+$` hides a `*-_` character-class *range* admitting `;` `<` `=` `>` `?` `@` `[` `\` `]` `^` — an **availability defect, not hygiene**: `[` passes validation, doublestar returns `ErrBadPattern`, and the enforce error aborts list handlers — one accepted line turns every request into a 500. Fix: per-position sets (subjects add `.`/`@`; other terms are lowercase alphanumerics plus `-`, `/`, `:`, `*`). Property-tested invariant: **no policy that passes validation can cause `Enforce` to return an error**.

An unbound role is a **no-op, not an error** (Kubernetes allows a `ClusterRole` without bindings, and GitOps-applied policy arrives in arbitrary order). The current `checkRoles`, which rejects the whole policy for one unbound role, is deleted.

`validate` additionally **warns** (not errors) on: grants without matching `clusters:read` (the empty-UI trap, §4.5); grants on a namespaced resource whose namespace no `namespaces:read` grant of the same subject covers, since the UI offers only readable namespaces (§4.9, §4.10); `backup-classes` write grants, including via `*` (the §4.8 escalation).

**`defaultRole` replaces the `enabled` flag.** `enabled: "false"` actually means *every identity that can authenticate is a full Everest admin* — most dangerous under SSO — and `IsEnabled` returns true only for the literal `"true"`, so a typo lands in everyone-is-admin: fail-open. Replaced by one key:

| `defaultRole` | Behavior |
|---|---|
| `role:admin` | Exactly the old `enabled: "false"` — but the config now says what it does |
| `role:viewer` | SSO onboarding: every authenticated user reads. **Single-tenant convenience only** — where the authenticating population spans tenants, use `""` and scoped group bindings |
| `""` (or unset) | Deny by default — the old `enabled: "true"` |

The migration is mechanical (`false` → `role:admin`, `true`/absent → `""`). The enforcer is always on; `UserPermissions.Enabled` and the UI's “RBAC disabled” branch are removed. **The chart ships `defaultRole: ""`** with a specified bootstrap: a binding rendered into the active policy store from `server.rbac.bootstrapAdmins` (default: the local `admin` account; SSO-first installs name an IdP group) binds the built-in admin role, so a fresh install is administrable through the product. A Day-1 recipe ships in §4.9, post-install NOTES name the next command, and zero resolvable bindings are surfaced loudly (Kubernetes Event + `/cluster-info` degraded flag). `defaultRole` maps 1:1 to a binding on the synthetic subject `everest:authenticated`; the `everest:` prefix is rejected from token claims at parse time (§4.8). Permissive/audit mode is deliberately **not** shipped at GA — it would reintroduce the `enabled: false` fail-open as a supported flag, for a population (in-place upgrades) that does not exist; the §4.12 denial counter is the data that would justify it later.

**Failure modes are fail-closed:**

| Condition | Behavior |
|---|---|
| Reload yields invalid policy | Keep last-known-good and log. Never fail open, never wipe. |
| ConfigMap missing/unreadable at startup | Built-in admin policy only; all other subjects denied. |
| `defaultRole` missing or empty | Deny by default — misconfiguration can only narrow access. |
| Enforce errors on one item | LIST: item omitted. Single-object: 500. Prevented at source by the no-enforce-errors invariant. |
| Zero resolvable admin bindings | Kubernetes Event + `/cluster-info` degraded flag. |

These semantics apply to the ConfigMap artifact. A store with per-object granularity (the CR candidate, §4.11) narrows “invalid policy” to a per-object condition — rejected at admission or excluded via status — never poisoning the whole enforcer. The fail-closed principle is store-independent; only the granularity varies.

### 4.7 Admin Policy Generation

`loadAdminPolicy()` grants the built-in admin role `*` on every resource, at the wildcard arity of its scope. Requirements:

*   Generation MUST fail on an uncategorized resource instead of falling back to a default (`instance-presets` relies on such a fallback today; `plugins` was missing from `AllResources` entirely — admin lockout — until [#3104](https://github.com/openeverest/openeverest/pull/3104) added it, cluster-scoped).
*   `AllResources` is generated from the OpenAPI path map, which cannot surface resources without endpoints; if non-endpoint resources are ever introduced (e.g. reserved management names, §4.2), the generator must support hand-merging them into the list.
*   A CI check asserts `AllResources` ⊆ (Global ∪ ClusterScoped ∪ ClusterNamespaced) over the merged list. One tier table feeds `loadAdminPolicy`, the validator, and the draft policy-store compiler (§4.11).

### 4.8 Threat Model

| Boundary / vector | Position |
|---|---|
| Everest RBAC is the **sole tenant boundary** | The Everest service account is fully privileged on managed clusters; nothing below this layer separates tenants. |
| ConfigMap write = RBAC root | Protect `everest-rbac` with Kubernetes RBAC; manage policy via GitOps for review and rollback. |
| IdP claims are trusted input | Group claims are Casbin subjects and `g(x, x)` identity-matches — an OIDC group named `role:super-admin` would inherit that role; reserved-prefix rejection is the *only* thing separating subjects from roles. `role:`/`everest:`/`plugin:`/`svc:` claims are rejected at every human subject source — OIDC `sub`, OIDC `groups` (every value), and local-account sessions — applied to the *resolved* subject (after the internal issuer's colon-truncation), plus at local-account creation. `everest:authenticated` is appended inside the enforcer wrapper, after rejection. Table test over all three human sources; docs call out IdP group hygiene. |
| Users and Groups share one Casbin namespace | A local account named like an IdP group (or vice versa) silently inherits its roles — with self-service IdP group creation, an escalation. Subject-kind prefixing (`user:`/`group:`, designed in the draft policy-store spec §4.3) closes this structurally — compiler-side, so it holds under any engine (Apache Casbin's new `TypedName` targets the same collision but would tie the fix to Casbin, §4.11); until it lands, operators MUST ensure the IdP forbids self-asserted group values. |
| `backup-classes:create/update` is not a routine grant | `BackupClass.spec.job.*.permissions`/`clusterPermissions` are arbitrary `rbacv1.PolicyRule`s minted into a job ServiceAccount (the manager holds `escalate`/`bind` for this) — effectively **cluster-admin on the targeted managed cluster**, executed via `backups:create`/`restores:create`. Treat as privileged; `validate` warns on it (§4.6). Bounding the primitive is a separate workstream. |
| Object injection | Impossible — all segments are DNS-1123 names, enforced per §4.1. |
| Plugin backends | Proxy-only after JWT + `plugins:use`, every method (§4.2); the caller's `Authorization`, `Cookie` and `X-Everest-User` are stripped — forwarding the caller's JWT (especially to `externalUrl`) is credential exfiltration. Three credentials are distinct and never interchangeable: the **delegated user token** (spec 005 §4.12) is allowed only what the user's policy and `spec.access.delegated.permissions` both allow; the **plugin workload JWT** is allowed only `spec.access.workload.permissions` within spec 003's fixed ceiling; and an external backend's `credentialsSecretRef` only authenticates the host to that backend. Both plugin JWTs are rejected on the proxy. `credentialsSecretRef` needs a namespace before it can be honored: `Plugin` is cluster-scoped; until then the proxy refuses such a plugin rather than send unauthenticated requests. External backends are an egress boundary. `plugin-context` is advisory, never an authorization input, and must not disclose the caller's group list. Principal kinds are typed; `plugin:` and `svc:` cannot be user or group subjects. |
| Delegated policy write = latency amplification | Policy size multiplies every enforce call, so a delegated policy author can degrade authorization globally. Any store offering delegation must cap compiled policy size (the CR candidate does — draft policy-store spec §4.10). |
| `clusters` write actions (future) | Cluster registration attaches remote-cluster credentials — a `backup-classes`-class grant. Read-only today; priced now so the endpoints don't land ungated. |
| Management API (planned) | Policy-editing endpoints need a privilege-escalation guard (grant only what you hold — `escalate`/`bind` semantics) and a last-admin lockout guard. |
| UI filtering | UX only, never a control. The server-side handler chain is the enforcement point. |

### 4.9 Policy Examples

Because `*` never crosses `/`, "access to everything" takes one line per scope tier:

```csv
# Full admin (equivalent to the built-in admin role)
p, role:super-admin, *, *, *
p, role:super-admin, *, *, */*
p, role:super-admin, *, *, */*/*

# Read-only everywhere (read does NOT include read-connection)
p, role:viewer, *, read, *
p, role:viewer, *, read, */*
p, role:viewer, *, read, */*/*

# Prod-cluster admin
p, role:prod-admin, clusters, read, prod
# NOTE: *-on-resources includes backup-classes writes — effectively cluster-admin
# on the managed cluster (§4.8). Enumerate resources if that is not intended.
p, role:prod-admin, *, *, prod/*
p, role:prod-admin, *, *, prod/*/*

# Dev team: the dev namespace on any cluster
p, role:dev, clusters, read, *
p, role:dev, namespaces, read, */dev
p, role:dev, providers, read, */*
p, role:dev, instances, *, */dev/*
p, role:dev, backups, *, */dev/*
p, role:dev, backup-storages, read, */dev/*
# catalog visibility + backend invocation for one plugin, any cluster
p, role:dev, plugins, read, */sql-explorer
p, role:dev, plugins, use, */sql-explorer

# Fine-grained: one instance, credentials included
p, alice, clusters, read, prod
p, alice, namespaces, read, prod/default
p, alice, instances, read, prod/default/my-db
p, alice, instances, read-connection, prod/default/my-db

# Preset-only deployer: may materialize vetted presets, not craft instances
p, role:deployer, clusters, read, *
p, role:deployer, namespaces, read, */*
p, role:deployer, instance-presets, read, */*/*
p, role:deployer, instances, read, */*/*
p, role:deployer, instances, create-from-preset, */*/*

# Role assignments (users or OIDC groups)
g, admin-user, role:super-admin
g, dev-group, role:dev
```

**`namespaces:read` is what puts a namespace in the UI.** The UI navigates by namespace, and offers only the namespaces the caller may read (§4.10). Granting someone a namespace therefore means `namespaces:read` on it and the grants inside it, as every example above does. A grant inside a namespace without `namespaces:read` on it still authorizes its requests, but the UI does not show that namespace; `settings rbac validate` warns about such a grant (§4.6).

Multi-tenant isolation (per-customer clusters) is the prod-admin pattern with a different cluster name per tenant; namespace tenancy on a shared cluster is the dev-team pattern.

**Day 1.** Deny-by-default ships with a recipe: the chart's bootstrap-admin binding (§4.6), a copy-paste docs bundle (bind the IdP admin group; optionally bind `everest:authenticated` to `role:viewer` — single-tenant only, no `read-connection`; grant one team a namespace), post-install NOTES naming the next command, and `everestctl settings rbac init --template editor|namespace-admin|deployer` emitting commented policy scaffolds — in the active store's format — to name, review, and commit.

### 4.10 Permissions Discovery & UI

Clients never evaluate policy: the UI and plugin frontends ask the server and render its answer. UI checks are a UX aid; the handler chain stays the enforcement point (§4.8). How an object is keyed (§4.2 †) belongs to the server. Clients do not parse tuples, match patterns or build object strings.

*   **Who am I? `GET /whoami`** returns the caller's subject, sign-in method, issuer, groups, roles and how each role was obtained, and `effectiveRules` (a count, or `null` if unknown). This is an identity view, not a list of grants. It remains available to a signed-in user with no grants, but not to a delegated plugin token.
*   **What can I do here? `POST /self-access-reviews`** answers batches of operations for the caller. A matrix for the selected cluster or namespace uses scope answers; a concrete action can ask a bound question. Neither needs raw grants or `allowedActions` embedded in list items. For the built-in authorizer, resolve the caller's rules **once per request** and match locally using the same `GlobMatch`, differential-tested against the engine through `Authorizer` (§4.11); `BatchEnforce` alone is a loop (§7.3).
*   **Why this result?** A denial carries the structured causes from §4.5. Richer `explain` for one item is a follow-up, not a prerequisite for the identity or scope views. Reviewing another subject via the planned `POST /access-reviews` is separately admin-gated, with the same batch bound. Neither a review nor `settings rbac can` promises an inventory of that subject's grants. In `rbac can` and `validate --dry-run`, expand wildcard actions into names (including `read-connection`), never object patterns into object lists.

**Operations, not tuples.** A review item is `{id, operation, params}`. `operation` is an OpenAPI `operationId`, or one of the pseudo-operations listed in the OpenAPI document for actions with no endpoint of their own (`useSecret`, `usePlugin`, `readEvents`). `params` are the operation's path parameters, plus `name` for every create operation, plus a short list of body fields that each operation declares in its `x-everest-authz` extension, for checks a read-filtered list can't answer. The fields are named by role, not by JSON path, so the plugin SDK's params survive a change to the body:

*   **Owner** — the object the check is keyed on when the path doesn't name it: `instance` for an instance's backup and for a restore's target, `storage` for an External backup. `deleteBackup`, `createBackup` and `createRestore` take it.
*   **Source** — whose data seeds the target: `sourceInstance` for an instance source, plus `sourceBackup` when the source is an instance's backup. `createInstance` (a clone) and `createRestore` take them. An External backup has no source instance; the operation table must specify the params for that case, not require the client to invent one.
*   **Preset** — `instancePreset` or `clusterInstancePreset` on `createInstance`: whether the caller may create an exact copy of that preset, with everything it pins. An edited preset is no longer an exact copy and is settled by `conditional` and `dryRun=Authorization` instead.

The server answers from the params alone and fetches nothing, the way a Kubernetes access review works; the one exception is presets, those an item names and, for a create mode (below), those of the cluster. Check read permission before batching the preset reads: a preset the caller can't read is `denied`, like one that doesn't exist. The real request still fetches the object and checks its real owner, so a wrong owner in a review only misleads the client that sent it, and a review never tells anyone whether an object exists. Each declared field states where it comes from in the object (`instance` from `spec.origin.instanceRef.name`, `storage` from `spec.storageRef.name`), and the generated client and the plugin SDK get a helper that builds the params from a rendered object, so no client hand-codes how an object is keyed. This requires no new nested create routes; it does not change the existing per-instance list routes in §4.5. Every other reference — the provider, classes, storages, user secret and monitoring destinations an instance names — is answered by a picker filtered by `read`, and a Secret's `use` by `useSecret`. Checks on values rather than objects — a schedule needing `backups:create`, an update checking only what changed — are settled by `conditional` and `dryRun=Authorization`. The server maps an operation and its params to objects with the same table that drives enforcement, so the client never learns which grants an operation needs. Tuples appear only as output, where a person reads or writes policy: the grant a denial names (§4.5) and `settings rbac can`.

**Bound items get a decision.** An item with every parameter its check is keyed on bound is answered `allowed`, `denied`, `conditional` or `error`. `error` is an item that couldn't be answered, such as an unknown operation. `conditional` means allowed, except that parts of the body need more: backup schedules need `backups:create` in that namespace, for example. The answer lists those conditions, so a form can hide the matching section up front; a condition already met for the whole scope (`all`) is not reported. The shape of a condition is defined with the server-side requirements table.

**Unbound parameters ask about a scope.** An item may leave any parameter the check is keyed on unbound, a create's `name` and an owner included, to ask about every object in that position: `createInstance` with `{cluster: prod, namespace: dev}` asks whether the caller may create an instance of any name in `prod/dev`, the question a Create button needs before the object has a name, and `deleteBackup` without an owner asks about every backup in the namespace, which is exactly how an External backup is checked. Such an item gets a `scope` instead of a decision:

*   `all` — for each check implied by the operation and params, one grant covers its whole requested scope. Different checks may be covered by different grants. A grant on `prod/dev/my-db` does not cover `prod/dev`, and a union of narrower grants is not proof of `all`. A bound item can still be `conditional` on an optional part of the body.
*   `none` — no object in the scope can be allowed, so no per-object question is needed.
*   `some` — neither guarantee could be established: ask per object. It does not imply that any object is allowed.

An External backup has no owning instance. For `deleteBackup`, offer deletion without an instance only on `all` for the namespace. Do not reuse the delete answer for read or create: an External backup read also checks its storage, and a create checks storage and class. A missing owner may hide an action but must not widen access.

**Namespaces come from `namespaces:read`.** The UI offers the namespaces the caller may read: it lists them (the list is filtered by `namespaces:read`, §4.5) and asks the review items a view needs for each, in requests of at most 256 items. A namespace is never offered because a grant names it or because the caller may read something in it: namespace names come from an explicit grant on the namespace only (§4.9). `expand` is reserved, and answered in place with `NotImplemented`. When `/whoami` reports rules but the caller may read no namespace, the UI says that the caller has permissions but no namespace access and should ask an administrator, instead of showing an empty layout.

**A create scope says how the caller may create.** A `createInstance` scope that binds `cluster` and `namespace` and names no preset carries `create`, the create flow a client offers there:

*   `full` — `instances:create`: the caller builds the instance, as the `scope` allows;
*   `presetOnly` — only `instances:create-from-preset`, and the caller may read at least one preset that applies to the namespace, an instance preset in it or a cluster instance preset: the caller may create exact copies of presets only. Its `scope` is `none`, since it may create no instance of its own, and the bound item naming a preset answers whether it may copy that one;
*   `none` — neither.

`create` carries only the mode: which names the caller may use is answered by a bound item with a `name`, and name hints wait for a form that needs them, since a field can be added then but not removed once clients rely on it. Telling `presetOnly` from `none` reads the cluster's presets, once per request; if that read fails, `create` is left out and the `scope` stands, since it does not depend on presets. This also answers "may the caller create from any preset here?" without listing presets against the item budget.

**Operation IDs are a runtime contract.** Plugin frontends are built once and are not rebuilt with the host, so they ask with the operation IDs they were built against. An operation, param or `expand` value the server does not know is answered in place with `NotImplemented` for that item, with `field` naming the part it does not know; the other items are answered as usual. Asking the same server again gets the same answer; an upgraded server answers it, and since the evaluator version is part of the revision, the upgrade changes the revision and the client's normal revalidation asks again. `InvalidRequest` is for an item no server version answers, such as a list item that binds a row's params: the client is wrong, and asking again unchanged gets the same answer. Renaming an operation keeps the old ID as an alias for the lifetime of the plugin SDK's major version, and CI fails when an `operationId` disappears without one.

**The cap bounds the cost of a request, not a page.** `maxItems: 256` keeps the cost of one request bounded: each item is matched against the caller's rules resolved once per request, never a full engine evaluation per item. A client with more items than the cap sends several requests. Each is answered on its own, possibly by a different replica, and carries its own `revision`; a client never waits for chunks to agree, and one chunk never holds back another. Presets are listed once per distinct `(kind, cluster)` after checking read on each named preset. A namespaced preset LIST spans every namespace named by the items in that scope, so namespaced and cluster-scoped presets require at most two LISTs per cluster. At most 4 items in a request may set `expand`, which is reserved. Review requests in flight are limited per user on each replica, configurably like the other API limits and sized so normal UI use never reaches it, several tabs each sending a page's requests included; above it the server answers `429` with `Retry-After`. A review whose client went away keeps its slot until the server stops working on it, which it does before the next item, so a cancelled review still counts against the limit while it runs. Event streams have a cap of their own: the streams one caller may hold at once are limited on each replica, and a stream above it is refused with `429` and `Retry-After` before any watch opens ([#3947](https://github.com/openeverest/openeverest/issues/3947)). An invalid item is answered in place with an error for that item; only an over-cap or malformed request is rejected with 400, so one bad item from a plugin never blanks a page that shares the host's batch.

**Decisions are advisory; the server says when they change.** The server enforces every request regardless (§4.8), so a stale decision can only show a control that then answers 403, or hide one for a while. Every authenticated response, 4xx included, carries `Everest-Authz-Revision`: an opaque value derived from the vocabulary version and the caller's resolved rules after any binding-scope narrowing, taken from the policy snapshot that answered the request. It changes only when the caller's effective access changes, replicas that have loaded the same policy send the same value, and no tenant can observe another's policy edits through it. Review responses carry the same value as `revision`, and every item in a response is answered from that same snapshot: a review response says which revision its answers hold for. A client reads a review response and a structured 403 as a tolerant reader: it drops a field it does not know, and an item it cannot read fails alone, so an additive field is never a breaking change during a rolling upgrade. The plugin proxy strips the header from plugin responses. A revision describes the token presented, so a new token, or a plugin's delegated token, may have a different one. Replicas may disagree briefly after a policy change, and throughout a rolling upgrade, since old and new replicas compute revisions differently; expect one burst of reviews per upgrade.

**A snapshot, not a stream.** The header and review responses are the fast path. `GET /authorization/revision` is the snapshot for first load, reconnects and idle tabs: it returns `{"revision": "…"}`, or `{}` when the server computes no revision, with the same value in `Everest-Authz-Revision` and as its `ETag`, so a request with a matching `If-None-Match` is answered `304`. Any authenticated caller may read its own revision, a plugin acting with a delegated token included, without any grant. It is not under `/clusters` and never depends on a cluster being reachable, an event stream, a cursor or history. No event stream carries the revision: a stream keeps the token it opened with, so it would report an old revision after a renewal, and an unreachable cluster would cut it off ([#3946](https://github.com/openeverest/openeverest/issues/3946)). If sub-second updates are ever needed, a push watch may be added later; it must push on policy reload with jitter and share one connection across tabs.

**Clients revalidate when the revision changes.** A client keeps decisions until the value changes and then revalidates them, stale-while-revalidate:

*   It learns of changes from the header on every API response and from `revision` in review responses.
*   It fetches the snapshot, conditionally, only when a tab becomes visible, on `online`, after a token renewal, or when a visible tab has had no response for 30 seconds. There is no other snapshot timer.
*   It MUST revalidate all cached decisions at once when any API request answers 403, keeping them on screen until the answers arrive. The 5-second limit below never delays it. A repeated 403 for the same method, URL and revision does not start another round; a 403 that carries no revision is a separate refusal and, when first seen, starts one. This applies to the core API only: a 403 without the header from the plugin proxy (`/clusters/{cluster}/plugins/{name}/*`) comes from the plugin backend, whose responses the proxy strips of the header; it says nothing about the caller's OpenEverest policy and starts no round. The proxy's own `plugins:use` refusal carries the header and revalidates as usual. Revision covers effective rules, not every source a review reads: a preset can change while the revision stays the same, so an unchanged revision does not prove that the repeated write no longer needs a review.
*   It revalidates on a header change at most once per 5 seconds per tab, because replicas report different revisions throughout a rolling upgrade.
*   A missing header, `{}` or `304` is "no news", never a change. A `429` the rate limiter answers before the policy is consulted carries no header.
*   It MUST drop its cached decisions when the signed-in subject changes, and discard a response to a request made for a previous subject.

**A decision holds for its revision.** A client keeps each answer with the `revision` of the response that carried it, and its current revision is the value of the latest response that carried one and whose request left after the current revision was learned: a response to a request that left before says which revision its own answers hold for, and nothing about what is current. An answer is current while its revision equals the current revision; any other answer is stale, stays in effect and is revalidated. Revisions are compared only for equality and never ordered: a response that left before a change and arrives after it carries the revision it was answered from, so it is stale, not mistaken for current, and `A → B → A` makes the answers kept for `A` current again, since one revision means one set of effective rules. Events wake one state reconciliation. A forced refresh cancels an in-flight review and starts a request after the event; a normal revision signal does not cancel it, and its result wakes the same reconciliation when it lands. A request that returns an answer for a revision other than the current one is asked again, even if the source event happened before the answer landed. An answer that comes back stale again waits for the next round, so replicas that disagree cost at most one round per interval and a client never loops until they converge. A revision covers what policy decides; a create mode also depends on the cluster's presets, which the 30-second refresh below covers. A hidden tab records that a revalidation is due and performs it once when it becomes visible again, so a change costs one review, not one per open tab. The list of namespaces, and the answers asked for each, are refreshed at least every 30 seconds in a visible tab, because a new namespace does not change the revision; this is the one periodic timer a healthy tab keeps, and its responses carry the header, so the snapshot's 30-second trigger fires only when nothing has answered. Groups from an IdP token stay fixed for the access token's lifetime, so for SSO sessions the UI offers "Re-check my access", which renews the IdP session and exchanges a fresh token. Today's 5-second re-fetch of `/permissions` goes away.

**No-access is a positive conclusion.** A known zero rule count identifies a user with no grants. When the count is unknown, show global no-access only if the caller may read no namespace and every review answered says nothing is available. `some`, a failed review or an empty filtered list is not that proof. Show what is known in the selected scope instead.

**How the UI asks.** These rules bind the Everest UI and plugin frontends; the implementation is documented with the UI code.

*   **One path.** Every check goes through a single function that collects the items asked at the same moment into one review request. No component matches grants itself, and plugin frontends ask through the host (plugin SDK) instead of reading `/permissions`. The SDK takes operations only, never tuples or object strings.
*   **Scope first.** The UI asks the unbound question for the scope a view shows, and asks per object only where that answer is `some`. Role grants are typically namespace-wide, so one answer usually covers every row of a table.
*   **Only what is rendered.** A check names the actions the view offers, not all of them. A `read` check is not needed to decide whether to call a list endpoint: lists arrive already filtered (§4.5).
*   **No flicker.** A control is never rendered enabled while its decision is pending, that is, before any answer for the signed-in subject has arrived. A stale decision is not pending: while it is revalidated the control keeps it, shown and usable, since the server enforces the request either way. Navigation and the page's primary action hold their space with a skeleton; any other control whose appearance would move the layout holds its space too, and appears only once the answer arrives. The scope questions a route needs are known from the route and are asked before it renders; a row menu resolves its items by the time it opens.
*   **Failure.** If a review request fails or is rate-limited, single-step actions fail open with one page-level notice ("Couldn't load your permissions; some actions may fail"): the server still enforces, and failing closed would turn an outage into "you have no access". Entering a multi-step flow, such as the create wizard, asks the server again first instead of using a kept answer, stale or not, and, if that fails, offers a retry instead of opening the flow. A failed revalidation keeps the stale decision and shows the page-level notice. A review request that has not answered within a bounded time has failed. A failed answer is never cached and never shows the no-access page. An item answered `InvalidRequest` is never asked again unchanged. One answered `NotImplemented` is asked again when the revision changes, which a server upgrade does; neither is retried by the 30-second refresh. Any other item error is a failure to answer and is retried a bounded number of times. Automatic sensitive fetches, such as preloading `/connection`, fail closed. Plugin contributions stay hidden while their review is pending and when it fails, like a multi-step flow: a plugin page opened on a guess can fail on every call rather than one, and the page-level notice already says why something is missing. On a `429` the client waits at least `Retry-After` (or about a second when the header is missing) and retries once without a notice; the failure rule applies only if the retry fails too.
*   **Denied controls.** A control RBAC denies is hidden, not disabled, and carries no per-control hint; disabled is only for what the caller may do but not right now (state, validation). No entry point opens a flow whose final step would be refused, and the flow's route is guarded too. If hiding leaves a page or section with nothing in it, that level shows one short message saying what the caller has no access to, instead of an empty layout.
*   **Empty states.** Lists arrive filtered (§4.5), so an empty list says only that the caller can see nothing there ("No instances you can access in dev"). It never claims that nothing exists unless the caller's `read` covers the whole scope (`all`), and never claims that hidden objects exist. Zero grants show the no-access page. Admin instructions (`kubectl`, Helm) are shown only to callers who could act on them.
*   **Before submit.** At render, a form hides the sections and options its `conditional` answer rules out, such as schedules without `backups:create`. A submit can still be refused, since access or the object can change between the check and the request; the form shows the causes the 403 discloses (§4.5) and keeps what the user entered. Authorization dry-run tests the supplied body, not admission or whether a later write will succeed.

**Migration.** Keep legacy `GET /permissions` unchanged until its last consumer moves; then retire it. `/whoami` can ship independently. Switch the common UI decision path only once reviews return decisions, not when OpenAPI stubs appear. Hooks take operations and generated params, not resources and objects. Exit criteria: no `casbin.js` import, no `toRBACObject` in `ui/`, and no “RBAC disabled → show everything” branch (§4.6).

Replace hooks that compose grants with one review item each: `useCanCreateClusterFromBackup` asks `createInstance` with `{cluster, namespace, sourceInstance, sourceBackup}` for an instance-origin backup (`sourceBackup` omitted for a PITR clone); `useCanRestore` asks `createRestore` with `{cluster, namespace, instance, sourceInstance, sourceBackup}` for an instance-origin backup; `useCanUseSecret` asks `useSecret`. Pass a create's `name` when known. Migrate the clone guard last: its review must match the server's source `read-connection` check for cross-instance operations ([source-check issue](https://github.com/openeverest/openeverest/issues/3476), [merged enforcement change](https://github.com/openeverest/openeverest/pull/3494)).

**Follow-ups and ownership.**

*   The [operation table and generated params helper](https://github.com/openeverest/openeverest/issues/3812) own the mappings. [Bound decisions](https://github.com/openeverest/openeverest/issues/3813), [scope answers](https://github.com/openeverest/openeverest/issues/3814) and [preset reviews](https://github.com/openeverest/openeverest/issues/3815) implement them. How an unnamed create conveys body conditions is still open; do not infer them from grants in the UI.
*   [Namespaces and create mode](https://github.com/openeverest/openeverest/issues/3819) are settled above: the UI offers the namespaces the caller may read, and a create scope's `create` mode is how the preset-only deployer of §4.9 reaches the exact-preset flow. Before GA, both §4.9 users, each with `namespaces:read` on their namespaces, complete their journeys end to end.
*   The server owns the [revision signal](https://github.com/openeverest/openeverest/issues/3817), the [revision snapshot](https://github.com/openeverest/openeverest/issues/3945), [removing the `authz` event from `/events`](https://github.com/openeverest/openeverest/issues/3946), the [cap on event streams](https://github.com/openeverest/openeverest/issues/3947) and [authorization-only dry-run on mutating operations](https://github.com/openeverest/openeverest/issues/3818). Client handling of revision changes, including replicas that disagree, rolling upgrades and `A → B → A`, is settled above by comparing revisions, with no client-side convergence; the choice of wizard steps that need dry-run remains to be agreed. A read-only review POST is not a mutation.
*   Design the public SDK shape with plugin integration. The host-mediated operation contract, compatibility for existing operation IDs, route guards and pending/error rules above apply regardless of that shape.

### 4.11 Policy Store

**The GA policy store is an open decision** (§7.1). The ConfigMap `policy.csv` is the current, pre-GA transitional store and is never documented as the GA interface. The leading candidate is Kubernetes CRs (`AccessRole`/`AccessBinding`), fully designed in a **draft policy-store spec** (numbered when proposed) — structured schema with compiler-owned arity, per-object failure granularity, delegation via Kubernetes RBAC; the alternative is hardening the ConfigMap, whose costs (1MiB ceiling, whole-file failure model, no delegation) the draft's §2 catalogues.

Enforcement is deliberately **storage- and engine-agnostic**. Handlers, the plugin proxy, `/whoami` and the review endpoints depend on one `Authorizer` interface in `pkg/rbac`; no Casbin type crosses it, and the store sits behind the adapter. The public contract is the vocabulary (§4.2–§4.3), the §4.10 shapes and the store's authoring format — never an engine's policy language; Casbin is the current implementation. Nothing else in this spec depends on the store outcome, and replacing the engine (§6) stays internal work — **provided the GA authoring format is not Casbin's own**: a `policy.csv` GA store would make Casbin's format public and couple the two decisions.

### 4.12 GA Audit Minimum

Full per-decision audit logging stays deferred (§7.2). Four cheap, bounded items ship at GA:

*   **Every successful `read-connection`** logs one structured line `{ts, subject, cluster, namespace, instance}` — one low-frequency endpoint, no LIST amplification; otherwise credential *use* is untracked.
*   **Structured denial logs on single-object and write paths** with the missing `resource:action:object`. Per-item LIST denials are excluded — counted, not logged (the per-row warning logged today is a defect this fixes).
*   **Policy-change auditability** = a documented Kubernetes audit-policy stanza for writes to the policy-store objects (the ConfigMap today; CRs if the CR candidate is adopted), with approver/diff/revert via GitOps.
*   Prometheus counter `everest_rbac_denials_total{resource,action}` on every deny — turns deny-by-default friction from anecdote into data.

## 5. Definition of Done

**Model & vocabulary:**
*   `model.conf`: request/policy/role definitions and matcher unchanged; effect expression reduced to `some(where (p.eft == allow))` (§4.6) — benchmark regression on 5,000 rules + decision-equality test over the CSV corpus.
*   Characterisation test pinning doublestar matching semantics (§4.1).
*   Every resource categorized (§4.2) with a CI completeness check; `instance-presets` categorized, the `default:` fallback removed (§4.7); one tier table for all consumers.
*   The slash convention documented as normative for future security-boundary resources (§4.2).
*   Dead v1 constants removed. The legacy plugin daemon token and `plugin_denylist.go` are removed; workload plugin access uses spec 003's allowlist ceiling instead.

**Enforcement:**
*   Every §4.2 endpoint enforces — including restores (handler gains the cluster parameter) and `/events` per the §4.5 mapping table. CI keeps route registration and the enforcement map in sync (`/events` and the proxy remain hand-registered — how [#3009](https://github.com/openeverest/openeverest/issues/3009) happened).
*   Connection endpoint: `read-connection` + the §4.12 log line; `instances:read` never returns credentials.
*   Derived checks (§4.5): instance create and update (delta-only; PATCH post-merge), backups (incl. `backup-classes:read`), restores; backups/restores keyed by owning instance (flat routes fetch-then-enforce); preset waiver limited to preset-pinned references.
*   `create-from-preset` exact-match = `spec` + metadata allowlist; mismatch 403s name field paths; action renamed from `deploy` in code.
*   Plugin proxy: JWT + `plugins:use` on `cluster/name`, every method; bundles from the declared asset path only; `Authorization`/`Cookie`/`X-Everest-User` stripped and backend `Set-Cookie` dropped; a delegated user token minted per request and enforced by the API as user policy ∩ `spec.access.delegated.permissions` (spec 003 §10.2); plugin token types rejected; the PoC `plugin/<name>` string and `ActionAll` shortcut removed. (Catalog/context filtering: [#3104](https://github.com/openeverest/openeverest/pull/3104).)
*   Uniform 403 before fetch on reads; LIST post-filtering with deny-and-continue; namespace listing works for non-admins (2-segment objects).
*   One `Authorizer` interface in `pkg/rbac` (§4.11) shared by the handler chain, the plugin proxy, `/whoami` and the review endpoints; no Casbin type crosses it. Reloads swap a fresh enforcer via `atomic.Pointer`, never `LoadPolicy` in place; informer handles Add/Update/Delete.

**Validation, tooling & failure modes:**
*   Pattern-form/arity/vocabulary validation (§4.6) in `validate` and at load; `can` handles all three arities; per-position charsets; the no-enforce-errors property test.
*   `validate`: targeted v1-name errors from the machine-readable mapping (§4.4); warns on missing `clusters:read` (the empty-UI trap) and on `backup-classes` write grants (§4.8); prints its vocabulary version.
*   `defaultRole` replaces `enabled`; the `IsEnabled` fail-open, `UserPermissions.Enabled`, and the UI disabled-branch are gone.
*   Invalid reload keeps last-known-good (tested).
*   Reserved-prefix rejection at all four subject sources + local-account creation (table-tested, §4.8); synthetic group injected post-rejection.
*   The §4.12 audit minimum implemented.

**Tests & docs:**
*   Unit tests per RBAC handler; e2e authorization matrix (resources × actions × allow/deny); install-then-login e2e for the bootstrap admin.
*   `/whoami`, `/self-access-reviews` and `/authorization/revision` in OpenAPI, including the distinction between zero and unknown rule count. No client-side matching: no `casbin.js` import and no `toRBACObject` in `ui/`.
*   Review items are `{id, operation, params}`, mapped through the enforcement table. Leaving any keyed param unbound asks for `all | some | none`; fully bound items get a decision. Invalid items, including unknown operations, are answered in place. CI fails when an `operationId` disappears without an alias.
*   Property-test scope guarantees: `none` implies every bound witness is denied; `all` implies every bound witness is allowed or conditional on the body. `some` carries no witness guarantee. For writes, compare bound authorization checks against `dryRun=Authorization` on the same policy snapshot and matching object, owner, source and preset data. Exercise a conditional answer with bodies that omit and include the named field; compare the resulting authorization causes, not a `conditional` label to a final write status.
*   UI checks go through one batching path, scope first, with no layout shift while decisions load and no control rendered enabled while pending. Verify the preset-only and single-instance journeys in §4.10 end to end before GA.
*   Docs: v2 vocabulary, §4.4 table + semantic deltas, Day-1 bundle (§4.9), group-binding onboarding with the `role:viewer` multi-tenant caveat, `backup-classes` and `plugins:use` warnings (§4.8).
*   Helm ships `defaultRole: ""` + bootstrap-admin binding + NOTES (§4.6).
*   GA docs present the decided policy store (§7.1) as the policy interface; `policy.csv` is pre-GA only.
*   `make test` and `make check` pass.

## 6. Alternatives Considered

**Casbin domains (`g = _, _, _`)** — native multi-tenancy with per-domain role assignments. Rejected: breaks every existing `g` line, domain matching doesn't use `globMatch` by default (poor cross-cluster wildcards), and `GetImplicitPermissionsForUser` doesn't resolve cross-domain roles without extra configuration.

**5th tuple field (`r = sub, res, act, obj, cluster`)** — cluster as an explicit dimension. Rejected: touches the model, every policy, every enforce call site, and migration tooling, for the same expressiveness the hierarchical object already provides.

**Per-cluster RBAC deployments** — an enforcer and policy store per managed cluster. Rejected: no centralized management, cross-cluster roles impossible, cross-cluster access reviews would need cross-enforcer aggregation.

**Custom matcher where `*` crosses `/`** — rejected: doublestar already supplies `**` for this and validation bans it (§4.6); a friendlier wildcard hides scope mistakes that arity validation surfaces loudly. (Argo CD is the cautionary example, not precedent: its glob does not treat `/` as a separator, and its docs must tell authors to "always use four slashes" — unenforced discipline where arity validation enforces it.)

**A different policy engine** — the engine is internal (§4.11), so this is a reversible implementation choice, recorded here with each candidate's reopen trigger. Precedent: CNCF-adjacent products with their own API and domain objects own their RBAC model — Argo CD and the Backstage RBAC plugin embed Casbin, Harbor uses fixed project roles — and external engines appear only as hooks (Envoy/Istio `ext_authz`, the Kubernetes webhook authorizer, Backstage's pluggable `PermissionPolicy`). None makes end users author Rego, Cedar or OpenFGA models as the native format.

**OPA/Rego** — a general-purpose policy language (CNCF graduated). If we write the Rego and customers supply roles as data, it adds weight and nothing over the current engine; if customers write Rego, policy becomes a program that is hard to review and loses §4.6's local reasoning. Its strength — one language for admission and application policy — is not our problem. Reopen: not as the native model; enterprises standardized on a central OPA are served by the §7.5 hook.

**Cedar** — purpose-built for application authorization: schema-typed entities (closing §4.8's user/group collision by construction), a verified evaluator, and SMT-based policy analysis. Our model maps cleanly (`Cluster ⊃ Namespace ⊃ Instance`, `like` for `dev-*`, `forbid` simply never compiled). Not now: the Go implementation (cedar-go v1.9) lacks the schema validator (experimental only), partial evaluation and policy templates — the features that make Cedar better than what we have are Rust-only, and AWS's Go Cedar-for-Kubernetes was retired for that reason. Reopen: label-based grants, time-bound or break-glass access, creator-owns-instance, or cedar-go reaching validator and partial-evaluation parity. The leading candidate if the engine changes.

**OpenFGA / Zanzibar-style ReBAC** — the wrong shape: every namespace and instance across N managed clusters becomes a relationship record to sync (or pass on every check), name globs (`dev-*`, `*/dev/*`) are unrepresentable, and it needs PostgreSQL or MySQL — a stateful dependency in an install whose only state is etcd. Reopen: per-object sharing or delegated ownership as product features.

**Kubernetes RBAC via mapped identities** — Argo Workflows' SSO RBAC maps OIDC groups to ServiceAccounts by annotation expression; kube-rbac-proxy delegates through SubjectAccessReview. Rejected: no cluster dimension, managed clusters don't recognize Everest identities, per-role ServiceAccounts on every managed cluster, and per-item LIST filtering becomes a SubjectAccessReview per row. Argo Workflows' own docs call complex rules "burdensome" for the installing team.

## 7. Open Questions

1.  **Policy store decision** (§4.11). The CR store (draft policy-store spec) is the leading candidate, **not a commitment**. Decision inputs: the compiler prototype (property tests + CSV-equivalence) as the feasibility artifact, and product runway. If CRs are adopted post-GA rather than at GA, the guardrails are: fail-loud CSV/CR coexistence, migrate shipping in the flipping release, one dual-read release, tuple-set verification. The reserved management resource names (§4.2) and subject-kind prefixing (§4.8) are settled in the same decision. Nothing else in this spec depends on the outcome.
2.  **Full audit logging** — deferred (LIST volume); §4.12 is the GA minimum.
3.  **Performance at scale** — post-filtered LIST is O(items × subjects × policies). Mitigations, in order: first-match short-circuit (§4.6); resolve-once-match-locally (§4.10); compiled-policy caps if the CR store is adopted (draft policy-store spec §4.10). Benchmarks (5,000 tuples × 500 items) gate GA.
4.  **Per-namespace plugin scoping** — `plugins:use` is a reachability gate (§4.3); requires plugin cooperation; post-GA.
5.  **External decision service (planned, post-GA)** — an optional external decision point for enterprises with a central OPA, OpenFGA or Cedar deployment. The expected protocol for this outbound call is the OpenID AuthZEN Authorization API 1.0 (Final, January 2026; implemented by OpenFGA); Everest's own review endpoints (§4.10) keep their Kubernetes-style shape, and the hook maps between the two. Composition is pinned now: the external service either **replaces** the built-in decision or is **unioned** with it (it can only add allows). Never a first-opinion-wins chain like Kubernetes' authorizer list — an external deny overriding built-in grants reintroduces deny semantics and voids §4.6's local reasoning.
6.  **Casbin v2 → v3** — Casbin is now Apache Casbin (Incubating), module path `github.com/casbin/casbin/v3`; we're on `casbin/v2` `v2.135.0`. Decide before GA whether v2 still receives fixes. The upgrade is gated by the §4.1 characterisation test and the §5 decision-equality test, and is the moment to price migrating against an owned evaluator — the §4.10 resolve-once local matcher already is one.

## 8. References

**Industry RBAC Patterns:**
*   [Casbin globMatch](https://casbin.org/docs/function#globmatch) — delegates to [`doublestar.Match`](https://github.com/bmatcuk/doublestar) (v4); single `*` never crosses `/`; extended forms banned by §4.6.
*   [ArgoCD RBAC](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/) — glob-scoped objects (no `/` separator; see §6).
*   [Rancher RBAC](https://ranchermanager.docs.rancher.com/how-to-guides/new-user-guides/authentication-permissions-and-global-configuration/manage-role-based-access-control-rbac) — global + cluster + project roles.
*   [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) — `Role` vs. `ClusterRole` scope separation.

**Engines and standards (§6, §7):**
*   [AuthZEN Authorization API 1.0](https://openid.net/wg/authzen/) — OpenID Foundation Final (January 2026); expected protocol for the §7.5 outbound hook.
*   [cedar-go](https://github.com/cedar-policy/cedar-go) — feature gaps vs. the Rust implementation; [Cedar Access Control for Kubernetes](https://github.com/cedar-policy/cedar-access-control-for-k8s) — Go proof of concept retired in favour of Rust for partial evaluation.
*   [OpenFGA](https://github.com/openfga/openfga) — storage backends, adopters, AuthZEN support.
*   [Open Policy Agent](https://www.openpolicyagent.org/) — CNCF graduated; Rego.
*   [Argo Workflows SSO RBAC](https://argo-workflows.readthedocs.io/en/latest/argo-server-sso/) — OIDC groups mapped to ServiceAccounts.
*   [Backstage RBAC plugin](https://github.com/backstage/community-plugins/blob/main/workspaces/rbac/plugins/rbac-backend/README.md) — embedded Casbin with a database store; `defaultRole`.
*   [Apache Casbin](https://github.com/apache/casbin) — ASF incubation, v3 module path, `TypedName`.

**OpenEverest Documentation:**
*   [OpenEverest v2 API spec](openeverest/api/openapi/http-api.yaml) — `/clusters/{cluster}/...` endpoint definitions.
*   [Core API types](openeverest/api/core/v1alpha1/) — `Instance`, `Provider` CRD definitions for the v2 API.
*   [Plugin Architecture spec](001-plugins-architecture.md) — how providers and plugins work in OpenEverest.
