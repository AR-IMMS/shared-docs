# AR-IMMS Fleet Management — Frontend System & API Handoff

**Status:** Synced to implemented `core-backend` and `fleet-manager` codebases (V2 NATS JetStream + mTLS gRPC architecture).  
**Companion Contracts:**
- [fleet-management-v1.openapi.yaml](../../contracts/public-api/fleet-management-v1.openapi.yaml)
- [asset-topology-v1.openapi.yaml](../../contracts/public-api/asset-topology-v1.openapi.yaml)
- [grpc-contract-v1.md](../../contracts/internal/fleet-events-and-grpc/grpc-contract-v1.md)
- [enrollment-event-v2.md](../../contracts/internal/fleet-events-and-grpc/enrollment-event-v2.md)

> **Scope Note:** This document defines system architecture, domain models, state machines, permission rules, and exact HTTP API contracts as implemented in backend services. UI layout structure and component design remain owned by the Frontend team.

---

## 1. System Architecture & Domain Model

### 1.1 End-to-End Architecture

AR-IMMS separates **human authority, business Asset topology, RBAC, and audit** (`core-backend`, NestJS) from **technical Agent identity, credentials, config validation, and OpAMP control** (`fleet-manager`, Go). Frontend clients communicate exclusively with `core-backend` (`/api/v1/*`) — never directly with `fleet-manager`, NATS, or MongoDB.

```mermaid
flowchart LR
    FE["Frontend Client<br/>(Bearer JWT / Browser Session)"] -->|HTTPS REST /api/v1| Core["Core Backend (NestJS)<br/>IAM, Asset Topology, Audit,<br/>Sync Fleet Facade, Outbox"]
    Core -->|mTLS gRPC :18083| Fleet["Fleet Manager (Go)<br/>Identity, Session Registry,<br/>Catalog/Composer, Rollout, Ops"]
    Fleet <-->|"NATS JetStream FLEET_EVENTS<br/>(fleet.enrollment.completed / fleet.agent.revoked)"| Core
    Fleet <-->|"NATS JetStream FLEET_COMMANDS<br/>(fleet.rollout.reconcile.>)"| Workers["DeploymentWorkerPool (8 workers)"]
    Fleet <-->|WSS OpAMP :18082<br/>Bearer + Instance UID| Sup["opamp-supervisor<br/>(Linux / Windows Agent Host)"]
    Sup -->|Process & Config Owner| OTel["ar-imms-otelcol<br/>(OTel Collector Binary)"]
    OTel -->|OTLP/TLS + Bearer :4317| Ingress["OTLP Ingress"]
```

Conceptual industry benchmarks (for domain workflow clarity only):
- **Configuration & Revision Pipeline (cf. Bindplane OP):** Revisions are immutable, content-addressed by SHA-256 of LF-normalized OTel YAML, and validated offline against an embedded `ar-imms-otelcol` binary + SecretGuard before rollout.
- **Policy Precedence & Selector Targeting (cf. Grafana Fleet Management):** Policies match agents via exact-match selectors and/or CEL expressions (`selector_cel`), continuously converging matching agents unless overridden by an explicit `MANUAL` lock, ordered by `Priority DESC > Specificity DESC > UpdatedAt DESC > PolicyID ASC` with `overridden_warnings[]`.
- **Day-2 Telemetry Introspection & Operations (cf. Datadog Fleet Automation):** Live runtime capabilities, bounded telemetry snapshots, zero-network isolated processor previews, redacted error logs, and cooled-down Collector restarts execute remotely over OpAMP without SSH access.

---

### 1.2 Core Domain Entities

