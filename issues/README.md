# AR-IMMS Cross-Repo Issue & Backlog Index

Centralized index of pending cross-repository enhancements, deferred contract items, and future governance capabilities.

---

## Status & Taxonomy

- **Statuses:**
  - `PENDING` — Approved roadmap item parked until prerequisite batches are stabilized in production.
  - `DEFERRED` — Intentionally kept at `501 Not Implemented` / `UNIMPLEMENTED` in current contracts until explicitly scheduled.
  - `IN_PROGRESS` — Active implementation across one or more repositories.
  - `DONE` — Shipped and verified against contracts and tests.
- **Categories (Search Tags):**
  - `fleet-ops` — Fleet Operations, Incident-to-Telemetry automation, Ephemeral profiles
  - `cost-governance` — Ingestion volume estimation, cardinality analysis, TCO guardrails
  - `sre-slo` — SLI/SLO definitions, error budgets, burn-rate alerts, on-call escalation
  - `enterprise-governance` — 4-Eyes CAB approval, multi-tenancy, Vault/KMS secret integration
  - `maintenance-realtime` — Maintenance workbench APIs, NATS host ops orchestration, SSE/WS streaming
  - `deferred-contract` — OpenAPI/gRPC fields intentionally returning `501` / `UNIMPLEMENTED`

---

## Master Search Index

### Batch 3 — Differentiation & Governance (`PENDING`)

| ID | Title | Priority | Status | Category | Target Repositories | Spec |
|---|---|---|---|---|---|---|
| `ISSUE-B3-01` | Incident-Driven Ephemeral Debug Mode (TTL Auto-Revert) | `P1` | `PENDING` | `fleet-ops` | `core-backend`, `fleet-manager`, `ar-imms-frontend` | [PENDING-BATCH-3.md](PENDING-BATCH-3.md#issue-b3-01--incident-driven-ephemeral-debug-mode-ttl-auto-revert) |
| `ISSUE-B3-02` | Telemetry Cost & High-Cardinality Gatekeeper | `P1` | `PENDING` | `cost-governance` | `fleet-manager`, `ar-imms-frontend` | [PENDING-BATCH-3.md](PENDING-BATCH-3.md#issue-b3-02--telemetry-cost--high-cardinality-gatekeeper) |
| `ISSUE-B3-03` | SLA/SLO Management, Error Budget & On-Call Escalation | `P2` | `PENDING` | `sre-slo` | `core-backend`, `ar-imms-data-platform`, `ar-imms-frontend` | [PENDING-BATCH-3.md](PENDING-BATCH-3.md#issue-b3-03--slaslo-management-error-budget--on-call-escalation) |
| `ISSUE-B3-04` | Enterprise Governance: 4-Eyes Approval (CAB), Multi-Tenancy & Vault/KMS | `P2` | `PENDING` | `enterprise-governance` | `core-backend`, `fleet-manager`, `telemetry-agent` | [PENDING-BATCH-3.md](PENDING-BATCH-3.md#issue-b3-04--enterprise-governance-4-eyes-approval-cab-multi-tenancy--vaultkms) |
| `ISSUE-B3-05` | Maintenance Activities API & Realtime Fleet Streaming (SSE/WS) | `P2` | `PENDING` | `maintenance-realtime` | `core-backend`, `fleet-manager`, `ar-imms-frontend` | [PENDING-BATCH-3.md](PENDING-BATCH-3.md#issue-b3-05--maintenance-activities-api--realtime-fleet-streaming-ssews) |

### Deferred Contract Boundaries (`DEFERRED`)

| ID | Contract Surface | Priority | Status | Category | Current Behavior | Target Repositories |
|---|---|---|---|---|---|---|
| `ISSUE-DEF-01` | `POST /api/v1/fleet/deployments` (`target_query`) | `P2` | `DEFERRED` | `deferred-contract` | Returns `501` / `UNIMPLEMENTED` (`TARGET_QUERY_DEFERRED`) | `fleet-manager`, `core-backend` |
| `ISSUE-DEF-02` | `POST /api/v1/fleet/deployments/:id/targets/:agentId/rollback` (`atomic_all=true`) | `P3` | `DEFERRED` | `deferred-contract` | Returns `501` / `UNIMPLEMENTED` (`ATOMIC_ALL_ROLLBACK_DEFERRED`) | `fleet-manager`, `core-backend` |
| `ISSUE-DEF-03` | `POST/PATCH /api/v1/fleet/policies` (`remediation_script`) | `P3` | `DEFERRED` | `deferred-contract` | Returns `501` / `UNIMPLEMENTED` (`CUSTOM_REMEDIATION_SCRIPTS_DEFERRED`) | `fleet-manager`, `core-backend` |
| `ISSUE-DEF-04` | Enterprise SAML 2.0 XML SSO | `P3` | `DEFERRED` | `deferred-contract` | OIDC PKCE `S256` is shipped; SAML 2.0 XML deferred | `core-backend`, `ar-imms-frontend` |
