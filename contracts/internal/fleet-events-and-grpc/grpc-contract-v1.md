# Fleet gRPC Behavioral Contract — v1

**Status:** Synced to implemented `core-backend` and `fleet-manager` behavior.  
**Scope:** Identity, Invitations, Revocation, Inventory Summary, Runtime Compatibility, Configuration, Rollout, and Day-2 Operations.  
**Companion:** [`../proto/arimms/fleet/v1/fleet.proto`](../proto/arimms/fleet/v1/fleet.proto) (`arimms.fleet.v1.FleetService`) plus `fleet-manager/proto/` (`AgentRuntimeService`, `ConfigurationService`, `RolloutService`, `OperationsService`).

## 1. Authority and boundaries

- `fleet.proto` (and the domain protos under `fleet-manager/proto/`) are authoritative for RPC signatures, field numbers, types, presence, and enum values. This document is authoritative for gRPC behavior; comments must agree.
- Core and Fleet pin the same shared-docs commit and generate bindings from it. Domain models and application ports remain local; generated types stay at transport boundaries.
- Core owns human IAM, Node eligibility, business binding, and business audit. Fleet owns Agent identity, enrollment generations, credentials, desired config, rollout, and technical effects.
- `arimms.fleet.v1.FleetService` exposes **7 unary RPCs** over private mTLS (`:18083`), alongside the 4 domain gRPC services documented in Section 4. Agent enrollment/recovery HTTPS, OpAMP WSS, and OTLP introspection contracts remain unchanged (`fleet-agent-http-v1.openapi.yaml`). Asynchronous enrollment completion and agent revocation use **NATS JetStream** (`FLEET_EVENTS`), and bulk deployment fan-out uses **NATS JetStream** (`FLEET_COMMANDS`).
- Reuse existing Fleet CA, Client CA, and Ingress CA. Core verifies Fleet server chain and DNS SAN; Fleet verifies client chain and configured Core service identity (`FLEET_ENROLLMENT_CORE_CLIENT_CN`). The Ingress client certificate is not authorized for gRPC. Private listener; no public proxy or new CA.

## 2. Common invariants

| Identity | Meaning |
|---|---|
| `agent_id` | Stable registered Agent identity; canonical lowercase hyphenated UUID, no normalization. |
| `enrollment_id` | Fleet-generated UUIDv4 for one enrollment generation; immutable. |
| `node_id` | Core-owned external reference; Fleet does not resolve business eligibility. |
| `invitation_id` | Opaque Fleet-generated identifier. Not a token. |
| `credential_id` | Authentication credential identity only; never a Core/Fleet binding fence. |

At most one active enrollment per Agent and per associated Node. Revocation keeps Agent and enrollment history. New authorized re-enrollment produces a new enrollment ID and scoped credentials; Agent ID remains unchanged. Trust status describes enrollment state, not connectivity, health, or token expiry.

### Validation and presence

- Reject missing required logical values, empty strings, surrounding whitespace, and invalid enum values (including `UNSPECIFIED`). Optional values must not be supplied empty or with invalid values. Do not silently trim/normalize IDs.
- Node and invitation IDs: nonempty, at most 128 ASCII characters matching `[A-Za-z0-9._:-]+`. Actor ID: 1–128 characters, no surrounding whitespace. Idempotency key: 16–128 characters, no surrounding whitespace. Do not use actor ID as authentication. Core public invitation Node IDs must remain UUIDs accepted by the Agent response validator.
- Agent ID and list cursor: canonical lowercase UUID syntax. Enrollment ID is UUIDv4.
- Timestamps are valid protobuf Timestamp values; expiration is determined by Fleet's clock. No client-supplied current time.
- Core validates response presence, identity correlation, enum, and cross-field invariants before using results (`502 FLEET_INVALID_RESPONSE` on invariant failure).

### Error and retry policy

