# 04 — Hướng dẫn tích hợp Web Frontend: Monitoring, Alert Rules & Incidents

Tài liệu này mô tả đầy đủ các HTTP & SSE API của module **Monitoring**, **Alert Rules**, và **Incidents** trong `core-backend` để đội Web Frontend tích hợp trực tiếp.

- **OpenAPI Contract:** [`monitoring-incident-v1.openapi.yaml`](../../contracts/public-api/monitoring-incident-v1.openapi.yaml)
- **Tài liệu nền tảng:** Đọc [`00-START-HERE.md`](00-START-HERE.md) về quy chuẩn `{ data, meta, pagination }`, RFC 9457 `application/problem+json` và `@RawResponse()` SSE.
- **Sổ tay vận hành DC Ops liên quan:** [`01-triage-incidents-and-ai-sre.md`](../operator-handbook/01-triage-incidents-and-ai-sre.md), [`02-manage-alert-rules.md`](../operator-handbook/02-manage-alert-rules.md).

> **Phạm vi triển khai hiện tại:**
> - `/api/v1/monitoring/alerts*`, `/api/v1/monitoring/alert-rules*`, và `/api/v1/incidents*` (bao gồm `/stream`, `/bulk-dismiss`, `/investigate`, `/feedback`, `/drafts`, `/ticket-draft`) đã triển khai đầy đủ trong `core-backend`.
> - Các API Maintenance Activity (`/api/v1/maintenance-activities*`) nằm trong contract riêng [`maintenance-v1.openapi.yaml`](../../contracts/public-api/maintenance-v1.openapi.yaml) (`src/modules/maintenance/presentation/maintenance.controller.ts`).

---

## 1. Monitoring Alerts (`GET /api/v1/monitoring/alerts`)

- **Quyền yêu cầu:** `monitoring:read`
- **Lưu ý:** `POST /api/v1/monitoring/alerts/grafana` dùng `GrafanaWebhookGuard` (chỉ dành cho Grafana webhook, Frontend không gọi).

### Query Parameters & Keyset Pagination

| Query Param | Kiểu / Enum | Mặc định | Ghi chú |
|---|---|---|---|
| `cursor` | `string` (max 512) | — | Opaque base64url cursor từ `pagination.next_cursor`. Phải khớp `sort` đã dùng ở trang trước, nếu lệch sort server trả `400`. |
| `page_size` | `integer` (`1..100`) | `20` | — |
| `incident_id` | `string` (max 128) | — | Lọc các alert thuộc 1 incident |
| `status` | `firing \| resolved` | — | — |
| `link_status` | `LINKED \| UNRESOLVED` | — | Trạng thái map tới Asset Graph |
| `signal_class` | `metric \| log \| trace \| availability \| anomaly` | — | — |
| `asset_ref` | `string` (max 256) | — | Ví dụ `asset:srv-01` |
| `suppression_state` | `NONE \| ASSET_MAINTENANCE \| SCHEDULED_WINDOW` | — | Trạng thái triệt tiêu nhiễu |
| `site_id`, `room_id`, `rack_id` | `string` (max 128) | — | Lọc theo vị trí vật lý |
| `from`, `to` | ISO-8601 `date-time` có offset | — | `from <= to`, nếu sai trả `400` |
| `search` | `string` (`1..128`) | — | Tìm kiếm text |
| `sort` | `alert_id_asc \| last_seen_at_desc \| starts_at_desc \| severity_desc` | `alert_id_asc` | Khi đổi `sort`, Frontend phải reset `cursor = undefined`. |

### Ví dụ Response `200 OK`

```json
{
  "data": [
    {
      "alert_id": "alt-01J9XYZ",
      "fingerprint": "a3f9c012e8",
      "rule_uid": "rule-cpu-high",
      "signal_class": "metric",
      "asset_ref": "asset:srv-db-01",
      "link_status": "LINKED",
      "incident_id": "inc-01J9ABC",
      "suppression_state": "NONE",
      "suppressed_by_window_id": null,
      "site_id": "site-hcm-01",
      "room_id": "room-a",
      "rack_id": "rack-r01",
      "severity": "HIGH",
      "status": "firing",
      "starts_at": "2026-12-28T10:15:00.000Z",
      "ends_at": null,
      "last_seen_at": "2026-12-28T10:20:00.000Z",
      "occurrence_count": 3,
      "labels": {
        "alertname": "HighCPUUsage",
        "severity": "high",
        "host_name": "srv-db-01"
      }
    }
  ],
  "meta": { "request_id": "req_01JEXAMPLE" },
  "pagination": {
    "type": "cursor",
    "next_cursor": null
  }
}
```