| Entity | Authority | Key & Identity Rules |
|---|---|---|
| **Asset** (`NODE \| PDU \| COOLING`) | `core-backend` (`asset-topology`) | Canonical UUID `id`; lifecycle state `ACTIVE \| MAINTENANCE \| RETIRED`; carries nullable read/query projection `agent_id` (populated only for active Fleet-managed enrollments, cleared atomically with binding revocation). |
| **Invitation** | `fleet-manager` / `core-backend` | Fleet-generated `invitation_id` and 600s OTP `invitation_token` (returned **only** on `POST /fleet/invitations` creation/pending replay; no `operation_id`). Supports ordinary (unregistered Agent) or targeted (`target_agent_id`, revoked Agent on same Node). Can be cancelled via `DELETE /fleet/invitations/:invitationId` (`204`). |
| **Agent** | `fleet-manager` | Canonical lowercase UUIDv4 `agent_id` generated locally by Agent/Supervisor; permanent across re-enrollments on the same Node. |
| **Enrollment** | `fleet-manager` | Immutable UUIDv4 `enrollment_id` identifying a single active/revoked trust generation of an Agent (used as the technical binding key instead of `credential_id`). |
| **Asset Association** | `core-backend` (`agent-management`) | Core business binding record `fleet:<id>` (`asset_association_id`) linking an Asset (`node_id`), `agent_id`, `enrollment_id`, and `association_status` (`ACTIVE \| REVOKED`). |
| **Revision** | `fleet-manager` (`configuration`) | Immutable UUIDv4 `revision_id` with `sha256` deduplication, `source` (`RAW_YAML \| COMPOSER`), `status` (`VALIDATED`), `raw_yaml`, and extracted `required_components` (`[{ kind, type }]`). |
| **Assignment** | `fleet-manager` (`rollout`) | One document per `agent_id` scoped to current `enrollment_id`; tracks ownership (`managed_by`: `MANUAL \| POLICY`, `owner_id`), hashes (`desired_hash`, `reported_hash`, `effective_hash`), `state` (`PENDING \| CONVERGED \| ERROR`), and `previous_revision_id`. |
| **Deployment** | `fleet-manager` (`rollout`) | Immutable bulk rollout target snapshot (`fleet_deployment_targets` collection; max 10,000 in Fleet domain, 1,000 per Core public DTO), supporting `strategy` (`immediate \| canary \| rolling`), `canary_percent`, `wave_size`, `failure_threshold_percent`, `scheduled_at`, `auto_rollback`, asynchronous fan-out via NATS JetStream `FLEET_COMMANDS` (`DeploymentWorkerPool`), and per-target `wave_index` + convergence state. |
| **Policy** | `fleet-manager` (`rollout`) | Named selector (`Record<string, string>` and/or `selector_cel`, max 512 chars on `os`, `arch`, `env`, `hostname`, `tags`) with `priority` (`-1000..10000`), `desired_revision_id`, and `enabled`. |
| **Operation** | `fleet-manager` / `core-backend` | Tracked async Collector restart or Mode B `ar-imms-otelcol` binary upgrade operation (`COLLECTOR_RESTART \| BINARY_UPGRADE`, UUIDv4 `operation_id`) polled via `GET /api/v1/fleet/operations/:operationId`. |

---

### 1.3 State Machines

#### A. Agent Trust Status & Session Connectivity
- **Trust Status** (persistent per Agent): `ACTIVE` (sole active enrollment exists), `REVOKED` (all enrollments revoked; representative = latest revoked), `UNKNOWN` (registered Agent with zero enrollments). At most one `ACTIVE` enrollment per Agent and per Node.
- **Connectivity** (derived in `GetInventorySummary` from `identity_agents.last_seen_at`, `OnlineConnectivityWindow = 90s`):
  - `ONLINE`: `last_seen_at` observed `< 90s` ago for the active `enrollment_id`.
  - `OFFLINE`: `last_seen_at >= 90s` ago or absent (including on unlink/revocation).
- **24h Summary Definitions (`GET /api/v1/fleet/agents/summary`):**
  - `connectivity.online_rate`: `ONLINE / ACTIVE` rounded to 4 decimal places (`0` when `ACTIVE == 0`).
  - `connectivity.stale_24h`: subset of `OFFLINE` `ACTIVE` agents with `last_seen_at < now - 24h` (or missing/zero observation time with `enrolled_at < now - 24h`).
  - `lifecycle.recently_enrolled_24h`: Fleet-managed agents whose latest representative `enrolled_at >= now - 24h`.

#### B. Rollout Ownership Precedence & Config Assignment Convergence

```mermaid
stateDiagram-v2
    [*] --> PENDING : Assign / Deploy / Policy Match
    PENDING --> CONVERGED : ReportedStatus == APPLIED, ReportedHash == DesiredHash, Healthy == true
    PENDING --> ERROR : Supervisor reports FAILED
    CONVERGED --> ERROR : Health check fails / Drift failure
    ERROR --> CONVERGED : Reconcile / Reassign / Rollback succeeds
```