| gRPC status | Meaning | Core handling |
|---|---|---|
| `INVALID_ARGUMENT` | Malformed fields, unsupported filter, or invalid TTL/input | Protocol/validation failure (`400`); no retry |
| `UNAUTHENTICATED` | No authenticated caller (TLS handshake failure) | Security/configuration failure; no retry loop |
| `PERMISSION_DENIED` | Verified caller is not the configured Core identity, or missing `x-arimms-actor-id` | Security/configuration failure |
| `NOT_FOUND` | Requested resource absent | `FleetNotFoundError` (`404`); nullable read ports convert to `null` |
| `FAILED_PRECONDITION` / `ALREADY_EXISTS` | State conflict, incompatible idempotency replay, rejected invitation, cooldown, or invariant violation | `FleetConflictError` (HTTP `409`); no automatic retry |
| `UNIMPLEMENTED` | Explicitly deferred capability (`BRANCH[...]` with `google.rpc.ErrorInfo` domain `fleet.arimms.internal`) | `FleetBranchDeferredError` (HTTP `501`) |
| `RESOURCE_EXHAUSTED` | Upstream rate/capacity exhaustion | `FleetUnavailableError` (HTTP `503 FLEET_UNAVAILABLE`) |
| `UNAVAILABLE` | Transient backend/transport failure or ambiguous storage result | `FleetUnavailableError` (HTTP `503 FLEET_UNAVAILABLE`) |
| `DEADLINE_EXCEEDED` / `CANCELLED` | Deadline/caller cancellation | Do not infer rollback; surface `503` |
| `INTERNAL` | Unexpected non-transient implementation failure | Sanitized failure |

Use `x-request-id` (lowercase gRPC metadata) for correlation. Default deadline: 5 s (configurable); bounded retry for reads and idempotent commands on transient unavailability only.

## 3. `arimms.fleet.v1.FleetService` (8 RPCs)

### `CreateInvitation`

- **Request:** `{ node_id, actor_id, idempotency_key, optional uint32 requested_ttl_seconds, optional string target_agent_id }` (field 1 `operation_id` is `reserved`).
- **Response:** `{ invitation_id, node_id, EnrollmentOperationStatus status, invitation_token, google.protobuf.Timestamp expires_at }` (field 1 `operation_id` is `reserved`).
- **Enums:** `EnrollmentOperationStatus`: `PENDING`, `EXCHANGED`, `CANCELLED`, `EXPIRED`.
- **Behavior:** Issues a pending one-use invitation for an eligible `node_id` (`TTL` default 600s, explicit 60–86400s). Ordinary invitation (`target_agent_id` absent) authorizes an unregistered Agent ID only; targeted invitation (`target_agent_id` present) requires an existing registered Agent with no active enrollment and its latest revoked enrollment on the same `node_id`. Same `idempotency_key` and normalized fingerprint replays the same pending `invitation_token` and `expires_at` while escrow is valid; changed fingerprint or consumed/cancelled/expired state returns `FAILED_PRECONDITION`. When a new `idempotency_key` is received while an unexpired `PENDING` invitation (`expires_at > now`) already exists for the same `node_id`, returns `FAILED_PRECONDITION` with `google.rpc.ErrorInfo` (`domain: "fleet.arimms.internal"`, `reason: "ACTIVE_INVITATION_EXISTS"`, `metadata: { existing_invitation_id, expires_at }`).

### `CancelInvitation`

- **Request:** `{ invitation_id }` (field 2 `operation_id` is `reserved`).
- **Response:** `{}` (`CancelInvitationResponse`).
- **Behavior:** Atomically invalidates a `PENDING` invitation and erases its replay escrow without revoking any enrollment. Already cancelled or expired returns `OK`; unknown `invitation_id` returns `NOT_FOUND`; already exchanged invitation returns `FAILED_PRECONDITION`. Mapped by Core `DELETE /api/v1/fleet/invitations/{invitationId}` → `204 No Content`.

### `ListInvitations`

- **Request:** `{ optional cursor, optional uint32 limit (1..50, default 20), optional EnrollmentOperationStatus status, optional string node_id, optional string target_agent_id }`.
- **Response:** `{ repeated InvitationSummary items, optional string next_cursor }` where `InvitationSummary` = `{ invitation_id, node_id, status, expires_at, optional target_agent_id, optional agent_id, optional enrollment_id, created_by, optional created_at }`.
- **Behavior:** Ascending `invitation_id` cursor pagination returning secret-free metadata (`token_hash` and `invitation_token` are never projected or returned). Effective `PENDING` vs `EXPIRED` status is evaluated against `expires_at > now`.

