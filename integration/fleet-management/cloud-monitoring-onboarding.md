# Cloud Telemetry Monitoring Onboarding & Environment Guide

End-to-end guide for deploying the AR-IMMS Cloud Control/Observability plane (**OVH + Coolify + Tailscale**) and onboarding `telemetry-agent` rack or cloud hosts (**Linux** and **Windows**) over a zero-public-management-port private plane.

---

## 1. Cloud Architecture (Zero Public Management Ports)

```mermaid
flowchart LR
  subgraph Host["Target Host (Linux / Windows on Tailscale)"]
    CTL["agentctl (install / enroll / env / upgrade)"]
    EXP["Exporters: node_exporter :9100 | windows_exporter :9182 | LHM :9190"]
    SUP["opampsupervisor v0.165.0"]
    COL["ar-imms-otelcol 0.2.0 / 0.2.1"]
    EXP -->|local scrape| COL
    SUP -->|lifecycle + $REMOTE_CONFIG| COL
  end

  subgraph OVH_Backend["OVH Coolify — Backend Resource (compose.production.yaml)"]
    CORE["core-backend (:8080 HTTPS domain)"]
    FM["fleet-manager (Tailscale :28081 HTTPS, :28082 WSS, private :18083 gRPC)"]
    ING["otlp-ingress (Tailscale :14319 TLS)"]
    NATS["NATS JetStream + Restate"]
    CORE <-->|mTLS gRPC + NATS| FM
    ING -->|introspect bearer| FM
  end

  subgraph OVH_Obs["OVH Coolify — Observability Resource (compose.observability.production.yaml)"]
    GW["otel-gateway (Tailscale :4318 / :4327 / :4328)"]
    PROM["Prometheus"]
    LOKI["Loki"]
    TEMPO["Tempo"]
    GRAF["Grafana (Tailscale :13000)"]
    GW --> PROM & LOKI & TEMPO --> GRAF
  end

  CTL -->|"HTTPS :28081 (Enroll + Upgrade Poll)"| FM
  SUP -->|"WSS :28082 (/v1/opamp)"| FM
  COL -->|"OTLP/HTTP + Bearer (:14319)"| ING
  ING -->|"HTTP :4318"| GW
  COL -.->|"Mode B binary GET (optional)"| R2["Cloudflare R2"]
```

- Only `core-backend:8080` is exposed via Coolify HTTPS reverse proxy (for Web DCIM, API clients, and public bootstrap CA/script endpoints).
- Fleet HTTP (`:28081`), OpAMP WSS (`:28082`), OTLP Ingress (`:14319`), OTLP Gateway (`:4318`), and Grafana (`:13000`) bind strictly to `TAILSCALE_BIND_ADDRESS` / `OTEL_BIND_ADDRESS`.

---

## 2. Coolify Cloud Environment Variables

### 2.1 Backend Resource (`ar-imms-infra/deploy/compose.production.yaml`)

