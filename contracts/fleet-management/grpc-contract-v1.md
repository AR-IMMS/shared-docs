# Fleet gRPC Behavioral Contract — v1

**Status:** Synced to implemented `core-backend` and `fleet-manager` behavior.  
**Scope:** Identity, Enrollment Gate, Inventory Summary, Runtime Compatibility, Configuration, Rollout, and Day-2 Operations.  
**Companion:** `proto/arimms/fleet/v1/fleet.proto` (`arimms.fleet.v1.FleetService`) plus `fleet-manager/proto/` (`AgentRuntimeService`, `ConfigurationService`, `RolloutService`, `OperationsService`).

## 1. Authority and boundaries

- `fleet.proto` is authoritative for RPC signatures, field numbers, types, presence and enum values. This document is authoritative for gRPC behavior; comments must agree. Do not maintain another handwritten wire schema in either repository.
- Core and Fleet pin the same shared-docs commit and generate bindings from it. Domain models and application ports remain local; generated types stay at transport boundaries.
- Core owns human IAM, Node eligibility, business binding and workflow policy. Fleet owns Agent identity, enrollment generations, credentials, gate ownership and technical effects. A successful Fleet command does not imply Core business finalization.
- Use the nine unary RPCs in `arimms.fleet.v1.FleetService` (plus the four implemented domain gRPC services documented in Section 7). Existing agent enrollment/recovery HTTPS, OpAMP, OTLP and OTLP introspection contracts remain unchanged. Native Restate remains the durable unlink and Asset-Agent cascade transport.
- Reuse existing Fleet CA, Client CA and Ingress CA. Core verifies Fleet server chain and DNS SAN; Fleet verifies client chain and configured Core service identity (existing CN policy). The Ingress client certificate is not authorized for FleetService. Private listener; no public proxy or new CA.

## 2. Common invariants

| Identity | Meaning |
|---|---|
| `agent_id` | Stable registered Agent identity; canonical lowercase hyphenated UUID, no normalization. |
| `enrollment_id` | Fleet-generated UUIDv4 for one enrollment generation; immutable. |
| `node_id` | Core-owned external reference; Fleet does not resolve business eligibility. |
| `operation_id` | Stable Core operation reference, reused on every retry. Not an enrollment or credential ID. |
| `invitation_id` | Opaque Fleet-generated identifier. Not a token. |
| `credential_id` | Authentication credential identity only; never a Core/Fleet binding fence. |

At most one active enrollment per Agent and per associated Node. Revocation keeps Agent and enrollment history. New authorized re-enrollment produces a new enrollment ID and scoped credentials; Agent ID remains unchanged. Trust status describes enrollment state, not connectivity, health or token expiry.

### Validation and presence

