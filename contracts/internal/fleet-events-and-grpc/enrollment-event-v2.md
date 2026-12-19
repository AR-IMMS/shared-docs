# Fleet NATS JetStream Events & Commands — v2

**Status:** Synced to implemented `fleet-manager` and `core-backend` codebases.  
**Authority:** NATS JetStream stream configurations, JSON event/command schemas, deduplication keys, and consumer ack semantics. Companion: [gRPC behavior](grpc-contract-v1.md), [enrollment identity (C01)](enrollment-identity-v1.md).

---

## 1. JetStream Streams & Core Subjects

All asynchronous cross-service Fleet events and bulk rollout reconciliation commands run over **NATS JetStream** (replacing HTTP callbacks and durable workflow callbacks).

| Stream / Subject / KV | Retention & Storage | Limits & Deduplication | Producer → Consumer |
|---|---|---|---|
| `FLEET_EVENTS` (`fleet.enrollment.completed`, `fleet.agent.revoked`, `fleet.audit.>`) | `LimitsPolicy`, `FileStorage`, `DiscardOld`, `num_replicas: FLEET_NATS_STREAM_REPLICAS` (`1..5`, default `1`) | `max_age: 7d` (`604800s`), `max_bytes: 256MiB` (`268435456`), `duplicate_window: 2m`, `Nats-Msg-Id` deduplication | Bidirectional between Fleet Manager and Core Backend |
| `FLEET_COMMANDS` (`fleet.rollout.reconcile.>`) | `WorkQueuePolicy`, `FileStorage`, `num_replicas: FLEET_NATS_STREAM_REPLICAS` (`1..5`, default `1`) | `max_age: 24h`, `max_bytes: 256MiB` (`268435456`), `duplicate_window: 2m`, `Nats-Msg-Id: dep-<deployment_id>-<agent_id>` | Fleet `DeploymentDispatcher` → Fleet `DeploymentWorkerPool` (8 workers) |
| NATS KV `fleet_leaders` (key `sweeper`) | JetStream Key-Value bucket | TTL `20s`, renew every `8s`, CAS `Create`/`Update` | Fleet Manager multi-replica background sweeper election |
| NATS Core `fleet.conn.<agent_id>.cmd` | Ephemeral NATS Core pub/sub | No stream persistence | Fleet API/worker replica → Fleet replica holding active OpAMP WebSocket |

Both `fleet-manager` (`internal/platform/nats/client.go`) and `core-backend` (`src/platform/nats/nats-jetstream.service.ts`) idempotently reconcile `FLEET_EVENTS` on startup with `LimitsPolicy`, `FileStorage`, `DiscardOld`, `max_age = 7d`, `max_bytes = 256MiB`, and `duplicate_window = 2m`. In HA deployments (`deploy/compose.ha.yaml`), set `FLEET_NATS_STREAM_REPLICAS=3`.

---

## 2. `fleet.enrollment.completed` (Fleet → Core)

### 2.1 Producer & Consumer

- **Producer:** `fleet-manager` commits registration, enrollment (`fleet_binding_id`), and scoped credentials atomically in MongoDB, then publishes immediately via `EnrollmentPublisher` (`internal/contexts/identity/infrastructure/nats/enrollment_publisher.go`). `EnrollmentEventSweeper` sweeps unpublished enrollments (missing `event_published_at`) every `10s` (batch size `100`) and marks `event_published_at` after successful JetStream ack.
- **Deduplication (`Nats-Msg-Id`):** `data.fleet_binding_id` (UUIDv4 `enrollment_id`), falling back to `event_id` if empty.
- **Consumer:** `core-backend` `FleetEnrollmentNatsConsumer` (`src/modules/agent-management/infrastructure/nats/fleet-enrollment-nats.consumer.ts`) binds durable explicit-ack consumer `core-backend-enrollment` on `FLEET_EVENTS` filtered to `fleet.enrollment.completed` (`ackWaitMs: 30_000`, `maxDeliver: 10`).