| Group | Variable | Value / Purpose |
|---|---|---|
| **Tailscale Plane** | `TAILSCALE_BIND_ADDRESS` | OVH host Tailscale IPv4 (binds `:28081`, `:28082`, `:14319`) |
| | `FLEET_OPAMP_ENDPOINT` | `wss://<OVH-TAILSCALE-HOST>:28082/v1/opamp` |
| | `OTLP_INGRESS_GATEWAY_ORIGIN` | `http://otel-gateway:4318` (with Coolify **Connect to Predefined Network** enabled on both Backend & Observability stacks; or `http://<OVH-TAILSCALE-IP>:4318`) |
| **Bootstrap Links** | `FLEET_BOOTSTRAP_PUBLIC_ORIGIN` | Public HTTPS Fleet/bootstrap origin (`https://<OVH-TAILSCALE-HOST>:28081`) |
| | `FLEET_BOOTSTRAP_CORE_ORIGIN` | Optional override for Core API origin (defaults to request `Host` + `X-Forwarded-Proto`) |
| | `FLEET_BOOTSTRAP_OTLP_ENDPOINT` | `https://<OVH-TAILSCALE-HOST>:14319` |
| | `FLEET_BOOTSTRAP_AGENT_VERSION` | Agent release tag for one-liner installers (default `v0.2.2`) |
| **Databases** | `CORE_MONGODB_URI` / `FLEET_MONGODB_URI` | Atlas SRV URIs for `ar_imms_core` and `ar_imms_fleet` |
| **IAM & Crypto** | `IAM_BROWSER_ALLOWED_ORIGINS` | Comma-separated exact HTTPS frontend origins |
| | `IAM_BROWSER_CSRF_SECRET` | Random secret (`>= 32` chars) |
| | `IAM_JWT_PRIVATE_KEY` / `IAM_JWT_PUBLIC_KEY` | Matching RSA PEM pair (preserve newlines in Coolify) |
| | `AGENT_ENROLLMENT_RECOVERY_KEY` | 32-byte base64 (`openssl rand -base64 32`) |
| | `FLEET_ENROLLMENT_ENCRYPTION_KEY` | Independent 32-byte base64 key |
| | `FLEET_ENROLLMENT_EVENT_KEY` / `FLEET_OPERATION_SUBMISSION_KEY` | Independent 32-byte hex keys (`openssl rand -hex 32`) |
| | `IAM_BOOTSTRAP_EMAIL` / `IAM_BOOTSTRAP_PASSWORD` | Initial admin login (`>= 12` char password) |
| | `IAM_ACCOUNT_SETUP_URL` / `IAM_SETUP_TOKEN_ENCRYPTION_KEY` | Frontend account setup URL & 32-byte key |
| **Orchestration / PKI** | `RESTATE_IDENTITY_KEYS` | `publickeyv1_...` from OVH Restate Ed25519 key |
| | `CORE_CLIENT_CN` / `INGRESS_CLIENT_CN` | mTLS client CNs (default `core-backend-local`, `ar-imms-otlp-ingress-uat`) |
| **Zammad & Mail** | `ZAMMAD_POSTGRES_PASSWORD`, `ZAMMAD_API_TOKEN`, `TICKET_EVIDENCE_SIGNING_KEY` | Ticket integration secrets (`MAIL_DRIVER=disabled` by default) |
| **Cloudflare R2 (Optional)** | `FLEET_ARTIFACTS_S3_ENDPOINT` | `https://<cloudflare-account-id>.r2.cloudflarestorage.com` |
| | `FLEET_ARTIFACTS_PUBLIC_ENDPOINT` | Optional R2 custom domain or same R2 endpoint |
| | `FLEET_ARTIFACTS_S3_REGION` / `FLEET_ARTIFACTS_S3_BUCKET` | `auto` / `ar-imms-artifacts` (`USE_PATH_STYLE=false`, `PRESIGN_TTL=15m`) |
| | `FLEET_ARTIFACTS_S3_ACCESS_KEY_ID` / `FLEET_ARTIFACTS_S3_SECRET_ACCESS_KEY` | Scoped R2 API token (read object) for Mode B collector upgrades |
| | `FLEET_PACKAGE_RELEASES_FILE` | Optional JSON seed path loaded into `fleet_package_releases` |

### 2.2 Observability Resource (`ar-imms-infra/deploy/compose.observability.production.yaml`)

| Variable | Value / Purpose |
|---|---|
| `OTEL_BIND_ADDRESS` | OVH Tailscale IPv4 (binds `:4318`, `:4327`, `:4328` privately) |
| `TAILSCALE_BIND_ADDRESS` | OVH Tailscale IPv4 (binds Grafana on `:13000`) |
| `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` | Grafana admin credentials (default user `admin`) |
| `PROMETHEUS_RETENTION` | Retention window (default `15d`) |
| `CORE_ALERT_WEBHOOK_URL` | `http://core-backend:8080/api/v1/monitoring/alerts/grafana` (via Coolify predefined network) |
| `MONITORING_GRAFANA_WEBHOOK_TOKEN` | Bearer token matching Backend's `MONITORING_GRAFANA_WEBHOOK_TOKEN` for alert webhook auth |

---

## 3. Step-by-Step Cloud Onboarding

### Step 1: Provision OVH PKI & Deploy Cloud Stacks
On the OVH host (if first time or Tailscale IP/host changed):
```bash
sudo bash scripts/provision-production.sh
sudo bash scripts/reissue-tailscale-server-certs.sh \
  --tailscale-host <OVH-TAILSCALE-HOST> \
  --tailscale-ip <OVH-TAILSCALE-IP>
```
Deploy **Observability** and **Backend** resources in Coolify, ensure Restate services (`http://core-backend:9080`) are registered on private admin `:9070`, and confirm `GET https://<CORE-DOMAIN>/health/ready` returns `200`.

### Step 2: Join Target Node to Tailscale & Verify Reachability
Connect the Linux or Windows host to the same Tailscale tailnet and confirm TCP connectivity:
```bash
# Linux
nc -zv <OVH-TAILSCALE-HOST> 28081 28082 14319
```
```powershell
# Windows PowerShell
28081, 28082, 14319 | ForEach-Object { Test-NetConnection <OVH-TAILSCALE-HOST> -Port $_ }
```

