# Fleet Management verification matrix

**Status:** Acceptance checklist; does not approve draft API fields.
[C01–C04 are canonical](../../contracts/internal/fleet-events-and-grpc/README.md).

## Evidence baseline

**Mock Fleet: PASS.** Telemetry Agent PR #40 head
a839893cb41cfcbbfb9163f4bbc3e764404ced73 passed Windows/Ubuntu
[CI 44388896953](https://github.com/AR-IMMS/telemetry-agent/actions/runs/44388896953).
Merged integration commit 15cbe300ef64fa96d1eeacc53800957f1a6f7f61 passed
[CI 44391516366](https://github.com/AR-IMMS/telemetry-agent/actions/runs/44391516366).

Recorded coverage includes protected enrollment application tests and managed
Supervisor/Collector fallback, remote configuration, rollback, reconnect and
revocation tests using provisional fixtures. These exercise Agent behavior and
pinned runtime integration, not a production Fleet implementation.

**Live Stack Builder UAT (Batch 0 / P1–P4 baseline): PASS.** `fleet-manager/tests/e2e/run_stack_builder_uat.py` (run tag `e1514e05`) passed **16/16** checks against real Docker `core-backend` + `fleet-manager` + official `opampsupervisor` `v0.165.0` + `otelcol-contrib` `0.160.0` + 3 live `agentctl` instances (`handoff-stack-builder-and-secrets.md`).

**Batch 1 & Batch 2 Verification Snapshot (2026-12-17):**
- `fleet-manager`: `gofmt`, `go vet`, `golangci-lint` (`lefthook` `go-lint`, `vet`, `tidy`, `race-tests`), Windows `go test -count=1 ./...`, Linux Docker `golang:1.26 go test -race -count=1 ./internal/contexts/identity/application/usecase`, plus MongoDB RS (`identity` & `rollout`) and NATS integration tests — **PASS**.
- `telemetry-agent`: `check-architecture.ps1`, Windows `go vet ./...` & `go test -count=1 ./...`, and Linux Docker `-race` (`test-linux-local.ps1`) — **PASS**.
- `core-backend`: `eslint`, `prettier`, `tsc --noEmit`, `check-architecture.mjs`, and `64/64` Jest suites (`298/298` tests across `audit`, `iam`, `agent-management`) — **PASS**.
- `ar-imms-frontend`: `tsc --noEmit`, Husky `eslint --fix`, `prettier --write` — **PASS**.
- `ar-imms-infra`: `nginx -t` and `docker compose -f compose.production.yaml -f compose.ha.yaml config --quiet` — **PASS**.

**MongoDB Receiver, Outbox Performance & Observability Verification Snapshot (2026-12-26):**
- **Live MongoDB Receiver E2E (`PASS` — 7/7 checks):** Executed `python fleet-manager/tests/e2e/run_mongodb_receiver_e2e.py --duration 75` on Windows against live Docker `/ar-imms-mongodb-1` (`MongoDB 8.x`) using pinned `ar-imms-otelcol v0.2.2` (`mongodbreceiver v0.165.0`) over HTTPS OTLP + Bearer token + TLS CA (`mongodb-metrics-otlp` protobuf/gzip wire check, JSON metrics/logs capture, and `otel-gateway` `:14133` health check). Before vs. after outbox and healthcheck tuning (70s scrape window @ 10s): `mongodb.operation.count{operation="getmore"}` `64 -> 0` (-100%), `mongodb.network.io.transmit` `35.32 MiB -> 6.16 MiB` (-82.5%), `platform_event_outbox` index accesses `640 -> 120` (-81.3%), `mongodb.operation.count{operation="query"}` `1,191 -> 662` (-44.4%), and steady-state `mongodb` Docker healthcheck `5s -> 30s` (-83.3%).
- **`AR-IMMS/core-backend`** (PR [#115](https://github.com/AR-IMMS/core-backend/pull/115), `dev` merge commit `8a361b02b7143c6b4745b6d3ff094526ec469828`): local `check-architecture.mjs` (`0 new` violations), `eslint`, `tsc --noEmit`, Jest (`11/11` outbox/scheduler tests), hosted PR CI (`7/7` checks), post-merge `CI` ([51935794136](https://github.com/AR-IMMS/core-backend/actions/runs/51935794136)), and `Release` ([51935794511](https://github.com/AR-IMMS/core-backend/actions/runs/51935794511), `sha256:8d191265a86aef2980b94c05d4047935819ba4eb99d14dadc5f618c84cb6dc39`) — **PASS**.
- **`AR-IMMS/fleet-manager`** (PR [#37](https://github.com/AR-IMMS/fleet-manager/pull/37), `dev` merge commit `a620355b566fcc58a72525a9ffec01239e1c449f`): catalog v0.3.0 (`mongodb` tech stack), pinned `ar-imms-otelcol 0.2.2` validator binary, negative schema / `SecretGuard` tests, `run_mongodb_receiver_e2e.py`; local `py_compile`, `lefthook` (`conventional-commit`, `go vet`, `go mod tidy`, `go test -race ./...`), hosted PR CI (`10/10` checks on Ubuntu/Windows + MongoDB Fleet binding), post-merge `CI` ([51935858991](https://github.com/AR-IMMS/fleet-manager/actions/runs/51935858991)), and `Release Fleet image` ([51935859238](https://github.com/AR-IMMS/fleet-manager/actions/runs/51935859238), `sha256:515299029b9306c519e6c19f1ec12581a4923517a60a966970b6079e98b37a0e`) — **PASS**.
- **`AR-IMMS/ar-imms-infra`** (PRs [#88](https://github.com/AR-IMMS/ar-imms-infra/pull/88), [#89](https://github.com/AR-IMMS/ar-imms-infra/pull/89), [#90](https://github.com/AR-IMMS/ar-imms-infra/pull/90), `main` HEAD `7f5a0bf7f407eceeebe2b0a33572d5d702e21d3f`): local `promtool check config` (`1 rule files found`) & `promtool check rules` (`8 rules found`), hosted `Promote published image` ([51936154605](https://github.com/AR-IMMS/ar-imms-infra/actions/runs/51936154605), [51936278712](https://github.com/AR-IMMS/ar-imms-infra/actions/runs/51936278712)), and `Deploy production` ([51936384132](https://github.com/AR-IMMS/ar-imms-infra/actions/runs/51936384132), Coolify `wozujvfipchbdgygsqg9mtvw`, commit match & `CORE_READY_URL` verified) — **PASS**.
- **`AR-IMMS/telemetry-agent`** (`feat/mongodb-receiver` @ `be9ad64`): pinned `ar-imms-otelcol 0.2.2` binary with `mongodbreceiver` verified in live E2E above; PR merge to `dev` remains **PENDING**.

## G01.2 & Batch 1–2 Acceptance Summary

| Milestone | Observable result |
|---|---|
| Contract | Buf lint/build/generate; same shared revision, Go/TS compile, optional/enum/int64 roundtrip. |
| gRPC + mTLS | `FleetService` (7 RPCs) + domain services (`AgentRuntimeService`, `ConfigurationService`, `RolloutService`, `OperationsService`); Core certificate allowed; missing/wrong CA, wrong hostname and Ingress client rejected. |
| Enrollment | Ordinary new Agent, targeted same-Agent/same-Node after revoke, wrong target/Node and ordinary reuse rejected; `CancelInvitation` (`DELETE /invitations/:id` -> `204`). |
| Exact generation | `GetAgent`, `RevokeAgent`, and NATS JetStream `fleet.enrollment.completed` / `fleet.agent.revoked` agree on Enrollment ID; stale unlink/event cannot touch newer generation. |
| Native E2E | Actual Core → Fleet → Agent; recover original attempt, Supervisor WSS + OTLP delivery, revoke both credentials, re-enroll same Agent new enrollment; restart continuity. |
| Cutover | Preserve Agent/Ingress HTTP; NATS JetStream `FLEET_EVENTS` & `FLEET_COMMANDS` active; CI Windows/Linux evidence. |

G01.1 local tests reported PASS for Fleet/Mongo/official Supervisor; native cross-repo E2E and hosted CI still pending. No G01.2 result is claimed. Immediate live-session disconnect and advanced inventory/config are later goals.

## Broader production acceptance (future goals)

| Flow / concern | Required observable result | Contract | Production evidence |
|---|---|---|---|
| Enrollment, approval and connection | Core-authorized invitation, atomic exchange/recovery, stable installation and authenticated UID binding; replay rejected | C01/C04 | PASS (Stack Builder UAT-01..16 + Mongo/NATS integration) |
| Health, capabilities and inventory | Authenticated scoped evidence, provenance/freshness; partial/failed/old snapshots preserve newer records; `arimms.env_keys` 3-layer pre-flight | C03/C04 | PASS (unit + integration; live telemetry-agent CI matrix expanding) |
| Configuration publication/application | Durable desired/publication mapping, live-session update, CAS/idempotency, canary/rolling waves, CEL/priority policies, auto-rollback | C02/C04 | PASS (Stack Builder UAT + rollout Mongo/NATS tests) |
| OTLP caching & credential rotation | Zero-transaction `VerifyOTLP`, bounded verification cache + NATS revocation eviction, automatic 90-day rotation loop | C01/Agent HTTP | PASS (unit + race tests) |
| HA failover, `arm64`, air-gap & upgrade | NATS KV `fleet_leaders` election, 3-node NATS overlay, `--artifact-base-url`, `agentctl upgrade` SHA-256 swap & rollback | Infra / C02 | PASS (unit/integration + compose/nginx syntax; live multi-node smoke pending) |
| Enterprise OIDC SSO & Tamper-Evident Audit | PKCE `S256` SSO login, `fleet.audit.>` NATS consumer, SHA-256 hash-chain verify & NDJSON/CEF export | IAM / Audit | PASS (`64/64` Jest suites; live IdP integration optional) |
| MongoDB receiver, outbox & cardinality governance | Catalog v0.3.0 + SecretGuard validation, live HTTPS OTLP/TLS/Bearer capture, bounded O(1) idle outbox polling, and Prometheus server-metric dedup recording rules | C02 / Infra | PASS (Core #115, Fleet #37, Infra #88–#90, Prod CD 51936384132; telemetry-agent PR pending) |
| Connection loss during apply | Outcome stays UNKNOWN until observed; restart/reconnect resolves hash against durable history and latest desired | C02/C04 | NOT VERIFIED |
| Invalid configuration/rollback | Previous working hash attributed correctly; latest desired not falsely APPLIED; collection/delivery restored | C02/C04 | NOT VERIFIED |
| Online credential revocation | Persist revoke before disconnect; matching sessions close; reconnect/config delivery denied | C01/C04 | NOT VERIFIED |
| Composition and dependencies | Local/remote/fallback collision tests; protected secrets; reachable managed exporter endpoints; one receiver/process owner | C02/C04 | NOT VERIFIED |
| Migration and compatibility | Existing IDs, CLI, SQLite, OS exporters and Operations preserved; explicit rollback on Windows/Linux | C01–C04 | NOT VERIFIED |

## Recording rules

Record source commit, OS, pinned binary versions/digests, commands, executed tests,
sanitized logs/artifacts and expected negative security assertions. Use PASS,
FAIL, BLOCKED or NOT_TESTED per scenario/platform; record exact missing contract
when blocked. Historical evidence must name its commit and scope.

Keep accepted intent, published revision/hash, reported applied hash, effective
configuration, Collector readiness, collection and OTLP delivery separate.
APPLIED or readiness alone does not prove delivery. UNKNOWN/unattributed/stale
evidence must remain visible. Test credential/revocation races, duplicate
requests and recovery after persistence/network failures.

The detailed acceptance rules and OPEN decisions remain in C01–C04; resolve
them there before declaring production acceptance.
