# Fleet Management Operational Runbook

Operational guide for deploying, configuring, rotating secrets, and troubleshooting **AR-IMMS Fleet Management** (`core-backend`, `fleet-manager`, `otlp-ingress`, and `telemetry-agent`).

> **Cloud Deployment (OVH + Coolify + Tailscale):** Follow [Cloud Telemetry Monitoring Onboarding & Environment Guide](./cloud-monitoring-onboarding.md) for Coolify environment variables, PKI Tailscale SAN setup, and Linux/Windows host onboarding.

---

## 1. Service & Port Map (Local / Standard Topology)

| Component | Purpose | Internal / Host Port(s) | Trust / Auth |
|---|---|---|---|
| `core-backend` | Human REST API (`/api/v1/fleet/*`), RBAC, OIDC SSO, Audit | `:18080` (HTTP), `:9080` (Restate) | JWT Bearer + `fleet:*` permissions |
| `fleet-manager` | Identity, OpAMP server, Config Validator, Rollout, Operations | Container `:18081` (HTTPS) / `:18082` (OpAMP WSS) / `:18083` (gRPC); Host `28081` / `28082` / `18083` | mTLS (`CORE_CLIENT_CN`, `INGRESS_CLIENT_CN`) + OpAMP Bearer + 16B UID |
| `otlp-ingress` | Authenticated OTLP/HTTP ingress | Container `:4317` (TLS); Host `14319` | Bearer token introspected via `fleet-manager` + bounded cache + NATS revocation eviction |
| `telemetry-agent` | `agentctl` + `opampsupervisor` + `otelcol` | Host-local status/health ports | `collector.env` strict ACL + supervisor token |

---

## 2. Standard Operator Workflows

### 2.1 Configure Per-Host Secrets (`collector.env`)
Use `agentctl env` on each target host so a single Fleet Revision can be shared across hosts with different credentials (e.g., `REDIS_PASSWORD`, `POSTGRES_PASSWORD`):

```powershell
# Linux / macOS
printf '%s\n' '<secret-value>' | agentctl env set REDIS_PASSWORD
printf '%s\n' '127.0.0.1:6379' | agentctl env set REDIS_ENDPOINT

# Windows (PowerShell)
'<secret-value>' | agentctl env set REDIS_PASSWORD
'127.0.0.1:6379' | agentctl env set REDIS_ENDPOINT

# Verify registered variable names (values are never printed)
agentctl env list --json
```

> **Auto-reload:** Running `agentctl env set` or `unset` triggers `watchSupervisorCredential` (5s poll) to reload `opampsupervisor` automatically without restarting the host service.

### 2.2 Compose, Validate, and Persist a Stack Revision
1. Fetch templates: `GET /api/v1/fleet/templates?limit=100` (group by `stack`, filter by target `platforms`).
2. Merge selected signals: `POST /api/v1/fleet/templates/instantiate-bundle` with `{ items: [{ template_id, params }] }`. Use `${env:VAR}` syntax for all secrets and host-specific endpoints.
3. Dry-run validate: `POST /api/v1/fleet/composer/compile` with `{ composer_json, dry_run: true }`.
4. Check target host modules: `POST /api/v1/fleet/agents/:agentId/compatibility-check` with `{ required_components }`.
5. Persist immutable Revision: `POST /api/v1/fleet/composer/compile` with `{ composer_json, dry_run: false, description }`. Inspect `data.referenced_env_vars` to confirm which variables every target host must define in `collector.env`.

### 2.3 Rollout via Policy vs Bulk Deployment
- **Policy (tag-based continuous convergence):** `POST /api/v1/fleet/policies` with `{ name, selector: { stack: "redis" }, desired_revision_id, enabled: true }`. Note: agents with an active manual assignment lock will not be overwritten by Policy until `DELETE /api/v1/fleet/agents/:agentId/assignment/manual-lock` is called.
- **Bulk Deployment (explicit snapshot):** `POST /api/v1/fleet/deployments` with `{ revision_id, target_agent_ids, force_override: true }` and an `Idempotency-Key` header.

### 2.4 Zero-Revision Secret Rotation & OTLP Caching
To rotate a database/Redis password on one host:
1. Run `agentctl env set REDIS_PASSWORD` on that host with the new password.
2. Wait up to **5–10 seconds** for `watchSupervisorCredential` to reload `opampsupervisor` (also refreshes `arimms.env_keys`).
3. Confirm telemetry continues arriving in Prometheus/Grafana without creating a new Fleet Revision.

For **OTLP ingestion**, `telemetry-agent`'s `OTLPRotationLoop` automatically rotates the 90-day OTLP credential via `POST /v1/credentials/rotate`. `otlp-ingress` caches valid introspections and evicts revoked agents immediately via NATS (`FLEET_EVENTS`):
- `OTLP_INGRESS_NATS_URL`: NATS endpoint for revocation eviction.
- `OTLP_INGRESS_VERIFY_CACHE_TTL` (default `30s`), `OTLP_INGRESS_VERIFY_CACHE_MAX_ENTRIES` (default `10000`).

