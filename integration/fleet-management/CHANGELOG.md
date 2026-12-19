# Fleet Management & Telemetry Release Changelog

Cross-repository changelog for `telemetry-agent`, `fleet-manager`, `core-backend`, and `ar-imms-infra`.

## [v0.2.3] - 2026-12-20

### `AR-IMMS/telemetry-agent` (PRs [#55](https://github.com/AR-IMMS/telemetry-agent/pull/55)–[#59](https://github.com/AR-IMMS/telemetry-agent/pull/59), Release `v0.2.3`)
- **Single-program interactive Command Center TUI (`agentctl`):** Running bare `agentctl` (or double-clicking `agentctl.exe`) on an interactive TTY opens a unified continuous alt-screen Bubbletea Command Center (`Live Status & Watch`, `Enroll / Re-enroll`, `Install`, `Exporters`, `Doctor`, `Logs`, `Uninstall`) with zero terminal flash between screens and clean version header formatting (`v0.2.3` / `v0.2.3-dev`). All direct CLI subcommands remain 100% intact for automation.
- **Upgraded `agentctl enroll` wizard & auto CA detection:** Interactive wizard prefills Fleet URL, Environment, and Host Tags from `state.db`, adds Space-toggleable `Re-enroll existing Agent` and `Provision & restart Supervisor` checkboxes, and auto-detects `fleet-root.crt` from `state.db` or standard OS cert directories.
- **Automatic OTLP bearer re-provisioning on re-enroll / rotation:** `watchSupervisorCredential` monitors both `CredentialRef` (OpAMP) and `OTLPCredentialRef` (OTLP), and `runManagedSupervisorOnce` + `agentctl enroll` refresh the protected OTLP token file automatically, eliminating silent `401` metric drops without requiring a manual OS service restart.
- **Live Telemetry Collection & Delivery status (`127.0.0.1:13135/metrics`):** Enabled loopback-only Collector self-telemetry (`level: basic`, auto-disabled for ephemeral test ports). `agentctl status` and `doctor` display `Telemetry` (`delivering` / `degraded` / `failing` / `idle`), `Exporters`, `FLEET CONNECTED • DELIVERY FAILING` warning badge, and truthful local diagnostics instead of confusing `unknown` rows.
- **Host hardware metadata reporting:** Collects `OSVersion`, `Vendor`, `SerialNumber`, `IPAddresses`, and `CPUArch` for OpAMP `AgentDescription` (`#55`).

### `AR-IMMS/fleet-manager` (PRs [#28](https://github.com/AR-IMMS/fleet-manager/pull/28), [#29](https://github.com/AR-IMMS/fleet-manager/pull/29))
- **Same-Node revoked Agent re-enrollment on ordinary invitations (`#29`):** Omitting `target_agent_id` in `POST /api/v1/fleet/invitations` now permits a previously revoked `agent_id` on the same `node_id` to re-enroll without `409 Conflict`, while continuing to block active-Agent reuse and cross-Node moves.
- **Agent host hardware sync (`#28`):** Syncs OpAMP-reported host hardware metadata via NATS and gRPC.

### `AR-IMMS/core-backend` (PRs [#103](https://github.com/AR-IMMS/core-backend/pull/103)–[#105](https://github.com/AR-IMMS/core-backend/pull/105))
- **Preserve Fleet Agent binding on Rack `unmap` (`#105`):** Removing an Asset from a Rack (`DELETE /placement`) preserves its active Fleet Agent binding so Nodes can move between Racks without terminal re-enrollment. Revocation remains active on `Retire`, `Purge`, and manual `Unlink`, and `hasActivePlacement` remains required for initial `POST /fleet/invitations`.
- **Asset host hardware projection (`#103`, `#104`):** Persists and exposes agent-discovered host hardware attributes on Assets.

### `AR-IMMS/shared-docs` (PRs [#24](https://github.com/AR-IMMS/shared-docs/pull/24), [#25](https://github.com/AR-IMMS/shared-docs/pull/25))
- **DCIM & Fleet Glossary + contract alignment:** Standardized `Unmap`, `Retire / Archive`, `Purge`, `Revoke / Unlink Agent`, and `Fresh Enroll vs. Re-enroll` in `GLOSSARY.md` and aligned OpenAPI contracts, Web Frontend guides, and Cloud Onboarding runbook.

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
