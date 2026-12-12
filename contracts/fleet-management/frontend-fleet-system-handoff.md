# AR-IMMS Fleet Management — Frontend System & API Handoff

**Status:** Synced to implemented `core-backend` and `fleet-manager` codebases (2026-12-10).  
**Companion Contracts:**
- [fleet-identity-inventory-v1.openapi.yaml](../openapi/fleet-identity-inventory-v1.openapi.yaml)
- [fleet-configuration-v1.openapi.yaml](../openapi/fleet-configuration-v1.openapi.yaml)
- [asset-topology.openapi.yaml](../openapi/asset-topology.openapi.yaml)
- [grpc-contract-v1.md](grpc-contract-v1.md)

> **Scope Note:** This document defines system architecture, domain models, state machines, permission rules, and exact HTTP API contracts as implemented in backend services. UI layout structure and component design remain owned by the Frontend team.

---

## 1. System Architecture & Domain Model

### 1.1 End-to-End Architecture

AR-IMMS separates **human authority, business Asset topology, RBAC, and audit** (`core-backend`, NestJS) from **technical Agent identity, credentials, config validation, and OpAMP control** (`fleet-manager`, Go). Frontend clients communicate exclusively with `core-backend` (`/api/v1/*`) — never directly with `fleet-manager`, Restate, or MongoDB.

```mermaid
flowchart LR
    FE["Frontend Client<br/>(Bearer JWT / Browser Session)"] -->|HTTPS REST /api/v1| Core["Core Backend (NestJS)<br/>IAM, Asset Topology, Audit,<br/>Sync Fleet Facade, Restate Cascade"]
    Core -->|mTLS gRPC :18083| Fleet["Fleet Manager (Go)<br/>Identity, Session Registry,<br/>Catalog/Composer, Rollout, Ops"]
    Core <-->|Durable Workflows & Events| Restate["Restate<br/>Unlink, Asset Cascade,<br/>Enrollment Event Delivery"]
    Fleet <-->|Durable Fan-out & Drift| Restate
    Fleet <-->|WSS OpAMP :18082<br/>Bearer + Instance UID| Sup["opamp-supervisor<br/>(Linux / Windows Agent Host)"]
    Sup -->|Process & Config Owner| OTel["ar-imms-otelcol<br/>(OTel Collector Binary)"]
    OTel -->|OTLP/TLS + Bearer :4317| Ingress["OTLP Ingress"]
```

Conceptual industry benchmarks (for domain workflow clarity only):
- **Configuration & Revision Pipeline (cf. Bindplane OP):** Revisions are immutable, content-addressed by SHA-256 of LF-normalized OTel YAML, and validated offline against an embedded `ar-imms-otelcol` binary + SecretGuard before rollout.
- **Policy Precedence & Selector Targeting (cf. Grafana Fleet Management):** Exact-match attribute Policies (`os`, `env`, host tags) continuously converge matching agents unless overridden by an explicit `MANUAL` lock, and multiple conflicting enabled Policies fail safely to `CONFLICT`.
- **Day-2 Telemetry Introspection & Operations (cf. Datadog Fleet Automation):** Live runtime capabilities, bounded telemetry snapshots, zero-network isolated processor previews, redacted error logs, and cooled-down Collector restarts execute remotely over OpAMP without SSH access.

---

### 1.2 Core Domain Entities

| Entity | Authority | Key & Identity Rules |
|---|---|---|
| **Asset** (`NODE`) | `core-backend` (`asset-topology`) | Canonical UUID `id`; lifecycle state `ACTIVE \| MAINTENANCE \| RETIRED`; carries nullable read/query projection `agent_id` (populated only for active Fleet-managed enrollments, cleared atomically with binding revocation). |
| **Invitation** | `fleet-manager` / `core-backend` | Fleet-generated `invitation_id` paired with Core `operation_id` and 600s OTP `invitation_token` (returned **only** on `POST /fleet/invitations` creation/pending replay). Supports ordinary (unregistered Agent) or targeted (`target_agent_id`, revoked Agent on same Node). |
| **Agent** | `fleet-manager` | Canonical lowercase UUIDv4 `agent_id` generated locally by Agent/Supervisor; permanent across re-enrollments on the same Node. |
| **Enrollment** | `fleet-manager` | Immutable UUIDv4 `enrollment_id` identifying a single active/revoked trust generation of an Agent (used as the technical binding key instead of `credential_id`). |
| **Asset Association** | `core-backend` (`agent-management`) | Core business binding record `fleet:<id>` (`asset_association_id`) linking an Asset (`node_id`), `agent_id`, `enrollment_id`, and `association_status` (`ACTIVE \| REVOKED`). |
| **Revision** | `fleet-manager` (`configuration`) | Immutable UUIDv4 `revision_id` with `sha256` deduplication, `source` (`RAW_YAML \| COMPOSER`), `status` (`VALIDATED`), `raw_yaml`, and extracted `required_components` (`[{ kind, type }]`). |
| **Assignment** | `fleet-manager` (`rollout`) | One document per `agent_id` scoped to current `enrollment_id`; tracks ownership (`managed_by`, `owner_id`), hashes (`desired_hash`, `reported_hash`, `effective_hash`), `state`, `previous_revision_id`, and `drift_failures`. |
| **Deployment** | `fleet-manager` (`rollout`) | Immutable bulk rollout target snapshot (max 1,000 `target_agent_ids`), asynchronous fan-out via Restate `BulkDeploymentWorkflow`, `force_override` flag, and per-target convergence/skip state. |
| **Policy** | `fleet-manager` (`rollout`) | Named exact-match flat selector (`Record<string, string>` of 1..16 keys such as `os`, `env`, or host tag keys) bound to `desired_revision_id` and `enabled`. |
| **Operation** | `core-backend` / `fleet-manager` | Tracked async operations: `AGENT_UNLINK` (64-char hex ID), `COLLECTOR_RESTART` (UUIDv4 ID), and Asset lifecycle cascade operations (`node-lifecycle-operations`). |

