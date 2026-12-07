# Fleet Enrollment Completed Event — v2

**Status:** proposed for G01.2 joint freeze.
**Authority:** signed enrollment event envelope, payload and delivery behavior. Companion: [native lifecycle](restate-lifecycle-v2.md), [gRPC behavior](grpc-contract-v1.md).

## 1. Transport and producer/consumer

Fleet writes enrollment and outbox atomically; publisher submits to existing internal Restate ingress `POST /FleetEnrollmentEventIngress/accept`. Core authenticates before parsing the payload, then durably sends to private `FleetEnrollmentEvents.onEnrollmentCompleted`. Preserve existing Restate identity/security and event HMAC key. No broker, new event endpoint, or new signing key required by this change.

## 2. Envelope and decoded payload

Envelope is a strict JSON object with exactly two string fields:

| Field | Contract |
|---|---|
| `payload` | Unpadded base64url UTF-8 JSON payload; 1..8192 characters, `[A-Za-z0-9_-]+` |
| `signature` | 64 lowercase hex characters, HMAC-SHA256 over ASCII `fleet-enrollment-v1:` concatenated with the exact encoded payload, using existing 32-byte shared secret |

Keep the domain separator `fleet-enrollment-v1:`: it identifies the existing envelope signing scheme, not the decoded payload schema. Verify MAC with constant-time comparison before decoding/parsing; do not reserialize before verification. Never put key, invitation token, recovery proof or credential material in the event or journal. Invalid envelope, MAC, schema or event correlation is terminal 403 as in the existing ingress. Reject v1 payload at clean cutover.

Decoded payload example:

```json
{
  "event_id": "enrollment:invite-01",
  "event_type": "fleet.enrollment.completed",
  "schema_version": 2,
  "occurred_at": "2026-12-07T08:00:00Z",
  "data": {
    "operation_id": "op-01",
    "invitation_id": "invite-01",
    "installation_id": "11111111-1111-4111-8111-111111111111",
    "node_id": "node-01",
    "fleet_binding_id": "22222222-2222-4222-8222-222222222222"
  }
}
```

All fields required, strict objects, no additional properties. `event_type` and `schema_version` are exact literals. `event_id` is `enrollment:<invitation_id>` (1..160 chars); `occurred_at` is RFC3339 date-time with offset. References follow the gRPC common invariants. `installation_id` is canonical Agent ID; `fleet_binding_id` is original committed Enrollment ID (UUIDv4), not OpAMP Credential ID. Core-owned `bindingId` remains separate. No new fields or renamed keys. The stored event's payload and ID are immutable across retries and later re-enrollment.

## 3. Acknowledgment and consistency

Successful ingress response has `accepted: true`, matching `eventId` and nonempty `invocationId` starting `inv_`:

```json
{"accepted":true,"eventId":"enrollment:invite-01","invocationId":"inv_example"}
```

Receipt means durable submission accepted, not business binding complete. Fleet marks delivery acknowledged only after validating existing response conditions (HTTP 200, bounded body, matching ID, accepted flag and invocation prefix); missing/invalid receipt retries original event. Preserve at-least-once delivery and Core deduplication beyond Restate retention. Private handler outcome remains `{ "outcome": "BOUND" }` or `{ "outcome": "HISTORICAL" }`. An authoritative immutable identity mismatch is terminal 409; transient failures retry. Compare original operation/invitation/Agent/Node/Enrollment against authoritative historical enrollment query; do not resolve to current Agent enrollment. Older events must not overwrite newer binding. Event, status query and gate snapshot for the same generation agree on Enrollment ID.

## 4. Acceptance and cutover

- Valid v2 signed event accepted; invalid MAC, unknown/extra fields, bad ID correlation and v1 payload rejected.
- Atomic outbox event has committed Enrollment ID, never credential ID. Status query matches original event after re-enrollment.
- Lost receipt, duplicate event and delayed old event do not duplicate or replace newer business binding.
- Coordinated cutover: stop old producers/consumers; drain or explicitly discard disposable v1 journal/outbox state before v2 startup. No dual decoder or replay of credential-ID events. No destructive changes to retained environments.

Source baseline: Fleet `internal/contexts/identity/domain/enrollment_event.go`, `internal/contexts/identity/delivery/restate/enrollment_publisher.go`; Core `src/modules/agent-management/presentation/restate/{enrollment-event-envelope,enrollment-event.handler}.ts`. Target v2 behavior, not a claim of completed implementation.
