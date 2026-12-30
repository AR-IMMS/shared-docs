# Unity / Mixed-Reality (Meta Quest 3S) Integration Guide

This guide documents the **implemented** `core-backend` HTTP endpoints for the Unity Meta Quest 3S client: authentication, QR code scanning, 3D room/rack topology rendering, live Fleet Agent status & diagnostics, and real-time incident streams.

All Core REST endpoints are mounted under `/api/v1` and wrap JSON responses in `{ "data": ..., "meta": { "request_id", "trace_id"? }, "pagination"? }` (except SSE `/incidents/stream`).

---

## 1. Authentication (Native Client Flow)

Use the native token endpoints from [`iam-v1.openapi.yaml`](../../contracts/public-api/iam-v1.openapi.yaml):

1. `POST /api/v1/auth/login` with `{ "identifier": "<username_or_email>", "password": "..." }` → returns `access_token`, `refresh_token`, and `must_change_password`.
2. Store `refresh_token` securely on device; keep `access_token` in memory and send `Authorization: Bearer <access_token>`.
3. Call `GET /api/v1/auth/me` to load user identity and `effective_permissions`.
4. On `401`, rotate once via `POST /api/v1/auth/refresh` (`{ "refresh_token": "..." }`) and replace the stored `refresh_token`.

---

## 2. QR Scanning & Asset / Rack Lookup (`asset:read`)

Contract: [`asset-topology-v1.openapi.yaml`](../../contracts/public-api/asset-topology-v1.openapi.yaml)

1. **Resolve scanned QR code:** `GET /api/v1/asset-topology/qr/{value}`
   - `data.target_type`: `"asset" | "rack"`, `data.target_id`, `data.target`.
   - If `target_type === "rack"`: `target` includes `{ id, name, u_capacity, status, location_label, current_location: { room_id, column, row, rotation } | null }`.
   - If `target_type === "asset"`: `target` includes `{ id, name, asset_type, lifecycle_state, current_placement: { rack_id, u_position } | null }`.
     > **Important:** The QR resolve response for an `asset` does **not** include `agent_id` or `manufacturer_serial_number`. Follow up with `GET /api/v1/asset-topology/assets/{asset_id}` (or `GET /api/v1/fleet/agents?node_id={asset_id}`) to get `agent_id` and agent status.
2. **Fetch Asset detail:** `GET /api/v1/asset-topology/assets/{asset_id}`
   - Returns `{ id, name, asset_type, lifecycle_state, agent_id, current_placement: { rack_id, u_position } | null }`.
3. **List/Filter Assets in a Rack:** `GET /api/v1/asset-topology/assets?rack_id={rack_id}&is_placed=true`
   - Useful when scanning a Rack QR to render all servers (`NODE`), `PDU`, and `COOLING` units mounted in each `u_position` (includes `agent_id` and `manufacturer_serial_number`).

---

## 3. 3D Room Layout, Racks & Blast Radius (`asset:read`)

Contracts: [`asset-topology-v1.openapi.yaml`](../../contracts/public-api/asset-topology-v1.openapi.yaml), [`asset-graph-v1.openapi.yaml`](../../contracts/public-api/asset-graph-v1.openapi.yaml)

1. **Browse hierarchy:**
   - `GET /api/v1/asset-topology/data-centers/default`
   - `GET /api/v1/asset-topology/data-centers/{data_center_id}/sites`
   - `GET /api/v1/asset-topology/sites/{site_id}/rooms?status=ACTIVE`
2. **Fetch 3D Room Grid Map:** `GET /api/v1/asset-topology/rooms/{room_id}/map`
   - Returns `width_mm`, `depth_mm`, `grid_snap_mm`, `grid: { columns, rows, origin: "lower-left" }`, `walkway_cells: [{ column, row }]`, and `racks: [{ rack_id, name, column, row, rotation, u_capacity, location_label }]`.
   - Use `grid.origin` (`"lower-left"`) and `grid_snap_mm` to map `(column, row)` and `rotation` to Unity world coordinates.
3. **Asset Dependency Graph & Blast Radius (AR overlay):**
   - `GET /api/v1/asset-graph?site_id={site_id}` → nodes & dependency edges (`nodes[]`, `edges[]`).
   - `GET /api/v1/asset-graph/assets/{asset_ref}/blast-radius?depth=2` (`depth` 1..6) → `{ root_asset_ref, impacted: [{ asset_ref, kind, name, distance, path_edge_kinds }] }`.

