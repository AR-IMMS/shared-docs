# AR-IMMS Fleet Management — Cross-System Contracts

**Status:** Synced to implemented `core-backend` and `fleet-manager` codebases (Identity, Summary, Runtime Compatibility, Configuration/Composer, Rollout/Policies, Day-2 Operations, and NATS JetStream Events/Commands).

## Contract authority

| Concern | Canonical source |
|---|---|
| Agent / Enrollment / Credential identity and lifecycle (C01) | [enrollment-identity-v1.md](enrollment-identity-v1.md) |
| Core–Fleet `FleetService` wire schema (7 RPCs incl. `CancelInvitation`, `RevokeAgent`, `GetInventorySummary`) | [fleet.proto](proto/arimms/fleet/v1/fleet.proto) |
| Core–Fleet synchronous gRPC behavior (`FleetService` + Runtime/Config/Rollout/Ops) | [grpc-contract-v1.md](grpc-contract-v1.md) |
| **Frontend System & Complete API Handoff** | [frontend-fleet-system-handoff.md](frontend-fleet-system-handoff.md) |
| NATS JetStream events & rollout commands (`FLEET_EVENTS`, `FLEET_COMMANDS`) | [enrollment-event-v2.md](enrollment-event-v2.md) |
| Transport, PKI and generation | [communication-config-v1.md](communication-config-v1.md) |
| Identity, Bootstrap, Summary, Invitations & Associations OpenAPI v1 | [fleet-identity-inventory-v1.openapi.yaml](../openapi/fleet-identity-inventory-v1.openapi.yaml) |
| Config, Composer, Rollout, Policies, Day-2 Operations & Audit OpenAPI v1 | [fleet-configuration-v1.openapi.yaml](../openapi/fleet-configuration-v1.openapi.yaml) |
| Asset Topology & Asset-Agent Lifecycle OpenAPI | [asset-topology.openapi.yaml](../openapi/asset-topology.openapi.yaml) |
| Agent exchange/recovery, Health and Ingress introspection HTTP | [fleet-agent-http-v1.openapi.yaml](../openapi/fleet-agent-http-v1.openapi.yaml) |
| Configuration & rollout architecture spec (C02) | [configuration-management-v1.md](configuration-management-v1.md) |
| Observations & health spec (C03 — runtime & summary implemented) | [inventory-health-v1.md](inventory-health-v1.md) |
| Native OpAMP profile (C04) | [opamp-integration-v1.md](opamp-integration-v1.md) |

Core owns IAM, Node eligibility, business binding, Asset Topology, and transactional `platform_outbox` publishing. Fleet owns technical Agent, Enrollment, Credential, desired-config, rollout, and OpAMP session authority; Agent owns local identity and protected credentials. Official Supervisor v0.160.0 owns Collector lifecycle in Fleet-managed mode. No shared database access. See [architecture](../../architecture/fleet-management/overview.md) and [verification](../../integration/fleet-management/verification-matrix.md).

## Shared rules

- Core and Fleet consume the same pinned shared revision; generated gRPC types must not be edited manually.
- Core–Fleet synchronous calls use mTLS gRPC (`:18083`); async enrollment completion (`fleet.enrollment.completed`) and agent revocation (`fleet.agent.revoked`) use NATS JetStream `FLEET_EVENTS` (`LimitsPolicy`, `2m` dedup window via `Nats-Msg-Id`, `256MiB`, `7d` retention), and bulk deployment fan-out uses NATS JetStream `FLEET_COMMANDS` (`WorkQueuePolicy`). Agent and Ingress HTTP contracts remain in [fleet-agent-http-v1.openapi.yaml](../openapi/fleet-agent-http-v1.openapi.yaml).
- Technical binding always refers to the immutable `enrollment_id`, never `credential_id`. Existing `installation_id` fields mean Agent ID at the relevant wire boundary; Core business `asset_association_id` (`fleet:<id>`) is separate.
- Ordinary invitation authorizes an unregistered Agent ID only; targeted invitation authorizes the exact inactive registered Agent whose latest revoked enrollment was on the same Node. Agent uses the same HTTP exchange/recovery for either type.
- Correlate operations using stable IDs; never log invitation secrets, recovery proof, credentials, or full secret-bearing config. Do not treat actor attribution as TLS authentication.
- Future desired state, published state, observed state, readiness, and delivered OTLP are separate evidence axes.

## Historical material

[Agent registration proposal](agent-registration-v1-proposal.md), its [OpenAPI](../openapi/agent-registration-v1-proposal.openapi.yaml), and the [old Core enrollment OpenAPI](../openapi/agent-enrollment.openapi.yaml) are retained for historical/source compatibility evidence only, not V2 implementation authority. The Core public Fleet API is maintained in Core `api/v1/agent-enrollment.yaml`.
