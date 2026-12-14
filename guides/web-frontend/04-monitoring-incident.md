# 04 — Monitoring & Incidents Guide

This guide summarizes the implemented Monitoring and Incident HTTP APIs in `core-backend` for Web Frontend developers.

- **OpenAPI Contract:** [`monitoring-incident-v1.openapi.yaml`](../../contracts/public-api/monitoring-incident-v1.openapi.yaml)
- **Prerequisites:** Read [`00-START-HERE.md`](00-START-HERE.md) for envelope, error, and SSE raw-response rules.

> **Implementation Scope Note:** `/api/v1/monitoring/alerts*` and `/api/v1/incidents*` (including `/api/v1/incidents/stream`) are implemented in `core-backend`. The `/api/v1/maintenance-activities*` endpoints described in `monitoring-incident-v1.openapi.yaml` are **not yet implemented** in `core-backend` controllers.

---

## 1. Monitoring Alerts (`monitoring:read`)

- **`GET /api/v1/monitoring/alerts`**: Paginated list of normalized Grafana alerts.
  - **Query parameters:** `cursor`, `page_size` (1..100, default 20), `incident_id`, `status` (`firing | resolved`), `link_status` (`LINKED | UNRESOLVED`), `signal_class` (`metric | log | trace | availability | anomaly`), `asset_ref`.
  - **Item fields:** `alert_id`, `fingerprint`, `rule_uid`, `signal_class`, `asset_ref`, `link_status`, `incident_id`, `severity`, `status`, `starts_at`, `ends_at`, `last_seen_at`, `occurrence_count`, `labels`.
- **`POST /api/v1/monitoring/alerts/grafana`**: Internal/webhook ingress (`GrafanaWebhookGuard`, not called by Frontend).

---

## 2. Incidents & Real-Time Stream (`incident:read` / `incident:manage`)

### Read & Live Stream

- **`GET /api/v1/incidents`** (`incident:read`): Paginated list of incident episodes.
  - **Query parameters:** `cursor`, `page_size` (1..100, default 20), `status` (`CANDIDATE | DISMISSED | OPEN | INVESTIGATING | REMEDIATING | VERIFYING | RESOLVED | CLOSED`), `severity` (`CRITICAL | HIGH | MEDIUM | LOW`), `site_id`, `asset_ref`.
  - **Item fields:** `incident_id`, `title`, `status`, `severity`, `derived_severity`, `site_id`, `room_id`, `root_asset_ref`, `asset_refs`, `alert_count`, `recovery_observed`, `ticket_id`, `opened_at`, `updated_at`.
- **`GET /api/v1/incidents/{incident_id}`** (`incident:read`): Full incident detail including `alerts[]`, `blast_radius_asset_refs`, `investigations`, `investigation_runs[]` (`{ investigation_id, status, requested_at, completed_at, failure_code }`), and `maintenance_activity_ids`.
- **`GET /api/v1/incidents/stream`** (`incident:read`, `@RawResponse()` SSE):
  - Subscribe using `EventSource` or streaming `fetch` with `Authorization: Bearer <token>`.
  - Supports `Last-Event-ID` header for resume.
  - Emits frames `id: <seq>`, `event: <type>`, `data: { event_id, incident_id, occurred_at, ...payload }`, plus `heartbeat` every 25 seconds.

### Incident Lifecycle Actions (`incident:manage`)

| Action | Endpoint | Request Body | Notes |
|---|---|---|---|
| Confirm candidate | `POST /api/v1/incidents/{incident_id}/confirm` | `{ "reason"?: string }` | Optional `Idempotency-Key` |
| Dismiss candidate | `POST /api/v1/incidents/{incident_id}/dismiss` | `{ "reason": string }` | Optional `Idempotency-Key` |
| Override severity | `PATCH /api/v1/incidents/{incident_id}/severity` | `{ "severity": "CRITICAL \| HIGH \| MEDIUM \| LOW", "reason": string }` | — |
| Create ticket draft | `POST /api/v1/incidents/{incident_id}/ticket-draft` | `{ "title": string, "description": string, "asset_ids"?: string[] }` | `201 Created`, optional `Idempotency-Key` |
| Resolve incident | `POST /api/v1/incidents/{incident_id}/resolve` | `{ "resolution_summary": string }` | Optional `Idempotency-Key` |
| Close incident | `POST /api/v1/incidents/{incident_id}/close` | `{ "closure_note"?: string }` | Optional `Idempotency-Key` |

> `POST /api/v1/incidents/{incident_id}/investigations` is an internal AI SRE endpoint protected by `SreAgentTokenGuard` (not called by Frontend).
