# Alert-to-Knowledge End-to-End Map & Verification Runbook

Tài liệu tham chiếu nhanh toàn bộ luồng khép kín từ **Alert Ingest → Suppression → Incident → AI Investigation → Maintenance → Engineer Feedback → Knowledge Flywheel → AI Copilot & Prometheus**, giúp các phiên phát triển / vận hành sau không phải lần lại codebase từ đầu.

## 1. High-Level Closed-Loop Diagram

```mermaid
flowchart LR
  A["Alert Source (Grafana)"] --> B["IngestAlertsUseCase"]
  B -->|"SCHEDULED_WINDOW / ASSET_MAINTENANCE"| C["Scheduling Windows"]
  B -->|"CorrelateAlertUseCase"| D["Incident Lifecycle"]
  D -->|"Restate Dispatch"| E["SRE Agent Investigation"]
  D --> F["Maintenance Activity (Opt-in Lock)"]
  D -->|"POST /incidents/:id/feedback"| G["Outbox & NATS JetStream"]
  G -->|"context_resolver + Anti-poisoning"| H["Qdrant incident_cases"]
  G -->|"Drift Counters"| I["Mongo & Prometheus /metrics"]
  H -->|"search_knowledge"| J["AI Copilot Chat (SSE)"]
```

## 2. Stage-by-Stage Contract & Code Map

| Chặng | API / Event / Storage | Guard / Permission | Canonical Code Paths |
|---|---|---|---|
| **1. Alert Ingest & Suppression** | `POST /api/v1/monitoring/alerts/grafana`<br>`/api/v1/scheduling/windows*` (chuẩn; legacy `/api/v1/maintenance-windows` đã gỡ bỏ) | `GrafanaWebhookGuard`<br>`scheduling:read/manage/override` | `core-backend/src/modules/monitoring/application/ingest-alerts.use-case.ts`<br>`core-backend/src/app/scheduling-monitoring-bridge.module.ts`<br>`core-backend/src/modules/scheduling/presentation/maintenance-window.controller.ts`<br>`core-backend/src/modules/monitoring/application/reconcile-closed-window.use-case.ts` |
| **2. Correlation & Incident** | `CorrelateAlertUseCase` + `AssetDisplayNameCache` (5m pos / 45s neg TTL)<br>`GET/POST /api/v1/incidents*` | `incident:read/manage` | `core-backend/src/modules/incidents/application/correlate-alert.use-case.ts`<br>`core-backend/src/modules/incidents/application/asset-display-name.cache.ts`<br>`core-backend/src/modules/incidents/application/incident-lifecycle.use-cases.ts` |
| **3. Investigation & Internal SRE Read APIs** | Restate `IncidentInvestigationWorkflow` → `sre-agent` `POST /v1/investigations`<br>`GET /api/v1/internal/sre/incidents*`, `/maintenance/activities`, `/scheduling/windows`, `/assets*`, `/asset-graph/blast-radius` | `SRE_AGENT_DISPATCH_TOKEN`<br>`MONITORING_SRE_AGENT_TOKEN`<br>`SCHEDULING_AGENT_TOKEN` | `core-backend/src/modules/incidents/presentation/sre-internal-read.controller.ts`<br>`core-backend/src/modules/maintenance/presentation/maintenance-sre-read.controller.ts`<br>`core-backend/src/modules/scheduling/presentation/scheduling-sre-read.controller.ts`<br>`ar-imms-data-platform/src/ai_runtime/harness/core_client.py` (`_unwrap_data`) |
| **4. Ticket & Maintenance Activity** | `/api/v1/maintenance-activities*`<br>Liên kết `maintenance_window_id` + index Mongo riêng | `maintenance:read/manage/execute` | `core-backend/src/modules/maintenance/maintenance.module.ts`<br>`core-backend/src/modules/maintenance/infrastructure/mongodb/migrations/maintenance-activities-schedule-indexes.migration.ts` |
| **5. Feedback → Outbox → NATS** | `POST /api/v1/incidents/:incident_id/feedback` (`Idempotency-Key` optional)<br>Outbox `incidents.feedback.submitted` v1 → NATS stream `INCIDENT_EVENTS`, subject `incidents.feedback.submitted.v1` (`msgID = event_id`) | `incident:manage` | `core-backend/src/modules/incidents/presentation/incidents.controller.ts`<br>`core-backend/src/modules/incidents/contracts/v1/feedback-events.v1.ts`<br>`core-backend/src/modules/incidents/application/feedback-outbox-nats.consumer.ts`<br>`core-backend/src/platform/nats/nats.constants.ts` |
| **6. Flywheel Enrichment & Indexing** | `sre-agent` durable consumer `arimms-feedback-flywheel`<br>`build_incident_context_resolver(_CORE_CLIENT)` (`asyncio.to_thread`)<br>Qdrant collection `incident_cases` (`doc_id = case:<incident_id>`, `source_uri = case://<incident_id>`) | Anti-poisoning gates | `ar-imms-data-platform/src/snapshot_builder/server.py`<br>`ar-imms-data-platform/src/knowledge/feedback_consumer.py`<br>`ar-imms-data-platform/src/knowledge/indexer.py` |
| **7. Drift Counters & Prometheus** | Mongo `ar_imms_core.ai_feedback_drift_counters` (`_id: "global"`)<br>`GET http://sre-agent:8090/metrics`<br>Metrics: `arimms_ai_feedback_total{label}`, `arimms_ai_feedback_indexed_total`, `arimms_ai_feedback_verified_total{verified}` | Internal network | `ar-imms-data-platform/src/knowledge/feedback_consumer.py` (`MongoDriftStore`)<br>`ar-imms-data-platform/src/ai_runtime/app.py`<br>`ar-imms-infra/configs/observability/prometheus/prometheus.yml` |
| **8. AI Copilot Chat Retrieval** | Tool `search_knowledge` → `KnowledgeRetriever.answer()` (`runbooks` + `incident_cases`)<br>SSE `/v1/chat/stream` → Core proxy `/api/v1/ai/sessions/:id/stream` | Human JWT | `ar-imms-data-platform/src/knowledge/retriever.py`<br>`ar-imms-data-platform/src/ai_runtime/harness/registry.py`<br>`ar-imms-data-platform/src/ai_runtime/app.py` |

