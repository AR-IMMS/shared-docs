# Cross-component contracts — decisions to make, not invented APIs

> Historical ownership draft below. Use [C04](../fleet-events-and-grpc/opamp-integration-v1.md) and [Fleet ownership](../../../architecture/ownership.md) for G01.2; the central Fleet Manager, not Core, owns OpAMP identity and desired state.

**Status: proposal checklist.** Do not implement guessed DTOs, endpoints, message topics or auth headers from this document.

| Contract | Must define before integration | Owner/reviewer |
|---|---|---|
| Identity | Installation ID ↔ authenticated principal ↔ OpAMP instance UID, collision/revocation/re-enrollment | Core + OpAMP + Agent |
| Connection auth | Credential verification, refresh/revocation, outage behavior, TLS termination | Core + OpAMP |
| Desired config | Who compiles Collector YAML, revision/hash rules, secrets boundaries, compatibility | Core + Agent + Supervisor |
| Delivery outcome | Attempted/accepted/applied/failed/unknown; idempotency and stale result protection | Core + OpAMP |
| Status event | Normalization, ordering, retry/backpressure, last seen semantics | Core + OpAMP |
| Capability profile | Which OpAMP/Collector/Supervisor versions actually support requested features | OpAMP + Agent |
| Local discovery | Inventory and integration intent from Telemetry Agent to Core | Agent + Core |

## A decision process

```mermaid
flowchart LR
  Scenario[Concrete scenario] --> Sequence[Write end-to-end sequence]
  Sequence --> Ownership[Choose source of truth + failure owner]
  Ownership --> Schema[Define minimal contract + version]
  Schema --> Tests[Consumer/provider contract tests]
  Tests --> Accept[Approve in shared-docs]
```

**Baseline scenarios:** initial enrollment and connection; normal status reporting; admin enables Redis integration; remote-config failure and recovery; revoked agent; reconnect with newer desired revision.

The Go server can be developed with explicit application ports and fake adapters until these contracts are accepted.
