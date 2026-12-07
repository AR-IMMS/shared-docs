# Native Restate Fleet Lifecycle — v2

**Status:** proposed for G01.2 joint freeze; replaces v1 semantics only after coordinated cutover.
**Authority:** JSON request/response schemas and durable lifecycle behavior for native Restate. [gRPC behavior](grpc-contract-v1.md) owns the synchronous API; [enrollment event](enrollment-event-v2.md) owns event delivery. Do not create duplicate lifecycle logic or another wire schema for this service.

## 1. Ownership and transport

- Core owns Node eligibility, human authorization, business binding, unlink workflow, compensation and reconciliation decisions.
- Fleet owns enrollment identity, gate acquisition/version, technical unlink, both credential revocations, and operation history in MongoDB.
- Keep the native private Restate service `FleetIdentityLifecycle` (`ingressPrivate: true`) with the three existing handlers. No public ingress route for these handlers. Keep Restate SDK calls, request identity/signing and journaled side effects. No new Restate deployment or gRPC proxy.
- gRPC Close/Complete and native Close/Complete MUST use the same application ports, transactions and durable operation history, regardless of transport.

## 2. JSON contract

All requests require `schema_version: 2` (integer literal). Reject v1 and unsupported versions. All listed fields are required; `active_binding` is explicitly null when absent. Preserve current field names, handler names and response shapes. Validate Node/operation references as in the gRPC common invariants, Agent IDs as canonical lowercase UUID syntax and Enrollment IDs as UUIDv4. Fence versions are positive safe integers (1..9007199254740991). Gate states are exactly `OPEN` or `CLOSED`. No `COMPLETED` gate state. Examples below show shapes; IDs are illustrative.

### CloseEnrollmentGate

Request:

```json
{"schema_version":2,"node_id":"node-01","operation_id":"op-01"}
```

Response:

```json
{"node_id":"node-01","operation_id":"op-01","version":4,"previous_state":"OPEN","active_binding":{"installation_id":"11111111-1111-4111-8111-111111111111","binding_id":"22222222-2222-4222-8222-222222222222"}}
```

`installation_id` means Agent ID; `binding_id` means Enrollment ID, never a credential. `active_binding: null` means no active enrollment was captured. Return the acquired fence and immutable original snapshot; identical replay even after completion returns the original result without changing a newer gate. Close fences issuance/exchange, does not itself revoke. Match Node/operation in response, validate version/state/identity and reject malformed results before using the fence. Multiple active enrollments are an invariant conflict, not an arbitrary selection.

### UnlinkInstallation

Request:

```json
{"schema_version":2,"node_id":"node-01","operation_id":"op-01","agent_id":"11111111-1111-4111-8111-111111111111","expected_binding_id":"22222222-2222-4222-8222-222222222222","gate_version":4}
```

Successful response:

```json
{"completed":true}
```

Core must match the immutable close snapshot to its authorized business binding. Fleet verifies the exact Node, operation, Agent, Enrollment ID and gate version. Revoke only that generation and its OpAMP/OTLP credentials; preserve Agent and enrollment history; retain existing pending invitation cancellation and recovery invalidation in the atomic operation. Resolve by enrollment, not credential or current Agent alone. Record the effect and replay result atomically. A duplicate original command acknowledges its historical result, even after subsequent re-enrollment, without touching the new generation. Changed target, owner or fence is a conflict. `completed: true` acknowledges technical unlink only, not Core finalization. No successful `completed: false`.

### CompleteEnrollmentGate

Request:

```json
{"schema_version":2,"node_id":"node-01","operation_id":"op-01","version":4,"state":"OPEN"}
```

Successful response:

```json
{"completed":true}
```

Core chooses final `OPEN` or `CLOSED`. Verify exact acquisition and version; atomically release ownership, increment version and record outcome. Identical completed replay is successful without affecting a newer gate. Different final state, owner or version conflicts. No implicit revocation or reopening on errors. The unlink workflow may complete after confirmed technical effect and business finalization, or safe compensation before technical unlink. Unknown outcomes require reconciliation, not reopening.

## 3. Failure and replay rules

| Native result | Meaning | Handling |
|---|---|---|
| 400 terminal | Invalid version, field, state or fence | Reject; correct request |
| 404 terminal | Target/acquisition not found | Apply explicit Core absence policy, not assumed rollback |
| 409 terminal | Deterministic identity/state/fence conflict | Reconcile or reject; do not mutate another generation |
| Retryable error | Unavailable store, unknown/ambiguous commit or unexpected failure | Native Restate retries with original command; preserve operation identity |

Use `sdk.Run` / `ctx.run` as appropriate for durable side effects. Journaled results do not replace database idempotency. Never expose credential or driver details. Invalid/uncertain remote responses cannot prove rollback. Core preserves reconciliation-required state when technical effect or business finalization is unknown.

```mermaid
sequenceDiagram
    participant C as Core workflow
    participant F as Fleet native handlers
    participant M as Fleet MongoDB
    C->>F: CloseEnrollmentGate v2
    F->>M: Acquire fence and snapshot
    F-->>C: Original snapshot (Agent + Enrollment)
    Note over C: Match business binding
    C->>F: UnlinkInstallation v2 (exact enrollment)
    F->>M: Atomic technical unlink + history
    F-->>C: completed=true
    Note over C: Finalize Core business binding
    C->>F: CompleteEnrollmentGate v2
    F->>M: Release exact fence
    F-->>C: completed=true
```

## 4. Required acceptance

- Close through gRPC, replay through Restate (and inverse), same original snapshot/version, one history record.
- Unlink/complete lost acknowledgment and restart: repeat original operation, no second technical effect; stale command cannot revoke new enrollment or reopen newer gate.
- Wrong Node/Agent/enrollment/owner/version, concurrent acquisition, invalid v1 payload and bad response rejected.
- Status query, close snapshot and signed event use identical enrollment identity; both scoped credentials denied after revocation; existing live-session teardown remains G01.3.

Source baseline: Fleet `internal/contexts/identity/delivery/restate/{contracts,lifecycle,errors}.go`; Core `src/modules/agent-management/presentation/restate/fleet-lifecycle.contract.ts`. This is a target contract, not existing v2 code. Coordinate deployment/reset of disposable old journal and database state before accepting v2 traffic; do not reset retained environments without a separate migration plan.