---

### 1.3 State Machines

#### A. Agent Trust Status & Session Connectivity
- **Trust Status** (persistent per Agent): `ACTIVE` (sole active enrollment exists), `REVOKED` (all enrollments revoked; representative = latest revoked), `UNKNOWN` (registered Agent with zero enrollments). At most one `ACTIVE` enrollment per Agent and per Node.
- **Connectivity** (process-local OpAMP `session.Registry`, `LivenessBudget = 90s`):
  - `ONLINE`: Live authenticated WebSocket with heartbeat observed `< 90s` ago.
  - `OFFLINE`: Socket cleanly closed or invalidated (including on unlink/revocation).
  - `UNKNOWN`: Missing session evidence (e.g., server restart before reconnect) or `>= 90s` silent heartbeat.
- **24h Summary Definitions (`GET /api/v1/fleet/agents/summary`):**
  - `active_online_rate = online_active_agents / by_status.ACTIVE` (`0` when denominator is `0`).
  - `stale_agents_24h`: `ACTIVE` agents with no live heartbeat within 24h and durable observation `last_seen_at < now - 24h` (or missing/zero observation time with `enrolled_at < now - 24h`).
  - `recently_enrolled_24h`: Fleet-managed agents whose latest representative `enrolled_at >= now - 24h`.

#### B. Rollout Ownership Precedence & Config Assignment Convergence

```mermaid
stateDiagram-v2
    [*] --> DESIRED : Assign / Deploy / Policy Match
    DESIRED --> RECEIVED : OpAMP AgentRemoteConfig sent
    RECEIVED --> APPLYING : Supervisor reports APPLYING
    APPLYING --> APPLIED : Reported hash matches desired
    DESIRED --> APPLIED : Already running effective hash + healthy
    APPLIED --> EFFECTIVE : EffectiveConfig hash == desired AND Healthy == true

    APPLYING --> FAILED : Supervisor reports FAILED
    APPLIED --> FAILED : Health check fails / Drift failure (< 3)
    FAILED --> APPLIED : Auto/Manual reconcile or retry

    FAILED --> DRIFT_RECONCILE_HALTED : 3 consecutive drift failures\n(Circuit breaker trips)
    DRIFT_RECONCILE_HALTED --> DESIRED : Manual reassign / Rollback

    DESIRED --> CONFLICT : >= 2 enabled Policies match with different revisions
    EFFECTIVE --> CONFLICT : Conflicting Policy added
    CONFLICT --> DESIRED : Conflicting Policy disabled or deleted
```

**Ownership Precedence (`managed_by`):**
1. **`MANUAL`** (set by `PUT /agents/:agentId/assignment` or `POST /agents/:agentId/assignment/rollback`): locks the agent against all automatic `POLICY` writes and blocks `DEPLOYMENT` writes unless `force_override: true` is passed on `POST /deployments`.
2. **`DEPLOYMENT`** (set by `POST /deployments`): skipped (`SKIPPED` / `OWNED_BY_MANUAL`) if locked by `MANUAL` and `force_override: false`.
3. **`POLICY`**: continuously reconciled on connect, policy mutation, or `DELETE /agents/:agentId/assignment/manual-lock` (`MANUAL -> POLICY`). Policy deletion leaves currently running Collector config untouched until superseded.

#### C. Bulk Deployment & Collector Restart States
- **Bulk Deployment `status`:** `IN_PROGRESS` (any target `PENDING_OFFLINE` or `IN_PROGRESS`) -> `COMPLETED_WITH_FAILURES` (none pending/in-progress, `>= 1` `FAILED`) or `COMPLETED`.
  - Per-target `state`: `PENDING_OFFLINE`, `IN_PROGRESS`, `EFFECTIVE`, `FAILED`, `SKIPPED` (`skip_reason`: `OWNED_BY_MANUAL` | `SUPERSEDED_BY_NEWER_DEPLOYMENT`).
