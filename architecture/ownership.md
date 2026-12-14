# AR-IMMS Fleet ownership map

G01.2 target; see [canonical contract index](../contracts/internal/fleet-events-and-grpc/README.md).

```mermaid
flowchart LR
  Core[Core: IAM / business binding] -->|gRPC mTLS| Fleet[Fleet: technical identity / policy]
  Core <-->|"NATS JetStream FLEET_EVENTS"| Fleet
  Agent[Telemetry Agent] -->|HTTPS enrollment| Fleet
  Fleet <-->|Native OpAMP WSS| Sup[Official Supervisor]
  Sup --> Collector[Collector]
  Collector -->|OTLP| GW[Ingress]
  GW -->|HTTPS mTLS introspection| Fleet
```

Core owns IAM, Node eligibility, business association and workflow policy. Fleet owns Agent registry, Enrollment generations, credential authority, desired configuration and observed fleet execution. Agent owns persisted local identity and protected credentials; official Supervisor owns Collector process in Fleet-managed mode. NATS JetStream (`FLEET_EVENTS` / `FLEET_COMMANDS`) handles durable async event delivery and bulk rollout fan-out. No service reads another service's database. See C01 for identity and C04 for OpAMP; future configuration/observations remain separately scoped.