### `GetAgent`

- **Request:** `{ agent_id }`.
- **Response:** `{ AgentView agent }` where `AgentView` = `{ agent_id, optional enrollment_id, optional node_id, TrustStatus trust_status, optional ConnectivityStatus connectivity, optional os, optional os_version, optional env, optional hostname, optional primary_ip, optional ManagedByStatus managed_by, optional last_seen_at, optional ConfigState config_state, optional collector_version, optional started_at, optional AgentPolicyRef policy }`.
- **Behavior:** Returns one representative view rooted at the Agent registry: active enrollment if present, otherwise latest revoked enrollment (`enrolled_at DESC, enrollment_id DESC`); `UNKNOWN` if no enrollments exist. Observation and assignment enrichment match `ListAgents`. Multiple active enrollments return `FAILED_PRECONDITION`.

### `ListAgents`

- **Request:** `{ optional cursor, optional uint32 limit (1..50, default 20), optional node_id, optional TrustStatus trust_status (ACTIVE | REVOKED), optional string search, optional ConnectivityStatus connectivity (ONLINE | OFFLINE), optional string os, optional string env, optional ManagedByStatus managed_by (MANUAL | POLICY), repeated string search_node_ids, optional ConfigState config_state (UNASSIGNED | PENDING | CONVERGED | ERROR) }`.
- **Response:** `{ repeated AgentView items, optional string next_cursor }` where `AgentView` carries `connectivity`, `last_seen_at`, `config_state`, `managed_by`, `policy`, `os`, `os_version`, `env`, `hostname`, `primary_ip`, `collector_version`, and `started_at` (observation fields gated on matching active `enrollment_id`).
- **Behavior:** Ascending `agent_id` order, cursor-paginated, one representative `AgentView` per registered Agent. Historical `REVOKED` agents superseded by an `ACTIVE` or newer enrollment (`enrolled_at DESC, enrollment_id DESC`) on the same `node_id` are excluded (they remain directly readable via `GetAgent` for audit traceability). `search` matches case-insensitively across `agent_id`, `hostname`, `primary_ip`, `ip_addresses`, and `search_node_ids` (resolved from Core Asset names).

### `GetActiveAgentByNode`

- **Request:** `{ node_id }`.
- **Response:** `{ AgentView agent }` (`ACTIVE`, `node_id` matching request, `enrollment_id` present).
- **Behavior:** Exact invariant lookup for the sole active enrollment on `node_id`. Zero matches → `NOT_FOUND`; multiple active enrollments → `FAILED_PRECONDITION`.

### `RevokeAgent`

- **Request:** `{ agent_id, enrollment_id, node_id, reason }`.
- **Response:** `{}` (`RevokeAgentResponse`).
- **Behavior:** Idempotently revokes an enrolled Agent's active enrollment + scoped credentials (OpAMP & OTLP), cancels any pending invitations for `node_id`, and disconnects live OpAMP sessions. Accepts empty `agent_id` and `enrollment_id` when `node_id` is provided and only has `PENDING` invitations (when provided, `agent_id` and `enrollment_id` must both be set). `reason` records audit context (e.g., `MANUAL_UNLINK`, `ASSET_UNMAPPED`, `ASSET_RETIRED`, `ASSET_PURGED`). Primary async revocation path uses NATS JetStream (`fleet.agent.revoked`); `POST /api/v1/fleet/asset-associations/{associationId}/unlink` also invokes `RevokeAgent` synchronously on a best-effort short timeout (2.5s) immediately after committing the local MongoDB transaction + NATS outbox event, keeping NATS JetStream as durable retry fallback. `RevokeAgent` also serves as the synchronous gRPC fallback when NATS is disabled.

### `GetInventorySummary`