**Ownership Precedence (`managed_by`):**
1. **`MANUAL`** (set by `PUT /agents/:agentId/assignment`, `POST /agents/:agentId/assignment/rollback`, or `POST /deployments` when creating/overriding an assignment): locks the agent against all automatic `POLICY` writes and blocks `POST /deployments` unless `force_override: true` is passed.
2. **`POLICY`**: continuously reconciled on connect, policy mutation, or `DELETE /agents/:agentId/assignment/manual-lock` (`MANUAL -> POLICY`).
   - **Deterministic Policy Tie-Breaking:** When multiple enabled Policies match an Agent, the winner is selected deterministically by:
     1. Priority (`priority` descending, default `0`)
     2. Selector specificity (`Object.keys(selector).length + (selector_cel ? 1 : 0)` descending)
     3. Most recently updated (`updated_at` descending)
     4. Policy ID (`policy_id` ascending)
   - Non-winning matched Policies report affected Agents in `overridden_warnings[]` (`{ agent_id, winning_policy_id, winning_policy_name }`).
   - Policy deletion leaves currently running Collector config untouched until replaced.

#### C. Bulk Deployment & Collector Restart States
- **Bulk Deployment `status`:** `SCHEDULED` (waiting for `scheduled_at`), `IN_PROGRESS` (active `current_wave` running or targets `PENDING`), `PAUSED` (error rate exceeded `failure_threshold_percent`), `ROLLED_BACK` (auto-rollback reverted applied targets when `auto_rollback: true`), `COMPLETED_WITH_FAILURES`, or `COMPLETED`.
  - Per-target `state`: `QUEUED` | `DISPATCHED` | `SKIPPED` (`skip_reason`: `OWNED_BY_MANUAL` | `AGENT_NOT_FOUND_OR_REVOKED` | `INCOMPATIBLE_RUNTIME` | `MISSING_ENV_VARS`), plus `wave_index` (`0` for Canary, `1..K` for rolling waves).
  - Per-target `assignment_state` (joined from live `Assignment` for `DISPATCHED` targets): `PENDING` | `CONVERGED` | `ERROR`.
- **Collector Restart & Binary Upgrade `status`:** `PENDING` → `VERIFIED_HEALTHY` (Supervisor reconnects/reports new `StartTimeUnixNano != PreviousStartTimeUnixNano` AND `Healthy == true`; `30s` window / `60s` `RESTART_COOLDOWN` for restarts, `180s` window / `120s` cooldown for `BINARY_UPGRADE`) or `FAILED`. Mode B upgrades also track `package_status` (`PENDING` → `DOWNLOADING` → `INSTALLING` → `INSTALLED` \| `INSTALL_FAILED`) and `rolled_back` (`boolean`).

#### D. Asset-Agent Lifecycle Projection & Outbox Revocation

```mermaid
stateDiagram-v2
    [*] --> ACTIVE_NO_AGENT : Register Asset (agent_id = null)
    ACTIVE_NO_AGENT --> ACTIVE_WITH_AGENT : NATS fleet.enrollment.completed (Tx updates binding + Asset.agent_id)
    ACTIVE_WITH_AGENT --> ACTIVE_NO_AGENT : Manual Unlink / Retire / Purge (Tx revokes + emits fleet.agent.revoked -> 204)
```

- **Transactional Asset Cascade (`204 No Content`):** `POST /retire` and `DELETE /purge` execute inside a Core MongoDB transaction. When an active Fleet binding exists (or pending invitations exist on `purge`), Core revokes the local binding, clears `Asset.agent_id`, and appends `agent-management.fleet.agent.revoked` to `platform_outbox`, which publishes to NATS JetStream (`fleet.agent.revoked`) for Fleet's `RevocationConsumer` (with synchronous gRPC `RevokeAgent` fallback if NATS is disabled). `DELETE /placement` (`unmap`) preserves the active Fleet Agent binding so Nodes can be moved across Racks without re-enrolling.
- **Zombie Enrollment Self-Healing:** If an in-flight Fleet enrollment finishes (`fleet.enrollment.completed`) after its Asset already transitioned (`ASSET_PURGED`, `ASSET_RETIRED`), `HandleEnrollmentCompletedUseCase` records the binding without setting `Asset.agent_id` and appends `FleetAgentRevokedFact` (`actorId: "system:enrollment-self-heal"`) to revoke the orphan Agent.

---

## 2. Global API Conventions, RBAC & Error Model

