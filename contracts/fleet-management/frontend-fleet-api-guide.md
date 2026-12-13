# Hướng dẫn tích hợp Fleet Configuration, Rollout & Operations API cho Frontend

**Contract liên quan:** [fleet-configuration-v1.openapi.yaml](../openapi/fleet-configuration-v1.openapi.yaml)  
**Target:** `core-backend` REST API (`/api/v1/fleet/*`)

---

## 1. Quy ước chung

- **Authentication:** Mọi request đều yêu cầu header `Authorization: Bearer <JWT>`.
- **Idempotency-Key:** Bắt buộc gửi header `Idempotency-Key: <UUIDv4/ULID>` cho các lệnh mutating:
  - `PUT /api/v1/fleet/agents/:agentId/assignment`
  - `POST /api/v1/fleet/agents/:agentId/assignment/rollback`
  - `POST /api/v1/fleet/deployments`
  - `POST /api/v1/fleet/deployments/:deploymentId/targets/:agentId/rollback`
  - `POST /api/v1/fleet/agents/:agentId/restart`
  - `POST /api/v1/fleet/invitations`
- **Pagination:** Dùng cursor-based `?cursor=<opaque>&limit=20` (tối đa `100`).
- **Error Format (RFC 7807 `application/problem+json`):**
  - `409 Conflict`: Bảo vệ an toàn (`SECRET_LITERAL_REJECTED`, `CONFLICT`, `OWNED_BY_MANUAL`, `RESTART_COOLDOWN`, `FALLBACK_RAW_YAML`).
  - `501 Not Implemented`: Tính năng chưa mở phạm vi, kèm `branchTag`.

---

## 2. Luồng chuẩn cho UI (Composer → Rollout → Verification)

### Bước 1 — Lấy danh sách Component & Starter Templates
- Gọi `GET /api/v1/fleet/catalog/components` để lấy danh sách `receivers`, `processors`, `exporters` kèm `json_schema`, `supported_signals` (`metrics` / `logs` / `traces`), `supervisor_managed`, và `default_config` (optional) để dựng form cấu hình.
- *(Tuỳ chọn)* Gọi `GET /api/v1/fleet/templates` và `POST /api/v1/fleet/templates/:templateId/instantiate` để tạo draft cấu hình nhanh theo cơ chế Copy-on-Create.
- **Lưu ý tên component chuẩn OTel v0.160.0:** Dùng `host_metrics`, `otlp_http`, `otlp_grpc`, `batch`, v.v. theo đúng `type` trả về từ Catalog.

### Bước 2 — Biên dịch & Validate cấu hình từ Composer (`dry_run` → Lưu Revision)
Gọi `POST /api/v1/fleet/composer/compile`:
- **Preview / Validate trước khi lưu (`dry_run: true`):** Trả `200 OK` gồm `valid`, `raw_yaml`, `required_components[]` (không lưu DB).
- **Lưu thành Revision bất biến (`dry_run: false`):** Trả `201 Created` gồm `revision_id` và `sha256`.

**Ví dụ payload chuẩn (đã kiểm chứng E2E):**
```json
{
  "dry_run": false,
  "description": "Host metrics -> Batch -> OTLP HTTP",
  "composer_json": {
    "schema_version": "v1",
    "receivers": [
      {
        "type": "host_metrics",
        "config": {
          "collection_interval": "1s",
          "scrapers": { "cpu": {}, "memory": {} }
        }
      }
    ],
    "processors": [
      {
        "type": "batch",
        "config": { "timeout": "500ms" }
      }
    ],
    "exporters": [
      {
        "type": "otlp_http",
        "config": {
          "endpoint": "${env:OTEL_GATEWAY_ENDPOINT}"
        }
      }
    ],
    "pipelines": [
      {
        "signal": "metrics",
        "receivers": ["host_metrics"],
        "processors": ["batch"],
        "exporters": ["otlp_http"]
      }
    ]
  }
}
```

> **Quan trọng (SecretGuard):** Mọi secret/endpoint nhạy cảm **không được hardcode literal**; phải dùng cú pháp `${env:VAR_NAME}` (ví dụ `${env:OTEL_GATEWAY_ENDPOINT}`), nếu không API sẽ trả `409 SECRET_LITERAL_REJECTED`.

### Bước 3 — Kiểm tra Runtime & Compatibility trước khi đẩy
- Gọi `GET /api/v1/fleet/agents/:agentId/runtime` để xem `live`, `os` (`linux` hoặc `windows`), `env`, `host_tags`, `advertised_capabilities`, và `available_components`.
- Gọi `POST /api/v1/fleet/agents/:agentId/compatibility-check` với `{ "revision_id": "<uuid>" }` để kiểm tra Agent có đủ component hay không.

### Bước 4 — Đẩy cấu hình xuống Agent & Poll hội tụ
- **Gán đơn lẻ:** `PUT /api/v1/fleet/agents/:agentId/assignment` với `{ "revision_id": "<uuid>" }` (hỗ trợ cả `linux` và `windows`).
- **Đẩy hàng loạt:** `POST /api/v1/fleet/deployments` với `{ "revision_id": "<uuid>", "target_agent_ids": [...] }`.
- **Poll trạng thái:** Gọi `GET /api/v1/fleet/agents/:agentId/assignment` (hoặc `GET /api/v1/fleet/deployments/:deploymentId`):
  - **Assignment (`state`):** `PENDING` → **`CONVERGED`** (hoặc **`ERROR`** kèm `last_error`). `managed_by` là `MANUAL` hoặc `POLICY`.
  - **Bulk Deployment (`deployments/:deploymentId`):** `targets[].state` là `QUEUED` | `DISPATCHED` | `SKIPPED`, kèm `targets[].assignment_state` (`PENDING` | `CONVERGED` | `ERROR`). `summary` gồm `total`, `queued`, `dispatched`, `skipped`, `pending`, `converged`, `error`.
  - **Policy (`policies`):** Dùng deterministic tie-breaking (độ đặc hiệu selector giảm dần → `updated_at` giảm dần → `policy_id` tăng dần) và trả `overridden_warnings[]` (cảnh báo khi có Policy cụ thể hơn thắng thế).
  - **Lưu ý hiển thị hash:** `reported_hash` khớp với `desired_hash` (`sha256` của revision), còn `effective_hash` là SHA-256 của cấu hình đã merge trên Collector (khác với `desired_hash` vì có thêm phần local/minimal của Supervisor). Khi `state === "CONVERGED"` và `reported_hash === desired_hash` là đã hội tụ thành công.

### Bước 5 — Diagnostics, Snapshot & Native Restart
- **Diagnostics:** `GET /api/v1/fleet/agents/:agentId/diagnostics?max_log_lines=50` để xem health từng component và log đã redact.
- **Live Snapshot & Preview:** `POST /api/v1/fleet/agents/:agentId/snapshots` → lấy mẫu telemetry → `POST /api/v1/fleet/preview` để xem `before`/`after` của processor.
- **Restart Collector:** `POST /api/v1/fleet/agents/:agentId/restart` trả `202 Accepted` kèm `operation_id` → poll `GET /api/v1/fleet/operations/:operationId` tới khi `status === "VERIFIED_HEALTHY"`.