- **Collector Restart `status`:** `PENDING` -> `VERIFIED_HEALTHY` (Supervisor reconnects/reports new `StartTimeUnixNano != PreviousStartTimeUnixNano` AND `Healthy == true` within 30s) or `FAILED`. Repeated calls within 60s return `409` (`RESTART_COOLDOWN`).

#### D. Asset-Agent Lifecycle Projection, Cascade & Self-Healing

```mermaid
stateDiagram-v2
    [*] --> ACTIVE_NO_AGENT : Register Asset (agent_id = null)
    ACTIVE_NO_AGENT --> ACTIVE_WITH_AGENT : Enrollment synced (Tx updates binding + Asset.agent_id)
    ACTIVE_WITH_AGENT --> ACTIVE_NO_AGENT : Manual Unlink (Revoke binding + clear Asset.agent_id)

    ACTIVE_NO_AGENT --> UNMAPPED_FAST : DELETE /placement (Fast-Path -> 204)
    ACTIVE_NO_AGENT --> RETIRED_FAST : POST /retire (Fast-Path -> 204)
    ACTIVE_NO_AGENT --> PURGED_FAST : DELETE /purge (Fast-Path -> 204)

    ACTIVE_WITH_AGENT --> PENDING_CASCADE : unmap / retire / purge (204 sync or 202 async)
    state PENDING_CASCADE {
        [*] --> CLOSING_GATE : CloseEnrollmentGate + validate generation
        CLOSING_GATE --> UNLINKING : Revoke Fleet Agent
        UNLINKING --> RECONCILE_HOLD : Fleet timeout / unknown outcome (503)\nGate stays CLOSED -> POST /retry
        RECONCILE_HOLD --> UNLINKING : Retry with same operation_id
    }
    PENDING_CASCADE --> COMPLETED_CASCADE : Clear agent_id + apply Asset mutation + finalize gate
```

- **Fail-Fast Preconditions:** Deterministic Asset rules (no active placement/QR/maintenance for `purge`; `FLEET_UNLINK_API_ENABLED=true` when an active Agent exists) are validated **before** touching Fleet gates.
- **Zombie Enrollment Self-Healing:** If an in-flight Fleet enrollment finishes after its Asset already transitioned via Fast-Path (`ASSET_PURGED`, `ASSET_RETIRED`, `ASSET_UNMAPPED`), `SynchronizeFleetEnrollmentUseCase` records the binding (`self_heal_reason`) without setting `Asset.agent_id` and automatically triggers `AgentUnlinkWorkflow` (`actorId: "system:enrollment-self-heal"`) to revoke the orphan Agent.

---

## 2. Global API Conventions, RBAC & Error Model

- **Base Prefix & Auth:** `/api/v1` with `Authorization: Bearer <HumanAccessToken>` JWT (or Core browser session cookie).
- **Success Envelope:** `{ "data": <payload>, "meta": { "request_id": "...", "trace_id"?: "..." }, "pagination"?: { "type": "cursor", "next_cursor": string | null } }`.
- **Errors (RFC 9457 `application/problem+json`):** `{ "type", "title", "status", "detail", "instance", "code", "request_id", "branchTag"?, "fallback"? }`.
  - Upstream HTTP `501 Not Implemented` indicates an explicitly deferred capability (`branchTag: "BRANCH[...]"`, e.g., `FIELD_LEVEL_ABAC_DEFERRED`, `MULTI_TENANT_FEDERATION_DEFERRED`, `TWO_WAY_SYNC_DEFERRED`, `TARGET_QUERY_DEFERRED`, `CANARY_ROLLOUT_DEFERRED`, `SCHEDULED_ROLLOUT_DEFERRED`, `ATOMIC_ALL_ROLLBACK_DEFERRED`, `POLICY_CEL_DEFERRED`, `HOST_REBOOT_DEFERRED`, `AGENT_UPGRADE_DEFERRED`).
  - Upstream HTTP `502 FLEET_INVALID_RESPONSE`: Core fail-closed rejection when Fleet returns malformed/invariant-violating responses.
  - Upstream HTTP `503 FLEET_UNAVAILABLE` (or `FLEET_OPERATION_PENDING` / `FLEET_SYNC_PENDING` / `NODE_LIFECYCLE_PENDING` / `FLEET_UNLINK_DISABLED`): safe to inspect/retry with the **exact same** `operation_id` / `Idempotency-Key`.