---

## 4. Agent Live Status, Diagnostics & Snapshots (`fleet:read` / `fleet:ops:execute`)

Contract: [`fleet-management-v1.openapi.yaml`](../../contracts/public-api/fleet-management-v1.openapi.yaml)

Given a `node_id` (an Asset with `asset_type: "NODE"` and non-null `agent_id`):

1. **Find Agent by `node_id`:** `GET /api/v1/fleet/agents?node_id={node_id}` (or `GET /api/v1/fleet/agents/{agentId}`)
   - Returns `agent_id`, `trust_status` (`ACTIVE | REVOKED | UNKNOWN`), `node`, `asset_association`.
2. **Live Connectivity & Host Metadata:** `GET /api/v1/fleet/agents/{agentId}/runtime`
   - Returns `{ agent_id, live, os?, env?, service_name?, service_version?, host_tags, advertised_capabilities, available_components }`.
3. **Component Health & Redacted Error Logs:** `GET /api/v1/fleet/agents/{agentId}/diagnostics`
   - Query: `max_log_lines?` (1..1000), `timeout_ms?` (100..30000).
   - Returns `{ overall_healthy, start_time_unix_nano, components_health: [{ component_id, kind, pipeline, status, healthy, last_error? }], error_logs, truncated, redacted, captured_at }`.
4. **On-Demand Live Telemetry Snapshot (`fleet:ops:execute`):** `POST /api/v1/fleet/agents/{agentId}/snapshots`
   - Body: `{ "pipeline": "metrics" | "traces" | "logs", "max_items": 20, "timeout_ms": 5000 }`.
   - Returns `{ snapshot_id, signal, items, truncated, captured_at }` directly from the live collector over OpAMP.

---

## 5. Alerts & Real-Time Incidents (`monitoring:read` / `incident:read`)

Contract: [`monitoring-incident-v1.openapi.yaml`](../../contracts/public-api/monitoring-incident-v1.openapi.yaml)

- `GET /api/v1/monitoring/alerts?asset_ref={asset_ref}&status=firing`
- `GET /api/v1/incidents?asset_ref={asset_ref}` / `GET /api/v1/incidents/{incident_id}`
- `GET /api/v1/incidents/stream` (SSE stream, supports `Last-Event-ID`, emits `heartbeat` every 25s).

---

## 6. Note on Historical Time-Series Telemetry (`node_id` / `agent_id`)

- `otlp-ingress` validates the Agent's OTLP credential and injects server-verified `node_id` and `agent_id` resource attributes onto all metrics, logs, and traces before forwarding through `otel-gateway` to **Prometheus** and **Grafana**.
- **`core-backend` does not currently expose a Prometheus/PromQL proxy endpoint.** For live point-in-time inspection inside Unity, use `GET /api/v1/fleet/agents/{agentId}/runtime`, `GET .../diagnostics`, and `POST .../snapshots`. For historical time-series charts filtered by `node_id` or `agent_id`, query Prometheus/Grafana directly (if exposed on the trusted network) or wait for a dedicated Core proxy endpoint if added later.

---

## 7. 2026-12-28 Standardized Field Companion Baseline

Unity AR and Mobile QR clients are standardized as **Field Companions** (read-heavy context presentation + authorized maintenance actions via Core APIs). They do **not** own independent domain state, asset lifecycle rules, or outcome decisions.

To remove extra round-trips and mock data, the following **3 backend endpoints** are standardized for implementation in Phases 1 & 3:

1. **Enriched QR Resolve (`GET /api/v1/asset-topology/qr/{value}`):** Extend `asset` responses with `agent_id`, `manufacturer_serial_number`, `active_incident_count`, `firing_alert_count`, and runtime `detected_stacks`.
2. **Read-Only PromQL Proxy (`GET /api/v1/monitoring/telemetry/query_range`):** Scoped by `asset_ref` / `node_id` for quick mobile/AR sparklines without exposing Prometheus directly.
3. **Unified SSE Stream (`GET /api/v1/events/stream`):** Shared NATS-backed realtime stream (Phase 1) replacing incident-only in-memory fan-out.
