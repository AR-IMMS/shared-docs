# Fleet Handoff — Stack-Aware Telemetry Builder & Secret Injection

**Status:** Implemented & Live-Verified (P1–P5 Complete; Phase 2 `SecretProvider` chain & Host Stack Auto-Discovery implemented)  
**Date:** 2026-12-17

---

## 1. Merged Baseline Across Repositories

| Repository | Base Branch | PR | Merge Commit | Scope |
|---|---|---|---|---|
| `AR-IMMS/shared-docs` | `main` | [#20](https://github.com/AR-IMMS/shared-docs/pull/20) | `a8a0832` | OpenAPI (`fleet-management-v1.openapi.yaml`) + Web Frontend guide (`03-fleet-and-config.md`) |
| `AR-IMMS/fleet-manager` | `dev` | [#25](https://github.com/AR-IMMS/fleet-manager/pull/25) | `754985f` | Proto, `catalog.v0.2.0` & `templates.v0.2.0`, `InstantiateTemplateBundle`, `referenced_env_vars`, `otelcol` TCP placeholder fix, UAT-01..16 suite |
| `AR-IMMS/core-backend` | `dev` | [#100](https://github.com/AR-IMMS/core-backend/pull/100) | `6df202d` | Generated gRPC client, adapter/service/DTOs, `POST /templates/instantiate-bundle`, unit & E2E tests, `docs/shared` submodule sync |
| `AR-IMMS/telemetry-agent` | `dev` | [#51](https://github.com/AR-IMMS/telemetry-agent/pull/51) | `3777dc5` | Strict-ACL `collector.env`, `opampsupervisor` env injection + 5s auto-reload, `agentctl env set\|unset\|list` |

---

## 2. Control Plane Capabilities & API Contracts

All public REST endpoints are documented in [`fleet-management-v1.openapi.yaml`](../../contracts/public-api/fleet-management-v1.openapi.yaml) and [`03-fleet-and-config.md`](../../guides/web-frontend/03-fleet-and-config.md):

1. **Stack / Signal / Platform Metadata (`P1`):**
   - `GET /api/v1/fleet/catalog/components` exposes optional `platforms` (`["linux"]`, `["windows"]`) on OS-specific components (`journald`, `windows_event_log`).
   - `GET /api/v1/fleet/templates` exposes `stack` (`redis | postgresql | docker | host | application`), `signal` (`metrics | logs | traces`), and `platforms` across 14 templates (`templates.v0.2.0.json`), including `windows-host-lhm-otlp` (`host_metrics` + `windows-exporter` + `libre-hardware-monitor` + `resource_detection`) and per-signal log/trace fragments (`redis-logs-otlp`, `postgres-logs-otlp`, `docker-logs-otlp`, `app-otlp-traces`, `app-otlp-logs`).
2. **Deterministic Multi-Template Bundle Merge (`P2`):**
   - `POST /api/v1/fleet/templates/instantiate-bundle` accepts `items: [{ template_id, params }]` (1–10 items) + optional `inherit_live`.
   - Shared `extensions`, `processors`, and `exporters` are deduplicated when deep-equal; conflicting definitions return `400` (`TEMPLATE_BUNDLE_CONFLICT`).
   - Conflicting `receivers` are renamed `<type>/<template_id>`; pipelines are named `<signal>/<template_id>`.
3. **Secret Guard & `referenced_env_vars` (`P3`):**
   - `SecretGuard` rejects plaintext credentials and `${env:VAR:-default}` fallback literals with **HTTP `409 Conflict`** (`code: "SECRET_LITERAL_REJECTED"`) without echoing the secret.
   - `instantiate`, `instantiate-bundle`, `composer/compile`, and `Revision` responses return `referenced_env_vars: string[]` (automatically filtering system-managed `OTEL_GATEWAY_ENDPOINT` and `AR_IMMS_*`).
4. **Live Compatibility & Validator Fix:**
   - `POST /api/v1/fleet/agents/:agentId/compatibility-check` verifies `required_components` against the live agent's runtime inventory (`COMPATIBLE` vs `MISSING_COMPONENTS`).
   - `otelcol` offline validator (`syntheticPlaceholder`) supplies `host:port` (`placeholder.invalid:4317`) for TCP endpoints (`REDIS_ENDPOINT`, `POSTGRES_ENDPOINT`, `OTEL_GATEWAY_ENDPOINT`, `*_ADDR`) and `https://placeholder.invalid:4317` for HTTP/OTLP endpoints (`OTLP_ENDPOINT`, `*_HTTP_ENDPOINT`, `*_HTTPS_ENDPOINT`, `*_URL`, `*_URI`).

---

## 3. Agent-Side Secret Injection (`P4`)

- **Storage:** `<data_dir>/credentials/collector.env` (64 KiB max, 256 lines max).
  - **Linux:** `0600` atomic write.
  - **Windows:** Owner-only DACL verified read-only via `verifyWindowsSecretACL` (`GetNamedSecurityInfo` + `GetAce`); any unexpected ACE (e.g., `Users`) fails closed.
- **CLI:** `agentctl env set <NAME>` (reads value from `stdin`, never echoes secret), `agentctl env unset <NAME>`, `agentctl env list [--json]` (names only).
- **Runtime & Guardrails:**
  - `buildSupervisorEnvironment` loads `collector.env` **before** system variables so `OTEL_GATEWAY_ENDPOINT` and `AR_IMMS_*` cannot be overridden (reserved keys log a warning with key name only).
  - `watchSupervisorCredential` polls `CollectorEnvFingerprint` every **5 seconds** and reloads `opampsupervisor` automatically when `collector.env` changes.

---

## 4. Verification Baseline & Known Boundaries

- **Live UAT (`UAT-01` → `UAT-16`):** Executed `fleet-manager/tests/e2e/run_stack_builder_uat.py` (run tag `e1514e05`, 47s) against rebuilt Docker `ar-imms` stack, official `opampsupervisor` `v0.165.0`, `otelcol-contrib.exe` `0.160.0`, 2 ephemeral `redis:7-alpine` containers (`16379`/`16380` with distinct passwords), and 3 live `agentctl` instances: **16/16 PASS**, 0 secret leaks, 0 leftover containers.
- **Real Collector Unit Validation:** `go test -p 1 -count=1 ./internal/contexts/configuration/...` with `FLEET_TEST_OTELCOL_BIN` passed all 6 packages (all 14 templates validated).
- **Implemented Env Readiness (`P5`):**
  - Agents report sorted `collector.env` variable *names* (never values) in OpAMP `non_identifying_attributes["arimms.env_keys"]` (`4096` bytes max, excluding `OTEL_GATEWAY_ENDPOINT` and `AR_IMMS_*`).
  - `GET /api/v1/fleet/agents/:agentId/runtime` returns `configured_env_keys`, and `POST /api/v1/fleet/agents/:agentId/compatibility-check` + deployment pre-flight check `referenced_env_vars` against `configured_env_keys` (`MISSING_ENV_VARS` / `missing_env_vars`).
- **Intentional Boundaries:**
  - **Egress Lock:** `otlp_http` + `bearertokenauth` egress lock is enforced in the Web Frontend Stack Builder UI; backend `raw_yaml` remains unrestricted for advanced operators.
