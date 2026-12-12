# AR-IMMS Fleet Management — Cross-System Contracts

**Status:** Synced to implemented `core-backend` and `fleet-manager` codebases (Identity, Summary, Runtime Compatibility, Configuration/Composer, Rollout/Policies, Day-2 Operations, and Asset-Agent Lifecycle Cascade).

## Contract authority

| Concern | Canonical source |
|---|---|
| Agent / Enrollment / Credential identity and lifecycle (C01) | [enrollment-identity-v1.md](enrollment-identity-v1.md) |
| Core–Fleet `FleetService` wire schema (9 RPCs incl. `GetInventorySummary`) | [fleet.proto](proto/arimms/fleet/v1/fleet.proto) |
| Core–Fleet synchronous gRPC behavior (`FleetService` + Runtime/Config/Rollout/Ops) | [grpc-contract-v1.md](grpc-contract-v1.md) |
| **Frontend System & Complete API Handoff** | [frontend-fleet-system-handoff.md](frontend-fleet-system-handoff.md) |
| Native durable lifecycle | [restate-lifecycle-v2.md](restate-lifecycle-v2.md) |
| Signed enrollment event | [enrollment-event-v2.md](enrollment-event-v2.md) |
| Transport, PKI and generation | [communication-config-v1.md](communication-config-v1.md) |
| Identity, Summary, Invitations, Bootstrap & Audit OpenAPI v1 | [fleet-identity-inventory-v1.openapi.yaml](../openapi/fleet-identity-inventory-v1.openapi.yaml) |
| Config, Composer, Rollout, Policies & Day-2 Operations OpenAPI v1 | [fleet-configuration-v1.openapi.yaml](../openapi/fleet-configuration-v1.openapi.yaml) |
| Asset Topology & Asset-Agent Cascade OpenAPI | [asset-topology.openapi.yaml](../openapi/asset-topology.openapi.yaml) |
| Agent exchange/recovery and Ingress introspection HTTP | [fleet-agent-http-v1.openapi.yaml](../openapi/fleet-agent-http-v1.openapi.yaml) |
| Configuration & rollout design spec (C02 — implemented core flows) | [configuration-management-v1.md](configuration-management-v1.md) |
| Observations & health design spec (C03 — runtime & summary implemented) | [inventory-health-v1.md](inventory-health-v1.md) |
| Native OpAMP profile (C04) | [opamp-integration-v1.md](opamp-integration-v1.md) |

Core owns IAM, Node eligibility, business binding and durable business workflows. Fleet owns technical Agent, Enrollment, Credential, gate and desired-config authority; Agent owns local identity and protected credentials. Official Supervisor v0.160.0 owns Collector lifecycle in Fleet-managed mode. No shared database access. See [architecture](../../architecture/fleet-management/overview.md) and [verification](../../integration/fleet-management/verification-matrix.md).

## Shared rules

- Core and Fleet consume the same pinned shared revision; generated gRPC types must not be edited manually.
- Core–Fleet synchronous calls use gRPC/mTLS; native Restate and signed events retain their transports with v2 payloads. Agent and Ingress HTTP contracts remain unchanged in G01.2. No new CA, broker or public gRPC listener.
- Technical binding always refers to the immutable `enrollment_id`, never `credential_id`. Existing `installation_id` fields mean Agent ID at the relevant wire boundary; Core business `binding_id` is separate.
- Ordinary invitation authorizes an unregistered Agent ID only; targeted invitation authorizes the exact inactive registered Agent whose latest revoked enrollment was on the same Node. Agent uses the same HTTP exchange/recovery for either type.
- Correlate operations using stable IDs; never log invitation secrets, recovery proof, credentials or full secret-bearing config. Do not treat actor attribution as TLS authentication.
- G01.2 uses a coordinated clean development cutover, no dual transport/version or automatic data deletion. Retained environments need separate migration approval.
- Future desired state, published state, observed state, readiness and delivered OTLP are separate evidence axes. C02–C04 future proposals are not approval to add new G01.2 RPCs.

## Historical material

[Agent registration proposal](agent-registration-v1-proposal.md), its [OpenAPI](../openapi/agent-registration-v1-proposal.openapi.yaml), and the [old Core enrollment OpenAPI](../openapi/agent-enrollment.openapi.yaml) are retained for historical/source compatibility evidence only, not G01.2 implementation authority. The Core public Fleet API is maintained in Core `api/v1/agent-enrollment.yaml`; its target invitation input change is defined in C01. Historical test evidence remains in the verification matrix. Contract freeze requires source alignment and actual generation/test evidence, not merely applying this documentation patch.