- **Request:** `{}` (`GetInventorySummaryRequest`).
- **Response:** `{ generated_at, lifecycle { total_agents, active_nodes, recently_enrolled_24h, by_trust_status { active, revoked }, pending_invitations }, connectivity { by_status { online, offline }, online_rate, stale_24h }, configuration { by_state { converged, pending, error, unassigned } } }`.
- **Behavior:** Computed via a single MongoDB `$facet` aggregation rooted in `identity_agents`, fronted by a short 10s TTL singleflight cache with an epoch generation guard. Cache entries are invalidated immediately on invitation create/cancel, agent enroll/re-enroll, revoke/uninstall, connectivity change (`ONLINE <-> OFFLINE`), assignment update (`PENDING <-> CONVERGED | ERROR`), and stale sweep transitions; Core Backend sets `Cache-Control: no-store` on both `GET /api/v1/fleet/agents/summary` and `GET /api/v1/fleet/agents`. Historical `REVOKED` agents superseded by an `ACTIVE` or newer enrollment (`enrolled_at DESC, enrollment_id DESC`) on the same `node_id` are excluded so re-enrolling the same node does not inflate `lifecycle.total_agents` or `lifecycle.by_trust_status.revoked`. Fails closed (`FAILED_PRECONDITION`) if any agent has multiple `ACTIVE` enrollments or has no `ACTIVE`/`REVOKED` enrollment. Derives `ONLINE | OFFLINE` connectivity from `identity_agents.last_seen_at` (`< 90s` => `ONLINE`, otherwise `OFFLINE`), computes `online_rate = ONLINE / ACTIVE` rounded to 4 decimal places (`0` when `ACTIVE == 0`), and joins `fleet_assignments` for V2 `configuration.by_state` (`CONVERGED`, `PENDING`, `ERROR`, `UNASSIGNED`).
- **Core Fail-Closed Invariants (`502 FLEET_INVALID_RESPONSE` if violated):**
  - `lifecycle.by_trust_status.active + lifecycle.by_trust_status.revoked == lifecycle.total_agents`
  - `connectivity.by_status.online + connectivity.by_status.offline == lifecycle.by_trust_status.active`
  - `configuration.by_state.converged + configuration.by_state.pending + configuration.by_state.error + configuration.by_state.unassigned == lifecycle.by_trust_status.active`
  - `lifecycle.active_nodes <= lifecycle.by_trust_status.active`, `connectivity.stale_24h <= connectivity.by_status.offline`, `lifecycle.recently_enrolled_24h <= lifecycle.total_agents`, and `connectivity.online_rate` matches `round_4dp(ONLINE / ACTIVE)`.

## 4. Additional Implemented Fleet gRPC Services

All four services below run on the same private mTLS gRPC listener (`fleet-manager:18083`). Domain errors map via `google.rpc.ErrorInfo` (domain `fleet.arimms.internal`) for deferred branches (`UNIMPLEMENTED` → HTTP `501`) and conflicts (`FAILED_PRECONDITION` / `ALREADY_EXISTS` → HTTP `409`).

### `arimms.fleet.identity.v1.AgentRuntimeService` (`proto/fleet/identity/v1/runtime.proto`)

| RPC | Request → Response | Notes |
|---|---|---|
| `GetAgentRuntime` | `{ agent_id }` → `{ agent_id, live, os, env, service_name, service_version, advertised_capabilities[], available_components { hash, complete, items[], reported_at }, host_tags, configured_env_keys[], lifecycle_status, stale_since }` | Read-only live session inspection. Offline returns `live=false`. Live sessions normalize `lifecycle_status="ACTIVE"` and clear `stale_since`. |
| `CheckCompatibility` | `{ agent_id, required_components[], required_env_vars[] }` → `{ compatible, reason, missing[], missing_env_vars[] }` | Offline returns `compatible=false`, `reason="RUNTIME_NOT_ELIGIBLE"`; missing required collector env keys returns `compatible=false`, `reason="MISSING_ENV_VARS"`. |

### `arimms.fleet.config.v1.ConfigurationService` (`proto/fleet/v1/configuration.proto`)