- **Idempotency-Key Formats:**
  - `POST /api/v1/fleet/invitations`: required header, 16..128 chars `/^[A-Za-z0-9._:-]+$/`.
  - Rollout & Restart mutations (`PUT /assignment`, `POST /assignment/rollback`, `POST /deployments`, `POST /deployments/.../rollback`, `POST /restart`): required header, **UUIDv4 or ULID** (`400 IDEMPOTENCY_KEY_REQUIRED` / `400 INVALID_IDEMPOTENCY_KEY`).
  - Asset lifecycle (`retire`, `unretire`, `unmap`, `purge`): optional header, 1..128 printable ASCII chars (`400 INVALID_IDEMPOTENCY_KEY`).

### Permission Matrix

| Capability | Required Permission(s) / Role |
|---|---|
| All Fleet read endpoints (`invitations/:id`, `agents*`, `asset-associations`, `operations/:id`, `revisions`, `catalog`, `templates`, `assignment`, `deployments`, `policies`, `diagnostics`, `audit-events`) | `fleet:read` |
| Invitations (`POST /fleet/invitations`, `POST /agent-fleet-invitations/:id/synchronize`), Single/Bulk Rollout & Manual Lock | `fleet:rollout:execute` |
| Configuration writes (`revisions`, `revisions/validate`, `templates/:id/instantiate`, `composer/compile`) | `fleet:config:write` |
| Policy writes (`POST /policies`, `PATCH /policies/:id`, `DELETE /policies/:id`) | `fleet:policy:write` |
| Day-2 Ops & Manual Unlink (`snapshots`, `preview`, `restart`, `asset-associations/:id/unlink`) | `fleet:ops:execute` |
| Asset reads (`asset-topology/assets*`) | `asset:read` |
| Asset lifecycle writes, placements, cascade retries (`retire`, `unmap`, `purge`, `node-lifecycle-operations*`) | `asset:manage` **AND** `IT_ADMIN` role |

---

## 3. Complete Feature & HTTP API Reference

> All examples below reflect the unwrapped `data` object inside Core's `{ data, meta, pagination? }` response envelope.

### 3.1 Onboarding, Invitations & Asset Associations

> **Note:** `CancelInvitation` exists in `FleetService` gRPC only; Core exposes **no** public HTTP cancel-invitation endpoint.

1. **`POST /api/v1/fleet/invitations`** (`fleet:rollout:execute`, header `Idempotency-Key`, sets `Cache-Control: no-store`)
   - Request: `{ "node_id": "<uuid>", "target_agent_id"?: "<uuid>" }`
   - Response (`201 Created`): `{ "operation_id": "<uuid>", "invitation_id"?: "<str>", "node_id"?: "<uuid>", "status": "PENDING", "expires_at"?: "<iso8601>", "invitation_token"?: "<secret>", "agent_id"?: "<uuid>" }`
     - `status`: `REQUEST_PENDING | PENDING | REDEEMED | CANCELLED | EXPIRED | REVOKED | UNKNOWN` (`invitation_token` returned **only** while `PENDING` and unexpired; TTL = 600s).
   - Errors: `400 IDEMPOTENCY_KEY_REQUIRED`, `404` (node not found), `409 NODE_NOT_ELIGIBLE | IDEMPOTENCY_KEY_REUSED | FLEET_CONFLICT`, `502 FLEET_INVALID_RESPONSE`, `503 FLEET_OPERATION_PENDING | FLEET_UNAVAILABLE`.
2. **`GET /api/v1/fleet/invitations/:invitationId`** (`fleet:read`)
   - Response (`200 OK`): `{ "invitation_id", "operation_id", "node_id", "status": "REQUEST_PENDING | INVITATION_ISSUED | SYNC_PENDING | BOUND | REVOKED | CANCELLED | EXPIRED | UNKNOWN", "agent_id": string | null, "asset_association_id": string | null, "expires_at": string | null }`. Never returns `invitation_token`.
3. **`POST /api/v1/agent-fleet-invitations/:invitationId/synchronize`** (`fleet:rollout:execute`)
   - Manually reconciles an exchanged Fleet invitation into Core (normal flow is automatic via signed Restate events).
   - Response (`201 Created`): `{ "operation_id", "invitation_id", "node_id", "status": "PENDING | REDEEMED | CANCELLED | EXPIRED | UNKNOWN | BOUND", "agent_id"?, "asset_association_id"? }`.
   - Errors: `404`, `409 FLEET_OPERATION_TERMINAL | FLEET_EVENT_IDENTITY_MISMATCH | FLEET_INSTALLATION_NOT_ACTIVE | FLEET_BINDING_GENERATION_MISMATCH | NODE_STATE_CHANGED_DURING_ENROLLMENT | FLEET_BINDING_ALREADY_REVOKED | NODE_OR_INSTALLATION_ALREADY_BOUND | FLEET_BINDING_PROJECTION_MISSING`, `502`, `503 FLEET_SYNC_PENDING | FLEET_UNAVAILABLE`.