- **Base Prefix & Auth:** `/api/v1` with `Authorization: Bearer <HumanAccessToken>` JWT (or Core browser session cookie). Public bootstrap routes (`/api/v1/fleet/bootstrap/*`) require no auth.
- **Success Envelope:** `{ "data": <payload>, "meta": { "request_id": "...", "trace_id"?: "..." }, "pagination"?: { "type": "cursor", "next_cursor": string | null } }`. (`204 No Content` responses have no body.)
- **Errors (RFC 9457 `application/problem+json`):** `{ "type", "title", "status", "detail", "instance", "code", "request_id", "branchTag"?, "fallback"? }`.
  - HTTP `501 Not Implemented` indicates an explicitly deferred capability (`branchTag: "BRANCH[...]"`, e.g., `FIELD_LEVEL_ABAC_DEFERRED`, `MULTI_TENANT_FEDERATION_DEFERRED`, `TWO_WAY_SYNC_DEFERRED`, `TARGET_QUERY_DEFERRED`, `ATOMIC_ALL_ROLLBACK_DEFERRED`, `CUSTOM_REMEDIATION_SCRIPTS_DEFERRED`, `HOST_REBOOT_DEFERRED`).
  - HTTP `502 FLEET_INVALID_RESPONSE`: Core fail-closed rejection when Fleet returns malformed/invariant-violating responses.
  - HTTP `503 FLEET_UNAVAILABLE`: safe to inspect/retry with the **exact same** `Idempotency-Key`.
- **Idempotency-Key Formats:**
  - `POST /api/v1/fleet/invitations`: required header, 16..128 chars `/^[A-Za-z0-9._:-]+$/`.
  - Rollout & Restart mutations (`PUT /assignment`, `POST /assignment/rollback`, `POST /deployments`, `POST /deployments/.../rollback`, `POST /restart`): required header, **UUIDv4 or 26-char ULID**.

### Permission Matrix

| Capability | Required Permission(s) / Role |
|---|---|
| Public Bootstrap (`GET /fleet/bootstrap/*`) | Public (`security: []`) |
| All Fleet read endpoints (`agents*`, `asset-associations*`, `operations/:id`, `revisions*`, `catalog`, `templates`, `assignment`, `deployments*`, `policies*`, `diagnostics`, `runtime`, `compatibility-check`, `audit-events`) | `fleet:read` |
| Invitations (`POST /fleet/invitations`, `DELETE /fleet/invitations/:invitationId`), Single/Bulk Rollout & Manual Lock | `fleet:rollout:execute` |
| Configuration writes (`revisions`, `revisions/validate`, `templates/instantiate-bundle`, `templates/:id/instantiate`, `composer/compile`) | `fleet:config:write` |
| Policy writes (`POST /policies`, `PATCH /policies/:id`, `DELETE /policies/:id`) | `fleet:policy:write` |
| Day-2 Ops & Manual Unlink (`snapshots`, `preview`, `restart`, `asset-associations/:id/unlink`) | `fleet:ops:execute` |
| Asset reads (`asset-topology/*`, `asset-graph*`) | `asset:read` |
| Asset lifecycle & placement writes (`retire`, `unretire`, `placement`, `purge`) | `asset:manage` **AND** `IT_ADMIN` role |

---

## 3. Complete Feature & HTTP API Reference

> All examples below reflect the unwrapped `data` object inside Core's `{ data, meta, pagination? }` response envelope.

### 3.1 Bootstrap, Onboarding, Invitations & Asset Associations

1. **Public Bootstrap (`security: []`, raw text/PEM — not wrapped in `{ data, meta }`):**
   - `GET /api/v1/fleet/bootstrap/ca/fleet.crt` (`application/x-pem-file; charset=utf-8`, `Cache-Control: public, max-age=3600`) — returns public Fleet Root CA PEM (`404` if missing, `503` if invalid).
   - `GET /api/v1/fleet/bootstrap/ca/ingress.crt` (`application/x-pem-file; charset=utf-8`, `Cache-Control: public, max-age=3600`) — returns public OTLP Ingress Root CA PEM (`404` / `503`).
   - `GET /api/v1/fleet/bootstrap/install.ps1` (`text/plain; charset=utf-8`, `Cache-Control: no-store`) — renders Windows PowerShell installer (`503` if bootstrap endpoints are unconfigured).
   - `GET /api/v1/fleet/bootstrap/install.sh` (`text/x-shellscript; charset=utf-8`, `Cache-Control: no-store`) — renders Linux Bash installer (`503` if unconfigured).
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
2. **`POST /api/v1/fleet/invitations`** (`fleet:rollout:execute`, header `Idempotency-Key`, sets `Cache-Control: no-store`)
   - Request: `{ "node_id": "<uuid>", "target_agent_id"?: "<uuid>" }` (`target_agent_id` is optional even for same-Node re-enrollment of a revoked Agent; pass it only to pin the invitation to a specific revoked `agent_id`)
   - Response (`201 Created`): `{ "invitation_id": "<str>", "node_id": "<uuid>", "status": "PENDING", "expires_at"?: "<iso8601>", "invitation_token"?: "<secret>", "commands"?: { "install": { "linux", "windows" }, "re_enroll": { "linux", "windows", "interactive" } } }`
     - `status`: `PENDING | REDEEMED | CANCELLED | EXPIRED | UNKNOWN` (`invitation_token` returned **only** while `PENDING` and unexpired; TTL = 600s; no `operation_id`).
     - `commands` (present when `status == "PENDING"` and bootstrap origins are resolved): uses `<INVITATION_TOKEN>` placeholder — never embeds the raw secret in URLs or command strings.
   - Errors: `400 IDEMPOTENCY_KEY_REQUIRED`, `404` (node not found), `409 NODE_NOT_ELIGIBLE | ACTIVE_INVITATION_EXISTS | FLEET_CONFLICT` (`ACTIVE_INVITATION_EXISTS` includes `existing_invitation_id` and `expires_at` when a different `Idempotency-Key` is sent while an unexpired `PENDING` invitation already exists for the same `node_id`), `502 FLEET_INVALID_RESPONSE`, `503 FLEET_UNAVAILABLE`.