### Step 3: Fetch Public Root CA Certificates (Never Copy `.key` Files)
Download the two public root CAs from Core's unauthenticated bootstrap endpoints (or copy from `/opt/ar-imms/pki/ca/{fleet,ingress}/root.crt`):
```bash
# Linux
sudo mkdir -p /etc/ar-imms/certs
sudo curl -fsSL "https://<CORE-DOMAIN>/api/v1/fleet/bootstrap/ca/fleet.crt" -o /etc/ar-imms/certs/fleet-root.crt
sudo curl -fsSL "https://<CORE-DOMAIN>/api/v1/fleet/bootstrap/ca/ingress.crt" -o /etc/ar-imms/certs/ingress-root.crt
```
```powershell
# Windows Administrator PowerShell
New-Item -ItemType Directory -Force -Path "C:\ProgramData\AR-IMMS\certs" | Out-Null
Invoke-WebRequest "https://<CORE-DOMAIN>/api/v1/fleet/bootstrap/ca/fleet.crt"   -OutFile "C:\ProgramData\AR-IMMS\certs\fleet-root.crt"
Invoke-WebRequest "https://<CORE-DOMAIN>/api/v1/fleet/bootstrap/ca/ingress.crt" -OutFile "C:\ProgramData\AR-IMMS\certs\ingress-root.crt"
```

### Step 4: Issue an Enrollment Invitation
Create or select a Node (`node_id` UUID) in Web DCIM, then call Core (`fleet:rollout:execute` permission):
```http
POST https://<CORE-DOMAIN>/api/v1/fleet/invitations
Authorization: Bearer <USER_JWT>
Idempotency-Key: inv-node-01-202612170001
Content-Type: application/json

{ "node_id": "<NODE_UUID>" }
```
Save `data.invitation_token` (single-use; omit `target_agent_id` for new enrollment or same-Node revoked Agent re-enrollment, or pass `target_agent_id` to pin strictly to a specific revoked `agent_id`).

> **Interactive TUI tip (`v0.2.3+`):** Running `agentctl` (or double-clicking `agentctl.exe`) with no arguments on an interactive terminal opens a single continuous alt-screen **Command Center** (`Live Status & Watch`, `Enroll / Re-enroll`, `Install`, `Exporters`, `Doctor`, `Logs`, `Uninstall`) with zero terminal flash between screens. Running `agentctl enroll` launches the guided wizard, which auto-detects `fleet-root.crt` from standard paths / `state.db`, prefills Fleet URL, Environment, and Host Tags, and pre-checks `[x] Re-enroll existing Agent` and `[x] Provision & restart Supervisor` when prior state exists. Both OpAMP and OTLP bearer tokens are automatically re-provisioned on `--re-enroll` without requiring a manual service restart.

### Step 5: Install & Enroll `telemetry-agent`

#### Option A — Explicit `agentctl` CLI (Recommended for Deterministic Control)

```bash
# Linux (amd64 / arm64, systemd + root)
sudo ./agentctl install \
  --opamp-server-url "wss://<OVH-TAILSCALE-HOST>:28082/v1/opamp" \
  --opamp-credential-source fleet \
  --gateway-endpoint "https://<OVH-TAILSCALE-HOST>:14319" \
  --otlp-ca-file "/etc/ar-imms/certs/ingress-root.crt" \
  --env prod \
  --host-tag role=cloud-node

export AR_IMMS_FLEET_INVITATION_TOKEN="<INVITATION_TOKEN>"
sudo -E ./agentctl enroll \
  --fleet-origin "https://<OVH-TAILSCALE-HOST>:28081" \
  --fleet-ca-file "/etc/ar-imms/certs/fleet-root.crt" \
  --provision-supervisor

sudo ./agentctl dependency install node-exporter
sudo ./agentctl status
sudo ./agentctl doctor --json
```

```powershell
# Windows (amd64, Administrator PowerShell)
.\agentctl.exe install `
  --opamp-server-url "wss://<OVH-TAILSCALE-HOST>:28082/v1/opamp" `
  --opamp-credential-source fleet `
  --gateway-endpoint "https://<OVH-TAILSCALE-HOST>:14319" `
  --otlp-ca-file "C:\ProgramData\AR-IMMS\certs\ingress-root.crt" `
  --env prod `
  --host-tag role=cloud-node

$env:AR_IMMS_FLEET_INVITATION_TOKEN = "<INVITATION_TOKEN>"
.\agentctl.exe enroll `
  --fleet-origin "https://<OVH-TAILSCALE-HOST>:28081" `
  --fleet-ca-file "C:\ProgramData\AR-IMMS\certs\fleet-root.crt" `
  --provision-supervisor

