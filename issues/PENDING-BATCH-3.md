# Pending Issues — Batch 3 (Differentiation & Enterprise Governance)

All items below are **parked (`PENDING`)** after completing Batch 1 (Production Hardening) and Batch 2 (Enterprise SRE, HA, Rollout Waves, CEL Policies, `arm64`/Air-gapped/Upgrade, OIDC SSO, and Hash-Chained Audit). Each item spans multiple repositories and should be promoted to implementation only after Batch 1–2 stabilization.

---

## `ISSUE-B3-01` — Incident-Driven Ephemeral Debug Mode (TTL Auto-Revert)

- **Status:** `PENDING`
- **Priority:** `P1`
- **Category:** `fleet-ops`
- **Target Repositories:** `core-backend`, `fleet-manager`, `ar-imms-frontend`
- **Suggested Wave:** Wave 3A

### Problem & Goal
During active incidents, SREs often need high-resolution telemetry (e.g., `5s` scrape intervals, debug logs, 100% trace sampling) for root-cause analysis without leaving expensive debug profiles enabled indefinitely after remediation.

### Scope
1. **Incident War Room Trigger (`core-backend`, `ar-imms-frontend`):** Add a 1-click "Enable Ephemeral Debug Profile" action from an active Incident targeting the affected Asset/Agent(s) with an explicit TTL (e.g., 15–30 minutes).
2. **TTL Assignment Override (`fleet-manager`):** Support time-bounded debug overrides that record `previous_revision_id` and `expires_at`.
3. **Auto-Revert & Audit:** When TTL expires or the Incident transitions to `RESOLVED`/`CLOSED`, automatically revert affected Agents back to their baseline revision and emit centralized `fleet.audit.>` events.

### Definition of Done (DoD)
- Closed-loop workflow: *Alert → Incident → Ephemeral Debug Profile (TTL) → Auto-Revert*.
- Full audit trail in `audit_records` covering activation, expiration/early cancel, and reversion.
- Updated OpenAPI (`fleet-management-v1.openapi.yaml`, `monitoring-incident-v1.openapi.yaml`) and frontend guides.

---

## `ISSUE-B3-02` — Telemetry Cost & High-Cardinality Gatekeeper

- **Status:** `PENDING`
- **Priority:** `P1`
- **Category:** `cost-governance`
- **Target Repositories:** `fleet-manager` (`operations`, `configuration`), `ar-imms-frontend`
- **Suggested Wave:** Wave 3A

### Problem & Goal
Deploying an unguarded OTel Collector configuration across large fleets can trigger sudden ingest spikes or cardinality explosions in Prometheus/Grafana (e.g., unfiltered `container.id`, `pod.uid`, or raw URL/query labels).

### Scope
1. **Ingest Volume Estimator (`fleet-manager`):** Extend `POST /api/v1/fleet/preview` (and Stack Builder compile dry-run) to estimate projected ingest bandwidth (`bytes/min`) based on target node count, scrape intervals, and active receivers/pipelines.
2. **Cardinality Analyzer:** Detect high-cardinality attribute patterns or missing filter/transform/batch processors and return structured warnings before rollout.
3. **UI Gatekeeper (`ar-imms-frontend`):** Surface projected `bytes/min` and cardinality warnings in the Composer and Deployment Pre-flight steps.

### Definition of Done (DoD)
- `POST /api/v1/fleet/preview` returns `estimated_bytes_per_min` and `cardinality_warnings[]`.
- Unfiltered high-cardinality labels (such as `container.id`) trigger actionable warnings prior to deployment.
- Contract and guide documentation updated in `docs/shared`.

---

## `ISSUE-B3-03` — SLA/SLO Management, Error Budget & On-Call Escalation

- **Status:** `PENDING`
- **Priority:** `P2`
- **Category:** `sre-slo`
- **Target Repositories:** `core-backend`, `ar-imms-data-platform`, `ar-imms-frontend`
- **Suggested Wave:** Wave 3B

### Problem & Goal
Enterprise buyers require formal SLI/SLO tracking mapped to physical/logical assets (Racks, Nodes, Services), automated error-budget burn-rate alerting, and integration with external on-call channels.