3. **`GET /api/v1/fleet/invitations`** (`fleet:read`)
   - Query: `cursor?` (1..128), `limit?` (1..50, default 20), `node_id?` (uuid), `status?` (`PENDING | REDEEMED | CANCELLED | EXPIRED`), `target_agent_id?` (canonical lowercase uuid).
   - Response (`200 OK`, paginated): `{ "invitation_id", "status", "expires_at", "created_by", "created_at"?, "node": { "id", "name": string | null }, "target_agent_id"?, "agent_id"?, "enrollment_id"? }[]` (secret-free: never returns `invitation_token`; use `status=PENDING` to recover pending invitations after closing the Enroll modal).
4. **`DELETE /api/v1/fleet/invitations/:invitationId`** (`fleet:rollout:execute`)
   - Response (`204 No Content`): Cancels an unconsumed pending invitation without revoking any enrollment.
5. **`GET /api/v1/fleet/asset-associations`** (`fleet:read`)
   - Query: `cursor?` (1..128), `limit?` (1..50, default 20), `node_id?` (uuid), `agent_id?` (uuid), `association_status?` (`ACTIVE | REVOKED`).
   - Response (`200 OK`, paginated): `{ "asset_association_id": "fleet:...", "invitation_id", "agent_id", "node_id", "association_status": "ACTIVE | REVOKED", "created_at", "revoked_at": string | null, "revocation_operation_id": string | null }[]` (`revocation_operation_id` is deprecated legacy metadata, `null` for V2 outbox-driven unlinks).
6. **`GET /api/v1/fleet/asset-associations/:associationId`** (`fleet:read`, path `/^fleet:[A-Za-z0-9._:-]+$/`)
   - Response (`200 OK`): single `AssetAssociation` object; `404` if absent.
7. **`POST /api/v1/fleet/asset-associations/:associationId/unlink`** (`fleet:ops:execute`)
   - Response (`204 No Content`): Revokes active association atomically in Core, clears `Asset.agent_id`, emits `fleet.agent.revoked` via NATS JetStream as durable fallback, and invokes best-effort synchronous gRPC `FleetService/RevokeAgent` (~2.5s timeout) after commit so Fleet reflects `REVOKED`/`OFFLINE` immediately when reachable.

---

### 3.2 Agent Inventory, Summary, Runtime & Compatibility

1. **`GET /api/v1/fleet/agents/summary`** (`fleet:read`)
   - All `connectivity` (`ONLINE | OFFLINE`) and `configuration` (`CONVERGED | PENDING | ERROR | UNASSIGNED`) counts are evaluated strictly on `ACTIVE` agents using the exact same rules as `GET /api/v1/fleet/agents`.
   - Response (`200 OK`):
     ```json
     {
       "generated_at": "2026-12-14T04:18:00.000Z",
       "lifecycle": {
         "total_agents": 120,
         "active_nodes": 98,
         "recently_enrolled_24h": 6,
         "by_trust_status": { "ACTIVE": 100, "REVOKED": 20 },
         "pending_invitations": 3
       },
       "connectivity": {
         "by_status": { "ONLINE": 92, "OFFLINE": 8 },
         "online_rate": 0.92,
         "stale_24h": 3
       },
       "configuration": {
         "by_state": { "CONVERGED": 84, "PENDING": 7, "ERROR": 2, "UNASSIGNED": 7 }
       }
     }
     ```