4. **`GET /api/v1/fleet/asset-associations`** (`fleet:read`)
   - Query: `cursor?` (1..128), `limit?` (1..50, default 20), `node_id?` (uuid), `agent_id?` (uuid), `association_status?` (`ACTIVE | REVOKED`).
   - Response (`200 OK`, paginated): `{ "asset_association_id": "fleet:...", "invitation_id", "agent_id", "node_id", "association_status", "created_at", "revoked_at": string | null, "revocation_operation_id": string | null }[]`.
5. **`GET /api/v1/fleet/asset-associations/:associationId`** (`fleet:read`, path `/^fleet:[A-Za-z0-9._:-]+$/`)
   - Response (`200 OK`): single `AssetAssociation` object; `404` if absent.
6. **Public One-Liner Bootstrap & Root CA Distribution** (`@PublicRoute()`, `@RawResponse()`, `security: none`, raw text/PEM — **not** wrapped in `{ data, meta }`):
   - **`GET /api/v1/fleet/bootstrap/ca/fleet.crt`** → `application/x-pem-file; charset=utf-8` (`Cache-Control: public, max-age=3600`); returns public Fleet Root CA PEM (`404` if unconfigured/missing, `503` if invalid or contains private key material).
   - **`GET /api/v1/fleet/bootstrap/ca/ingress.crt`** → `application/x-pem-file; charset=utf-8` (`Cache-Control: public, max-age=3600`); returns public OTLP Ingress Root CA PEM (`404` / `503`).
   - **`GET /api/v1/fleet/bootstrap/install.ps1`** → `text/plain; charset=utf-8` (`Cache-Control: no-store`); renders Windows PowerShell installer (`503` if bootstrap endpoints are unconfigured).
   - **`GET /api/v1/fleet/bootstrap/install.sh`** → `text/x-shellscript; charset=utf-8` (`Cache-Control: no-store`); renders Linux Bash installer (`503` if unconfigured).
   - **Frontend Copy-Paste Integration:** After `POST /api/v1/fleet/invitations` returns `invitation_token`, Frontend may display one-liner commands passing the secret strictly via `AR_IMMS_FLEET_INVITATION_TOKEN` env var (never as a URL query parameter):
     - Windows (Admin PowerShell):
       ```powershell
       $env:AR_IMMS_FLEET_INVITATION_TOKEN = "<invitation_token>"
       irm https://<core-host>/api/v1/fleet/bootstrap/install.ps1 | iex
       ```
     - Linux (root / `sudo -E`):
       ```bash
       export AR_IMMS_FLEET_INVITATION_TOKEN="<invitation_token>"
       curl -fsSL https://<core-host>/api/v1/fleet/bootstrap/install.sh | sudo -E bash
       ```

---

### 3.2 Agent Inventory, Summary, Runtime & Compatibility

1. **`GET /api/v1/fleet/agents/summary`** (`fleet:read`)
   - Response (`200 OK`):
     ```json
     {
       "generated_at": "2026-12-10T13:37:26.169Z",
       "total_agents": 5,
       "active_nodes": 5,
       "online_active_agents": 4,
       "offline_active_agents": 1,
       "unknown_connectivity_active_agents": 0,
       "active_online_rate": 0.8,
       "stale_agents_24h": 0,
       "recently_enrolled_24h": 5,
       "by_status": { "ACTIVE": 5, "REVOKED": 0, "UNKNOWN": 0 },
       "by_config_state": { "EFFECTIVE": 4, "IN_PROGRESS": 1, "FAILED": 0, "DRIFT_OR_CONFLICT": 0, "UNASSIGNED": 0 }
     }
     ```
   - Errors: `502 FLEET_INVALID_RESPONSE`, `503 FLEET_UNAVAILABLE`.
2. **`GET /api/v1/fleet/agents`** (`fleet:read`)
   - Query: `cursor?` (uuid), `limit?` (1..50, default 20), `node_id?` (uuid), `trust_status?` (`ACTIVE | REVOKED`).
   - Response (`200 OK`, paginated): `[{ "agent_id", "trust_status": "ACTIVE | REVOKED | UNKNOWN", "node": { "id", "name": string | null } | null, "asset_association": { "asset_association_id", "association_status": "ACTIVE | REVOKED" } | null }]`.
3. **`GET /api/v1/fleet/agents/:agentId`** (`fleet:read`) -> Response (`200 OK`): single `FleetAgent` item (`404` if not found).
4. **`GET /api/v1/fleet/agents/:agentId/runtime`** (`fleet:read`)
   - Response (`200 OK`): `{ "agent_id", "live": boolean, "os"?, "env"?, "service_name"?, "service_version"?, "host_tags": Record<string,string>, "advertised_capabilities": string[], "available_components": { "hash"?, "complete": boolean, "items": [{ "kind", "type" }], "reported_at"? } }`.
