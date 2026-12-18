# Fleet Management & Telemetry Release Changelog

Cross-repository changelog for `telemetry-agent`, `fleet-manager`, `core-backend`, and `ar-imms-infra`.

## [v0.2.2] - 2026-12-18

### `AR-IMMS/telemetry-agent` (PR [#54](https://github.com/AR-IMMS/telemetry-agent/pull/54), Release `v0.2.2`)
- **Fixed `OTEL_GATEWAY_ENDPOINT` scheme handling (`normalizeOTELGatewayEndpoint`):** Stripped leading `http://` / `https://` prefixes when exporting `collector.env`, preventing `https://https://...` export failures when `--gateway-endpoint` is passed as an HTTPS URL.
- **Auto-restart OS service on `agentctl enroll --provision-supervisor`:** Automatically restarts `ar-imms-telemetry-agent` on Windows SCM and Linux systemd so `opampsupervisor` connects to Fleet immediately without manual `Restart-Service` / `systemctl restart`.
- **Safe `agentctl uninstall` / `--purge` when OS service is stopped:** Skips waiting when zero dependencies remain and falls back to direct local dependency teardown + `CompleteTeardown` when the service is stopped.
- **Libre Hardware Monitor scheduled task self-heal:** Recovers an Agent-owned, enabled Scheduled Task in a stopped/unhealthy state via managed update instead of blocking `agentctl dependency install libre-hardware-monitor`.
- **Structured `otlp-ingress` error logging (`slog`):** Logs verification failures (`503`/`401`/`403`), malformed payloads (`400`), and upstream gateway failures (`503`) without exposing bearer tokens or raw bodies.

### `AR-IMMS/fleet-manager` (PR [#27](https://github.com/AR-IMMS/fleet-manager/pull/27))
- **Aligned catalog & validator component names with `ar-imms-otelcol v0.2.0` (`v0.165.0`):** Updated `filelog` → `file_log`, `windowseventlog` → `windows_event_log`, and `resourcedetection` → `resource_detection` across `catalog.v0.2.0.json`, `templates.v0.2.0.json`, `PathGuard` (retaining backwards compatibility for `filelog`), and `OtelcolValidator`.
- **Dashboard-ready starter templates:** Added `resource_detection` (`detectors: [system, env]`) to `host-metrics-otlp` and `prometheus-scrape-otlp`, and added `windows-host-lhm-otlp` combining `host_metrics`, `windows-exporter` (`:9182`), `libre-hardware-monitor` (`:9190`), and `resource_detection`.

### `AR-IMMS/core-backend` (PR [#102](https://github.com/AR-IMMS/core-backend/pull/102))
- **Improved one-liner bootstrap scripts (`install.ps1` / `install.sh`):** Replaced `exit $LASTEXITCODE` with `throw` in `install.ps1` so interactive PowerShell `irm ... | iex` windows stay open on failure; added `--opamp-credential-source fleet` to `agentctl install`; bumped default `FLEET_BOOTSTRAP_AGENT_VERSION` to `v0.2.2`.

### `AR-IMMS/ar-imms-infra`
- Updated `OTLP_INGRESS_GATEWAY_ORIGIN=http://otel-gateway:4318` (Coolify predefined network), promoted `otlp-ingress` / `fleet-manager` / `core-backend` images, and bumped `FLEET_BOOTSTRAP_AGENT_VERSION` to `v0.2.2`.

## [v0.2.1] - 2026-12-12
- Initial `v0.2.1` `agentctl` release, non-root `otlp-ingress` image with `node_id` attribution, Mode B remote `ar-imms-otelcol` binary upgrades, and TUI install/enroll wizards.
