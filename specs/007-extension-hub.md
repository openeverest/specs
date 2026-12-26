# OpenEverest Extension Hub

*   **Status:** Draft
*   **Authors:** @recharte
*   **Created:** 2026-05-18
*   **Last Updated:** 2026-12-23
*   **Related Issues:** openeverest/roadmap#1

---

## 1. Summary

The OpenEverest Extension Hub is a centralized discovery and distribution catalog for all installable extensions — Providers (spec 001), generic plugins (spec 003), and integrations that connect OpenEverest to external systems (starting with monitoring backends). It uses a **formula/pointer model**: a central git repository (`openeverest/hub`) holds small YAML metadata files that reference OCI artifacts hosted in their authors' own registries. A CI-generated JSON index powers a browseable website, the `everestctl` CLI, and an in-product UI for one-click discovery and installation. Artifacts are pinned by OCI digest on named channels (`stable`/`edge`), giving authors independent release cadence while providing users with strong supply-chain integrity guarantees.

## 2. Motivation

OpenEverest v2 ships with zero providers or plugins preinstalled. The modular architecture introduced in spec 001 (Providers) and spec 003 (Generic Plugins) decouples the core platform from database engines and integrations. This creates an immediate need for users to **discover**, **evaluate**, and **install** extensions without requiring manual chart URL hunting or deep knowledge of the ecosystem.

A third family of extensions does not fit either of those two: **integrations**, which connect OpenEverest to a system that lives outside it. The first area is monitoring — charts such as `monitoring-pmm`, `monitoring-prometheus`, and `monitoring-coroot` install a `MonitoringClass` and the controller that fulfils it, so database metrics flow to a PMM server, a Prometheus, or Coroot the user already runs. They are not database operators (Providers) and they do not extend OpenEverest's own UI, CLI, or API (generic plugins), yet users need to discover and install them the same way. Future areas include secrets/KMS, identity, logging, alerting, and backup storage.

Existing challenges:

- **No single discovery surface** — users must know the exact OCI reference or Helm repo of the extension they want to install.
- **High barrier to contribution** — without a standardized publishing workflow, extension authors must coordinate directly with the OpenEverest team to make their work visible.
- **No trust signal** — users cannot distinguish a community experiment from a production-ready, signed, actively-maintained extension.
- **No install automation** — installing a provider today requires manual `helm install` commands with correct namespace, values, and version selection.
- **Air-gap environments** — without digest-pinned references, offline mirroring of a known-good set of extensions is impractical.

Package managers like Homebrew, Krew (kubectl plugins), and Artifact Hub have demonstrated that a lightweight pointer model — where a central index references decentralized artifacts — scales to thousands of entries while keeping infrastructure costs minimal and preserving author autonomy.

## 3. Goals & Non-Goals

**Goals:**

* A single, unified discovery surface for all OpenEverest extensions (Providers, generic plugins, and integrations).
* Describe integrations with enough structured metadata (area, what they install, what they need from providers and from the external system) for users to pick one before installing it.
* One-click / one-command install from both the `everestctl` CLI and the OpenEverest UI.
* Independent release cadence for each extension author — no coupling to OpenEverest core releases.
* A formula format that supports verification, signing, and federation as future extensions without schema-breaking changes.
* Air-gap-friendly distribution path — all artifacts referenced by OCI digest so they can be mirrored with standard tooling (`crane`, `skopeo`, `oras`).
* An open submission model that encourages community contributions while surfacing trust signals (verified-publisher badge).
* A browseable website for extension discovery.
* Surface a lifecycle maturity signal and a free-form capability matrix so users can evaluate production-readiness and feature coverage of each extension.

**Non-Goals (v1):**