5. **`POST /api/v1/fleet/agents/:agentId/compatibility-check`** (`fleet:read`)
   - Request: `{ "revision_id"?: "<uuid>", "required_components"?: [{ "kind": "receiver|processor|exporter|extension|connector", "type": "<str>" }] }` (at least one required; else `400 INVALID_ARGUMENT`).
   - Response (`200 OK`): `{ "compatible": boolean, "reason": string, "missing": [{ "kind", "type" }] }`.

---

### 3.3 Catalog, Templates, Composer, SecretGuard & Revisions

1. **`GET /api/v1/fleet/catalog/components`** (`fleet:read`)
   - Query: `kind?` (`receiver | processor | exporter | connector | extension`).
   - Response (`200 OK`): `{ "catalog_version", "items": [{ "kind", "type", "display_name", "description", "supported_signals": string[], "json_schema": object, "supervisor_managed": boolean }] }`.
2. **`GET /api/v1/fleet/templates`** (`fleet:read`)
   - Query: `cursor?`, `limit?` (1..100).
   - Response (`200 OK`, paginated): `[{ "template_id", "name", "description", "params_schema", "required_components": [{ "kind", "type" }] }]`.
3. **`POST /api/v1/fleet/templates/:templateId/instantiate`** (`fleet:config:write`)
   - Request: `{ "params"?: Record<string,any>, "inherit_live"?: boolean }` (Copy-on-Create independent draft).
   - Response (`200 OK`): `{ "draft_json", "raw_yaml_preview", "required_components": [{ "kind", "type" }] }`.
4. **`POST /api/v1/fleet/composer/compile`** (`fleet:config:write`)
   - Request: `{ "composer_json": object | string, "dry_run"?: boolean (default false), "description"?: string, "two_way_sync"?: boolean }`.
   - `two_way_sync: true` returns `501 TWO_WAY_SYNC_DEFERRED`.
   - `dry_run: true` -> `200 OK`: `{ "valid", "raw_yaml", "required_components", "diagnostics": string[] }`.
   - `dry_run: false` -> `201 Created`: `{ ...RevisionView, "valid": boolean, "diagnostics": string[], "deduplicated": boolean }` (emits `fleet.revision.composed`).
   - Plaintext secret outside `${env:...}` triggers SecretGuard -> `409` (`INVALID_ARGUMENT` / conflict from Fleet `ValidationError` — note SecretGuard / invalid config returns `400` or `409` depending on branch/validation; `fleet-e2e` observes `409` for SecretGuard rejection!).
5. **`POST /api/v1/fleet/revisions`** (`fleet:config:write`)
   - Request: `{ "raw_yaml": string (1..524288), "description"?: string (<=1024) }`.
   - Response (`201 Created`): `{ "revision_id", "sha256", "raw_yaml", "required_components": [{ "kind", "type" }], "source": "RAW_YAML | COMPOSER", "status": "VALIDATED", "description"?, "created_by", "created_at", "deduplicated": boolean }`.
6. **`POST /api/v1/fleet/revisions/validate`** (`fleet:config:write`)
   - Request: `{ "raw_yaml": string (1..524288) }`.
   - Response (`200 OK`): `{ "valid": boolean, "required_components": [{ "kind", "type" }], "diagnostics": string[] }`.
7. **`GET /api/v1/fleet/revisions`** (`fleet:read`)
   - Query: `cursor?`, `limit?` (1..100, default 20), `source?` (`RAW_YAML | COMPOSER`).
   - Response (`200 OK`, paginated): `RevisionSummary[]` (`RevisionView` without `raw_yaml`).
8. **`GET /api/v1/fleet/revisions/:revisionId`** (`fleet:read`) -> Response (`200 OK`): full `RevisionView`.

---

### 3.4 Rollout: Assign, Manual Lock, Bulk Deploy, Policy & Rollback

1. **`GET /api/v1/fleet/agents/:agentId/assignment`** (`fleet:read`)
   - Response (`200 OK`): `AssignmentView`: `{ "agent_id", "enrollment_id", "managed_by": "MANUAL|DEPLOYMENT|POLICY", "owner_id", "desired_revision_id", "desired_hash", "previous_revision_id"?, "reported_hash"?, "effective_hash"?, "state", "last_error"?, "updated_by", "updated_at", "effective_at"?, "drift_failures": number, "last_drift_at"? }`.
2. **`PUT /api/v1/fleet/agents/:agentId/assignment`** (`fleet:rollout:execute`, header `Idempotency-Key` UUIDv4/ULID)
   - Request: `{ "revision_id": "<uuid>" }`.
   - Response (`202 Accepted`): flat `AssignmentView` (`managed_by = "MANUAL"`). Errors: `400`, `404`, `409` (offline / incompatible runtime / unsupported OS / idempotency conflict).