2. **`GET /api/v1/fleet/agents`** (`fleet:read`)
   - Query: `cursor?` (uuid), `limit?` (1..50, default 20), `node_id?` (uuid), `trust_status?` (`ACTIVE | REVOKED`), `search?` (hostname, IP, `agent_id`, or Asset name), `connectivity?` (`ONLINE | OFFLINE`), `config_state?` (`UNASSIGNED | PENDING | CONVERGED | ERROR`), `managed_by?` (`MANUAL | POLICY`), `os?`, `env?`.
   - Response (`200 OK`, paginated `FleetAgentView`): `[{ "agent_id", "node": { "id", "name": string | null } | null, "hostname": string | null, "primary_ip": string | null, "os": string | null, "os_version": string | null, "env": string | null, "collector_version": string | null, "started_at": string | null, "trust_status": "ACTIVE | REVOKED | UNKNOWN", "connectivity": "ONLINE | OFFLINE", "last_seen_at": string | null, "config_state": "UNASSIGNED | PENDING | CONVERGED | ERROR", "managed_by": "MANUAL | POLICY" | null, "policy": { "id", "name" } | null, "asset_association": { "asset_association_id", "association_status": "ACTIVE | REVOKED" } | null }]`.
3. **`GET /api/v1/fleet/agents/:agentId`** (`fleet:read`) -> Response (`200 OK`): single `FleetAgentView` item with the exact same enriched fields (`404` if not found).
4. **`GET /api/v1/fleet/agents/:agentId/runtime`** (`fleet:read`)
   - Response (`200 OK`): `{ "agent_id", "live": boolean, "os"?, "os_version"?, "cpu_arch"?, "vendor"?, "serial_number"?, "primary_ip"?, "ip_addresses"?: string[], "hostname"?, "env"?, "service_name"?, "service_version"?, "host_tags": Record<string,string>, "advertised_capabilities": string[], "available_components": { "hash"?, "complete": boolean, "items": [{ "kind", "type" }], "reported_at"? }, "configured_env_keys": string[] }`.
5. **`POST /api/v1/fleet/agents/:agentId/compatibility-check`** (`fleet:read`)
   - Request: `{ "revision_id"?: "<uuid>", "required_components"?: [{ "kind": "receiver|processor|exporter|extension|connector", "type": "<str>" }] }` (at least one required).
   - Response (`200 OK`): `{ "compatible": boolean, "reason": string, "missing": [{ "kind", "type" }], "missing_env_vars": string[] }` (3-layer pre-flight: runtime eligibility, components, and collector env keys -> `reason: "MISSING_ENV_VARS"` when missing).

---

### 3.3 Catalog, Templates, Composer, SecretGuard & Revisions

1. **`GET /api/v1/fleet/catalog/components`** (`fleet:read`), query `kind?` — items include optional `platforms?: ("linux" | "windows")[]`.
2. **`GET /api/v1/fleet/templates`** (`fleet:read`), query `cursor?`, `limit?` (1..100) — items include optional `stack?: "redis" | "postgresql" | "docker" | "host" | "application"`, `signal?: "metrics" | "logs" | "traces"`, and `platforms?: ("linux" | "windows")[]`.
3. **`POST /api/v1/fleet/templates/instantiate-bundle`** (`fleet:config:write`) — Request `{ "items": [{ "template_id", "params"?: {} }], "inherit_live"?: false }` (1..10 items) → `{ "draft_json", "raw_yaml_preview", "required_components", "referenced_env_vars" }` (`400 TEMPLATE_BUNDLE_CONFLICT` on conflicting shared component configs).
4. **`POST /api/v1/fleet/templates/:templateId/instantiate`** (`fleet:config:write`) → `{ "draft_json", "raw_yaml_preview", "required_components", "referenced_env_vars" }`.
5. **`POST /api/v1/fleet/composer/compile`** (`fleet:config:write`): `dry_run: true` → `200 OK` (`{ valid, raw_yaml, required_components, referenced_env_vars, diagnostics }`), `dry_run: false` → `201 Created` (`RevisionView` + `valid`, `diagnostics`, `deduplicated`, `referenced_env_vars`) (`two_way_sync: true` → `501 TWO_WAY_SYNC_DEFERRED`; plaintext secret outside `${env:...}` → `409`).
6. **`POST /api/v1/fleet/revisions`** (`fleet:config:write`) → `201 Created` (`RevisionView` + `deduplicated`, including `referenced_env_vars`)
7. **`POST /api/v1/fleet/revisions/validate`** (`fleet:config:write`) → `200 OK`
8. **`GET /api/v1/fleet/revisions`** (`fleet:read`) & **`GET /api/v1/fleet/revisions/:revisionId`** (`fleet:read`, includes `referenced_env_vars` excluding `AR_IMMS_*` and `OTEL_GATEWAY_ENDPOINT`)

