# C01 — Agent Identity, Enrollment & Credential Lifecycle

**Status:** G01.1 identity model implemented in Fleet source; G01.2 cross-system alignment proposed for freeze. This document defines domain semantics, not a duplicate wire schema. See the [contract index](README.md).

## Ownership and identifiers

| Concept | Authority / meaning |
|---|---|
| Agent | Stable registered resource, independent of current enrollment; Agent generates and persists canonical lowercase UUID locally; Fleet authorizes registration. |
| Enrollment | Fleet-generated UUIDv4 for one authorized generation. References Agent and optional domain Node; Core-authorized enrollment currently requires an eligible Node. ACTIVE or REVOKED. |
| Credential | Separate authentication identity and secret, scoped to one enrollment; never a business or technical binding fence. |
| Node | Core-owned asset reference; Fleet does not invent physical topology. |
| Core business binding | Core-owned association/history (existing `fleet:<invitation_id>` binding ID); its technical `fleet_binding_id` refers to Enrollment ID. |
| Invitation / attempt / operation | Invitation authorizes one exchange; durable attempt supports recovery; Core operation ID identifies business intent. None is Agent or Enrollment identity. |
| Supervisor instance_uid | Separate native protocol identity; first authenticated OpAMP binding pins it to the scoped credential; no automatic remap. |

At most one active enrollment per Agent and associated Node. Revocation preserves the Agent and historical enrollment records. A lost installation identity is a new Agent by default; identical cloned state/credentials cannot be distinguished merely by host metadata. `host_id`, hostname, compute type, orchestrator and deployment scope are evidence, never authorization. See C03 for evidence axes.

## Enrollment and re-enrollment

```mermaid
sequenceDiagram
    participant C as Core
    participant F as Fleet
    participant A as Agent
    participant S as Supervisor
    C->>F: CreateInvitation (gRPC/mTLS)
    F-->>C: Pending invitation + secret
    A->>F: HTTPS exchange (stable Agent ID + attempt + proof)
    F->>F: Atomic Agent / Enrollment / Credentials / outbox
    F-->>A: OpAMP and OTLP credentials
    F-->>C: Signed enrollment event v2 via Restate
    A->>S: Provision protected OpAMP credential
    S->>F: Authenticated OpAMP WSS
```

Core checks IAM and Node eligibility before requesting invitation; Fleet enforces gate and technical identity constraints at issuance/exchange. Ordinary invitation only authorizes a new Agent ID. Targeted invitation includes `target_agent_id` and requires exact registered Agent, no active enrollment, latest revoked enrollment on the same Node; no cross-Node move in G01.2. Recheck in the exchange transaction. New authorized generation has the same Agent ID, new Enrollment ID and new credentials.

Core public `POST /api/v1/fleet/invitations` retains its existing IAM, idempotency header, Node UUID and response envelope; add optional `target_agent_id` (canonical lowercase UUID; absent for ordinary invitation; null/empty/invalid rejected). Store target in immutable operation intent and fingerprint, propagate on initial creation AND pending replay after uncertain result. The original operation, target, Node and TTL must be reused. Core public API details are maintained in Core `api/v1/agent-enrollment.yaml` and controller DTOs; gRPC fields are defined in proto, not duplicated here. Fleet may reject target eligibility independently of Core business authorization. Do not send target field in Agent exchange; invitation token binds the target.

Fleet commits registration, enrollment, both scoped credentials, invitation redemption, attempt/recovery escrow and outbox together. Same durable attempt and recovery proof recover original result only while valid; revoked/expired recovery cannot restore access. Do not create new enrollment on uncertain outcome. Scope, expiry and active enrollment checks must precede authorization. Preserve encrypted escrow and token digests; never log raw secrets.

## Transport and trust

- Core synchronous lifecycle: [gRPC behavior](grpc-contract-v1.md) and proto. Core→Fleet unlink: [native Restate lifecycle v2](restate-lifecycle-v2.md); Fleet→Core notification: [signed event v2](enrollment-event-v2.md). These must identify the same historical Enrollment ID.
- Agent exchange/recovery and Ingress introspection: [HTTP v1 wire schema](../openapi/fleet-agent-http-v1.openapi.yaml). Do not add Enrollment ID, target or schema-version field to existing Agent JSON. Agent uses strict decoding. Ingress validates only OTLP credentials with dedicated mTLS identity and no positive cache.
- Supervisor WSS: [C04](opamp-integration-v1.md). OpAMP token `opamp.connect` is separate from Collector `otlp.write` token. Current source issues OTLP token with 90-day expiry; OpAMP may have null expiry, and non-null expiry is enforced. Neither token authorizes Core API or the other scope.
- Close gate captures exact enrollment and exclusive owner/fence; native unlink revokes that generation and both scoped credentials atomically; complete gate releases exact owner. Replay cannot revoke a newer generation or reopen its gate. Live-session fencing/disconnect enhancements belong to G01.3; revoked credentials deny subsequent authenticated callbacks and reconnects, not necessarily terminate Collector.
- Credential rotation, broader rebind, cross-Node reassignment, observation scope, and remote configuration remain later work. No migration/backfill or compatibility layer for disposable dev identity state. No automatic deletion of production data.

## Verification

See [G01.2 verification scenarios](../../integration/fleet-management/verification-matrix.md). G01.1 local unit, Mongo replica-set and official Supervisor evidence does not establish Core/Fleet/Agent v2 interoperability. Contract freeze and runtime acceptance are separate gates.
