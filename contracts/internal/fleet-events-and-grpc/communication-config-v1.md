# Core–Fleet Communication Configuration — v1

**Status:** Synced to implemented `core-backend` and `fleet-manager` setup. No deployment changes are made by this document.
**Authority:** transport configuration, service identity and code generation workflow. Wire contracts are the [proto](../proto/arimms/fleet/v1/fleet.proto), [gRPC behavior](grpc-contract-v1.md), and [NATS JetStream events](enrollment-event-v2.md).

## 1. Existing transport boundaries

| Path | Protocol | Decision |
|---|---|---|
| Frontend → Core | REST | Keep |
| Core → Fleet synchronous commands/queries | gRPC unary over mTLS (`:18083`) | Active (`FleetService`, `AgentRuntimeService`, `ConfigurationService`, `RolloutService`, `OperationsService`) |
| Fleet ↔ Core async enrollment & revocation | NATS JetStream (`FLEET_EVENTS`: `fleet.enrollment.completed`, `fleet.agent.revoked`) | Active (with `RevokeAgent` gRPC fallback when `NATS_URL` unset) |
| Fleet bulk rollout fan-out | NATS JetStream (`FLEET_COMMANDS`: `fleet.rollout.reconcile.>`) | Active (`WorkQueuePolicy`, 8 workers) |
| Agent enrollment/recovery → Fleet | HTTPS (`:18081`) | Keep |
| Supervisor → Fleet | OpAMP WSS (`:18082`) | Keep |
| Collector → OTLP ingress; ingress → Fleet introspection | Existing OTLP; HTTPS mTLS | Keep |

## 2. PKI and config

Reuse existing three CAs and leaf certificates from `ar-imms-infra/pki/config.example.json`. Fleet server certificate SAN includes `fleet-manager`, `localhost`, and `127.0.0.1`; verify the actual target SAN and certificate validity before deploying. Fleet CA authenticates Fleet server, Client CA authenticates Core/Ingress clients, Ingress CA authenticates OTLP ingress server. No extra CA or TLS termination proxy. Fleet gRPC listener must require verified client certificates and authorize only `FLEET_ENROLLMENT_CORE_CLIENT_CN` (default infra value `core-backend-local`); reject Ingress identity even when CA chain is valid. No insecure fallback. Reuse mounted leaf files read-only; do not export secrets to shared-docs.

| Config | Proposed value / source |
|---|---|
| Fleet `FLEET_GRPC_LISTEN_ADDRESS` | `0.0.0.0:18083` in Compose; localhost/private network for local native runs |
| Fleet `FLEET_HTTP_TLS_CERT_FILE` | Reuse `/run/fleet/tls/server.crt` |
| Fleet `FLEET_HTTP_TLS_KEY_FILE` | Reuse `/run/fleet/tls/server.key` |
| Fleet `FLEET_HTTP_CLIENT_CA_FILE` | Reuse `/run/fleet/tls/client-ca.crt` (mandatory for gRPC) |
| Fleet `FLEET_ENROLLMENT_CORE_CLIENT_CN` | Reuse configured Core CN |
| Core `FLEET_MANAGER_GRPC_TARGET` | `fleet-manager:18083` inside Compose |
| Core `FLEET_CA_CERTIFICATE_FILE` | Reuse `/run/fleet/tls/fleet-ca.crt` |
| Core `FLEET_CLIENT_CERTIFICATE_FILE` | Reuse `/run/fleet/tls/core-client.crt` |
| Core `FLEET_CLIENT_KEY_FILE` | Reuse `/run/fleet/tls/core-client.key` |

Proposed simplification: reuse existing Fleet HTTP TLS file settings as input to a separate strict gRPC TLS configuration rather than adding duplicate gRPC certificate variables. HTTP's optional client-auth policy must NOT be reused for gRPC. Validate required gRPC config at startup. Keep ports 18081 (HTTPS), 18082 (OpAMP), and ingress endpoints, plus `NATS_URL` for JetStream (`FLEET_EVENTS` and `FLEET_COMMANDS`). Do not publish 18083 externally or route via Traefik. Use host-side loopback only if a local smoke test requires it. Set Core target using actual network DNS name; never disable hostname verification.

After both adapters are implemented, replace `FLEET_MANAGER_BASE_URL` in Core and infra where used for migrated calls; do not remove URLs used by remaining protocols. Update `deploy/compose.yaml`, `compose.local.yaml`, `compose.production.yaml`, applicable durability overlays/env templates and bootstrap/test scripts; review actual uses first. Do not apply runtime configuration ahead of compatible image availability. CI verifies missing cert, wrong CA, valid but unauthorized Ingress client, wrong hostname, valid Core and listener privacy.

## 3. Buf and generation

Use Buf v2 with STANDARD lint and FILE breaking checks. The package `arimms.fleet.v1` requires directory `proto/arimms/fleet/v1/` (no hyphen). Do not change protobuf package or Go import path. The checked-in `buf.yaml` and `buf.gen.yaml` are the generation configuration. Pin exact local tool versions and verify output before freeze; no BSR is needed. References: [Buf v2 config](https://buf.build/docs/configuration/v2/buf-yaml/), [generation](https://buf.build/docs/configuration/v2/buf-gen-yaml/), [ts-proto](https://github.com/stephenh/ts-proto).

Use local `protoc-gen-go`, `protoc-gen-go-grpc`, `protoc-gen-ts_proto`. No BSR or separate contract repo. Generate both languages in one staging directory under the proto root; the Go module option matches existing `go_package`. TypeScript uses generated grpc-js stubs through a NestJS provider/adapter (no handwritten wire interface, no duplicate dynamic proto loader); `forceLong=string` preserves exact int64, then adapter validates safe positive fence before converting to number. Validate timestamp and explicit optional presence across both languages. Pin exact Buf/plugin versions in tooling/lock files before first freeze; use identical versions in developer and CI generation. Version pins and runtime dependencies are not inferred from uninstalled tools.

From `contracts/fleet-management/proto` with all pinned plugins on PATH:

```sh
buf lint
buf build
buf generate
```

Staging outputs: `gen/go/internal/gen/fleet/v1/` → Fleet `internal/gen/fleet/v1/`; `gen/ts/` → Core `src/generated/` (copy all generated dependencies including Google Timestamp if emitted). Do not commit staging output to shared-docs; commit generated bindings in consuming repositories only, verify regeneration from same pinned shared revision. Use `buf breaking` against the first frozen schema revision for subsequent changes (no stable gRPC baseline yet). CI must fail on generated drift. Compile both applications and exercise optional absence, enum validation, timestamp and int64 roundtrip. No claim that plugins have been run in this patch.

## 4. Freeze gate

- [ ] Review existing shared-docs and update stale REST/binding references, especially enrollment identity, architecture, OpenAPI and inventory; preserve Agent and Ingress public routes.
- [ ] Agree native/event v2, error and validation rules, generated paths, exact tool versions and config keys.
- [ ] Buf lint/build/generate and both application compiles pass; same shared commit pinned.
- [ ] Infra smoke test uses actual existing PKI and new private listener after code available.
- [ ] Coordinate clean dev cutover: no replay of old credential-ID outbox/journal data; no automatic or production data deletion.