---

### 3.4 Rollout: Assign, Manual Lock, Bulk Deploy, Policy & Rollback

1. **`GET /api/v1/fleet/agents/:agentId/assignment`** (`fleet:read`)
   - Response (`200 OK`): `AssignmentView`: `{ "agent_id", "enrollment_id", "managed_by": "MANUAL | POLICY", "owner_id", "desired_revision_id", "desired_hash", "previous_revision_id"?, "reported_hash"?, "effective_hash"?, "state": "PENDING | CONVERGED | ERROR", "last_error"?, "updated_by", "updated_at", "effective_at"? }`.
2. **`PUT /api/v1/fleet/agents/:agentId/assignment`** (`fleet:rollout:execute`, `Idempotency-Key` UUIDv4/ULID) → `202 Accepted` (`AssignmentView`, `managed_by = "MANUAL"`).
3. **`POST /api/v1/fleet/agents/:agentId/assignment/rollback`** (`fleet:rollout:execute`, `Idempotency-Key` UUIDv4/ULID) → `202 Accepted` (`AssignmentView`).
4. **`DELETE /api/v1/fleet/agents/:agentId/assignment/manual-lock`** (`fleet:rollout:execute`) → `200 OK` (`AssignmentView`, `managed_by = "POLICY"`).
5. **`POST /api/v1/fleet/deployments`** (`fleet:rollout:execute`, `Idempotency-Key` UUIDv4/ULID)
   - Request: `{ "revision_id": "<uuid>", "target_agent_ids": ["<uuid>"], "force_override"?: boolean, "strategy"?: "immediate|canary|rolling", "canary_percent"?: 0..50, "wave_size"?: 1..1000, "failure_threshold_percent"?: 0..100, "scheduled_at"?: "<iso>", "auto_rollback"?: boolean }`. (Only `target_query` remains deferred → `501`.)
   - Response (`202 Accepted`): `{ "deployment_id", "revision_id", "revision_hash", "force_override", "strategy"?, "canary_percent"?, "scheduled_at"?, "current_wave"?, "total_waves"?, "auto_rollback"?, "paused_reason"?, "status": "IN_PROGRESS | COMPLETED | COMPLETED_WITH_FAILURES | SCHEDULED | PAUSED | ROLLED_BACK", "summary": { "total", "queued", "dispatched", "skipped", "pending", "converged", "error" }, "total_targets", "created_by", "created_at", "updated_at", "deduplicated" }`.
6. **`GET /api/v1/fleet/deployments`** (`fleet:read`, optional `status` filter) & **`GET /api/v1/fleet/deployments/:deploymentId`** (`fleet:read`)
   - Detail includes `targets: [{ "agent_id", "managed_by": "MANUAL | POLICY", "state": "QUEUED | DISPATCHED | SKIPPED", "assignment_state"?: "PENDING | CONVERGED | ERROR", "skip_reason"?, "previous_revision_id"?, "last_error"?, "wave_index"?, "updated_at" }]`.
7. **`POST /api/v1/fleet/deployments/:deploymentId/targets/:agentId/rollback`** (`fleet:rollout:execute`, `Idempotency-Key` UUIDv4/ULID)
   - Body: `{ "atomic_all"?: false }` (`atomic_all: true` → `501`).
   - Response (`202 Accepted`): `{ "deployment_id", "agent_id", "target_state": "QUEUED | DISPATCHED | SKIPPED | UNSPECIFIED", "assignment"?: AssignmentView }`.