3. **`POST /api/v1/fleet/agents/:agentId/assignment/rollback`** (`fleet:rollout:execute`, header `Idempotency-Key` UUIDv4/ULID)
   - Request: `{ "target_revision_id"?: "<uuid>" }` (omit to roll back to `previous_revision_id`).
   - Response (`202 Accepted`): flat `AssignmentView`. Errors: `409` (`ErrNoPreviousRevision`, offline, incompatible).
4. **`DELETE /api/v1/fleet/agents/:agentId/assignment/manual-lock`** (`fleet:rollout:execute`)
   - Response (`200 OK`): flat `AssignmentView` (`managed_by = "POLICY"`, triggers policy re-evaluation).
5. **`POST /api/v1/fleet/deployments`** (`fleet:rollout:execute`, header `Idempotency-Key` UUIDv4/ULID)
   - Request: `{ "revision_id": "<uuid>", "target_agent_ids": ["<uuid>"], "force_override"?: boolean }`. (Optional deferred fields `target_query`, `canary_percent`, `strategy`, `scheduled_at` -> `501`).
   - Response (`202 Accepted`): `{ "deployment_id", "revision_id", "revision_hash", "force_override", "status", "summary": { "total", "pending_offline", "in_progress", "effective", "failed", "skipped" }, "total_targets", "created_by", "created_at", "updated_at", "deduplicated" }`.
6. **`GET /api/v1/fleet/deployments`** (`fleet:read`, query `cursor?`, `limit?` 1..100, `status?`) -> Paginated `DeploymentView[]` (without `targets`).
7. **`GET /api/v1/fleet/deployments/:deploymentId`** (`fleet:read`) -> Full `DeploymentView` with `targets: [{ "agent_id", "managed_by", "state", "skip_reason"?, "previous_revision_id"?, "last_error"?, "updated_at" }]`.
8. **`POST /api/v1/fleet/deployments/:deploymentId/targets/:agentId/rollback`** (`fleet:rollout:execute`, header `Idempotency-Key` UUIDv4/ULID)
   - Body: `{ "atomic_all"?: false }` (`atomic_all: true` -> `501`).
   - Response (`202 Accepted`): `{ "deployment_id", "agent_id", "target_state", "assignment"?: AssignmentView }`.
9. **Policies:**
   - **`POST /api/v1/fleet/policies`** (`fleet:policy:write`, optional `Idempotency-Key`): `{ "name", "selector": Record<string,string>, "desired_revision_id", "enabled"?: true }` -> `201 Created` `{ ...PolicyView, "matched_agents": string[], "conflict_agents": string[], "overridden_manual_agents": string[] }`.
   - **`GET /api/v1/fleet/policies`** (`fleet:read`, query `cursor?`, `limit?` 1..100, `enabled?` `'true'|'false'`) -> `200 OK` paginated `[{ "policy": PolicyView, "matched_count", "conflict_count", "overridden_manual_count" }]`.
   - **`GET /api/v1/fleet/policies/:policyId`** (`fleet:read`) -> `200 OK` `{ ...PolicyView, "matched_agents", "conflict_agents", "overridden_manual_agents" }`.
   - **`PATCH /api/v1/fleet/policies/:policyId`** (`fleet:policy:write`): `{ "name"?, "selector"?, "clear_selector"?, "desired_revision_id"?, "enabled"? }` -> `200 OK` `{ "policy": PolicyView, "matched_agents", "conflict_agents", "overridden_manual_agents" }`.
   - **`DELETE /api/v1/fleet/policies/:policyId`** (`fleet:policy:write`) -> `204 No Content` (keeps Collector config intact; re-evaluates remaining conflicted agents).

---

### 3.5 Day-2 Operations (`Snapshots`, `Preview`, `Diagnostics`, `Restart`) & Audit

1. **`POST /api/v1/fleet/agents/:agentId/snapshots`** (`fleet:ops:execute`)
   - Request: `{ "pipeline"?: string (default "traces"), "max_items"?: 1..100 (default 20), "timeout_ms"?: 100..30000 (default 5000) }`.
   - Response (`200 OK`): `{ "snapshot_id", "signal", "items": any[], "truncated": boolean, "captured_at" }`.
2. **`POST /api/v1/fleet/preview`** (`fleet:ops:execute`)
   - Request: `{ "signal"?: string (default "traces"), "snapshot_items": any[] (max 20), "draft_processor_yaml": string (1..131072) }`.
   - Response (`200 OK`): `{ "before": any[], "after": any[], "warnings": string[] }`.
3. **`GET /api/v1/fleet/agents/:agentId/diagnostics`** (`fleet:read`)
   - Query: `max_log_lines?` (1..1000, default 100), `timeout_ms?` (100..30000, default 5000).
   - Response (`200 OK`): `{ "agent_id", "overall_healthy", "start_time_unix_nano", "components_health": [{ "component_id", "kind", "pipeline", "status", "healthy", "last_error"?, "status_time_unix_nano" }], "error_logs": string[], "truncated", "redacted", "captured_at" }`.