### 2.5 HA Control Plane Overlay, `linux/arm64`, Air-Gapped Mirror & Upgrade
- **HA Deployment (`ar-imms-infra/deploy/compose.ha.yaml`):** Runs a 3-node NATS JetStream cluster (`nats`, `nats-2`, `nats-3`), sets `FLEET_NATS_STREAM_REPLICAS=3` (`1..5`), scales `fleet-manager` (`FLEET_MANAGER_REPLICAS`, default `2`) and `otlp-ingress` (`OTLP_INGRESS_REPLICAS`, default `2`) behind an L4 TLS Nginx proxy (`28081`, `28082`, `14319`). Active replicas coordinate background sweepers via JetStream KV bucket `fleet_leaders` (key `sweeper`, TTL `20s`, renew `8s`).
- **`linux/arm64` & Air-Gapped Install:** Both `install.sh` (`--base-url`) and `agentctl install --artifact-base-url` (or `AR_IMMS_ARTIFACT_BASE_URL`) redirect artifact downloads to an internal HTTP/HTTPS mirror while enforcing pinned SHA-256 + byte-size verification across `windows/amd64`, `linux/amd64`, and `linux/arm64`.
- **Remote & Manual Binary Upgrade (Phase 1 Mode B, `ar-imms-otelcol` only):** Operators trigger an upgrade via `POST /api/v1/fleet/agents/{agentId}/restart` with `{ upgrade_binary: true, target_version }`. `fleet-manager` looks up the `(version, os, arch)` release in `fleet_package_releases`, mints a short-lived SigV4 pre-signed `GET` URL (`FLEET_ARTIFACTS_S3_ENDPOINT`, `FLEET_ARTIFACTS_PUBLIC_ENDPOINT`, `FLEET_ARTIFACTS_S3_REGION`, `FLEET_ARTIFACTS_S3_BUCKET`, `FLEET_ARTIFACTS_S3_USE_PATH_STYLE`, `FLEET_ARTIFACTS_S3_ACCESS_KEY_ID`, `FLEET_ARTIFACTS_S3_SECRET_ACCESS_KEY`, `FLEET_ARTIFACTS_PRESIGN_TTL`; local MinIO via `deploy/compose.local.yaml` + `scripts/publish-artifact.ps1`, or Cloudflare R2 `REGION=auto` in production), and serves it on `GET /v1/agents/self/desired-package`. `agentctl collector run` polls desired packages (`AR_IMMS_UPGRADE_POLL_INTERVAL`, default `30s`), reports phases (`DOWNLOADING`, `INSTALLING`, `INSTALLED`, `INSTALL_FAILED`) via `POST /v1/agents/self/package-status`, pauses `opampsupervisor`, performs SHA-256 verification and atomic swap (keeping 1 `.bak`), verifies `--version` + Collector health for `30s`, and rolls back automatically on failure. Operators can also run `agentctl upgrade [--check] [--state-path <path>] [--target-path <path>]`.

---

## 3. Troubleshooting Playbook

| Symptom / Error | Root Cause | Resolution |
|---|---|---|
| `HTTP 409 SECRET_LITERAL_REJECTED` on compile/create | Plaintext secret or `${env:VAR:-default}` fallback detected by `SecretGuard` | Replace with bare `${env:VAR}` reference and provision `VAR` via `agentctl env set VAR` on target hosts |
| `HTTP 400 TEMPLATE_BUNDLE_CONFLICT` on `instantiate-bundle` | Two selected templates define the same shared extension/processor/exporter with different configs | Align shared component parameters or compile via Composer JSON directly |
| `MISSING_COMPONENTS` on `compatibility-check` | Target agent's collector binary lacks a required receiver/processor/exporter | Upgrade collector binary or remove unsupported component |
| `MISSING_ENV_VARS` on `compatibility-check` or rollout skip | Agent `arimms.env_keys` lacks variables referenced by target revision | Run `agentctl env set <KEY>` on the target host and wait ~5s for Supervisor attribute refresh |
| Cross-OS validation warning (`journald` / `windows_event_log`) | Validator runs on Linux (`fleet-manager` container) while targeting Windows or vice versa | Expected informational diagnostic when valid components exist; full validation runs on target host |
| Collector log shows `NOAUTH` / `WRONGPASS` / auth failure | Missing or stale `${env:REDIS_PASSWORD}` / `${env:POSTGRES_PASSWORD}` in host `collector.env` | Run `agentctl env list` on the host, set the missing variable with `agentctl env set`, wait ~5s for reload |
| `agentctl env` or agent startup fails mentioning `collector.env` ACL/permissions | File permissions on `<data_dir>/credentials/collector.env` were widened (e.g., `0644` or Windows `Users:(R)`) | Remove group/world/Users ACEs (`chmod 600` on Linux; `icacls ... /inheritance:r /grant:r ...` on Windows) or recreate via `agentctl env set` |
| Log warning `reserved variable ignored: OTEL_GATEWAY_ENDPOINT` (or `AR_IMMS_*`) | Reserved system env var was placed in `collector.env` | Remove it with `agentctl env unset <NAME>`; agent system configuration remains protected |

---

## 4. Health & Verification Commands

```powershell
# Control Plane readiness
Invoke-RestMethod http://127.0.0.1:18080/health/ready
Invoke-RestMethod http://127.0.0.1:13000/api/health

# Fleet-manager unit + real otelcol template validation
$env:GOTOOLCHAIN = 'go1.26.12'
$env:FLEET_TEST_OTELCOL_BIN = '<path-to-otelcol>'
go test -p 1 -count=1 ./internal/contexts/configuration/...

# Full end-to-end live UAT-01..UAT-16 (requires Docker + opampsupervisor)
python fleet-manager/tests/e2e/run_stack_builder_uat.py --supervisor-bin '<path-to-opampsupervisor>'
```