### 2.2 JSON Payload Schema

```json
{
  "event_id": "enrollment:invite-01",
  "event_type": "fleet.enrollment.completed",
  "schema_version": 2,
  "occurred_at": "2026-12-13T08:00:00Z",
  "data": {
    "operation_id": "invite-01",
    "invitation_id": "invite-01",
    "installation_id": "11111111-1111-4111-8111-111111111111",
    "node_id": "33333333-3333-4333-8333-333333333333",
    "fleet_binding_id": "22222222-2222-4222-8222-222222222222"
  }
}
```

| Field | Type & Constraints | Meaning |
|---|---|---|
| `event_id` | string (`1..160` chars), exact format `enrollment:<invitation_id>` | Deterministic event correlation ID |
| `event_type` | literal `"fleet.enrollment.completed"` | Subject/schema discriminator |
| `schema_version` | integer literal `2` | Contract version |
| `occurred_at` | RFC 3339 date-time with offset (`enrolled_at`) | Commit timestamp from Fleet MongoDB |
| `data.operation_id` | optional string (`<= 128` chars) | Populated with `invitation_id` by Fleet sweeper |
| `data.invitation_id` | string (`1..128` chars, `[A-Za-z0-9._:-]+`) | Consumed Fleet invitation ID |
| `data.installation_id` | canonical lowercase UUID | Stable `agent_id` |
| `data.node_id` | string (`1..128` chars, `[A-Za-z0-9._:-]+`) | Core-owned Node Asset UUID |
| `data.fleet_binding_id` | canonical lowercase UUIDv4 | Committed `enrollment_id` (never credential ID) |

Never include invitation tokens, recovery proofs, or OpAMP/OTLP credentials in the payload.

### 2.3 Consumer Ack / Nak / Term Semantics

- **`msg.ack()`**: `HandleEnrollmentCompletedUseCase.executeEvent` succeeds (new binding committed or idempotent historical replay).
- **`msg.term()`**: Malformed JSON, Zod schema mismatch, `event_id !== "enrollment:" + data.invitation_id`, or terminal `FleetConflictError` with code `FLEET_EVENT_IDENTITY_MISMATCH`.
- **`msg.nak(5_000)`**: Transient database or dependency failure; redelivered up to `maxDeliver: 10`.

---

## 3. `fleet.agent.revoked` (Core → Fleet)

### 3.1 Producer & Consumer

- **Producer:** `core-backend` (`UnlinkAgentBindingUseCase` on manual unlink, or `AssetTopology` `retire` / `purge` inside a MongoDB transaction) revokes the local business binding, clears `Asset.agent_id`, and appends `agent-management.fleet.agent.revoked` (`v1`) to `platform_outbox`. `FleetRevocationOutboxConsumer` (`src/modules/agent-management/application/revocation/fleet-revocation-outbox.consumer.ts`) publishes the fact onto `fleet.agent.revoked` with `Nats-Msg-Id = fact.event_id`.
  - When `NATS_URL` is unset (e.g., isolated unit/fallback environments), `FleetRevocationOutboxConsumer` falls back to synchronous mTLS gRPC `FleetService/RevokeAgent`.
- **Consumer:** `fleet-manager` `RevocationConsumer` (`internal/contexts/identity/infrastructure/nats/revocation_consumer.go`) binds durable explicit-ack consumer `fleet-manager-revocation` on `FLEET_EVENTS` filtered to `fleet.agent.revoked` (`AckWait: 30s`, `MaxDeliver: 10`), executes idempotent `RevokeAgentExecutor.Execute`, and terminates active OpAMP sessions for the revoked Agent.

### 3.2 JSON Payload Schema

```json
{
  "event_id": "44444444-4444-4444-8444-444444444444",
  "event_type": "agent-management.fleet.agent.revoked",
  "event_version": 1,
  "occurred_at": "2026-12-13T08:05:00.000Z",
  "payload": {
    "binding_id": "fleet:invite-01",
    "agent_id": "11111111-1111-4111-8111-111111111111",
    "enrollment_id": "22222222-2222-4222-8222-222222222222",
    "node_id": "33333333-3333-4333-8333-333333333333",
    "reason": "MANUAL_UNLINK",
    "revoked_by": "user-uuid"
  }
}
```