## 3. Operational Invariants (Không được phá vỡ)

1. **Tách biệt Suppression & Asset Lock:** `MaintenanceWindow` (`/api/v1/scheduling/windows`) chỉ tạm nén alert (`SCHEDULED_WINDOW`) và không khóa asset. Khóa vật lý `MAINTENANCE` chỉ do `MaintenanceActivity` (`requires_asset_lock=true`) quyết định (BR-14).
2. **Anti-Poisoning Knowledge Flywheel:** Chỉ feedback thỏa cả 3 điều kiện mới được ghi vào Qdrant `incident_cases`:
   - `verified_by_engineer === true`
   - `label !== "false_positive"`
   - `confirmed_root_cause` không rỗng
   - Các ca bị từ chối **vẫn cộng vào drift counters** (`MongoDriftStore` + `/metrics`).
3. **Metadata Filter Parity (Qdrant):**
   - `core-backend` phát `asset_type = "NODE"` (`NODE | PDU | COOLING`) và `IncidentCaseV1` mặc định `domain = "general"`.
   - `KnowledgeIndexer.index_incident_case` luôn gắn `asset_types: ["NODE", "SERVER"]` cho case `NODE`/`SERVER`.
   - `KnowledgeRetriever.search` map `ASSET -> NODE` và với `incident_cases` luôn cho phép khớp `domain` hoặc `"general"`.
4. **Non-blocking Consumer & Fail-open Context:** NATS handler chạy `consumer.handle_event` qua `asyncio.to_thread(...)`; lỗi gọi `core-backend` trong `context_resolver` trả `{}` và không chặn việc index feedback đã verify.
5. **Coolify Cross-Stack DNS:** Local Compose đặt `sre-agent` và `prometheus` chung mạng `observability`. Trên Coolify prod (`compose.production.yaml` vs `compose.observability.production.yaml`), cần kiểm tra Prometheus Targets UI xác nhận `sre-agent:8090/metrics` hiển thị `UP` sau khi deploy.

## 4. Quick E2E Smoke Verification Checklist

1. **Legacy Removal (`#9`):**
   - `GET /api/v1/maintenance-windows` → `404 Not Found`.
   - `GET /api/v1/scheduling/windows` → `200 OK` (cursor-paginated `{ data, meta }`).
2. **Negative Anti-Poisoning (`#10`):**
   - `POST /api/v1/incidents/<id>/feedback` với `verified_by_engineer: false`, `label: "wrong_rca"`.
   - Assert `arimms_ai_feedback_verified_total{verified="false"}` tăng, Qdrant `incident_cases` **không chứa** bản ghi.
3. **Positive Verified + `context_resolver` Enrichment (`#10`):**
   - `POST /api/v1/incidents/<id>/feedback` với `verified_by_engineer: true`, `label: "accurate"`, `confirmed_root_cause`, `effective_steps`, `notes: null`.
   - Assert `arimms_ai_feedback_indexed_total` tăng ở cả Mongo `ai_feedback_drift_counters` lẫn `GET :18090/metrics`.
   - Assert point `doc_id = "case:<id>"` trong Qdrant `incident_cases` có `symptoms_summary` chứa **title thật** của incident (không phải fallback `"Incident <id> (accurate)"`).
4. **Prometheus Scrape (`#10`):**
   - `GET /api/v1/targets` → job `sre-agent` có `health == "up"`.
   - `GET /api/v1/query?query=arimms_ai_feedback_indexed_total` → trả giá trị >= 1.
5. **AI Copilot Retrieval (`#10`):**
   - Hỏi qua AI Copilot về triệu chứng/root cause vừa verify → kiểm tra citation trả `case://<id>`.
   - Dọn point test tổng hợp khỏi Qdrant sau khi xác minh trên local.