| RPC | Request → Response | Notes |
|---|---|---|
| `CreateRevision` | `{ raw_yaml, description }` → `{ revision, deduplicated }` | Requires `x-arimms-actor-id`. SecretGuard + `ar-imms-otelcol validate`; deduplicates by LF-normalized SHA-256. |
| `GetRevision` | `{ revision_id }` → `{ revision }` | Immutable `Revision` (`RAW_YAML \| COMPOSER`, `VALIDATED`). |
| `ListRevisions` | `{ cursor, limit, source }` → `{ items[], next_cursor }` | Descending creation order; returns `RevisionSummary[]` (no `raw_yaml`). |
| `ValidateConfig` | `{ raw_yaml }` → `{ valid, required_components[], diagnostics[] }` | Dry-run SecretGuard + `otelcol validate`. |
| `ListCatalogComponents` | `{ kind }` → `{ catalog_version, items[] }` | Curated `ar-imms-otelcol` catalog and JSON schemas. |
| `ListTemplates` | `{ cursor, limit }` → `{ items[], next_cursor }` | Copy-on-Create starter templates. |
| `InstantiateTemplate` | `{ template_id, params_json, inherit_live }` → `{ draft_json, raw_yaml_preview, required_components[] }` | Independent draft instantiation. |
| `ComposeRevision` | `{ composer_json, dry_run, description }` → `{ valid, raw_yaml, required_components[], diagnostics[], revision, deduplicated }` | `dry_run=false` requires `x-arimms-actor-id`. |

### `arimms.fleet.rollout.v1.RolloutService` (`proto/fleet/rollout/v1/rollout.proto`)

- **Enums:**
  - `ManagedBy`: `MANUAL`, `POLICY`
  - `AssignmentState`: `PENDING`, `CONVERGED`, `ERROR`
  - `DeploymentStatus`: `IN_PROGRESS`, `COMPLETED`, `COMPLETED_WITH_FAILURES`, `SCHEDULED`, `PAUSED`, `ROLLED_BACK`
  - `DeploymentTargetState`: `QUEUED`, `DISPATCHED`, `SKIPPED`
- **Metadata:** Mutating RPCs require `x-arimms-actor-id`; idempotent RPCs require `x-idempotency-key` or `request.idempotency_key`. Supports both `linux` (`amd64`/`arm64`) and `windows` targets.

