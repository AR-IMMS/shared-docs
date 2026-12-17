# Fleet Management architecture overview

**Status:** B+ architecture ACCEPTED; wire details retain the status in the canonical contracts.
**Audience:** Fleet, Core and Agent developers. **Target:** v0.1.4a-next.
This is a navigation and ownership summary, not another contract.
[Canonical contract index](../../contracts/internal/fleet-events-and-grpc/README.md).

## Accepted B+ decisions

Core is the public control entrypoint and business authorizer. Fleet Management
Server is the separate AR-IMMS Go service using opamp-go; it owns fleet enrollment,
credentials, desired Collector configuration, revisions, publications, sessions,
observed outcomes and fleet execution audit. The official OpenTelemetry OpAMP
Supervisor v0.165.0 is a different product on the managed host.

| Component | Authority and responsibility |
|---|---|
| Core Backend | IAM, Node/Asset binding, business authorization and business audit; existing Core-authorized NATS Operations |
| Fleet Management Server | Fleet registration and credential authority; desired policy, revision/CAS, durable publication and observed execution history |
| Official OpAMP Supervisor | Native OpAMP client; sole Collector lifecycle and configuration executor in Fleet-managed native mode; supported fallback and rollback |
| Collector | Receivers, processors, exporters, scraping and OTLP delivery |
| Telemetry Agent | Installation, stable identity, environment evidence, protected credentials, Supervisor provisioning, OS exporters, CLI, diagnostics and infrastructure Operations |

Use upstream OTel components before custom telemetry execution. Do not implement
Supervisor behavior inside Fleet or Agent. Fleet and Core own separate persistence;
neither accesses the other's database repositories. Core business audit and Fleet
execution audit correlate by operation IDs.

```mermaid
flowchart LR
    User[Operator] --> Core[Core Backend]
    Core <-->|gRPC mTLS :18083| Fleet[Fleet Management Server]
    Core <-->|"NATS JetStream FLEET_EVENTS (incl. fleet.audit.>)"| Fleet
    Agent[Telemetry Agent] -->|Enrollment and observations| Fleet
    Agent -->|Provision and contain| Sup[Official OpAMP Supervisor]
    Fleet <-->|Native OpAMP WSS| Sup
    Sup -->|Exclusive lifecycle and config execution| Col[Collector]
    Agent -->|Manage OS dependencies| Exp[Windows Exporter / LHM / Node Exporter]
    Col -->|Scrape| Exp
    Col -->|OTLP| Gateway[Gateway]
    Core -->|Existing authorized NATS Operations| Agent
```

## Accepted identity principles

Reuse the persisted installation UUID as agent_id. Keep it stable across restart
and upgrade; never derive it from hostname, machine fingerprint or session.
host_id is optional OS-derived evidence, never an authentication credential or
proof of physical placement. Hostname is mutable metadata.

Keep compute_type (BARE_METAL / VM / UNKNOWN), orchestrator
(NONE / KUBERNETES / UNKNOWN), and deployment_scope
(HOST_SERVICE / K8S_NODE_AGENT / K8S_POD / UNKNOWN) independent.
host_type is a derived presentation category. A Kubernetes node can itself be
a VM or bare metal; Kubernetes environment variables alone do not prove node scope.
Include OS, architecture, inspected versions, timestamps and provenance. Missing
or conflicting evidence stays UNKNOWN.

Duplicate host fingerprints never automatically merge installations. Copied
installation state/credentials require explicit collision handling. Core owns
confirmed business topology; Agent/Fleet evidence cannot silently establish it.
Supervisor instance_uid is a protocol identity bound to an authenticated
Agent through its scoped credential, not a credential itself. The first UID is pinned; no automatic remap. [C01](../../contracts/internal/fleet-events-and-grpc/enrollment-identity-v1.md) governs Agent, Enrollment and Credential separation. Technical binding uses Enrollment ID; Core business binding is separate.

See [C01](../../contracts/internal/fleet-events-and-grpc/enrollment-identity-v1.md) and
[C03](../../contracts/internal/fleet-events-and-grpc/inventory-health-v1.md) for canonical rules.

## Cutover and runtime status

Use the [communication contract](../../contracts/internal/fleet-events-and-grpc/communication-config-v1.md) and [contract index](../../contracts/internal/fleet-events-and-grpc/README.md). Core–Fleet synchronous APIs use mTLS gRPC (`:18083`), async enrollment/revocation/audit events use NATS JetStream (`FLEET_EVENTS`: `fleet.enrollment.completed`, `fleet.agent.revoked`, `fleet.audit.>`), and wave/bulk rollout fan-out uses NATS JetStream (`FLEET_COMMANDS`).

Multi-replica HA deployments (`deploy/compose.ha.yaml`) set `FLEET_NATS_STREAM_REPLICAS=3` on a 3-node NATS cluster and elect a single background sweeper leader via JetStream KV bucket `fleet_leaders` (key `sweeper`, TTL `20s`). Bulk deployments store per-target rows in a separate `fleet_deployment_targets` MongoDB collection (scaling up to 10,000 Fleet targets with canary/rolling waves and auto-rollback). `otlp-ingress` uses a bounded in-memory verification cache (`OTLP_INGRESS_VERIFY_CACHE_TTL`) with immediate NATS revocation eviction (`OTLP_INGRESS_NATS_URL`).

Agent-managed Windows Exporter, Libre Hardware Monitor and Node Exporter, CLI compatibility, SQLite history, protected secrets, `linux/arm64` artifacts, air-gapped mirror bootstrap (`--artifact-base-url`), `agentctl upgrade`, and Operations safety remain required. Dependency teardown must respect live/fallback configuration references.

See the [verification matrix](../../integration/fleet-management/verification-matrix.md) for current integration evidence.

## Proposed and open work

Batch 1 & Batch 2 delivered OTLP credential rotation, centralized `fleet.audit.>` hash-chained audit logs, canary/rolling scheduled deployments, Policy priority + CEL selectors, `arimms.env_keys` 3-layer pre-flight, `linux/arm64`, air-gapped mirror support, and OIDC PKCE SSO. Remaining deferred/open scope includes `target_query`, `atomic_all` rollback, custom `remediation_script`, SAML 2.0 XML, and Batch 3 governance/SLO features. Resolve wire changes in C01–C04, not in this overview. Native OpAMP Collector restart (`OperationsService/RestartCollector`) is implemented for live Supervisor sessions.