.\agentctl.exe dependency install windows-exporter
.\agentctl.exe status
.\agentctl.exe doctor --json
```

> **Linux `arm64` note:** If deploying on `linux/arm64` where the Collector SHA-256 is not pre-pinned in `linux_collector_release.json`, export `AR_IMMS_COLLECTOR_ARM64_SHA256` (and optionally `AR_IMMS_ARTIFACT_BASE_URL` for internal mirrors) before `agentctl install`.

#### Option B — Core Bootstrap One-Liner
When `FLEET_BOOTSTRAP_*` variables are configured in Coolify (`install.ps1` / `install.sh` automatically fetch both public Root CAs, download & SHA-256-verify `agentctl`, run `install` with `--opamp-credential-source fleet`, and run `enroll --provision-supervisor`):
- **Linux:**
  ```bash
  export AR_IMMS_FLEET_INVITATION_TOKEN="<INVITATION_TOKEN>"
  curl -fsSL "https://<CORE-DOMAIN>/api/v1/fleet/bootstrap/install.sh" | sudo -E bash
  ```
- **Windows (Administrator PowerShell):**
  ```powershell
  $env:AR_IMMS_FLEET_INVITATION_TOKEN = "<INVITATION_TOKEN>"
  irm "https://<CORE-DOMAIN>/api/v1/fleet/bootstrap/install.ps1" | iex
  ```
- `agentctl enroll --provision-supervisor` automatically restarts the installed Agent OS service so `opampsupervisor` connects right away.

### Step 6: Per-Host Secrets, Monitoring Rollout & Cloud Verification
1. **Provision host secrets locally (never in revisions):**
   ```powershell
   '<secret>' | agentctl env set REDIS_PASSWORD
   agentctl env list --json
   ```
   `opampsupervisor` reloads within 5 seconds and publishes key names under `arimms.env_keys`.
2. **Verify agent online:** `GET https://<CORE-DOMAIN>/api/v1/fleet/agents` shows `status: ONLINE` and runtime `os`/`arch`.
3. **Compile & assign config revision:** Use Web DCIM Stack Builder (`GET /templates` → `POST /templates/instantiate-bundle` → `POST /composer/compile`) — e.g. `host-metrics-otlp` on Linux or `windows-host-lhm-otlp` on Windows (`host_metrics` + `windows-exporter` + `libre-hardware-monitor` + `resource_detection`) — then attach via Policy (`POST /policies` selector `{ "role": "cloud-node" }`) or Bulk Deployment (`POST /deployments`, include `"force_override": true` when overriding a `MANUAL` agent).
4. **Verify local delivery & cloud data in Grafana:** Run `agentctl status` (or `agentctl status --watch`) and confirm `Telemetry: ● delivering (... pts sent, 0 failed)` (sourced from loopback `127.0.0.1:13135/metrics`). Then open `http://<OVH-TAILSCALE-IP>:13000` over Tailscale and check Dashboard 01 (`Fleet & Host Infrastructure`) or query **Prometheus**, **Loki**, and **Tempo** filtered by host/instance attributes.
5. **Optional Mode B remote collector upgrade:** Publish `ar-imms-otelcol` to R2 (`ar-imms-infra/scripts/publish-artifact.ps1`), seed `fleet_package_releases`, and call `POST /api/v1/fleet/agents/{agentId}/restart` with `{ "upgrade_binary": true, "target_version": "0.2.1" }`.

---

## 4. Quick Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| `x509: certificate is valid for ... not <host>` | OVH server cert lacks Tailscale SAN | Re-run `reissue-tailscale-server-certs.sh` on OVH and restart Backend stack |
| `agentctl doctor` fails on `:28082` or `:14319` | Target host not on Tailscale or `TAILSCALE_BIND_ADDRESS` unset | Join tailnet on target host; verify Tailscale ACL allows ports `28081`, `28082`, `14319` |
| `AwaitingEnrollment` in `status` | `enroll` failed or interrupted before credential save | Run `agentctl enroll --resume` (or `--re-enroll` with a fresh invitation) |
| Rollout skipped (`MISSING_ENV_VARS`) | Revision references `${env:VAR}` not set on host | Run `agentctl env set <VAR>` on target host and wait ~5s |
| Deployment `COMPLETED` with `SKIPPED` (`OWNED_BY_MANUAL`) | Target agent is owned by `MANUAL` management | Pass `"force_override": true` on `POST /deployments` or bind a Policy |
| `Telemetry: ✕ failing (0 sent, N failed)` in `agentctl status` | Expired/revoked OTLP token or unreachable `:14319` | Run `agentctl enroll --re-enroll` (service refreshes OTLP token automatically within ~5s) or check `otlp-ingress` logs |