---

## 2. Monitoring Alert Rules (`/api/v1/monitoring/alert-rules*`)

Quản lý live các Grafana Unified Alerting rules qua Core Backend (5 endpoints trong `MonitoringAlertRulesController`). Mọi response đều gắn `ApiSchemaVersion('1.0')`.

### 2.1 Danh sách 5 Endpoints

| Method & Path | Permission | Mô tả & Query / Body | Status Codes |
|---|---|---|---|
| `GET /api/v1/monitoring/alert-rules` | `monitoring:read` | Query: `cursor` (max 128), `page_size` (`1..100`, mặc định `50`), `state` (`ACTIVE \| PAUSED`), `severity` (`critical \| high \| medium \| low \| info`), `search` (max 128). Trả mảng `AlertRuleSummaryV1` + cursor pagination. | `200`, `400`, `401`, `403`, `502` |
| `GET /api/v1/monitoring/alert-rules/{rule_uid}` | `monitoring:read` | Path: `rule_uid` (`1..64`). Trả `AlertRuleDetailV1`. | `200`, `401`, `403`, `404`, `502` |
| `PATCH /api/v1/monitoring/alert-rules/{rule_uid}` | `monitoring:manage` | Body (`UpdateAlertRuleRequestV1`): tối thiểu 1 field trong `title`, `summary`, `for_duration`, `severity`, `state`, `threshold`. Trả `AlertRuleDetailV1`. | `200`, `400`, `401`, `403`, `404`, **`422`**, `502` |
| `POST /api/v1/monitoring/alert-rules/{rule_uid}/pause` | `monitoring:manage` | Không cần body. Chuyển `state -> PAUSED`. Trả `AlertRuleDetailV1`. | `200`, `401`, `403`, `404`, `502` |
| `POST /api/v1/monitoring/alert-rules/{rule_uid}/resume` | `monitoring:manage` | Không cần body. Chuyển `state -> ACTIVE`. Trả `AlertRuleDetailV1`. | `200`, `401`, `403`, `404`, `502` |

### 2.2 JSON Schema & Ví dụ thực tế

#### `GET /api/v1/monitoring/alert-rules/{rule_uid}` — Response `200 OK` (`AlertRuleDetailV1`)
```json
{
  "data": {
    "rule_uid": "rule-cpu-high",
    "title": "Server CPU Utilization High",
    "folder_uid": "dc-infra",
    "rule_group": "compute-metrics",
    "state": "ACTIVE",
    "severity": "high",
    "signal_class": "metric",
    "for_duration": "5m",
    "summary": "CPU usage stayed above threshold for 5 minutes",
    "editability": "FULL_SIMPLE",
    "threshold": {
      "operator": "gte",
      "value": 85
    },
    "grafana_url": "https://grafana.internal/alerting/grafana/rule-cpu-high/edit",
    "updated_at_utc": "2026-12-28T08:30:00.000Z",
    "no_data_state": "NoData",
    "exec_err_state": "Error",
    "query_summary": "100 - (avg by(instance) (rate(node_cpu_seconds_total{mode=\"idle\"}[5m])) * 100)"
  },
  "meta": {
    "request_id": "req_01JEXAMPLE",
    "schema_version": "1.0"
  }
}
```
*(Ghi chú: `List` item `AlertRuleSummaryV1` gồm các trường từ `rule_uid` đến `updated_at_utc`, không có `no_data_state`, `exec_err_state`, `query_summary`.)*

#### `PATCH /api/v1/monitoring/alert-rules/{rule_uid}` — Request Body (`UpdateAlertRuleRequestV1`)
```json
{
  "title": "Server CPU Utilization High",
  "summary": "CPU usage stayed above 90% for 10 minutes",
  "for_duration": "10m",
  "severity": "critical",
  "state": "ACTIVE",
  "threshold": {
    "operator": "gte",
    "value": 90
  }
}
```
- `for_duration` bắt buộc khớp regex `/^[0-9]+(s|m|h|d)$/`.
- `threshold.operator`: `gt` | `lt` | `gte` | `lte`; `threshold.value`: finite number.
- `summary` nhận `string` (max 1000) hoặc `null` để xóa annotation `summary`.