4. **`POST /api/v1/fleet/agents/:agentId/restart`** (`fleet:ops:execute`, header `Idempotency-Key` UUIDv4/ULID)
   - Request: `{}` (`host_reboot`, `upgrade_binary`, `target_version` -> `501`).
   - Response (`202 Accepted`, `Location: /api/v1/fleet/operations/{operation_id}`): `{ "operation_id", "agent_id", "status": "PENDING|VERIFIED_HEALTHY|FAILED", "previous_start_time_unix_nano", "new_start_time_unix_nano", "requested_at", "verified_at"?, "last_error"? }`. Errors: `409 RESTART_COOLDOWN | RESTART_UNSUPPORTED | AGENT_OFFLINE`.
5. **`GET /api/v1/fleet/operations/:operationId`** (`fleet:read`)
   - Polls both `AGENT_UNLINK` (64-hex ID) and `COLLECTOR_RESTART` (UUID ID) operations (`200 OK`).
6. **`GET /api/v1/fleet/audit-events`** & **`GET /api/v1/fleet/agents/:agentId/audit-events`** (`fleet:read`)
   - Query: `cursor?`, `limit?` (1..100, default 20), `agent_id?`, `actor_id?`, `action?`, `revision_id?`, `from?`, `to?` (`400 INVALID_AUDIT_CURSOR`; `export` / `verify_hash_chain=true` -> `501`).
   - Response (`200 OK`, paginated): `{ "event_id", "event_type", "event_schema_version", "occurred_at", "recorded_at", "actor", "action", "resource", "changes", "context" }[]`.

---

### 3.6 Manual Unlink, Asset Projection & Lifecycle Cascade

1. **`POST /api/v1/fleet/asset-associations/:associationId/unlink`** (`fleet:ops:execute`)
   - Response (`202 Accepted`, `Location: /api/v1/fleet/operations/{operation_id}`): `{ "operation_id", "asset_association_id", "status": "ACCEPTED | RUNNING | COMPLETED | REJECTED | REQUIRES_ATTENTION" }`.
2. **`GET /api/v1/asset-topology/assets`** (`asset:read`)
   - Supports `agent_id?` (exact Fleet Agent UUID filter) and `has_agent?` (boolean) alongside `cursor`, `page_size`, `asset_type`, `lifecycle_state`, `rack_id`, `is_placed`, `search`.
   - Returns `Asset` / `AssetReference` containing `agent_id: string | null`.
3. **Cascade Endpoints** (`asset:manage` + `IT_ADMIN`, optional printable-ASCII `Idempotency-Key` header):
   - **`DELETE /api/v1/asset-topology/assets/:asset_id/placement`** (Unmap)
   - **`POST /api/v1/asset-topology/assets/:asset_id/retire`** (Retire)
   - **`DELETE /api/v1/asset-topology/assets/:asset_id/purge`** (Permanent Delete)
   - **Outcomes:**
     - `204 No Content`: Completed via Fast-Path (when `agent_id == null`) or synchronous cascade completion.
     - `202 Accepted`: `{ "operation_id", "stage": "PENDING_CASCADE", "retry_url": "/api/v1/asset-topology/node-lifecycle-operations/{operation_id}/retry" }`.
     - `409 Conflict`: `ASSET_IN_MAINTENANCE`, `ASSET_HAS_ACTIVE_PLACEMENT`, `ASSET_HAS_ACTIVE_QR`, `ASSET_HAS_PENDING_LIFECYCLE_OPERATION`, `ASSET_HAS_ACTIVE_BINDING`, `NODE_LIFECYCLE_OPERATION_PENDING`, `NODE_LIFECYCLE_IDEMPOTENCY_CONFLICT`, `BINDING_GENERATION_MISMATCH`, `AGENT_PROJECTION_DRIFT_RECONCILE_REQUIRED`.
     - `503 Service Unavailable`: `FLEET_UNLINK_DISABLED` (when `FLEET_UNLINK_API_ENABLED=false` and active Agent exists) or `NODE_LIFECYCLE_PENDING` (`stage: RECONCILE_HOLD` -> retry via `/retry`).
4. **Cascade Inspection & Retry** (`asset:manage` + `IT_ADMIN`):
   - **`GET /api/v1/asset-topology/node-lifecycle-operations`**: Query `limit?` (1..100, default 50; invalid -> `409 INVALID_LIMIT`), `cursor?` (`400 INVALID_CURSOR`), `stage?`, `node_id?`.
   - **`POST /api/v1/asset-topology/node-lifecycle-operations/:operation_id/retry`**: Re-drives pending cascade with the same `operation_id`; returns `200 OK` (completed) or `202 Accepted` (still pending).