8. **Policies:**
   - **`POST /api/v1/fleet/policies`** (`fleet:policy:write`, optional `Idempotency-Key`) — accepts `selector`, `selector_cel`, `priority` (`-1000..10000`), `desired_revision_id`, `enabled` (`remediation_script` → `501`) → `201 Created` `{ ...PolicyView, "matched_agents": string[], "overridden_warnings": PolicyOverrideWarning[], "overridden_manual_agents": string[] }`.
   - **`GET /api/v1/fleet/policies`** (`fleet:read`) → `200 OK` paginated `[{ "policy": PolicyView, "matched_count", "overridden_warning_count", "overridden_manual_count" }]`.
   - **`GET /api/v1/fleet/policies/:policyId`** (`fleet:read`) → `200 OK` `{ ...PolicyView, "matched_agents", "overridden_warnings", "overridden_manual_agents" }`.
   - **`PATCH /api/v1/fleet/policies/:policyId`** (`fleet:policy:write`) — accepts `selector`, `clear_selector`, `selector_cel`, `clear_selector_cel`, `priority`, `desired_revision_id`, `enabled` → `200 OK` `{ "policy": PolicyView, "matched_agents", "overridden_warnings", "overridden_manual_agents" }`.
   - **`DELETE /api/v1/fleet/policies/:policyId`** (`fleet:policy:write`) → `204 No Content`.

---

### 3.5 Day-2 Operations (`Snapshots`, `Preview`, `Diagnostics`, `Restart`) & Audit

1. **`POST /api/v1/fleet/agents/:agentId/snapshots`** (`fleet:ops:execute`) → `200 OK`
2. **`POST /api/v1/fleet/preview`** (`fleet:ops:execute`) → `200 OK`
3. **`GET /api/v1/fleet/agents/:agentId/diagnostics`** (`fleet:read`) → `200 OK` (`start_time_unix_nano` and `status_time_unix_nano` are strings)
4. **`POST /api/v1/fleet/agents/:agentId/restart`** (`fleet:ops:execute`, header `Idempotency-Key` UUIDv4/ULID) → `202 Accepted`, `Location: /api/v1/fleet/operations/{operation_id}`
   - Pass `{ upgrade_binary: true, target_version }` to initiate a Phase 1 Mode B single-agent `ar-imms-otelcol` binary upgrade (response adds `operation_type: "BINARY_UPGRADE"`, `package_name`, `target_version`, `package_status`, etc.). `host_reboot: true` remains `501`.
5. **`GET /api/v1/fleet/operations/:operationId`** (`fleet:read`)
   - Polls `COLLECTOR_RESTART` or `BINARY_UPGRADE` operations (`200 OK`): `{ "operation_id", "type": "COLLECTOR_RESTART" | "BINARY_UPGRADE", "agent_id", "target": { "type": "AGENT", "id" }, "status", "previous_start_time", "new_start_time", "requested_at", "completed_at": string | null, "error": { "message": string } | null, "upgrade"?: { "package_name", "previous_version"?, "target_version", "new_version"?, "package_status"?, "rolled_back" } }`.
6. **`GET /api/v1/fleet/audit-events`** & **`GET /api/v1/fleet/agents/:agentId/audit-events`** (`fleet:read`)
   - `GET /api/v1/fleet/audit-events` also supports `limit` (`1..100`), `verify_hash_chain=true` (returns `{ valid, checked_count, broken_at_seq?, broken_event_id?, latest_seq?, latest_hash? }`), and `export=ndjson|cef` (downloads raw `fleet-audit-events.ndjson` or `fleet-audit-events.cef`).

---

### 3.6 Asset Projection & Lifecycle Transitions (`asset-topology`)

1. **`GET /api/v1/asset-topology/assets`** (`asset:read`)
   - Supports `asset_type` (`NODE | PDU | COOLING`), `agent_id?`, `has_agent?`, `cursor`, `page_size`, `lifecycle_state`, `rack_id`, `is_placed`, `search`.
   - Returns `Asset` / `AssetReference` containing `agent_id: string | null`.
2. **Lifecycle Endpoints** (`asset:manage` + `IT_ADMIN`):
   - **`DELETE /api/v1/asset-topology/assets/:asset_id/placement`** (`unmapAsset`) → `204 No Content`
   - **`POST /api/v1/asset-topology/assets/:asset_id/retire`** (`retireAsset`) → `204 No Content`
   - **`POST /api/v1/asset-topology/assets/:asset_id/unretire`** (`unretireAsset`) → `204 No Content`
   - **`DELETE /api/v1/asset-topology/assets/:asset_id/purge`** (`purgeAsset`) → `204 No Content`
   - All four execute atomically inside a Core MongoDB transaction; if an active Fleet binding (or pending invitation on `purge`) exists, Core revokes locally, clears `agent_id`, and emits `fleet.agent.revoked` via transactional outbox + NATS JetStream.