### Scope
1. **SLI/SLO Domain Model (`core-backend`, `ar-imms-data-platform`):** Define availability, latency, and error-rate objectives linked to Asset/Service Graph entities.
2. **Error Budget & Burn-Rate Engine:** Compute remaining error budget windows and trigger multi-window burn-rate alerts.
3. **On-Call Escalation Connectors:** Deliver escalation notifications via Slack, Microsoft Teams, PagerDuty, or generic signed webhooks.
4. **Dashboard UI (`ar-imms-frontend`):** Display SLA percentage, remaining error budget, and escalation status per Rack/Service.

### Definition of Done (DoD)
- Operators can configure SLO targets per Asset/Service and inspect live SLA % and Error Budget.
- Burn-rate threshold breaches trigger external on-call notifications with audit logging.

---

## `ISSUE-B3-04` — Enterprise Governance: 4-Eyes Approval (CAB), Multi-Tenancy & Vault/KMS

- **Status:** `PENDING`
- **Priority:** `P2`
- **Category:** `enterprise-governance`
- **Target Repositories:** `core-backend`, `fleet-manager`, `telemetry-agent`
- **Suggested Wave:** Wave 3B

### Problem & Goal
Regulated enterprise environments require separation of duties for production changes (Change Advisory Board / 4-eyes approval), strict tenant isolation, and centralized secret management instead of per-host static `collector.env` entries.

### Scope
1. **4-Eyes Approval (CAB):** Production Policy and Bulk Deployment mutations enter `PENDING_APPROVAL` and require a distinct authorized reviewer before execution.
2. **Multi-Tenancy (`Org / Tenant` Isolation):** Scope MongoDB queries, NATS subjects/headers, and RBAC tokens by tenant boundary across `core-backend` and `fleet-manager`.
3. **Vault / KMS Secret Provider (`telemetry-agent` & `core-backend`):** *(Phase 2 baseline complete: pluggable `SecretProvider` chain `env_file` + `file_dir` + lightweight stdlib `vault` KV v2 provider implemented in `telemetry-agent`, and `PlatformSecretsModule` `env`/`*_FILE`/`SECRET_FILES_DIR` implemented in `core-backend`. Remaining: cloud KMS adapters & production Vault AppRole/OIDC auth.)*

### Definition of Done (DoD)
- Production rollout/policy changes cannot self-approve and require peer sign-off.
- Cross-tenant queries return zero cross-org visibility.
- Agent resolves dynamic secrets from Vault/KMS without storing plaintext secrets in Fleet revisions.

---

## `ISSUE-B3-05` — Maintenance Activities API & Realtime Fleet Streaming (SSE/WS)

- **Status:** `DONE` *(PoC baseline shipped & verified on production, 2026-12-31; optional NATS Host Ops remote command dispatch remains out-of-scope for PoC)*
- **Priority:** `P2`
- **Category:** `maintenance-realtime`
- **Target Repositories:** `core-backend`, `fleet-manager`, `ar-imms-frontend`
- **Suggested Wave:** Wave 3A

### Problem & Goal
The Maintenance Workbench UI expects `/api/v1/maintenance-activities*` endpoints and NATS Host Operations orchestration, while Bulk Deployment and Collector Restart views currently rely on HTTP polling.

### Scope
1. **Maintenance Activities Backend (`core-backend`):** Shipped `/api/v1/maintenance-activities*` and `/api/v1/maintenance-windows*` CRUD and lifecycle transitions (Flow 05 BR-01/BR-02/BR-14 opt-in asset lock, QR verification, evidence attachments). Optional NATS Host Ops remote command dispatch is out-of-scope for the PoC baseline.
2. **Realtime Fleet Streaming (`fleet-manager`, `core-backend`, `ar-imms-frontend`):** Shipped unified NATS JetStream-backed SSE endpoint `/api/v1/events/stream` covering `incidents`, `fleet.agents`, `fleet.deployments`, `fleet.operations`, `maintenance`, and `notifications` with anti-buffering headers and immediate heartbeat flush.

### Definition of Done (DoD)
- Maintenance Workbench operates end-to-end against real `core-backend` persistence and NATS Host Ops.
- Bulk Deployment progress and Collector Restart status update in real time in the UI without polling.