### 2.3 Quy tắc UI cho `editability: METADATA_ONLY` & Xử lý lỗi `422` / `502`

1. **Khi `rule.editability === "METADATA_ONLY"`:**
   - Field `threshold` sẽ là `null`.
   - Frontend nên **khóa (disable) form nhập `threshold`**, chỉ cho phép sửa `title`, `summary`, `for_duration`, `severity`, `state`, đồng thời hiển thị nút **"Edit threshold in Grafana"** trỏ ra `rule.grafana_url` (`target="_blank" rel="noopener noreferrer"`).
   - **Không gửi** trường `threshold` trong body `PATCH` nếu `editability === "METADATA_ONLY"`.
2. **Xử lý khi server trả về `422 Unprocessable Entity`:**
   ```json
   {
     "type": "https://ar-imms.local/problems/alert-rule-threshold-not-editable",
     "title": "Alert Rule Threshold Not Editable",
     "status": 422,
     "detail": "Alert rule \"rule-complex-01\" uses a complex query or condition; edit its threshold directly in Grafana",
     "grafana_url": "https://grafana.internal/alerting/grafana/rule-complex-01/edit"
   }
   ```
   - Đọc `error.grafana_url` và render CTA mở tab Grafana cho người dùng (không retry tự động).
3. **Xử lý `502 Bad Gateway`:** Grafana upstream tạm thời không khả dụng (`https://ar-imms.local/problems/grafana-upstream-unavailable`). Hiển thị trạng thái fallback và nút "Retry".
4. **Phân quyền UI:** Kiểm tra `effective_permissions.includes('monitoring:manage')` trước khi bật nút Pause / Resume / Edit, nhưng luôn handle `403`.

---

## 3. Incidents, Filters, Keyset Pagination & Real-Time SSE

### 3.1 Danh sách Incidents (`GET /api/v1/incidents`, `incident:read`)

#### Query Parameters (bao gồm BE 1.x filters & keyset pagination)

| Query Param | Kiểu / Enum | Mặc định | Ghi chú |
|---|---|---|---|
| `cursor` | `string` (max 512) | — | Opaque base64url cursor (`pagination.next_cursor`). Phải khớp `sort`, nếu không khớp server trả `400`. |
| `page_size` | `integer` (`1..100`) | `20` | — |
| `status` | `CANDIDATE \| DISMISSED \| OPEN \| INVESTIGATING \| REMEDIATING \| VERIFYING \| RESOLVED \| CLOSED` | — | — |
| `severity` | `CRITICAL \| HIGH \| MEDIUM \| LOW` | — | — |
| `site_id`, `room_id`, `rack_id` | `string` (max 128) | — | Lọc theo hierarchy topology |
| `asset_ref` | `string` (max 256) | — | — |
| `from`, `to` | ISO-8601 `date-time` có offset | — | `from <= to` |
| `search` | `string` (`1..128`) | — | Tìm kiếm text |
| `sort` | `incident_id_asc \| opened_at_desc \| opened_at_asc \| updated_at_desc \| severity_desc` | `incident_id_asc` | **Bắt buộc reset `cursor`** mỗi khi thay đổi `sort` hoặc bộ lọc. |

- **Item fields (`IncidentSummary`):** `incident_id`, `title`, `status`, `severity`, `derived_severity`, `site_id`, `room_id`, `rack_id`, `root_asset_ref`, `asset_refs[]`, `alert_count`, `recovery_observed`, `ticket_id`, `opened_at`, `updated_at`.

### 3.2 Chi tiết Incident (`GET /api/v1/incidents/{incident_id}`, `incident:read`)