* Hosting artifacts (charts, images, JS bundles) — authors host their own in any OCI-compliant registry.
* Mandatory supply-chain enforcement (cosign/SBOM/SLSA) — the format carries the fields; enforcement is deferred.
* Federation / multi-catalog UI — the format supports it; only the official catalog is wired in v1.
* Full air-gap tooling (offline bundle generator, `everestctl mirror` command) — deferred to a follow-up spec.
* Marketplace monetization, ratings, reviews, or download telemetry.
* Plugin-to-plugin dependency resolution (extensions are installed independently).
* Defining the generic plugin runtime model (that is spec 003's domain).
* Defining integration runtime contracts (e.g. the monitoring `MonitoringClass` API) or computing provider ↔ integration compatibility in the hub — core owns both (§4.11).
* Installing the external system an integration connects to (e.g. a Prometheus or PMM server) — the hub only points at it via `spec.install.prerequisites`.

## 4. Proposed Solution / Design

### 4.0 Phase 1: Developer Preview (Minimal Viable Hub)

Before building the full solution (§4.1–§4.12), a **developer preview** delivers the core value — discoverability and guided installation — with minimal moving parts. It is a valid foundation: every subsequent phase adds capabilities without replacing existing ones.

#### What Phase 1 includes

**Hub repo (`openeverest/hub`)** — a flat `extensions/` tree with simplified formula files. No JSON Schema enforcement, no healthcheck automation, no website, no cosign. A single 10-line GitHub Action regenerates `index.json` on every push to `main` and commits it to the repo (served via GitHub Pages raw CDN).

**Simplified formula** (a strict subset of the full schema in §4.3 — fully forward-compatible):

```yaml
# extensions/providers/percona-server-mongodb/formula.yaml
apiVersion: hub.openeverest.io/v1
kind: Extension
metadata:
  name: percona-server-mongodb
  type: provider
  displayName: "Percona Server for MongoDB"
  description: "Production-ready MongoDB clusters powered by the Percona Operator."
  categories: [database, mongodb]
  homepage: https://github.com/openeverest/provider-percona-server-mongodb
  sourceRepo: https://github.com/openeverest/provider-percona-server-mongodb
  license: Apache-2.0
  maturity: stable  # alpha | beta | stable | deprecated (defaults to alpha)
  maintainers:
    - github: "openeverest"
spec:
  provider:
    providerName: percona-server-mongodb
    supportedEngines: [mongodb]
  compatibility:
    openeverest: ">=2.0.0"
  capabilities:
    ha: true
    ha.topologies: [replicaset, sharded]
    backups: true
    pitr: true
    monitoring.prometheus: true
  artifacts:
    chart:
      defaultChannel: stable
      channels:
        stable:
          ref: oci://ghcr.io/openeverest/charts/provider-percona-server-mongodb
          version: "0.7.2"
  install:
    helm:
      releaseName: provider-percona-server-mongodb
      namespace: openeverest-system
```

Note: `digest` is omitted in Phase 1. It becomes required when Phase 2 (CLI install) ships, since digest pinning is a prerequisite for `helm install` from the CLI.

Phase 1 introduces two optional, additive fields that ship from day one: `metadata.maturity` (lifecycle enum; defaults to `alpha` when omitted) and `spec.capabilities` (free-form annotation map advertising extension features). Both are surfaced by `everestctl extension list` and `info`. No schema enforcement applies in Phase 1; validation arrives in Phase 2 alongside the digest pinning requirement. The recommended (non-binding) capability vocabulary is published in `docs/CAPABILITIES.md` in the hub repo.

**Two CLI commands** — no installer, no CRD, no UI, no Helm execution:

```
everestctl extension list              # Fetch index.json, print a table of available extensions
                                       #   --type provider|plugin|integration filters by type
everestctl extension info <name>       # Print metadata + the exact helm install command to copy-paste
```

Example output of `everestctl extension info percona-server-mongodb`:

```
Name:        percona-server-mongodb
Type:        provider
Version:     0.7.2 (stable)
Maturity:    stable
Compatible:  yes (requires OpenEverest >=2.0.0)
Homepage:    https://github.com/openeverest/provider-percona-server-mongodb

Capabilities:
  ha                     true
  ha.topologies          [replicaset, sharded]
  backups                true
  pitr                   true
  monitoring.prometheus  true

Prerequisites:
  cert-manager           Required by this provider to issue webhook TLS certificates.
                         Docs: https://cert-manager.io/docs/installation/helm/

To install, run:
  helm install provider-percona-server-mongodb \
    oci://ghcr.io/openeverest/charts/provider-percona-server-mongodb \
    --version 0.7.2 \
    --namespace openeverest-system \
    --create-namespace
```

#### What Phase 1 explicitly excludes

- `helm install` executed by the CLI (Phase 2)
- OCI digest pinning (Phase 2)
- Upgrade detection in plugin-hub (Phase 3)
- UI Extensions page (Phase 4)
- Verified-publisher badge, healthcheck automation (Phase 5)
- Frontend bundle distribution (Phase 6)
- JSON Schema CI validation of formulas (Phase 2 — added alongside digest requirement)
- Federation / multi-catalog support (Phase 5+)

#### Upgrade path

The Phase 1 formula is a **strict subset** of the full schema. Adding `digest`, `verification`, `frontend`, and other fields in later phases is non-breaking. The `apiVersion: hub.openeverest.io/v1` field ensures clients can detect schema version if a breaking change were ever needed.

The `integration` extension type (§4.3) is additive in the same way: a new `metadata.type` value, a new `spec.integration` block, and a new `extensions/integrations/` directory. Existing provider and plugin entries are unaffected, and clients that do not know the type can still list the entry and render its install command.

| Phase | Adds | Formula changes |
|-------|------|-----------------|
| **1 — Developer preview** | Hub repo, simplified formula, static index, `list`/`info` CLI | Baseline + `metadata.maturity` and `spec.capabilities` introduced as optional fields |
| **2 — CLI install** | Digest pinning required, `install`/`upgrade`/`uninstall` CLI, `--allow-prerelease` gate for non-stable maturity | `digest` becomes required in `channels`; `maturity` enum validated; `capabilities` shape validated (map of scalars/string arrays) |
| **3 — Lifecycle** | Upgrade and drift detection in plugin-hub, read from core's public API (§4.10); nothing in core | No formula changes |
| **4 — UI** | Extensions browser page, in-product install, maturity badges, capability filter facets | No formula changes |
| **5 — Trust** | Verified-publisher automation, healthchecks, federation hooks, optional automated `capabilities` verification | `verification` block, `health` field in index |
| **6 — Generic plugins / frontend** | OCI frontend artifact, bundle serving | `frontend` artifact block |
| **7 — Gated extensions** | `metadata.access` marker, `spec.gated` block, "Contact vendor" CTA in UI/CLI in lieu of install instructions | `metadata.access` and `spec.gated` introduced as optional fields; no changes to existing entries |

---

### 4.1 Pattern Choice

The hub follows a **pointer/formula with OCI digests** pattern — a hybrid of the Homebrew and Krew models adapted for OCI-native distribution.

| Pattern | Pros | Cons | Why not chosen (if applicable) |
|---------|------|------|-------------------------------|
| **Formula → OCI digest (this spec)** | Lightweight repo; authors own release cadence; immutable digests; air-gap mirrorable; PR = audit trail | Slightly more complex format; authors must publish to OCI | — |
| **Artifact Hub only** | Zero infra | Loses OpenEverest-specific metadata, branding, and tight in-product install UX | No in-product integration; no control over UX |
| **OLM-style centralized catalog image** | Strongest integrity; single pull for all metadata | Heavy ops; monolithic image rebuilt on every change; doesn't fit generic plugins | Over-engineered for a young ecosystem |
| **Fully centralized (Docker Hub-style)** | Best UX; full control | Significant infra (storage, CDN, auth); hosting liability; author lock-in | Unsustainable hosting burden |
| **Chart-repo index reference (no digest)** | Zero PR overhead per release | Mutable: author can replace artifacts without notice; no integrity; runtime verification only | Insufficient supply-chain guarantees |
| **Just use Helm repos as-is** | No new concept | No discovery, no trust signals, no UI integration, no air-gap story | Doesn't solve the problem |

### 4.2 Repository Layout

```
openeverest/hub/
├── extensions/
│   ├── providers/
│   │   ├── percona-server-mongodb/
│   │   │   ├── formula.yaml
│   │   │   ├── README.md
│   │   │   └── logo.svg
│   │   └── percona-xtradb-cluster/
│   │       ├── formula.yaml
│   │       ├── README.md
│   │       └── logo.svg
│   ├── plugins/
│   │   ├── sql-browser/
│   │   │   ├── formula.yaml
│   │   │   ├── README.md
│   │   │   └── logo.svg
│   │   └── ai-copilot/
│   │       ├── formula.yaml
│   │       ├── README.md
│   │       └── logo.svg
│   └── integrations/
│       ├── monitoring-pmm/
│       │   ├── formula.yaml
│       │   ├── README.md
│       │   └── logo.svg
│       └── monitoring-prometheus/
│           ├── formula.yaml
│           ├── README.md
│           └── logo.svg
├── schemas/
│   └── formula-v1.json              # JSON Schema for CI validation
├── index/                            # Generated; committed for GitHub Pages
│   ├── index.json
│   └── index.json.sig               # Cosign signature on the index
├── site/                             # Static website source (Hugo/Next.js)
│   └── ...
├── docs/
│   ├── PUBLISHING.md                 # How to submit an extension
│   ├── VERIFIED-PUBLISHER.md         # Verified badge requirements
│   └── SUPPLY-CHAIN.md              # Best practices for signing
├── .github/
│   └── workflows/
│       ├── validate.yaml             # PR: schema, digest reachability, naming
│       ├── build-index.yaml          # main: regenerate index/, deploy site
│       └── healthcheck.yaml          # Scheduled: digest reachability, status
└── README.md
```

**Conventions:**
- Extension directory name = globally unique slug (lowercase, alphanumeric + hyphens).
- Extensions live under the directory matching their `metadata.type`: `extensions/providers/<slug>/`, `extensions/plugins/<slug>/`, or `extensions/integrations/<slug>/`.
- Each extension directory contains exactly one `formula.yaml`, one `README.md` (rendered on the website), and an optional `logo.svg`.
- The `index/` directory is auto-generated and should not be hand-edited.

### 4.3 Formula Schema

The formula is the core metadata unit. It is validated against `schemas/formula-v1.json` on every PR.

**Extension types.** `metadata.type` selects one of three types, and the formula carries exactly one matching type-specific block under `spec`:

| `metadata.type` | Block | What it is | Example |
|---|---|---|---|
| `provider` | `spec.provider` | A database operator integration that reconciles `Instance`s (spec 001). | `percona-server-mongodb` |
| `plugin` | `spec.plugin` | Extends OpenEverest itself — UI, CLI, or backend API (spec 003). | `sql-browser` |
| `integration` | `spec.integration` | Connects OpenEverest to an external system. The first `area` is `monitoring`: the chart installs one or more `MonitoringClass`es and the controller that fulfils them. | `monitoring-prometheus` |

Integrations are grouped by `spec.integration.area`. Each area has its own required sub-block (`spec.integration.monitoring` for `area: monitoring`); new areas (secrets/KMS, identity, logging, alerting, backup storage, …) are added by extending the `area` enum with a matching block, without changing existing entries.

> **Naming note.** Core also uses the word "integration" in `Provider.spec.monitoring.integrations`, which lists *operator-native* monitoring integrations (e.g. `pmm` built into the Percona operators). In the hub, `integration` is an extension type; a hub integration that relies on an operator-native one refers to it as `spec.integration.monitoring.nativeIntegration`.

```yaml
# extensions/providers/percona-server-mongodb/formula.yaml
apiVersion: hub.openeverest.io/v1
kind: Extension

metadata:
  # Globally unique slug. Must match the directory name.
  name: percona-server-mongodb
  # Extension type discriminator.
  type: provider  # provider | plugin | integration
  displayName: "Percona Server for MongoDB"
  description: |
    Production-ready MongoDB clusters powered by the Percona Operator.
    Supports replica sets and sharded topologies.
  categories:
    - database
    - mongodb
  keywords:
    - nosql
    - document-store
    - percona
  homepage: https://github.com/openeverest/provider-percona-server-mongodb
  sourceRepo: https://github.com/openeverest/provider-percona-server-mongodb
  license: Apache-2.0
  # Author-declared lifecycle stage. Defaults to `alpha` when omitted.
  # Orthogonal to channels (release cadence) and to `health` (operational status).
  maturity: stable  # alpha | beta | stable | deprecated
  # Distribution mode. Defaults to `public` when omitted.
  # `gated` extensions are listed in the catalog for discovery but cannot be
  # installed without contacting the vendor first (license key, private
  # registry credentials, partner agreement, etc.). Orthogonal to `maturity`,
  # `verified`, and `health`. See `spec.gated` for the vendor CTA payload.
  access: public  # public | gated
  maintainers:
    - name: "OpenEverest Team"
      email: "maintainers@openeverest.io"
      github: "openeverest"
  # Relative path to logo file in this directory.
  icon: ./logo.svg
  # Annotations for arbitrary metadata (future use, UI hints, etc.)
  annotations: {}

spec:
  # --- Type-specific block (exactly one of `provider`, `plugin`, or `integration`,
  #     matching metadata.type; see the integration example below) ---
  provider:
    # Must match the Provider CR .metadata.name deployed by this chart.
    providerName: percona-server-mongodb
    supportedEngines:
      - mongodb

  # plugin:
  #   contributes:
  #     ui: true
  #     cli: false
  #     backend: true
  #   extensionPoints:
  #     - database-detail-tab
  #     - navigation-sidebar

  # --- Compatibility constraints ---
  compatibility:
    # Semver range of compatible OpenEverest core versions.
    openeverest: ">=2.0.0 <3.0.0"
    # Minimum Kubernetes version.
    kubernetes: ">=1.27"

  # --- Capability matrix (optional, free-form annotations) ---
  # Advertises what this extension supports. Values may be scalar
  # (string/bool/number) or arrays of strings. Keys are free-form; see
  # docs/CAPABILITIES.md in the hub repo for the recommended vocabulary.
  # Dot-namespaced keys are a convention for grouping, not enforced.
  capabilities:
    ha: true
    ha.topologies: [replicaset, sharded]
    backups: true
    backups.types: [full, incremental]
    backups.destinations: [s3, gcs, azure]
    pitr: true
    pitr.minRpo: "5m"
    scaling.vertical: true
    scaling.horizontalRead: true
    monitoring.prometheus: true
    monitoring.pmm: true
    encryption.atRest: true
    encryption.inTransit: true

  # --- Artifact references ---
  artifacts:
    # Helm chart artifact (required for providers; optional for UI-only plugins).
    chart:
      defaultChannel: stable
      channels:
        stable:
          ref: oci://ghcr.io/openeverest/charts/provider-percona-server-mongodb
          version: "0.7.2"
          digest: "sha256:a1b2c3d4e5f6..."
        edge:
          ref: oci://ghcr.io/openeverest/charts/provider-percona-server-mongodb
          version: "0.8.0-rc1"
          digest: "sha256:f6e5d4c3b2a1..."

    # Frontend JS bundle (optional; for generic plugins with UI contribution).
    frontend:
      defaultChannel: stable
      channels:
        stable:
          ref: oci://ghcr.io/openeverest/plugins/sql-browser-ui
          version: "0.3.1"
          digest: "sha256:..."
          # Subresource integrity hash for browser verification.
          integrity: "sha512-..."

  # --- Supply-chain verification (optional in v1, format-ready) ---
  verification:
    cosign:
      issuer: https://token.actions.githubusercontent.com
      identityRegexp: "^https://github.com/openeverest/.*"
    sbom: "oci://ghcr.io/openeverest/sbom/provider-psmdb@sha256:..."
    slsaProvenance: "oci://ghcr.io/openeverest/provenance/provider-psmdb@sha256:..."

  # --- Gated-access details (required when metadata.access == gated) ---
  # Example (this extension is public, so the block is commented out):
  # gated:
  #   contactUrl: "https://acme.example.com/openeverest/request-access"
  #   instructions: "Enterprise license required. Contact sales for a trial."
  #   provider: "Acme Corp"

  # --- Install configuration ---
  install:
    # Companion charts or tools that must be installed before this extension's
    # Helm chart. Surfaced by the hub UI and `everestctl extension info`.
    prerequisites:
      - name: cert-manager
        description: "Required by this provider to issue webhook TLS certificates."
        installUrl: https://cert-manager.io/docs/installation/helm/
        # Optional Helm coordinates used to generate a copy-paste install command.
        helm:
          oci: oci://quay.io/jetstack/charts/cert-manager
          version: "v1.16.2"
          namespace: cert-manager
          createNamespace: true
          defaultValues:
            crds.enabled: "true"
    helm:
      releaseName: provider-percona-server-mongodb
      namespace: openeverest-system
      # Optional: pointer to a published values.schema.json for UI form rendering.
      valuesSchema: "oci://ghcr.io/openeverest/charts/provider-percona-server-mongodb-values-schema@sha256:..."
      # Default Helm values applied on install (user can override).
      defaultValues: {}
```

**Integration example.** An integration uses the same `metadata`, `compatibility`, `artifacts`, and `install` fields; only the type-specific block differs. `spec.install.prerequisites` is reused to describe the external system the integration connects to:

```yaml
# extensions/integrations/monitoring-prometheus/formula.yaml
apiVersion: hub.openeverest.io/v1
kind: Extension

metadata:
  name: monitoring-prometheus
  type: integration
  displayName: "Prometheus"
  description: |
    Send the metrics of OpenEverest database instances to a Prometheus run by
    the Prometheus Operator.
  categories: [monitoring, observability]
  homepage: https://github.com/openeverest/monitoring-prometheus
  sourceRepo: https://github.com/openeverest/monitoring-prometheus
  license: Apache-2.0
  maturity: alpha
  maintainers:
    - github: "openeverest"
  icon: ./logo.svg

spec:
  integration:
    # Required. Integration area; selects the area-specific block below.
    area: monitoring  # enum: [monitoring]
    # Required when area == monitoring.
    monitoring:
      # Required, at least one: MonitoringClass names the chart installs (DNS-1123 labels).
      classes: [prometheus]
      # Required, at least one: how the classes are fulfilled.
      executionModes: [ExtensionManaged]  # ProviderManaged | ExtensionManaged
      # Optional. What a provider's components must expose (ExtensionManaged).
      requires:
        metrics: true      # components expose OpenMetrics
        connection: false  # components accept native-protocol connections from agents (e.g. Coroot)
      # Optional. For ProviderManaged classes: the operator-native integration
      # matched against Provider.spec.monitoring.integrations (e.g. `pmm`).
      # nativeIntegration: pmm

  compatibility:
    openeverest: ">=2.0.0-dev.5"

  artifacts:
    chart:
      defaultChannel: stable
      channels:
        stable:
          ref: oci://ghcr.io/openeverest/charts/monitoring-prometheus
          version: "0.1.0"
          digest: "sha256:..."

  install:
    helm:
      releaseName: monitoring-prometheus
      namespace: everest-system
    # For integrations, prerequisites describe the external system.
    prerequisites:
      - name: Prometheus Operator
        description: "Renders the generated PodMonitors; a Prometheus must select them."
        installUrl: https://github.com/prometheus-community/helm-charts/tree/main/charts/kube-prometheus-stack
        helm:
          oci: oci://ghcr.io/prometheus-community/charts/kube-prometheus-stack
          namespace: monitoring
          createNamespace: true
```

**Field rules:**

| Field | Required | Notes |
|-------|----------|-------|
| `metadata.name` | Yes | Must match directory name; globally unique; `[a-z0-9][a-z0-9-]*` |
| `metadata.type` | Yes | `provider`, `plugin`, or `integration` |
| `metadata.displayName` | Yes | Human-readable, max 64 chars |
| `metadata.description` | Yes | Max 500 chars |
| `metadata.license` | Yes | Valid SPDX identifier |
| `metadata.maturity` | No | One of `alpha`, `beta`, `stable`, `deprecated`. Defaults to `alpha`. Independent of channels (release cadence) and of `health` (operational status). |
| `metadata.access` | No | One of `public`, `gated`. Defaults to `public`. When `gated`, the catalog surfaces a vendor CTA instead of install instructions (§4.5). |
| `metadata.maintainers` | Yes | At least one entry with `github` handle |
| `spec.provider`, `spec.plugin`, or `spec.integration` | Yes | Exactly one, matching `metadata.type`. The other two are forbidden. |
| `spec.integration.area` | Conditional | Required when `metadata.type == integration`. Enum: `monitoring` (more areas added later). Selects the required area-specific block. |
| `spec.integration.monitoring` | Conditional | Required when `area == monitoring`. No additional properties. |
| `spec.integration.monitoring.classes` | Conditional | Required, ≥ 1. `MonitoringClass` names the chart installs; each a DNS-1123 label. |
| `spec.integration.monitoring.executionModes` | Conditional | Required, ≥ 1. Each `ProviderManaged` or `ExtensionManaged`, mirroring core's `MonitoringClass` execution modes. |
| `spec.integration.monitoring.requires` | No | `ExtensionManaged` only: what a provider's components must expose. Optional booleans `metrics` (OpenMetrics endpoint) and `connection` (native-protocol connections from agents, plus pod annotations). No additional properties. |
| `spec.integration.monitoring.nativeIntegration` | No | `ProviderManaged` only: the operator-native integration name matched against `Provider.spec.monitoring.integrations` (e.g. `pmm`). |
| `spec.compatibility.openeverest` | Yes | Valid semver range |
| `spec.capabilities` | No | Free-form `string -> scalar \| string[]` map advertising extension features. No taxonomy enforced in v1; see `docs/CAPABILITIES.md` for the recommended vocabulary. |
| `spec.artifacts.chart` | Conditional | Required unless `metadata.type == plugin` AND `spec.plugin.contributes.ui == true` AND all other contributes are false |
| `spec.artifacts.frontend` | Conditional | Required when `spec.plugin.contributes.ui == true` |
| `spec.artifacts.*.channels.*.digest` | Yes | SHA-256 OCI manifest digest |
| `spec.verification` | No | Optional in v1 |
| `spec.gated` | Conditional | Required iff `metadata.access == gated`. Must set `contactUrl` (valid URL). Optional `instructions` (≤ 200 chars) and `provider` (display name). |
| `spec.install.prerequisites` | No | Optional list of companion charts/tools required before this extension's chart. Each entry needs `name`; optional `description`, `installUrl` (docs link), and a `helm` block (`oci` + `namespace` required; optional `version`, `createNamespace`, `defaultValues`) used to render an install command. Surfaced in the hub UI drawer and `everestctl extension info`. For integrations, this describes the external system the integration connects to (e.g. the Prometheus Operator, a PMM server). |
| `spec.install.helm.namespace` | Yes | Must be `openeverest-system` for providers |

### 4.4 Generated Index

On every merge to `main`, a GitHub Action regenerates `index/index.json`:

```json
{
  "apiVersion": "hub.openeverest.io/v1",
  "kind": "ExtensionIndex",
  "metadata": {
    "catalogId": "openeverest-official",
    "generatedAt": "2026-05-18T12:00:00Z",
    "schemaVersion": "v1",
    "totalExtensions": 42
  },
  "extensions": [
    {
      "name": "percona-server-mongodb",
      "type": "provider",
      "displayName": "Percona Server for MongoDB",
      "description": "...",
      "categories": ["database", "mongodb"],
      "keywords": ["nosql", "document-store", "percona"],
      "homepage": "https://...",
      "sourceRepo": "https://...",
      "license": "Apache-2.0",
      "icon": "https://hub.openeverest.io/extensions/providers/percona-server-mongodb/logo.svg",
      "verified": true,
      "health": "healthy",
      "maturity": "stable",
      "access": "public",
      "compatibility": {
        "openeverest": ">=2.0.0 <3.0.0",
        "kubernetes": ">=1.27"
      },
      "capabilities": {
        "ha": true,
        "ha.topologies": ["replicaset", "sharded"],
        "backups": true,
        "backups.types": ["full", "incremental"],
        "pitr": true,
        "pitr.minRpo": "5m",
        "scaling.vertical": true,
        "monitoring.prometheus": true,
        "encryption.atRest": true,
        "encryption.inTransit": true
      },
      "integration": null,
      "channels": {
        "chart": {
          "default": "stable",
          "stable": { "version": "0.7.2", "digest": "sha256:a1b2..." },
          "edge": { "version": "0.8.0-rc1", "digest": "sha256:f6e5..." }
        }
      },
      "install": {
        "helm": {
          "releaseName": "provider-percona-server-mongodb",
          "namespace": "openeverest-system"
        },
        "prerequisites": [
          {
            "name": "cert-manager",
            "description": "Required by this provider to issue webhook TLS certificates.",
            "installUrl": "https://cert-manager.io/docs/installation/helm/"
          }
        ]
      },
      "lastUpdated": "2026-05-10T08:30:00Z"
    }
  ]
}
```

Properties:
- **`catalogId`** — identifies this catalog for federation (multiple sources can coexist in the resolver).
- **`verified`** — computed from the verified-publisher policy (§4.6).
- **`health`** — one of `healthy`, `degraded`, `broken`, `deprecated`; computed by the healthcheck workflow (§4.7).
- **`maturity`** — author-declared lifecycle stage from the formula (`alpha`, `beta`, `stable`, `deprecated`). Always emitted; the index applies the `alpha` default when the formula omits the field.
- **`access`** — distribution mode from the formula (`public`, `gated`). Always emitted; the index applies the `public` default when the formula omits the field. When `gated`, the entry also carries a `gated` object copied verbatim from `spec.gated` (`contactUrl`, optional `instructions`, optional `provider`).
- **`capabilities`** — verbatim copy of `spec.capabilities` from the formula. Emitted only when non-empty.
- **`integration`** — verbatim copy of `spec.integration` for `type: integration` entries (e.g. `{"area": "monitoring", "monitoring": {"classes": ["prometheus"], "executionModes": ["ExtensionManaged"], "requires": {"metrics": true}}}`); `null` for providers and plugins. Lets the CLI and UI filter and describe integrations without fetching the formula.
- **`install.prerequisites`** — verbatim copy of `spec.install.prerequisites` from the formula. Emitted only when non-empty; consumers (hub UI, `everestctl`) surface these before the install step.
- **Signed** — `index.json.sig` is a cosign keyless signature (Sigstore transparency log) so consumers can verify the index hasn't been tampered with.

The index is hosted via **GitHub Pages** at `https://hub.openeverest.io/index.json` (or equivalent custom domain).

### 4.5 Distribution & Runtime Install Flow

```mermaid
sequenceDiagram
    participant User
    participant CLI as everestctl / UI
    participant Index as Hub Index (GitHub Pages)
    participant OCI as OCI Registry (ghcr.io)
    participant K8s as Kubernetes Cluster

    User->>CLI: extension install percona-server-mongodb
    CLI->>Index: GET /index.json (cached, TTL-based)
    Index-->>CLI: Extension metadata + channel digests
    CLI->>CLI: Resolve: stable channel → oci://...@sha256:a1b2...
    CLI->>CLI: Check compatibility (openeverest version, k8s version)
    CLI->>OCI: Pull Helm chart by digest
    OCI-->>CLI: Chart archive
    CLI->>K8s: helm install (digest-pinned, with defaultValues)
    K8s-->>CLI: Release created
    CLI-->>User: ✓ Installed percona-server-mongodb v0.7.2 (stable)
```

For **generic plugins with a frontend bundle**, an additional step occurs:

```mermaid
sequenceDiagram
    participant CLI as everestctl / UI
    participant OCI as OCI Registry
    participant Core as OpenEverest Core

    CLI->>OCI: Pull frontend bundle by digest (oci://...@sha256:...)
    OCI-->>CLI: JS bundle artifact
    CLI->>Core: Store bundle (PVC / ConfigMap)
    Core->>Core: Serve at /plugins/<name>/ui/...
    Core-->>CLI: Frontend registered
```

**Key behaviors:**

1. **Index caching** — only clients cache `index.json`: `everestctl` and plugin-hub, each with a configurable TTL (default: 1 hour). `everestctl extension update-index` forces a refresh. The OpenEverest API never fetches or caches the index (§4.10).
2. **Compatibility gating** — the resolver refuses to install extensions whose `compatibility.openeverest` range doesn't match the running core version. The UI hides incompatible entries.
3. **Channel selection** — defaults to `defaultChannel`; user can override with `--channel edge`.
4. **Digest pinning** — the exact OCI manifest digest from the formula is used for the pull. No tag resolution occurs at install time. This guarantees the same bits reviewed in the PR are what gets installed.
5. **Installed state** — core keeps no catalog state (no catalog ID, channel, or digest). Plugin-hub reads what's installed from core's public API and compares it with its cached index for upgrade detection (channel head moved) and drift detection; uninstall is done by the client, as install is (§4.10).
6. **Air-gap escape hatch** — the catalog URL is configurable (`everestctl extension catalog add <url>`). OCI refs are mirrorable with standard tools. A future `everestctl extension mirror` command can automate this.
7. **Gated extensions** — entries with `access: gated` appear in the catalog for discovery but skip the install path entirely. The UI and CLI surface a "Contact vendor" CTA pointing at `spec.gated.contactUrl`; no chart reference, version, or command snippet is rendered. `everestctl extension install <gated-name>` hard-fails with a message pointing at `contactUrl`. A future phase may add license-key / private-registry-auth flows on top of the same `spec.gated` block without a schema break.

### 4.6 Trust Model

#### Open submissions

Anyone can submit an extension by opening a PR to `openeverest/hub`. The PR validation workflow enforces:

- `formula.yaml` passes JSON Schema validation.
- `metadata.name` matches directory name and is globally unique.
- `metadata.license` is a valid SPDX identifier.
- All OCI refs in `spec.artifacts` are reachable and the declared digests match.
- `README.md` exists and is non-empty.
- PR is DCO signed-off.

PRs are reviewed by hub maintainers (lightweight review: metadata accuracy, no malicious intent, README quality). There is no code review — the formula is a pointer, not code.

#### Verified-publisher badge

An extension is marked `verified: true` in the index when ALL of the following hold:

1. **Identity match** — the `metadata.maintainers[].github` org/user owns the OCI registry namespace in `spec.artifacts.*.channels.*.ref` (e.g., `ghcr.io/openeverest/*` → `openeverest` GitHub org membership).
2. **Cosign signature present** — at least one channel's artifact has a verifiable cosign signature matching the declared `spec.verification.cosign` identity.
3. **Active maintenance** — no `health: broken` status in the last 30 days (see §4.7).
4. **Source repo accessible** — `metadata.sourceRepo` resolves and is not archived. **Skipped when `metadata.access == gated`**, since gated extensions may legitimately keep their source repository private.

Verification is **computed**, not manually granted. The healthcheck workflow (§4.7) re-evaluates criteria continuously. The badge is revoked automatically when criteria stop holding.

#### Maturity, verification, and health

The hub surfaces three orthogonal trust signals. Keeping them separate avoids overloading any single field and lets each evolve independently:

- **`maturity`** — author-declared lifecycle stage of the extension as a whole (`alpha`, `beta`, `stable`, `deprecated`). Lives in `metadata.maturity`. Independent of channels: a brand-new provider can publish a `stable` channel (latest released bits) while still declaring `maturity: alpha` (early in its lifecycle). The CLI gates non-`stable` installs behind `--allow-prerelease` (§4.9) so users do not accidentally adopt experimental extensions.
- **`verified`** — computed supply-chain trust signal (identity match between maintainer and OCI namespace, cosign signature present, active maintenance, accessible source repo). Independent of maturity: a `stable` extension that loses its cosign signature drops to `verified: false` without changing its declared maturity.
- **`health`** — current operational status from the daily healthcheck (`healthy`, `degraded`, `broken`, `deprecated`). Independent of both: a `stable`, `verified: true` extension can still go `health: broken` if its OCI artifacts become unreachable.

A composed "production-ready" derived signal — e.g., `productionReady: true` when `maturity == stable` && `verified == true` && `health == healthy` && a category-appropriate minimum capability set is satisfied — is intentionally deferred. The three signals above are the building blocks; once they stabilise in production, a future spec revision can add the derived badge without changing the formula schema.

#### Federation readiness

The index format carries a `catalogId`. The CLI/UI can register multiple catalog URLs:

```bash
everestctl extension catalog add https://partner.example.com/hub/index.json
everestctl extension catalog list
everestctl extension catalog remove partner
```

In v1, only the official catalog is configured by default. The schema and resolver are ready for multiple catalogs without breaking changes.

### 4.7 Healthcheck & Lifecycle

A scheduled GitHub Action (daily) verifies for each listed extension:

| Check | Passes when |
|-------|-------------|
| OCI digest reachability | All channel refs pull successfully |
| Cosign signature validity | Signature still verifies (key not revoked) |
| Source repo liveness | `metadata.sourceRepo` returns HTTP 200, repo not archived |

Results are written to the index as `health`:

| Status | Meaning |
|--------|---------|
| `healthy` | All checks pass |
| `degraded` | Source repo archived OR cosign check fails, but OCI refs still pull |
| `broken` | OCI refs unreachable — extension cannot be installed |

**Deprecation flow:**
- After 7 consecutive days of `broken` status → automated PR moves the formula to an `extensions/_deprecated/` directory and sets `metadata.maturity: deprecated` on the formula, keeping the author-declared lifecycle stage in sync with the operational state.
- Deprecated extensions remain in the index with `health: deprecated` and a `deprecatedAt` timestamp. They are hidden by default in the UI/CLI but can be shown with `--include-deprecated`.
- Formulas are never deleted from git history — preserves audit trail.

### 4.8 Supply-Chain Story (v1: Documented Best Practices)

The `spec.verification` block is present in the schema from day one. In v1, it is optional and not enforced at install time. A `docs/SUPPLY-CHAIN.md` guide documents:

1. **Sign with cosign keyless** from GitHub Actions OIDC (zero-key management burden for authors).
2. **Publish SBOM** as an OCI referrer (CycloneDX or SPDX).
3. **Emit SLSA provenance** via `slsa-github-generator`.
4. **Pin all container image digests** inside the Helm chart (not just tags).

A future spec can flip verification fields to required, enforce signature verification at install time, and reject unsigned artifacts. The format won't need to change.

### 4.9 CLI & UI Surface

#### CLI (`everestctl extension`)

```
everestctl extension search <query>              # Search by name, keyword, category
  --type <type>                                  # Filter by type (provider|plugin|integration)
  --maturity <level>                             # Filter by maturity (alpha|beta|stable|deprecated)
  --capability <key[=value]>                     # Filter by capability key/value (repeatable)
everestctl extension info <name>                 # Show metadata, maturity, capabilities, channels, compatibility
everestctl extension install <name>              # Install from default channel
  --channel <channel>                            # Override channel
  --version <version>                            # Pin specific version within channel
  --values <file>                                # Custom Helm values
  --dry-run                                      # Show what would be installed
  --allow-prerelease                             # Required to install extensions with maturity alpha or beta
everestctl extension list                        # List installed extensions; includes Type and Maturity columns
  --type <type>                                  # Filter by type, e.g. --type integration
everestctl extension upgrade <name>              # Upgrade to channel head
  --all                                          # Upgrade all installed
everestctl extension uninstall <name>            # Remove extension and cleanup
everestctl extension update-index                # Force index refresh

# Catalog management (federation hook)
everestctl extension catalog list                # Show configured catalog URLs
everestctl extension catalog add <url>           # Add a catalog source
everestctl extension catalog remove <name>       # Remove a catalog source
```

Maturity gating: when the resolved extension has `maturity: alpha` or `maturity: beta`, `extension install` refuses to proceed unless `--allow-prerelease` is set, and prints a one-line explanation of what the user is opting into. `maturity: deprecated` extensions install without the flag but emit a stronger warning and require interactive confirmation in TTY mode. `--allow-prerelease` is one flag covering both `alpha` and `beta` — finer-grained gating can be added later if it becomes necessary.

#### UI (Extensions page)

- **Browse** — grid/list view of available extensions with category filters, search, type tabs (Providers / Plugins / Integrations), maturity badge on each card, maturity filter chip (default hides `alpha` and `deprecated`), a "Gated" badge on cards where `access == gated`, an "Include gated" filter toggle (default on), and capability filter facets auto-populated from observed keys in the index.
- **Detail** — extension page showing description, README, channels, version history, verification status, compatibility, maturity badge with explanatory tooltip, and a capability matrix table rendered from `capabilities`. Integration pages also show the area and its details (for monitoring: the `MonitoringClass`es installed, execution modes, provider requirements, and native integration) and list the external-system prerequisites before the install action.
- **Install** — one-click install with channel selector and optional values override (rendered from `valuesSchema` if available). When the extension's maturity is `alpha`, `beta`, or `deprecated`, the install modal explicitly surfaces this and requires the user to confirm before proceeding. When `access == gated`, the install section is replaced with a **"Contact vendor"** primary button linking to `gated.contactUrl` plus the optional `instructions` text and "Provided by {provider}" line; no chart reference, version, channel selector, or command snippet is rendered.
- **Installed** — list of installed extensions with current version, channel, available upgrades, maturity, and health status.
- **Upgrade** — one-click upgrade to channel head with diff preview.

### 4.10 Core Boundary

**Core depends on nothing in plugin-hub or the catalog.** Plugin-hub uses core's public API, like any other client. Core never fetches, caches, or reads `index.json`, never calls plugin-hub, and has no CRD or controller that carries catalog state (catalog ID, channel, digest, available upgrade). Core keeps working, air-gapped, with plugin-hub not installed. This follows spec 009 §8, which keeps privileged, internet-capable code out of core: installing and upgrading extensions needs cluster-admin and registry or internet access. Any future install or lifecycle controller follows the same rule: it ships outside core and uses core's public API.

An earlier draft of this spec added an `InstalledExtension` CRD with a reconciler in core that compared installed digests with the cached index. It is dropped (openeverest/openeverest#4017). Plugin-hub owns that work instead:

- **Upgrade and drift detection** — compare what's installed, read from core's public API, with the current channel head in plugin-hub's cached index, and surface it on the Installed and Upgrade views (§4.9).
- **Uninstall cleanup** — done by the client that runs the uninstall (`everestctl` or plugin-hub): Helm uninstall plus frontend bundle removal.

**Identity and discovery.** Core learns an installed extension's identity from its own CRs, not from the catalog: `Provider` and `Plugin` carry a display name, description, vendor, and an inline `iconData` (openeverest/openeverest#4015). Core links to discovery of extensions that aren't installed yet only through enabled plugins that declare an `extensionCatalog` extension point, such as plugin-hub (openeverest/openeverest#4016).

### 4.11 Compatibility & Resolution Rules

1. **Semver gating** — `compatibility.openeverest` is checked against the running core version at install and upgrade time. Incompatible extensions are rejected with a clear error.
2. **Channel pinning** — install records the exact digest. The extension stays at that version until the user explicitly upgrades.
3. **Upgrade** — resolves current channel head from the index; if the digest differs from installed, the upgrade is available. Pulls and installs the new digest.
4. **Downgrade** — explicit `--version` flag allows installing an older version from the same channel (if the author still lists it, or user provides direct OCI ref). A warning is shown.
5. **Multiple channels** — a user can switch channels (`everestctl extension install <name> --channel edge`); this is treated as a fresh install of that channel's head.
6. **Integration ↔ provider compatibility** — whether an integration works with a given provider is decided by core at runtime, not by the hub. For monitoring, core computes it per Provider from `Provider.spec.monitoring` and publishes it in `MonitoringClass.status.providers` (which providers can use the class and in which execution mode). The hub only advertises the integration's side of the contract — `requires.metrics`, `requires.connection`, and `nativeIntegration` — so users can anticipate compatibility before installing. Computing a full provider × integration compatibility matrix in the hub would require providers to publish matching monitoring capabilities in their formulas; this is future work (§7).

### 4.12 Author Publishing Workflow

```mermaid
flowchart LR
    A[Author releases<br/>new chart version] --> B[Author's CI pushes<br/>to OCI registry + signs]
    B --> C[Author opens PR<br/>to openeverest/hub<br/>bumping digest in formula]
    C --> D[Hub CI validates:<br/>schema, digest, reachability]
    D --> E[Maintainer merges]
    E --> F[Index rebuilt,<br/>site updated]
    F --> G[Users see new version<br/>in CLI/UI]
```

For high-velocity authors, a **GitHub Action template** is provided that automatically opens a PR to `openeverest/hub` when a new release is tagged in the source repo. This keeps the formula in sync without manual intervention.

## 5. Definition of Done

### Phase 1 — Developer Preview

* [ ] `openeverest/hub` repository exists with simplified formula files for at least one provider (`percona-server-mongodb`) and a `README.md` describing how to submit an extension.
* [ ] The first published `formula.yaml` includes `metadata.maturity` and a non-empty `spec.capabilities` block.
* [ ] A GitHub Action regenerates `index.json` on every push to `main` and publishes it via GitHub Pages. The index emits `maturity` (with `alpha` default applied when the formula omits the field) and emits `capabilities` verbatim when non-empty.
* [ ] `everestctl extension list` fetches `index.json` and prints a table of available extensions, including a `Maturity` column.
* [ ] `everestctl extension info <name>` prints metadata (including `Maturity`), a `Capabilities` key/value table, and the exact copy-paste `helm install` command.
* [ ] A developer can discover and manually install a provider end-to-end using only the two CLI commands above.

### Full Solution

* [ ] `openeverest/hub` repository exists with:
  * `schemas/formula-v1.json` (JSON Schema)
  * `extensions/providers/percona-server-mongodb/formula.yaml` (first entry)
  * PR validation workflow (schema + digest reachability + naming)
  * Index generation workflow (builds `index.json`, deploys to GitHub Pages)
  * Healthcheck workflow (scheduled daily)
* [ ] Browseable website deployed at `hub.openeverest.io` (or equivalent), rendering README, metadata, and logos for each extension.
* [ ] `everestctl extension search|info|install|list|upgrade|uninstall` commands implemented and documented.
* [ ] OpenEverest UI Extensions page implemented (browse, detail, install, installed list, upgrade).
* [ ] Plugin-hub detects available upgrades from core's public API and its cached index. Core has no `InstalledExtension` CRD or catalog-reading controller, and works with plugin-hub not installed (§4.10).
* [ ] Provider `percona-server-mongodb` published as the first formula and installable end-to-end via CLI and UI.
* [ ] At least one generic plugin with a frontend bundle published and installable end-to-end (validates the frontend-OCI path).
* [ ] Monitoring integrations (`monitoring-pmm`, `monitoring-prometheus`, `monitoring-coroot`) published under `extensions/integrations/` with a `spec.integration` block validated by `schemas/formula-v1.json`, and the index emits the `integration` field.
* [ ] `everestctl extension search|list` support `--type provider|plugin|integration`, and the UI Extensions page has an Integrations tab.
* [ ] `docs/PUBLISHING.md` written — step-by-step guide for extension authors.
* [ ] `docs/VERIFIED-PUBLISHER.md` written — criteria and process for earning the badge.
* [ ] `docs/SUPPLY-CHAIN.md` written — best practices for signing and attestation.
* [ ] `docs/CAPABILITIES.md` written — recommended (non-binding) capability vocabulary covering at least database, storage, LLM, and observability categories.
* [ ] `everestctl extension install` enforces `--allow-prerelease` for `alpha`/`beta` maturity and emits a stronger warning for `deprecated`.
* [ ] `everestctl extension search` supports `--maturity` and `--capability` filters.
* [ ] UI Extensions page renders maturity badges, maturity filter chip, capability filter facets, and a capability matrix on each extension's detail page.
* [ ] GitHub Action template provided for automated formula PRs on release.

## 6. Alternatives Considered

| Alternative | Summary | Why not chosen |
|---|---|---|
| **Artifact Hub only** | Publish extensions to the existing CNCF Artifact Hub and link out from OpenEverest | No in-product integration; can't control UX; loses OpenEverest-specific metadata (topology info, compatibility ranges); no in-product install flow |
| **OLM-style centralized catalog image** | Bundle all extension metadata into a single container image, rebuild on every change | Over-engineered; monolithic rebuild on every PR; doesn't fit generic plugins; high operational burden for a young ecosystem |
| **Fully centralized hub (Docker Hub model)** | OpenEverest hosts all artifacts, provides a full registry | Significant infrastructure (storage, CDN, auth, availability); hosting liability; locks authors into our registry; doesn't scale without dedicated ops team |
| **Chart-repo index references (no digest pinning)** | Formula points at a Helm repo URL; versions resolve dynamically at install time | Mutable: author can replace `v1.2.3` with different bits without review; no integrity guarantee; verification becomes a runtime problem; breaks air-gap reproducibility |
| **External CDN for frontend bundles** | Plugin frontends served from third-party CDNs | Air-gap hostile; supply-chain weak (CDN can swap content); browser pulls from third-party origin (CSP/privacy concerns); link rot |
| **No hub — just documentation** | Document known extensions in a markdown file; users `helm install` manually | Doesn't scale; no programmatic discovery; no install automation; no trust signals; high user friction |

## 7. Open Questions

1. **InstalledExtension CRD API group** — answered: there is no `InstalledExtension` CRD; core keeps no catalog state (§4.10).

2. **Frontend bundle storage** — PVC (durable, requires StorageClass), ConfigMap (size-limited to 1MiB, simple), in-memory cache (lost on restart), or stream-from-OCI-on-demand (stateless but cold-start on every pod restart)? Likely PVC with ConfigMap fallback for tiny bundles.

3. **GitOps story** — should `everestctl` emit an `extensions.lock` file that users commit to their infra repo for reproducible installs? Digest pinning already makes installs deterministic, but a lockfile would make the set of installed extensions declarative and diffable.

4. **Multi-tenancy / namespace scoping** — are extensions always cluster-wide, or can they be scoped per namespace? Providers are naturally cluster-scoped (they reconcile across namespaces). Generic plugins may want namespace isolation. Defer to spec 003 runtime model?

5. **CNCF governance intersection** — how does the verified-publisher process intersect with eventual CNCF governance for OpenEverest? Who are the hub maintainers? Is there a formal TSC approval for "official" extensions?

6. **Install telemetry** — should we count installs (opt-in) to surface popularity? Where does that data live? Privacy implications?

7. **Breaking changes between extension versions** — how does the hub signal backward-incompatible upgrades? Should `channels` carry a `breakingFrom` field? Should the UI require explicit confirmation?

8. **Extension dependencies** — what if a plugin requires a specific provider to be installed (e.g., an AI copilot that only works with MongoDB)? Should the formula declare `requires: [percona-server-mongodb]`? Deferred for v1 but format should reserve the field.

9. **Private extensions** — enterprises may want internal extensions not published to the public hub. The federation model (`catalog add`) supports this, but should we provide more guidance on running a private hub instance?

10. **Index size at scale** — with hundreds of extensions, `index.json` could grow large. Should we support paginated/filtered index endpoints, or is a single JSON file sufficient for the foreseeable future?

11. **`metadata.maturity` default** — should the field default to `alpha` (opt-in to higher claims, friendly to early-stage authors, current proposal) or be required with no default (forces authors to think about it explicitly at submission time)?

12. **Capability vocabulary promotion** — when should the recommended vocabulary in `docs/CAPABILITIES.md` get promoted to a validated, category-scoped taxonomy? Phase 5 healthcheck-driven verification is the natural moment (e.g., scrape chart for backup CRDs to corroborate `backups: true`).

13. **Maturity downgrade notification** — should maturity downgrades (e.g., `stable` → `beta`) trigger a consumer-facing notification on already-installed extensions via plugin-hub's upgrade detection (§4.10)? Or is the next-upgrade-attempt warning sufficient?

14. **Gated-extension automation** — the current design stops at a "Contact vendor" CTA. Follow-up questions: (a) should `spec.gated` grow a `licenseKeyEndpoint` for the vendor to validate a key entered in the UI, (b) should a `pullSecretRef` field be added so a resolved key can inject a Kubernetes `imagePullSecret` for a private OCI chart, (c) should `everestctl` add a `--gated-acknowledged` escape hatch for users who have obtained credentials out-of-band? All three fit on the existing block without a schema break.

15. **Hub-side integration compatibility matrix** — core computes provider ↔ integration compatibility at runtime (§4.11). To show a matrix in the hub before anything is installed, provider formulas would need a richer capability declaration mirroring `Provider.spec.monitoring` (component types exposing metrics or accepting connections, supported native integrations and agent versions). Should that be a structured `spec.provider.monitoring` block, or stay in free-form `capabilities`? Deferred until the monitoring API stabilises.

16. **Further integration areas** — which areas come next (secrets/KMS, identity, logging, alerting, backup storage), and does each need its own area-specific block, or can some be described by `categories` and `prerequisites` alone?

17. **Integration prerequisites automation** — should `everestctl extension install` offer to install an integration's external system from `spec.install.prerequisites[].helm`, or keep it informational? Installing a monitoring backend is usually an operator decision outside OpenEverest.

## 8. References

* [Spec 001 — Plugins Architecture (Providers)](./001-plugins-architecture.md)
* [Spec 003 — Generic Plugins (Extensions)](./003-generic-plugins.md)
* [Spec 009 — Provider Upgrades](./009-provider-upgrades.md) — §8 keeps privileged, internet-capable code out of core
* [openeverest/monitoring-prometheus](https://github.com/openeverest/monitoring-prometheus) — reference monitoring integration (`MonitoringClass` + controller)
* [Homebrew formulae](https://docs.brew.sh/Formula-Cookbook) — pointer model with centralized index
* [Krew plugin index](https://krew.sigs.k8s.io/docs/developer-guide/release/new-plugin/) — YAML manifests in a central git repo
* [Artifact Hub](https://artifacthub.io/) — CNCF metadata hub for Helm, OLM, Krew, etc.
* [OCI Distribution Spec](https://github.com/opencontainers/distribution-spec) — standard for artifact storage
* [Sigstore / cosign](https://docs.sigstore.dev/) — keyless signing and verification
* [SLSA framework](https://slsa.dev/) — supply-chain levels for software artifacts
* [Headlamp plugin system](https://headlamp.dev/docs/latest/development/plugins/) — runtime JS plugin loading
* [Helm OCI support](https://helm.sh/docs/topics/registries/) — `helm push`/`pull` with OCI registries