| Field | Type & Constraints | Meaning |
|---|---|---|
| `event_id` | string (UUID) | Outbox event ID; also used as `Nats-Msg-Id` |
| `event_type` | literal `"agent-management.fleet.agent.revoked"` | Business fact type |
| `event_version` | integer literal `1` | Business fact version |
| `occurred_at` | RFC 3339 / ISO-8601 timestamp | Transaction commit timestamp |
| `payload.binding_id` | `string \| null` | Core business `asset_association_id` (`null` when node only had pending invitations) |
| `payload.agent_id` | `string \| null` | Canonical `agent_id` (both `agent_id` and `enrollment_id` must be non-null together or both `null`) |
| `payload.enrollment_id` | `string \| null` | Exact `enrollment_id` to revoke |
| `payload.node_id` | non-empty string | Core Node UUID |
| `payload.reason` | `"MANUAL_UNLINK" \| "ASSET_UNMAPPED" \| "ASSET_RETIRED" \| "ASSET_PURGED"` | Audit/diagnostic revocation reason (`ASSET_UNMAPPED` retained for legacy/historical event compatibility; rack unmap no longer revokes) |
| `payload.revoked_by` | non-empty string | Core actor ID |

Fleet's `RevocationConsumer` accepts either the nested `payload` envelope above or flat fields (`agent_id`, `enrollment_id`, `node_id`, `reason`) and requires at least one of `node_id` or `agent_id`.

### 3.3 Consumer Ack / Nak / Term Semantics

- **`msg.ack()`**: `RevokeAgentExecutor.Execute` succeeds (revoked active enrollment + credentials, cancelled pending invitations for `node_id`, and closed live OpAMP session; repeated delivery is idempotent).
- **`msg.term()`**: Malformed JSON, missing both `node_id` and `agent_id`, or permanent `domain.ErrEnrollmentConflict`.
- **`msg.nak(5s)`**: Transient database or transport failure; redelivered up to `MaxDeliver: 10`.

---

## 4. `FLEET_COMMANDS` (`fleet.rollout.reconcile.>`)

- **Subject:** `fleet.rollout.reconcile.<agent_id>` (stream `FLEET_COMMANDS`, `WorkQueuePolicy`, `FileStorage`, `max_age: 24h`, `max_bytes: 256MiB`, `duplicate_window: 2m`).
- **Deduplication (`Nats-Msg-Id`):** `dep-<deployment_id>-<agent_id>`.
- **Payload (`ReconcileJob`):**
  ```json
  {
    "deployment_id": "55555555-5555-4555-8555-555555555555",
    "agent_id": "11111111-1111-4111-8111-111111111111",
    "revision_id": "66666666-6666-4666-8666-666666666666",
    "force_override": false,
    "actor_id": "user-uuid"
  }
  ```
- **Worker Pool:** `DeploymentWorkerPool` (`fleet-rollout-workers`, 8 concurrent workers) executes each target reconciliation against `AgentReconcilerUseCase`, transitioning targets from `QUEUED` to `DISPATCHED` or `SKIPPED`.

---

## 5. `fleet.audit.>` (Fleet → Core)

- **Producer:** `fleet-manager` publishes background operational audit events (drift healed, deployment wave advanced/paused/auto-rolled-back, OTLP credential rotated) onto `fleet.audit.<action>` with idempotent `Nats-Msg-Id = event_id`.
- **Consumer:** `core-backend` `FleetAuditNatsConsumer` (`src/modules/audit/infrastructure/nats/fleet-audit-nats.consumer.ts`) subscribes to `fleet.audit.>` on `FLEET_EVENTS` and appends records idempotently into `audit_records` with sequential SHA-256 hash-chaining (`chainSeq`, `prevHash`, `entryHash`).