| RPC | Request → Response | Notes |
|---|---|---|
| `AssignAgent` | `{ agent_id, revision_id, idempotency_key }` → `{ assignment }` | Sets `MANUAL` lock, pushes `$REMOTE_CONFIG` via OpAMP. |
| `GetAssignment` | `{ agent_id }` → `{ assignment }` | Returns `state` (`PENDING \| CONVERGED \| ERROR`), hashes, `previous_revision_id`. |
| `RollbackAgent` | `{ agent_id, target_revision_id, idempotency_key }` → `{ assignment }` | Falls back to `previous_revision_id` when `target_revision_id` is omitted. |
| `ReleaseManualOwnership` | `{ agent_id, idempotency_key }` → `{ assignment }` | Transitions `MANUAL` → `POLICY` and triggers policy re-evaluation. |
| `CreateDeployment` | `{ revision_id, target_agent_ids[], force_override, idempotency_key, strategy, canary_percent, wave_size, failure_threshold_percent, scheduled_at, auto_rollback, ...deferred }` → `{ deployment, deduplicated }` | Supports `immediate`, `canary` (`canary_percent` 1..50), `rolling` (`wave_size` 1..1000), `scheduled_at`, and `auto_rollback`. Enqueues active-wave targets onto NATS JetStream `FLEET_COMMANDS` (`fleet.rollout.reconcile.<agent_id>`). Only `target_query` remains `UNIMPLEMENTED`. |
| `ListDeployments` | `{ cursor, limit, status }` → `{ items[], next_cursor }` | Cursor-paginated `DeploymentSummaryItem[]` including `strategy`, `canary_percent`, `scheduled_at`, `current_wave`, `total_waves`, `auto_rollback`, `paused_reason`. |
| `GetDeployment` | `{ deployment_id }` → `{ deployment }` | Summary (`total, queued, dispatched, skipped, pending, converged, error`) + `targets[]` (each with `state`, `assignment_state`, and `wave_index`). |
| `RollbackDeploymentTarget` | `{ deployment_id, agent_id, idempotency_key, atomic_all }` → `{ deployment_id, agent_id, target_state, assignment }` | `atomic_all=true` returns `UNIMPLEMENTED`. |
| `CreatePolicy` | `{ name, selector, desired_revision_id, enabled, idempotency_key, selector_cel, priority, ...deferred }` → `{ policy, matched_agents[], overridden_warnings[], overridden_manual_agents[] }` | Exact-match `selector` and/or `selector_cel` (`maxLength: 512`, cost limit `1000`) with `priority` (`-1000..10000`). Winning order: `priority` DESC, specificity DESC (`+1` for `selector_cel`), `updated_at` DESC, `policy_id` ASC. Only `remediation_script` remains `UNIMPLEMENTED`. |
| `ListPolicies` | `{ cursor, limit, optional enabled }` → `{ items[], next_cursor }` | Each item has `policy` (including `selector_cel`, `priority`), `matched_count`, `overridden_warning_count`, `overridden_manual_count`. |
| `GetPolicy` | `{ policy_id }` → `{ policy, matched_agents[], overridden_warnings[], overridden_manual_agents[] }` | Live match and override breakdown. |
| `UpdatePolicy` | `{ policy_id, name, selector, clear_selector, desired_revision_id, enabled, selector_cel, clear_selector_cel, priority, ...deferred }` → `{ policy, matched_agents[], overridden_warnings[], overridden_manual_agents[] }` | Re-evaluates affected agents. Only `remediation_script` returns `UNIMPLEMENTED`. |
| `DeletePolicy` | `{ policy_id }` → `{}` | Leaves running Collector configs untouched; re-evaluates remaining policies. |

### `arimms.fleet.operations.v1.OperationsService` (`proto/fleet/operations/v1/operations.proto`)

All 5 RPCs require `x-arimms-actor-id` (`PermissionDenied`).

| RPC | Request → Response | Notes |
|---|---|---|
| `CaptureSnapshot` | `{ agent_id, pipeline, max_items, timeout_ms, ...deferred }` → `{ snapshot_id, signal, items_json[], truncated, captured_at }` | OpAMP `CustomMessage` `io.arimms.snapshot.v1`. |
| `PreviewProcessor` | `{ signal, snapshot_items_json[], draft_processor_yaml, ...deferred }` → `{ before_json[], after_json[], warnings[] }` | Zero-network isolated `ar-imms-otelcol` sandbox. |
| `GetAgentDiagnostics` | `{ agent_id, max_log_lines, timeout_ms, ...deferred }` → `{ agent_id, overall_healthy, start_time_unix_nano, components_health[], error_logs[], truncated, redacted, captured_at }` | OpAMP `CustomMessage` `io.arimms.diagnostics.v1`. |
| `RestartCollector` | `{ agent_id, idempotency_key, host_reboot, upgrade_binary, target_version }` → `{ operation_id, agent_id, status, previous_start_time_unix_nano, new_start_time_unix_nano, requested_at, verified_at, last_error, operation_type, package_name, previous_version, target_version, new_version, package_status, rolled_back }` | Native OpAMP `CommandType_Restart` (60s cooldown, 30s verify window); when `upgrade_binary: true` + `target_version`, initiates Mode B `ar-imms-otelcol` binary upgrade (120s cooldown, 180s verify window) with SigV4 presigned URL; `host_reboot: true` deferred (`501`). |
| `GetRestartOperation` | `{ operation_id }` → `{ operation_id, agent_id, status, previous_start_time_unix_nano, new_start_time_unix_nano, requested_at, verified_at, last_error, operation_type, package_name, previous_version, target_version, new_version, package_status, rolled_back }` | Mapped to `GET /api/v1/fleet/operations/{operationId}` (`COLLECTOR_RESTART` and `BINARY_UPGRADE`). |