- Reject missing required logical values, empty strings, surrounding whitespace and invalid enum values (including `UNSPECIFIED`). Optional values must not be supplied empty or with invalid values. Do not silently trim/normalize IDs.
- Operation, Node and invitation IDs: nonempty, at most 128 ASCII characters matching `[A-Za-z0-9._:-]+` (proposed common boundary to match Core's existing strict event parser). Actor ID: 1–128 characters, no surrounding whitespace. Idempotency key: 16–128 characters, no surrounding whitespace. Do not use actor ID as authentication. Core public invitation Node IDs must remain UUIDs accepted by the Agent response validator; generic internal reference syntax does not authorize non-UUID Nodes in this flow.
- Agent ID and list cursor: canonical lowercase UUID syntax as implemented in G01.1; current Fleet parser does not check UUID version bits. Enrollment ID must be generated as UUIDv4. Do not tighten Agent UUID version acceptance independently of the shared enrollment contract.
- `gate_version` must be a positive integer representable exactly in JavaScript (maximum 9007199254740991). Generated TS mapping must reject overflow; no lossy conversion. Required message-valued responses must be present.
- Timestamps are valid protobuf Timestamp values; expiration is determined by Fleet's clock. No client-supplied current time.
- Core validates response presence, identity correlation, enum and cross-field invariants before using results. Invalid successful responses are protocol failures, not absence or proof of rollback.

### Error and retry policy

| gRPC status | Meaning | Core handling |
|---|---|---|
| `INVALID_ARGUMENT` | Malformed fields, unsupported filter or invalid TTL/version | Protocol/validation failure; no retry |
| `UNAUTHENTICATED` | No authenticated caller (TLS handshake may fail before an RPC status exists) | Security/configuration failure; no retry loop |
| `PERMISSION_DENIED` | Verified caller is not the configured Core identity | Security/configuration failure |
| `NOT_FOUND` | Requested resource absent | FleetNotFoundError; only read ports documented as nullable convert to null |
| `FAILED_PRECONDITION` / `ALREADY_EXISTS` | State/fence conflict, incompatible idempotency replay, rejected invitation or invariant violation | `FleetConflictError` (HTTP `409`); no automatic retry |
| `UNIMPLEMENTED` | Explicitly deferred capability (`BRANCH[...]` with `google.rpc.ErrorInfo` domain `fleet.arimms.internal`) | `FleetBranchDeferredError` (HTTP `501`) |
| `RESOURCE_EXHAUSTED` | Upstream rate/capacity exhaustion | `FleetUnavailableError` (HTTP `503 FLEET_UNAVAILABLE`) |
| `UNAVAILABLE` | Transient backend/transport failure or ambiguous storage result | `FleetUnavailableError` (HTTP `503 FLEET_UNAVAILABLE`); mutation outcome may be unknown |
| `DEADLINE_EXCEEDED` / `CANCELLED` | Deadline/caller cancellation | Do not infer rollback; preserve mutation identity for reconciliation |
| `INTERNAL` | Unexpected non-transient implementation failure | Sanitized failure; never assume mutation rolled back |

Use typed validation/domain errors, not substring matching of errors. The single conflict status intentionally preserves the existing coarse domain conflict model. Never expose raw database errors, invitation tokens, recovery proofs or credentials in logs, status messages, tracing or metadata. Use `x-request-id` (existing correlation header, lowercase gRPC metadata) as gRPC metadata; the operation/idempotency fields in the proto are authoritative. No duplicate header authority.

Default proposed total deadline: 5 s (configurable); bounded retry for reads and idempotent commands on transient unavailability only, within the original deadline. Preserve the exact command identity/payload on retry. Do not stack unbounded transport retries and workflow retries. On uncertain mutations, reconcile via the existing operation journal or replay with original keys/fence. Native Restate retains its own retry and terminal-error behavior.

## 3. RPC behavior

### CreateInvitation

**Purpose:** issue a pending one-use invitation for an eligible Node. Core authenticates and authorizes the actor, verifies Node eligibility and persists the operation intent before calling Fleet.

**Preconditions:** valid actor/operation/key/Node; gate open with no pending owner for a new issuance. TTL absent = configured default; present = 60–86400 seconds and not above configured maximum. Ordinary invitation authorizes only a previously unregistered Agent ID. Targeted invitation requires the exact registered Agent, no active enrollment and its latest enrollment revoked on the same Node. No cross-Node reassignment. Recheck targeted eligibility and gate at exchange, in the existing atomic transaction. Issuance alone does not enroll an Agent or reserve successful exchange.

**Success:** return PENDING, matching operation/Node IDs, invitation ID, original token and expiration. Store invitation and encrypted replay escrow atomically. Do not expose credentials. Core must not journal/log plaintext invitation secrets outside the existing approved secret handling.

**Replay:** key is scoped to authenticated Core identity; same key, operation and normalized fingerprint (principal, CREATE_INVITATION, Node, target or absence, effective TTL) returns the same pending token/expiry while valid escrow exists. Do not regenerate a token or extend TTL. Original actor/audit remains unchanged; actor is not part of the existing Fleet fingerprint. Core must persist the target in its own immutable operation intent/fingerprint and resend it from that record on pending-create recovery; absence and a concrete target are distinct intents. A replay is not a new gate acquisition; exchange still checks the gate. Changed fingerprint/operation, operation collision or consumed/cancelled/expired/non-replayable invitation → FAILED_PRECONDITION. Missing target → NOT_FOUND. Gate closed, target active/wrong Node/no revoked history → FAILED_PRECONDITION. Backend uncertainty → UNAVAILABLE.

### CancelInvitation

**Preconditions:** valid invitation and its original operation ID. Unknown invitation → NOT_FOUND; mismatched operation or exchanged invitation → FAILED_PRECONDITION.

**Success:** invalidate a pending invitation and erase its replay escrow atomically; never revoke an enrollment. Already cancelled or expired → OK, without recreating or reviving the invitation. Preserve the existing persisted-expiration handling; a logically expired pending record may be marked CANCELLED by cancellation, but cannot be exchanged. Repeat exact cancellation → OK. Exchange and cancellation race through the same transaction: only one can consume the pending invitation.

### GetEnrollmentOperation

**Preconditions:** valid operation ID. Unknown → NOT_FOUND.

**Success:** return matching operation, invitation and Node IDs. Map stored REDEEMED to EXCHANGED; pending at/past expiry is reported EXPIRED. `agent_id` and `enrollment_id` are both present exactly when EXCHANGED, representing the original committed generation, even after later revoke or re-enroll. Read these from the historical invitation/exchange record, not the Agent's current enrollment. No token or credential ID. Missing/inconsistent historical IDs → FAILED_PRECONDITION. Read-only; safe to retry.

### GetAgent

**Preconditions:** valid Agent ID. Unknown Agent → NOT_FOUND.

**Success:** one `AgentView` rooted at Agent registry; select the active enrollment, otherwise latest revoked by `enrolled_at DESC, enrollment_id DESC`. No enrollment → UNKNOWN, with enrollment and Node absent. ACTIVE/REVOKED requires enrollment ID; Node present when associated. No credential join required to identify a generation. Multiple active enrollments or invalid selected record → FAILED_PRECONDITION. Read-only; safe to retry.

### ListAgents

**Preconditions:** cursor absent for first page, otherwise canonical Agent ID (exclusive); limit absent = 20, range 1–50; optional Node filter applies to representative enrollment. Optional trust filter accepts only ACTIVE/REVOKED (absence includes UNKNOWN). Reject present-empty or unsupported filters. A cursor is a position, not a requirement that the referenced Agent still exists.

**Success:** one representative per registered Agent, identical selection semantics to GetAgent. Apply filters before taking the page. Sort ascending by Agent ID, return at most limit rows. `next_cursor` exists only if additional matching rows exist; equals last returned Agent ID. Empty page = OK with no next cursor. No duplicates within a page; keep filters fixed across pagination. Live query, not a cross-page snapshot. Do not silently choose among multiple active enrollments in returned candidates; conflict → FAILED_PRECONDITION. Read-only; safe to retry.

### GetActiveAgentByNode

**Preconditions:** valid Node reference. This is an exact invariant lookup, not ListAgents(limit=1).

**Success:** precisely one active enrollment, registered Agent exists, returned Node matches request and enrollment ID present. No active enrollment → NOT_FOUND (not an assertion that Core's Node does not exist). More than one active enrollment, missing Agent or invalid record → FAILED_PRECONDITION. Read-only; safe to retry.

### CloseEnrollmentGate

**Purpose:** fence Node lifecycle operations, including existing synchronous asset lifecycle callers. Core owns eligibility policy.

**Preconditions:** valid Node and operation. A gate may be absent (default OPEN) or already CLOSED with no pending operation. A different pending owner or reused operation for another Node/kind → FAILED_PRECONDITION.

**Success:** atomically acquire exclusive ownership, set CLOSED, increment version, and persist immutable previous state plus exact active enrollment snapshot (Agent ID, enrollment ID; absent when no active enrollment). Multiple active enrollments or inconsistent binding → FAILED_PRECONDITION, no arbitrary selection. Serialize acquisition with invitation and exchange via the existing gate transaction/write fence. Close does not revoke or cancel credentials/invitations by itself.

**Replay:** same Node/operation returns original snapshot, even after completion. It does not reacquire a gate, increment version again or read a newer enrollment. Ambiguous post-commit failure → retry same operation, not a new one.

### CompleteEnrollmentGate

**Preconditions:** valid Node/operation, exact acquired version, final OPEN or CLOSED (Core decides). Missing acquisition → NOT_FOUND. Wrong owner, Node, version, kind or changed final state → FAILED_PRECONDITION.

**Success:** atomically release the matching pending ownership, set requested final state, increment gate version and record the completion outcome. Does not perform unlink, change credentials or claim that the overall Core workflow finished. No COMPLETED gate state. Replay of identical historical completion returns OK without touching any newer gate. For unlink, Core may complete only after confirmed technical effects and business finalization, or safe pre-unlink compensation. Unknown unlink outcome must not reopen the gate.

### GetInventorySummary

**Purpose:** Read-only aggregate inventory summary across all Fleet-managed representative Agent records, computed via a single MongoDB `$facet` aggregation joined against live `session.Registry` connectivity (90s `LivenessBudget` expiry) and `fleet_assignments`.

**Contract & Semantics:**
- Capture a single UTC timestamp `now` (`generated_at = now`) and `cutoff24h = now - 24h`.
- `total_agents`: total registered Fleet-managed Agents (`by_status.active + by_status.revoked + by_status.unknown`).
- `active_nodes`: `COUNT(DISTINCT node_id)` where `trust_status == ACTIVE` and `node_id != ""`.
- Connectivity (`online_active_agents`, `offline_active_agents`, `unknown_connectivity_active_agents`): scoped to `ACTIVE` agents only using live `session.Registry` state (`LivenessBudget = 90s`).
- `stale_agents_24h`: `ACTIVE` agents not seen in live sessions within 24h whose durable `identity_latest_observations.evidence.receivedat` is `< cutoff24h` (or missing / zero-time when `enrolled_at < cutoff24h`).
- `recently_enrolled_24h`: Fleet-managed agents whose latest representative `enrolled_at >= cutoff24h`.
- `by_config_state` (scoped to `ACTIVE` agents): `effective` (`EFFECTIVE`), `in_progress` (`DESIRED | RECEIVED | APPLYING | APPLIED`), `failed` (`FAILED`), `drift_or_conflict` (`CONFLICT | DRIFT_RECONCILE_HALTED`), `unassigned` (absent or stale-generation assignment).
- Empty DB returns all zeros with valid `generated_at` and zero error.
- Read-only; mTLS + `x-request-id` metadata; 5s default deadline; retryable on `UNAVAILABLE`. `RESOURCE_EXHAUSTED` maps to `503 FLEET_UNAVAILABLE` in Core.
- **Core Fail-Closed Invariants (`502 FLEET_INVALID_RESPONSE` if violated):**
  - `by_status.active + by_status.revoked + by_status.unknown == total_agents`
  - `online_active_agents + offline_active_agents + unknown_connectivity_active_agents == by_status.active`
  - `effective + in_progress + failed + drift_or_conflict + unassigned == by_status.active`
  - `active_nodes <= by_status.active`, `stale_agents_24h <= by_status.active`, `recently_enrolled_24h <= total_agents`.

## 4. Restate and event alignment

Native Restate and signed enrollment events are separate transports, not additional gRPC RPCs. The shared [Restate lifecycle v2 contract](restate-lifecycle-v2.md) and [enrollment event v2 contract](enrollment-event-v2.md) own their respective JSON wire schemas. The shared [communication configuration](communication-config-v1.md) owns transport, PKI and code-generation decisions. All are proposed together for the G01.2 freeze.

Both gate adapters call the same application use cases and MongoDB operation history. All transport representations identify the same immutable Enrollment ID; never use a credential ID as a binding fence. Keep the eight RPC signatures unchanged. The new gRPC service remains v1; native lifecycle and event payloads move to v2 at coordinated cutover.

## 5. Source impact and cutover checklist

Source evidence: `fleet-manager(5).zip`, `core-backend(3).zip`, companion `fleet.proto`. The following is a target change list, not a claim that implementation already exists.

| Location | Required change |
|---|---|
| Fleet `identity/infrastructure/mongodb/queries.go`, `installation_list.go` | Project enrollment ID directly; remove credential-ID dependency for identity queries. |
| Fleet `exchange.go`, `enrollment_outbox.go` | Invitation already stores enrollment ID; publish that ID instead of credential ID, in same transaction. |
| Fleet `gate.go`, `unlink.go`, `revocation.go`, identity ports | Snapshot enrollment ID; resolve exact enrollment directly instead of credential anchor; preserve fence/history/atomic revocation. |
| Fleet `delivery/restate/{contracts,lifecycle,errors}.go` | Align semantic values and version; preserve native durable transport and failure classification. |
| Core `agent-management/infrastructure/fleet/` | Replace HTTP adapters with generated gRPC client adapter; preserve application ports and error translation. |
| Core `agent-management/presentation/restate/` | Update `fleet-lifecycle.contract.ts`, unlink validation/workflow and `enrollment-event-envelope.ts` together with Fleet. |
| Core invitation use case, public request DTO, operation fingerprint and persistence | Add optional `target_agent_id`; authorize and persist exact intent; pass to Fleet. |
| Core synchronization and binding projection | Consume enrollment ID from both status and event; keep Core-owned business binding identity distinct. |
| Infra and shared docs | Pin same shared revision, use existing PKI, private gRPC listener, update env/deployment/test harnesses. |
| Telemetry Agent | No wire schema change planned; verify strict existing HTTPS enrollment/recovery and same-ID re-enrollment. |

Clean break requires stopping old writers, draining or explicitly discarding pending dev workflow/outbox state and resetting affected disposable Core/Fleet databases, Restate journals and local Agent enrollment state before fresh E2E. Do not replay old credential-ID snapshots/events into new handlers. Do not reset production data or automate deletion. If any environment must retain history, stop: it needs a separate migration plan outside G01.2. Remove old Core-only HTTP transport after coordinated cutover; keep Agent and Ingress routes.

## 6. Contract verification / freeze gates

- [ ] Same shared revision on Core/Fleet; Buf lint, generate and compile both language bindings. Confirm exact optional presence, enum handling and int64 mapping.
- [ ] Agree ID validation constraints, status mapping, retry deadline, Restate/event version decision and native JSON authority in shared docs; reconcile comments in proto.
- [ ] mTLS: valid Core succeeds; wrong CA, missing client cert, Ingress client, wrong server hostname rejected. No public gRPC exposure.
- [ ] Invitation ordinary/targeted success; same key replay, changed target/TTL conflict, cancellation/expiry, concurrent exchange/close, no duplicate generation.
- [ ] Query historical exchange after re-enroll; representative selection, pagination/filtering, no-active and multi-active cases.
- [ ] Same gate operation through gRPC and Restate returns same original snapshot; competing owner conflicts; historical completion cannot modify a newer gate.
- [ ] Fault injection before/after transaction commit; durable unlink replay and outbox duplicate delivery do not affect newer enrollment. Status/event/snapshot equality tested.
- [ ] Native Agent E2E: enroll → OpAMP/OTLP accepted → unlink/revoke → old credentials denied (new authentication/introspection; live-session teardown is G01.3) → targeted re-enroll same Agent ID/new enrollment/new credentials → new access accepted. Restart/recovery checked. Run existing Windows/Linux CI and security gates.

**Open before freeze:** reconcile existing enrollment-identity, architecture, inventory and OpenAPI documents with the new companion contracts; their current contents were not available when preparing this patch. Resolve every contradiction before implementation. Verify actual Buf configuration and generate/compile both bindings. No runtime verification is claimed. Credential rotation, new session management and extended inventory remain out of scope.

## 7. Additional Implemented Fleet gRPC Services (Beyond `FleetService`)

All services below run on the same private mTLS gRPC listener (`fleet-manager:18083`). Domain errors map via `google.rpc.ErrorInfo` (domain `fleet.arimms.internal`) for deferred branches (`UNIMPLEMENTED` -> HTTP `501`) and conflicts (`FAILED_PRECONDITION` / `ALREADY_EXISTS` -> HTTP `409`).

| Service (`proto` in `fleet-manager/proto/`) | RPCs | Metadata & Auth Rules |
|---|---|---|
| `arimms.fleet.identity.v1.AgentRuntimeService` | `GetAgentRuntime`, `CheckCompatibility` | Read-only live session inspection (`AvailableComponents`, capabilities, `os`/`env`/`host_tags`). Offline returns `live=false` / `RUNTIME_NOT_ELIGIBLE`. |
| `arimms.fleet.config.v1.ConfigurationService` | `CreateRevision`, `GetRevision`, `ListRevisions`, `ValidateConfig`, `ListCatalogComponents`, `ListTemplates`, `InstantiateTemplate`, `ComposeRevision` | Mutating RPCs (`CreateRevision`, `ComposeRevision` with `dry_run=false`) require `x-arimms-actor-id` (`PermissionDenied`). Runs SecretGuard + `ar-imms-otelcol validate`. |
| `arimms.fleet.rollout.v1.RolloutService` | `AssignAgent`, `GetAssignment`, `RollbackAgent`, `ReleaseManualOwnership`, `CreateDeployment`, `ListDeployments`, `GetDeployment`, `RollbackDeploymentTarget`, `CreatePolicy`, `ListPolicies`, `GetPolicy`, `UpdatePolicy`, `DeletePolicy` | Mutating RPCs require `x-arimms-actor-id` (`PermissionDenied`). `AssignAgent`, `RollbackAgent`, `ReleaseManualOwnership`, `CreateDeployment`, `RollbackDeploymentTarget`, `CreatePolicy` accept/require `x-idempotency-key` or body `idempotency_key`. Supports both `linux` and `windows` targets (`reconciler.go`). |
| `arimms.fleet.operations.v1.OperationsService` | `CaptureSnapshot`, `PreviewProcessor`, `GetAgentDiagnostics`, `RestartCollector`, `GetRestartOperation` | All 5 RPCs require `x-arimms-actor-id` (`PermissionDenied`). `RestartCollector` enforces 60s `RESTART_COOLDOWN` and 30s health verification window. |

## 8. Future Proposal (Unimplemented — NOT in Current Bindings)

The earlier draft for inline `AgentView.inventory` and `ListAgentsRequest.{search, connectivity_status, health_status}` filtering with 2,000-candidate `RESOURCE_EXHAUSTED` bounding is **not implemented** in `fleet.pb.go` or `handlers_agent_gate.go`. Aggregate fleet metrics are served by `GetInventorySummary`, and per-agent live runtime details are served by `AgentRuntimeService/GetAgentRuntime`.