Bổ sung so với Summary:
- `severity_overridden` (`boolean`), `dismiss_reason`, `resolution_summary`, `closure_note`, `last_alert_at`
- `alerts[]`: Mảng `NormalizedAlert` gắn với incident
- `blast_radius_asset_refs[]`: Các node chịu ảnh hưởng từ Asset Graph
- `investigations[]`: Mảng `InvestigationReport` (gồm `status: ok | degraded | abstain`, `timeline[]`, `rag_abstained`, `abstain_reason`, `citations[]`, `summary`, `worklog_draft`, `hypotheses[]`, `missing_data[]`, `checklist_draft[]`, `cost`)
- `investigation_runs[]`: Mảng `{ investigation_id, status: REQUESTED | RUNNING | COMPLETED | FAILED | TIMED_OUT, requested_at, completed_at, failure_code }`
- `maintenance_activity_ids[]`

### 3.3 Real-Time SSE Stream (`GET /api/v1/incidents/stream`, `incident:read`, `@RawResponse()`)

- Dùng `fetch` streaming hoặc SSE client hỗ trợ header `Authorization: Bearer <token>` (tránh truyền JWT qua query URL).
- Hỗ trợ header **`Last-Event-ID`**: khi reconnect, backend phát lại tối đa **200** events có `seq > Last-Event-ID`, sau đó nối sang live stream.
- **Các event type cần lắng nghe:**
  - `incident.candidate_created`
  - `incident.status_changed` (`{ event_id, incident_id, occurred_at, previous_status, status }`)
  - `incident.investigation_requested` (`{ ..., investigation_id, retry? }`)
  - `incident.investigation_started` (`{ ..., investigation_id }`)
  - `incident.investigation_ready` (`{ ..., investigation_id, model, top_root_asset_ref }`)
  - `incident.investigation_failed` (`{ ..., investigation_id, failure_code }`)
  - `incident.recovery_observed`
  - `heartbeat` (mỗi **25 giây**, `{ timestamp }`, không có `id`)

---

## 4. Incident Actions, Bulk Dismiss, AI SRE & Ticket Drafts

Mọi mutation dưới đây yêu cầu quyền **`incident:manage`** (trừ `GET /drafts` chỉ cần `incident:read`).

### 4.1 Bảng tổng hợp Endpoints

| Action | Method & Endpoint | Status | Idempotency-Key | Request Body |
|---|---|---|---|---|
| Confirm candidate | `POST /api/v1/incidents/{incident_id}/confirm` | `200` | Optional | `{ "reason"?: string }` (max 1000) |
| Dismiss candidate | `POST /api/v1/incidents/{incident_id}/dismiss` | `200` | Optional | `{ "reason": string }` (1..1000) |
| **Bulk dismiss (BE 1.x)** | `POST /api/v1/incidents/bulk-dismiss` | `200` | Optional | `{ "incident_ids": string[], "reason": string }` (`1..100` IDs) |
| Override severity | `PATCH /api/v1/incidents/{incident_id}/severity` | `200` | — | `{ "severity": IncidentSeverity, "reason": string }` |
| **Retry AI investigation** | `POST /api/v1/incidents/{incident_id}/investigate` | `202` | Optional | Không body |
| **Submit AI feedback** | `POST /api/v1/incidents/{incident_id}/feedback` | `201` | Optional | `SubmitIncidentFeedbackRequest` |
| **List Ticket Drafts** | `GET /api/v1/incidents/{incident_id}/drafts` | `200` | — | — (`incident:read`) |
| **Create Ticket Draft** | `POST /api/v1/incidents/{incident_id}/ticket-draft` | `201` | Optional | `{ "title": string, "description": string, "asset_ids"?: string[] }` |
| Resolve incident | `POST /api/v1/incidents/{incident_id}/resolve` | `200` | Optional | `{ "resolution_summary": string }` (1..2000) |
| Close incident | `POST /api/v1/incidents/{incident_id}/close` | `200` | Optional | `{ "closure_note"?: string }` (max 2000) |

> `POST /api/v1/incidents/{incident_id}/investigations` là endpoint nội bộ cho `sre-agent` (`SreAgentTokenGuard`), Frontend **không gọi**.

### 4.2 Chi tiết các API mới (BE 1.1 – 1.4)

#### A. Bulk Dismiss Candidates (`POST /api/v1/incidents/bulk-dismiss`)
Cho phép người dùng chọn nhiều dòng ở trạng thái `CANDIDATE` trên bảng và dismiss trong 1 lần gọi. Server trả `200 OK` kèm báo cáo **partial-success**:

- **Request:**
```json
{
  "incident_ids": ["inc-01", "inc-02", "inc-99"],
  "reason": "Scheduled fiber maintenance caused expected link flap"
}
```
- **Response `200 OK`:**
```json
{
  "data": {
    "dismissed_incident_ids": ["inc-01"],
    "dismissed_count": 1,
    "skipped_count": 2,
    "skipped": [
      {
        "incident_id": "inc-02",
        "code": "STATE_CONFLICT",
        "message": "Cannot transition Incident from OPEN to DISMISSED"
      },
      {
        "incident_id": "inc-99",
        "code": "NOT_FOUND",
        "message": "Incident \"inc-99\" was not found"
      }
    ]
  },
  "meta": { "request_id": "req_01JEXAMPLE" }
}
```
- **UI pattern:** Hiển thị toast tóm tắt `dismissed_count` thành công; nếu `skipped_count > 0`, hiển thị danh sách `skipped[]` theo mã `NOT_FOUND` / `STATE_CONFLICT` và refresh list.

#### B. Retry AI Investigation (`POST /api/v1/incidents/{incident_id}/investigate`)
- Chỉ hợp lệ khi `status` là `OPEN`, `INVESTIGATING`, hoặc `REMEDIATING` (ngoài các trạng thái này trả `409 Conflict`).
- Trả về **`202 Accepted`** với `IncidentDetail` cập nhật `investigation_runs[]` có run mới ở trạng thái `REQUESTED`. UI chờ SSE `incident.investigation_started` -> `incident.investigation_ready` (hoặc `incident.investigation_failed`).

#### C. Submit Investigation Feedback (`POST /api/v1/incidents/{incident_id}/feedback`)
- **Request:**
```json
{
  "investigation_id": "inv-01J9XYZ",
  "label": "accurate",
  "confirmed_root_cause": "Faulty optical transceiver on tor-r01 Eth1/48",
  "effective_steps": ["Check RX optical level", "Swap SFP+ transceiver"],
  "verified_by_engineer": true,
  "notes": "Verified during on-site swap"
}
```
  - `label`: `accurate` | `false_positive` | `wrong_rca` | `unhelpful_checklist` (bắt buộc).
  - `verified_by_engineer`: `boolean` (mặc định `false`). Khi `true`, sự kiện được đưa vào Qdrant `incident_cases`.
- **Response `201 Created`:**
```json
{
  "data": {
    "incident_id": "inc-01J9ABC",
    "investigation_id": "inv-01J9XYZ",
    "label": "accurate",
    "verified_by_engineer": true,
    "submitted_at": "2026-12-28T11:10:00.000Z",
    "event_id": "evt-01J9FDBK"
  },
  "meta": { "request_id": "req_01JEXAMPLE" }
}
```

#### D. Ticket Drafts (`GET /drafts` & `POST /ticket-draft`)
- **`POST /api/v1/incidents/{incident_id}/ticket-draft`** (`201 Created`): Chỉ hợp lệ khi Incident đang ở `OPEN`, `INVESTIGATING`, hoặc `REMEDIATING` (ngược lại trả `409`).
  ```json
  {
    "title": "[R01] Swap degraded SFP+ on tor-r01",
    "description": "Optical RX dropped to -19 dBm. Checklist attached.",
    "asset_ids": ["srv-01", "tor-r01"]
  }
  ```
- **`GET /api/v1/incidents/{incident_id}/drafts`** (`200 OK`, `incident:read`): Trả mảng `IncidentTicketDraft[]` sắp xếp **mới nhất trước**:
  ```json
  {
    "data": [
      {
        "draft_id": "draft-01J9DRF",
        "revision": "1",
        "incident_id": "inc-01J9ABC",
        "title": "[R01] Swap degraded SFP+ on tor-r01",
        "description": "Optical RX dropped to -19 dBm. Checklist attached.",
        "asset_ids": ["srv-01", "tor-r01"],
        "created_at": "2026-12-28T11:15:00.000Z"
      }
    ],
    "meta": { "request_id": "req_01JEXAMPLE" }
  }
  ```
  - `draft_id` và `revision` được truyền sang Flow 04 khi promote Draft thành Ticket chính thức.
