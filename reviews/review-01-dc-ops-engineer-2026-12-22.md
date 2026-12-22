# Review 01 — Tiến độ dự án & Đánh giá AR-IMMS (Góc nhìn Senior DC Operations Engineer)

- **Phiên bản:** Review 01
- **Ngày thực hiện:** 2026-12-22
- **Vai trò đánh giá:** Senior Data Center Operations Engineer *(Read-only Audit — góc nhìn khách hàng khó tính cân nhắc xuống tiền)*
- **Phạm vi kiểm tra:** `shared-docs`, `core-backend`, `ar-imms-frontend`, `fleet-manager`, `telemetry-agent`, `ar-imms-data-platform`, `ar-imms-infra`
- **Điểm tổng thể:** **4.3 / 10**
- **Verdict:** **Chưa dám dùng**

---

## 0. Log tiến độ dự án (10 dòng — Snapshot 2026-12-22)

1. **Tổng tiến độ:** ~**77.5%** toàn dự án PoC (bao gồm Unity AR/MR Client `SC-05`); ~**85.0%** phần Platform trong workspace (Backend, Fleet/Agent, Web FE, Data/AI, Infra).
2. **IAM, Auth, SSO & Audit (~95%):** Hoàn thiện RBAC, OIDC SSO (`178dfb5`), hash-chained `AuditFactV2` + SIEM UI (`71a66d7`, `1b4620a`); còn thiếu `ServiceAccessToken` M2M chuẩn IAM và OIDC state đang nằm trên RAM.
3. **Flow 01 — Infrastructure Asset & Topology (~92%):** Đủ Site → Room → Rack → Node, 2D Room Map + ETag + walkway, QR PDF/SVG, unmap giữ Agent (`#105`), host hardware sync (`ad6b401`), manual `maintenance-state` (`433f49a`); thiếu UI nút maintenance-state & auto workload discovery.
4. **Flow 02 — Agent Registration & Fleet Management (~95%):** `telemetry-agent v0.2.3` (`9daa526`: Command Center TUI, auto CA, auto OTLP re-provision, Mode B upgrade + `.bak` rollback) và `fleet-manager` (`da322c2`: same-node re-enroll, CEL policies, canary/waves, HA, R2 presigner); nhánh FE `feat/remote-binary-upgrade` chưa merge.
5. **Flow 03 — Monitoring, Alerting & Incidents (~85%):** LGTM + Grafana `node_id` heartbeat (`920fda7`), Core correlation/Restate/SSE (`9741933`, `f8e8086`), FE Monitoring/Alerts/War Room (`f233b34`); thiếu demo simulated PDU/Cooling (`F3-AC-10`), outbound paging và AI prod wiring.
6. **Flow 04 — Ticket Management / Zammad (~92%):** Manual & Draft Ticket, liên kết 2 chiều `Incident ↔ Ticket ↔ Maintenance` (`1901edf`), FE Blueprint UI (`9612ba9`, `be0ff19`); cần verify live E2E sau commit nối `TicketWorkflowLinksPort`.
7. **Flow 05 (Core + Web) — Ticket-driven Maintenance (~82%):** Core `MaintenanceModule` hoàn chỉnh (`e79b2e2`..`9fc92f9`: state machine, opt-in asset lock + rollback, `Idempotency-Key`, OpenAPI), FE có workspace nhưng lệch method/schema với Core; `SC-08` controlled restart chưa chốt contract.
8. **Data Platform, AI SRE & Knowledge Flywheel (~72%):** Hoàn thành ADR-0002 Phases 1–5 + sửa 3 P0 audit (`0c84724`, `v1.6`, `78/78` tests, `7/7` `lint-imports`); eval gate vẫn FAIL (`rca_top1=45.73% < 60%`, `normal_FPR=28.57% > 25%`, `citation_groundedness=N/A`, chưa có `EventsQueryClient`).
9. **Infra, Production CD & Chaos E2E (~68%):** Local Compose chạy thông full stack (kể cả Qdrant, MinIO, Restate, `sre-agent`); `compose.production.yaml` còn thiếu `sre-agent`/`qdrant`/LGTM; `chaos-runner` (`SCN-00..06`) đang ở worktree `feat/chaos-runner`.
10. **AR/MR Client (`SC-05`) & Đồng bộ Git (~10% AR client):** Đã có Backend APIs + `00-unity-integration-guide.md`, chưa có source code Unity Meta Quest 3S trong workspace; các nhánh mới nhất (`core-backend` +19, `data-platform` +49, `infra` +6, `shared-docs` +5, FE `feat/iam-contract-alignment`) chưa merge/promote đồng bộ.

---

## 1. Chấm điểm tổng thể góc nhìn người mua & Verdict

| Khía cạnh đánh giá | Điểm (/10) | Nhận định nhanh |
| --- | :---: | --- |
| 1. Đời sống trực ca & vận hành hằng ngày (Day-2 Ops) | **3.5** | Thiếu gần hết công cụ sống còn của phòng NOC/DC: bàn giao ca, lịch PM định kỳ, cửa sổ bảo trì theo giờ, tìm nhanh IP/Rack-U, báo cáo SLA/MTTR. |
| 2. Độ đầy đủ API & độ khớp với Web Frontend | **4.5** | Thiết kế REST/idempotency/audit ở BE khá bài bản, nhưng **đứt hợp đồng nặng ở FE ↔ BE** (nhiều màn hình Maintenance & Blast Radius lỗi `400`/`404` hoặc crash runtime). |
| 3. Trải nghiệm sự cố 2 giờ sáng & ngoài hiện trường (Floor/AR) | **4.0** | Luồng War Room → Draft → Ticket → Maintenance rườm rà, F5 mất draft; nút `Start` Maintenance mute alert không confirm; không có offline queue; role `TECHNICIAN` bị khóa quyền xem Incident/Fleet. |
| 4. Độ tin cậy của AI & Dữ liệu giám sát | **4.5** | Tư duy read-only guardrail & trung thực khi báo FAIL gate rất đáng nể, nhưng `rca_top1=45.73%`, `FPR=28.57%`, `EventsQueryClient=None`, `lag_s=0.0` hardcode, bỏ `PDU/powered_by` khỏi RCA và FE ẩn mất `abstain`/`citations`. |
| 5. Tích hợp & Quản trị doanh nghiệp (Enterprise Readiness) | **5.0** | PKI 3-root mTLS, OpAMP + Mode B rollback, SOPS+age, HA overlay làm rất chắc; nhưng thiếu SNMP/IPMI/PDU/UPS/Switch, RBAC chỉ có 3 role global, OIDC lưu state trong RAM, `compose.production.yaml` chưa chạy AI & LGTM. |
| **TỔNG ĐIỂM NGƯỜI MUA** | **4.3 / 10** | |

### Verdict thẳng thắn: **Chưa dám dùng**

**3 lý do chính chưa thể xuống tiền ngay:**

- **Đứt gãy hợp đồng runtime ở luồng lõi:**
  - Maintenance & Blast Radius trên Web Dashboard đang lệch HTTP method, payload schema và response shape so với `core-backend`.
  - Thao tác thực tế sẽ dính `404`/`400` hoặc crash `undefined.map()`.
- **Mù tầng vật lý DC & thiếu kênh báo động ra ngoài:**
  - Chưa có SNMP/IPMI/Redfish/Syslog/Modbus cho Switch, PDU, UPS, BMC, CRAC; AI còn loại hẳn `PDU`/`powered_by` khỏi RCA.
  - Không có outbound paging/webhook ra Slack, Teams, PagerDuty, Email, Telegram hay SMS.
- **AI SRE chưa vượt release gate & thiếu ngữ cảnh thay đổi:**
  - Eval thực tế tự báo FAIL (`rca_top1=45.73% < 60%`, `normal_FPR=28.57% > 25%`).
  - `EventsQueryClient` chưa được implement nên AI không biết thay đổi deploy/config vừa xảy ra.

> **Khuyến nghị mua hàng:** Chỉ cân nhắc **PoC trong lab không có tải thật** sau khi đội dev vá xong đứt gãy FE ↔ BE, bổ sung outbound paging và mở tối thiểu collector SNMP/IPMI.

---

## 2. Phân tích sâu 5 khía cạnh thực chiến

### 2.1. Đời sống trực ca & vận hành hằng ngày (Day-2 Operations)

- **Bàn giao ca trực (Shift Handover):**
  - Toàn bộ `core-backend/src/modules/` và `shared-docs/contracts/public-api/*.openapi.yaml` chưa có khái niệm shift/on-call roster.
  - Không có handover log hay snapshot tổng hợp sự cố mở / ticket chờ / asset đang lock để bàn giao giữa ca đêm và ca sáng.
- **Bảo trì định kỳ (Recurring / Preventive Maintenance):**
  - `core-backend/src/modules/maintenance/presentation/maintenance.schemas.ts:27-45` chỉ hỗ trợ tạo Maintenance Activity gắn cứng với 1 `ticket_id` thủ công.
  - Chưa có lịch cron/RRULE (kiểm tra ắc quy UPS, vệ sinh lọc gió CRAC, audit firmware) và chưa có `scheduled_start_at`/`scheduled_end_at`.
- **Cửa sổ bảo trì theo lịch (Scheduled Maintenance Window Suppression):**
  - `core-backend/src/modules/monitoring/application/ingest-alerts.use-case.ts:113-115` chỉ mute alert khi Asset đang ở trạng thái thủ công `lifecycle_state === 'MAINTENANCE'`.
  - Không thể đặt lịch mute trước theo Rack/Room/Site/label.
  - **Rủi ro mất dấu hậu kiểm:** khi `item.suppressed === true` (dòng `197-200`), hệ thống gọi `continue` và **vứt bỏ luôn alert** không lưu vào `monitoring_alerts`.
- **Tìm kiếm nhanh toàn cục (`Ctrl+K`):**
  - `ar-imms-frontend/src/components/layout/web-dashboard/topbar.tsx` không có ô tìm kiếm toàn cục.
  - `GET /api/v1/asset-topology/assets` (`asset-read.controller.ts:85-90`) chỉ search theo `name` hoặc `manufacturer_serial_number`.
  - `registerAssetSchema` (`asset-registry.schemas.ts:9-14`) chưa có `ip_address`, `bmc_ip`, `asset_tag`, `u_height`, `vendor`, `warranty`, cũng thiếu filter `site_id`/`room_id` và `sort`.
- **Báo cáo SLA/MTTR & Audit Export nửa vời:**
  - Chưa có endpoint thống kê/báo cáo SLA, MTTR, MTTA, MTBF hay export CSV/PDF cho quản lý/khách hàng colocation.
  - `core-backend/src/modules/audit/presentation/audit.controller.ts:76-129` có `verify_hash_chain=true` và `export=ndjson|cef`, nhưng chỉ xuất tối đa 1 trang (`page_size <= 100` theo `audit-event-query.schema.ts:8`), không stream toàn bộ dải ngày.
  - Web Frontend chưa nối trang Audit chung (chỉ nối `/api/v1/fleet/audit-events`).

### 2.2. Độ đầy đủ API & Đối chiếu lệch hợp đồng FE ↔ BE

#### A. Các API còn thiếu hoặc nửa vời ở `core-backend` / `shared-docs`

- **Outbound Notification / Webhook / Paging:** Hoàn toàn chưa có (không Slack, Teams, PagerDuty, Telegram, Webhook, SMTP alert). `GET /api/v1/ticket-notifications` chỉ là hộp thư polling trong app cho riêng Ticket; SMTP trong `compose.production.yaml` chỉ gửi email kích hoạt tài khoản IAM.
- **Health Rollup theo Site / Room / Rack:** `GET /api/v1/asset-topology/rooms/:room_id/map` và `GET /api/v1/asset-topology/racks` chỉ trả tọa độ/tên/U-capacity (`rack.controller.ts`), thiếu rollup số alert firing, incident active, agent offline và asset `MAINTENANCE`.
- **Bulk Actions cho Asset / Incident / Ticket:** Chỉ Fleet có Bulk Deployment (`POST /api/v1/fleet/deployments`). Asset chưa có bulk import CSV, bulk move, bulk maintenance-state hay bulk retire; Incident chưa có bulk dismiss/ack.
- **Pagination / Sort / Filter không đồng nhất:** `GET /api/v1/asset-topology/racks` không phân trang (`rack.controller.ts:110`); `GET /api/v1/incidents` (`incidents.schemas.ts:10-28`) và `GET /api/v1/monitoring/alerts` (`monitoring.schemas.ts:27-37`) thiếu `search`, `from`/`to`, `sort`, `room_id`, `rack_id`.
- **Prometheus / Telemetry Proxy API:** `shared-docs/guides/unity-ar/00-unity-integration-guide.md:85` xác nhận `core-backend` chưa có PromQL proxy; Web phải nhúng iframe Grafana (`monitoring-shell.tsx`, `grafana-embed-frame.tsx`), còn kính AR không vẽ được lịch sử time-series.

#### B. Đích danh các điểm FE ↔ BE nối lệch hoặc chưa nối

| Hạng mục | Thực tế ở `core-backend` | Thực tế ở `ar-imms-frontend` | Hậu quả thực chiến |
| --- | --- | --- | --- |
| **Maintenance: Record Step** | `PATCH /maintenance-activities/:activity_id/steps/:step_id` (`maintenance.controller.ts:205`); `status` enum `PENDING\|IN_PROGRESS\|COMPLETED\|SKIPPED\|FAILED`, `z.strictObject` không có `evidence_refs` (`maintenance.schemas.ts:47-50`). | `maintenance-service.ts:74` gọi **`POST`**; `types/maintenance.ts:29-33,84-88` & `maintenance-checklist-runner.tsx:25,53-57` gửi `status: 'DONE'` và `evidence_refs`. | **100% lỗi `404` & `400`** — không tick được checklist. |
| **Maintenance: Create Activity** | Nhận `steps`, `description`, `requires_asset_lock`, `assigned_to` (`z.strictObject`, `maintenance.schemas.ts:27-45`). | `create-maintenance-modal.tsx:116-123` & `types/maintenance.ts:75-82` gửi `checklist`, `runbook_ref`; thiếu `requires_asset_lock`/`assigned_to`; truyền nhầm `detail.asset_refs` (`"asset:..."`) vào `asset_ids` (`incident-war-room-view.tsx:222`). | **100% lỗi `400 Bad Request`** khi tạo từ UI. |
| **Maintenance: Complete Activity** | Nhận `outcome` enum `RESOLVED_CONFIRMED\|PARTIAL\|UNRESOLVED\|INSPECTION_ONLY\|NO_ACTION` và `outcome_note` (`maintenance.schemas.ts:52-61`). | `complete-maintenance-modal.tsx:22,54-58` & `types/maintenance.ts:11-16,90-94` gửi `RESOLVED` / `NO_ACTION_NEEDED`, trường `summary` và `evidence_refs`. | **100% lỗi `400 Bad Request`** khi hoàn tất bảo trì. |
| **Maintenance: Response Shape** | `maintenance-serializer.ts:31` trả về **`steps[]`**. | `types/maintenance.ts:56` & `maintenance-checklist-runner.tsx:147` đọc **`activity.checklist.map(...)`**. | **Crash runtime `TypeError`** (`undefined.map`). |
| **Maintenance: Quyền nút Abort** | `POST :activity_id/abort` yêu cầu `maintenance:manage` (`maintenance.controller.ts:289`). | `incident-maintenance-tab.tsx:153-173` hiện nút `Abort` theo `canExecuteMaintenance` (`TECHNICIAN`), ẩn với `OPERATOR`. | Technician bấm dính **`403 Forbidden`**, Operator cần hủy lại không thấy nút. |
| **Asset Graph: Blast Radius** | `asset-graph.service.ts:143-148,524-658` trả `nodes[].ref`, `kind` chữ thường, `edges[].id/src_ref/dst_ref/source`; `blast-radius` trả `impacted[]` (`asset_ref`, `distance`, `path_edge_kinds`); query chỉ cho `site_id`. | `types/asset-graph.ts:37-85` & `blast-radius-explorer.tsx:38-47,139,200` đọc `impacted_nodes[].node.asset_ref`, `hop_distance`, `edges[]`; cho phép gửi `room_id`, `at`. | **Crash runtime** tại `blast-radius-explorer.tsx:200` (`impacted_nodes.map`). |
| **Incident: Resolve sớm bị khóa** | Cho resolve từ `OPEN\|INVESTIGATING\|REMEDIATING\|VERIFYING` (`incidents.controller.ts:449`). | `incident-constants.ts:270` khóa `canResolve: status === 'VERIFYING'`. | Không thể chủ động resolve sớm khi sự cố đã xử lý xong. |
| **Incident: AI Retry, Feedback & Brief mới** | Đã có `POST /incidents/:id/investigate` & `POST /incidents/:id/feedback` (`incidents.controller.ts:328-401`); trả thêm `status`, `timeline`, `rag_abstained`, `abstain_reason`, `citations`, `summary`, `worklog_draft`, `investigation_runs`. | `api-endpoint.ts:108-125`, `incident-service.ts`, `types/incident.ts:119-128`, `ai-investigation-tab.tsx` **chưa nối 2 endpoint** và **không hiển thị các trường mới**. | AI fail không bấm retry được, không gửi feedback, người trực không thấy cờ `abstain`/`citations`. |
| **Asset: Manual Maintenance State** | Đã có `POST /api/v1/asset-topology/assets/:asset_id/maintenance-state` (`asset-write.controller.ts`). | Không có trong `ASSET_ENDPOINTS` (`api-endpoint.ts:33-71`) hay bất kỳ UI nào. | Không khóa/mở bảo trì thủ công được trên Web. |
| **Reviewed Draft, Audit chung & Legacy 404** | Đã có `POST /tickets/from-reviewed-draft` (`ticket-workflow.controller.ts:294`), `GET /audit/events`, `POST /fleet/templates/instantiate-bundle`. | FE chưa nối 3 endpoint này; vẫn poll endpoint legacy 404 `/node-lifecycle-operations` mỗi 15s (`asset-service.ts:109,117`, `useActivePendingOps.ts`) và `.../agent-fleet-invitations/:id/synchronize` (`fleet-inventory-service.ts:55`). | Bỏ qua hợp đồng chống trùng draft, thiếu trang Audit toàn hệ thống và sinh lỗi `404` nền liên tục. |

### 2.3. Trải nghiệm lúc sự cố 2 giờ sáng & ngoài hiện trường (Floor & AR/Mobile)

#### A. Đánh giá từng bước luồng 2 giờ sáng (`Alert → Khoanh vùng → Runbook → Ticket → Maintenance`)

- **Bước 1 — Nhận báo động:** Không có paging ra điện thoại/Slack/PagerDuty; kỹ sư chỉ biết nếu đang mở tab Web Dashboard (`SSE /incidents/stream`).
- **Bước 2 — Triage & Confirm:** Từ Queue → mở War Room → bấm `Confirm & Start AI SRE` → modal → Confirm. Nếu AI lỗi/timeout, UI **không có nút Retry** (dù BE đã có `POST /investigate`).
- **Bước 3 — Khoanh vùng (Blast Radius):** Mở tab `Blast Radius` bị **crash hoặc rỗng** do lệch schema `impacted` vs `impacted_nodes`. Muốn xem biểu đồ metric trước-sau phải nhảy sang trang `Monitoring` (Grafana iframe rời), mất ngữ cảnh War Room.
- **Bước 4 — Tạo Ticket (rườm rà, dễ mất dữ liệu):** Bấm `Prepare Ticket Draft` → điền modal → lưu vào React `useState` cục bộ (`incident-war-room-view.tsx:58`, **F5 là mất draft**) → bấm `Promote to Flow 04 Ticket` → ghi `sessionStorage` → nhảy sang `/tickets` → mở form lại và submit (~6–8 bước click cho việc lẽ ra chỉ cần 1–2 click ngay trong War Room).
- **Bước 5 — Khóa máy & thực thi Maintenance (dễ bấm nhầm):**
  - Trong `incident-maintenance-tab.tsx:131-140`, nút **`Start` chạy thẳng `handleStart()` không có modal xác nhận**. Nếu Activity có `requires_asset_lock=true`, 1 cú tap nhầm trên tablet lúc 2h sáng sẽ khóa ngay asset vào `MAINTENANCE` và **mute toàn bộ alert**.
  - Ngược lại, Fleet Bulk Deployment xử lý an toàn hơn nhiều (`deployment-step-confirm.tsx:266-306` bắt gõ `OVERRIDE` khi ghi đè MANUAL lock).

#### B. Mức độ sẵn sàng cho thiết bị hiện trường (Mobile/Tablet & Meta Quest 3S)

- **Web Mobile/Tablet trước tủ rack:** Có responsive cơ bản (`asset-left-rail.tsx:95-107`), nhưng **không có PWA (`manifest.json`), không Service Worker, không offline mutation queue** (`ar-imms-frontend/public` trống). Ở tầng hầm DC sóng chập chờn, upload ảnh Evidence (`ticket-service.ts:223`, XHR timeout 60s) hoặc tick checklist khi rớt mạng sẽ phải làm lại.
- **Kính AR Meta Quest 3S (`00-unity-integration-guide.md`):**
  - QR resolve (`GET /api/v1/asset-topology/qr/{value}`) thiếu `agent_id` và `manufacturer_serial_number`, buộc kính AR gọi thêm round-trip thứ 2 (`guide:28`).
  - Thiếu PromQL proxy để vẽ sparkline CPU/Nhiệt độ (`guide:85`), chỉ có snapshot điểm thời gian (`POST /fleet/agents/:id/snapshots` đòi `fleet:ops:execute`).
- **Lỗi phân quyền chí mạng cho người đeo kính:**
  - Role `TECHNICIAN` (`core-backend/src/modules/iam/domain/role-permissions.ts:35-42`) **KHÔNG CÓ `incident:read`, `fleet:read`, `fleet:ops:execute`**.
  - Kỹ thuật viên dùng tài khoản `TECHNICIAN` mặc định đi kiểm tra tủ rack sẽ dính **`403 Forbidden`** ngay ở các bước 4 & 5 trong Unity Integration Guide.

### 2.4. Độ tin cậy của AI & Dữ liệu giám sát

#### A. Kết quả benchmark thực tế (`eval-real-datasets-benchmark.md`, Run 7 `v1.6`, 499 cases)

- **`rca_top1 = 45.73%`** *(FAIL gate `>= 60%`)* — hơn một nửa số lần (54.3%), nguyên nhân gốc #1 AI đề xuất là sai *(Top-3 đạt `82.32%`)*.
- **`normal_false_alarm_rate = 28.57%`** *(`2/7` SMD normal windows, FAIL gate `<= 25%`)* — cỡ mẫu `n=7` quá nhỏ, khoảng tin cậy Wilson 95% rất rộng.
- **`citation_groundedness = N/A (null)`** — chưa benchmark thật có RAG + LLM trên bộ 499 cases; mới chỉ đo deterministic engine (`retriever=None, llm=None`).
- **`gate_passed = false (EXIT=1)`** — release gate đang chặn trung thực.

#### B. 4 điểm mù nghiêm trọng trong dữ liệu & pipeline AI

- **Thiếu dữ liệu thay đổi hạ tầng (`change_events`):** `snapshot_builder/provider.py:46-51` chỉ wire Prometheus/Loki/Tempo; **`EventsQueryClient` chưa có implementation thật (`events_client=None`)**. AI không biết ai vừa deploy, đổi config hay reboot 15 phút trước.
- **Hardcode `lag_s = 0.0` (mù dữ liệu stale):** `arimms_dp/pipeline.py:64-69` truyền cứng `metrics_lag_s=0.0` miễn là có bất kỳ dòng nào trong cửa sổ — stream chết 50 phút trước vẫn báo `"ok"`.
- **Loại bỏ `PDU` và `powered_by` khỏi RCA:** `independent-architecture-eval-review.md:68` xác nhận chủ đích loại bỏ nguồn điện khỏi DP/RCA, bỏ sót tình huống nhảy CB/trip nhánh PDU A/B kinh điển trong DC.
- **Thiếu ngữ cảnh trực quan trong `IncidentBriefV1` (`contracts/v1/investigation.py:115-149`):**
  - Chưa có lịch sử sự cố cũ / tần suất tái diễn trên đúng node đó.
  - Chưa có chart/sparkline trước-sau nhúng kèm finding; `to_core_investigation_callback` (`ai_runtime/app.py:123-133`) còn cắt bỏ `observed`/`baseline` và hardcode `prompt_tokens: 0`, `completion_tokens: 0`, `checklist_draft[].risk: "LOW"`.
  - FE `ai-investigation-tab.tsx` không hiển thị `status` (`ok|degraded|abstain`), `rag_abstained`, `abstain_reason`, `citations` hay `timeline`.

### 2.5. Tích hợp & Quản trị doanh nghiệp (Enterprise Readiness)

- **Phân quyền RBAC quá thô (Global-only):**
  - `core-backend/src/modules/iam/domain/role-permissions.ts:7-43` chỉ có 3 role cố định toàn cục (`IT_ADMIN`, `OPERATOR`, `TECHNICIAN`).
  - Không có RBAC theo `Site`/`Room`, không multi-tenancy (`idempotency-key.util.ts:41-63` chủ động throw `FleetBranchDeferredError` nếu gửi `tenant_id`/`org_id`/`field_abac`), không custom role, không có **4-eyes approval (CAB)**.
- **OIDC / Active Directory nửa vời:**
  - `core-backend/src/modules/iam/application/oidc-auth.service.ts` đã có PKCE + JWKS nhưng lưu `pendingStates` trong `Map` trên RAM (dòng `112`) → **gãy SSO khi chạy `>= 2` replica `core-backend`**.
  - Không có mapping AD/OIDC group → role/permission (`defaultRole ?? 'OPERATOR'` tại dòng `103`).
- **Khoảng trống tích hợp hạ tầng DC thật:**
  - `telemetry-agent/packaging/collector/builder-config.yaml` chỉ có receiver OS/app (`hostmetrics`, `dockerstats`, `redis`, `postgresql`, `prometheus`, `filelog`, `journald`, `windowseventlog`).
  - Hoàn toàn thiếu `snmpreceiver`, `ipmireceiver`/Redfish (iDRAC/iLO/BMC), `syslogreceiver`, Modbus/BACnet cho Switch, Firewall, PDU, UPS, CRAC.
  - Asset Registry chỉ có 3 loại cứng `NODE | PDU | COOLING` (`asset-type-code.ts`) — thiếu Switch, Router, Storage, UPS, Firewall, Patch Panel.
  - Chưa có đầu nối đồng bộ 2 chiều với CMDB/DCIM (NetBox, Nautobot, ServiceNow); chỉ gắn chặt Zammad (chưa có Jira/ServiceNow).
- **Production Readiness (`ar-imms-infra/deploy/compose.production.yaml`):**
  - Dùng `SOPS + age` đẩy ~55 env tĩnh + bind-mount PEM trực tiếp trên host `/opt/ar-imms/pki`, chưa có Secret Vault/KMS động.
  - **Chưa bao gồm `ai-runtime`, `qdrant`, hay LGTM stack** (`PROMETHEUS`/`LOKI`/`TEMPO`/`GRAFANA`), cũng chưa cấu hình `MONITORING_SRE_AGENT_URL`.
  - HA overlay (`compose.ha.yaml`) mới phủ NATS (3), `fleet-manager` (2), `otlp-ingress` (2); còn `core-backend`, `restate`, `zammad-postgres` vẫn single-node (SPOF) và chưa có backup/restore tự động cho Restate volume & Zammad Postgres.

---

## 3. Bảng "Sản phẩm đang thiếu gì?"

### 3.1. Must-have (Thiếu là không dám dùng thật)

| Hạng mục thiếu | Mảng | Vì sao kỹ sư DC cần | Bằng chứng đối chiếu từ repo |
| --- | --- | --- | --- |
| Vá đồng bộ hợp đồng FE ↔ BE cho Maintenance & Blast Radius | FE / API | Hiện bấm tạo/tick/hoàn tất bảo trì trả `400`/`404` hoặc crash; tab Blast Radius crash `undefined.map()`. | `maintenance-service.ts:74` (`POST` vs `PATCH`), `types/maintenance.ts` (`checklist`/`DONE`/`RESOLVED`/`summary` vs `steps`/`COMPLETED`/`RESOLVED_CONFIRMED`/`outcome_note`), `blast-radius-explorer.tsx:200` (`impacted_nodes` vs `impacted`). |
| Kênh cảnh báo ra ngoài (Outbound Paging & Webhook) | API / Infra | 2h sáng không ai ngồi canh màn hình Web; phải đánh thức người trực qua PagerDuty/Slack/Teams/Telegram/SMS/Email + escalation. | Không có outbound notification module trong `core-backend/src/modules/`; chỉ có in-app `ticket-notifications.controller.ts` cho riêng Ticket. |
| Thu thập phần cứng DC (SNMP, IPMI/Redfish, Syslog) & mở rộng Asset Type | Infra / API | DC không chỉ có OS host; sự cố nguồn PDU, UPS, Switch ToR, quạt/PSU qua iDRAC/iLO chiếm phần lớn trực ca. | `telemetry-agent/packaging/collector/builder-config.yaml` thiếu `snmp`/`ipmi`/`syslog`; `asset-registry.schemas.ts` chỉ có `NODE\|PDU\|COOLING`, thiếu IP/BMC IP/U-height. |
| Cửa sổ bảo trì theo lịch (Scheduled Maintenance Window) + không drop alert | API / FE | Bảo trì thay nguồn/nâng cấp firmware phải đặt lịch mute trước theo Rack/Room/Asset và vẫn lưu alert bị suppress để hậu kiểm. | `ingest-alerts.use-case.ts:113-115,197-200` chỉ check manual `lifecycle_state === 'MAINTENANCE'` rồi `continue` vứt luôn alert. |
| Cấp quyền hợp lý cho `TECHNICIAN` + Confirm dialog cho nút nguy hiểm | API / FE | Kỹ thuật viên hiện trường cần xem Incident/Agent runtime; nút `Start` khóa asset/mute alert không confirm rất dễ bấm nhầm. | `role-permissions.ts:35-42` thiếu `incident:read` & `fleet:read`; `incident-maintenance-tab.tsx:131-140` gọi `handleStart` thẳng; nút `Abort` lệch `maintenance:execute` vs `maintenance:manage`. |
| Hiển thị rõ `ok/degraded/abstain`, `citations`, `timeline` & kéo AI vượt eval gate | AI / FE | Với `rca_top1=45.73%` và `FPR=28.57%`, người trực phải thấy rõ độ tin cậy, lý do abstain và bằng chứng gốc trước khi đụng phần cứng. | `eval-real-datasets-benchmark.md` (`gate_passed=false`), `types/incident.ts:119-128` & `ai-investigation-tab.tsx` ẩn `status`/`rag_abstained`/`citations`; `pipeline.py:66` hardcode `lag_s=0.0`. |
| Production stack hoàn chỉnh (AI Runtime, Qdrant, LGTM, OIDC state lưu DB/Redis, backup) | Infra / API | Không thể lên production khi thiếu AI/Observability, OIDC gãy ở multi-replica và chưa có backup tự động. | `ar-imms-infra/deploy/compose.production.yaml`, `oidc-auth.service.ts:112` (`pendingStates = new Map()`). |

### 3.2. Should-have (Cần có để cạnh tranh với tool hiện tại)

| Hạng mục thiếu | Mảng | Vì sao kỹ sư DC cần | Bằng chứng đối chiếu từ repo |
| --- | --- | --- | --- |
| Bàn giao ca trực (Shift Handover) & lịch trực On-Call | API / FE | Cuối ca 12 tiếng cần 1 click tạo biên bản bàn giao (sự cố mở, asset đang lock, ticket chờ linh kiện, ghi chú ca trước). | Không có module/endpoint shift hay handover trong `core-backend/src/modules/` và `shared-docs`. |
| Bảo trì định kỳ (Recurring Preventive Maintenance) | API / FE | Kiểm tra ắc quy UPS, lọc gió CRAC, audit firmware diễn ra lặp lại hằng tuần/tháng. | `maintenance.schemas.ts:27-45` chỉ có one-off activity gắn `ticket_id`. |
| Global Quick Search (`Ctrl+K`) theo IP, BMC IP, Hostname, Serial, Asset Tag, Rack-U | API / FE | Khách báo "server IP 10.20.3.45 rack A04 U12 chết", cần 3 giây ra ngay Asset + Alert + Agent + Ticket. | `topbar.tsx` không có search bar; `asset-read.controller.ts:85-90` chỉ search `name`/`manufacturer_serial_number`. |
| Health Rollup theo Site / Room / Rack + PromQL Proxy cho Web & AR | API / FE | Bản đồ phòng máy và kính AR cần tô màu tủ rack đỏ/vàng và vẽ sparkline mà không phụ thuộc iframe Grafana. | `rack.controller.ts` không trả health counters; `00-unity-integration-guide.md:85` xác nhận thiếu PromQL proxy. |
| RBAC theo Site/Room + AD/OIDC Group Mapping + 4-Eyes Approval (CAB) | API / FE | Ngăn Operator site A khóa/deploy nhầm sang site B; thay đổi lớn cần người duyệt thứ 2. | `role-permissions.ts:7` global-only; `oidc-auth.service.ts:103` gán cứng `defaultRole`; `idempotency-key.util.ts:41-63` defer ABAC/multi-tenant. |
| `EventsQueryClient` thật + Lịch sử sự cố node + RCA nguồn (`PDU`) | AI / API | Biết vừa có deploy/rollout hay nhảy nguồn PDU là manh mối mạnh nhất nâng `rca_top1`. | `provider.py:46-51` (`events_client=None`); `independent-architecture-eval-review.md:68` loại bỏ `PDU`/`powered_by`. |
| Báo cáo SLA/MTTR/MTTA + Audit UI + Export toàn phần (CSV/PDF) | API / FE | Cần số liệu hằng tháng báo cáo quản lý & audit ISO 27001/SOC2 không bị cắt cụt ở 100 dòng. | `audit.controller.ts:88-129` giới hạn `page_size <= 100` (NDJSON/CEF); FE chưa có trang `/audit`. |
| Đồng bộ CMDB/NetBox & Bulk Asset Operations | API / Infra | DC 500–5.000 thiết bị không thể nhập tay từng node/rack hay khóa bảo trì từng máy. | `asset-write.controller.ts` chỉ CRUD đơn lẻ; chưa có NetBox/CSV import connector. |

### 3.3. Nice-to-have (Điểm cộng)

| Hạng mục thiếu | Mảng | Vì sao kỹ sư DC cần | Bằng chứng đối chiếu từ repo |
| --- | --- | --- | --- |
| PWA + Offline Mutation Queue cho Tablet/Mobile hiện trường | FE | Tick checklist và chụp ảnh hiện trường ở hành lang tủ kín không mất dữ liệu khi rớt Wi-Fi tạm thời. | `ar-imms-frontend/public` trống (không `manifest.json`/SW); `ticket-service.ts:223` upload XHR fail thẳng khi mất mạng. |
| Sparkline trước-sau nhúng trong `IncidentBrief` & tạo Ticket 1-click trong War Room | AI / FE | Rút thời gian đọc hiểu sự cố lúc 2h sáng từ vài phút xuống ~15 giây. | `IncidentBriefV1` chưa có mini-series; `incident-war-room-view.tsx:58` giữ draft bằng `useState` và redirect sang `/tickets`. |
| Hỗ trợ nhiều ITSM ngoài Zammad (Jira/ServiceNow) & KMS/Vault tích hợp | Infra / API | Giảm rào cản bán vào ngân hàng/telco đã chuẩn hóa ServiceNow và HashiCorp Vault. | `compose.production.yaml` gắn chặt Zammad + SOPS/age tĩnh. |

---

## 4. Danh sách cụ thể các API nên bổ sung hoặc hoàn thiện

| Endpoint gợi ý | Mục đích thực chiến | Hiện trạng trong repo |
| --- | --- | --- |
| `GET /api/v1/search?q=...&types=asset,rack,incident,ticket,agent` | Global Quick Search (`Ctrl+K`) theo IP, BMC IP, Serial, Asset Tag, Hostname, `Rack-U`, Ticket/Incident ID. | **Chưa có.** Chỉ có `GET /asset-topology/assets?search=` tìm `name` & `manufacturer_serial_number` (`asset-read.controller.ts:86`). |
| `GET /api/v1/asset-topology/rooms/{room_id}/health` | Rollup sức khỏe từng Rack/Asset (firing alerts, active incidents, agent online/offline, `MAINTENANCE`) cho bản đồ 2D & kính AR. | **Chưa có.** `GET /rooms/{room_id}/map` (`rack.controller.ts`) chỉ trả tọa độ tĩnh. |
| `POST/GET/PATCH/DELETE /api/v1/maintenance-windows` | Cửa sổ bảo trì theo lịch (`starts_at`, `ends_at`, `rrule`, scope `site/room/rack/asset`), suppress alert tự động nhưng **vẫn lưu DB kèm `suppressed_by_window_id`**. | **Chưa có.** `ingest-alerts.use-case.ts:113,197` chỉ check manual `MAINTENANCE` state và drop alert. |
| `POST/GET/PATCH/DELETE /api/v1/notifications/channels` & `/routing-rules` | Outbound webhook/paging ra PagerDuty, Slack, Teams, Telegram, Email theo severity & Site/Room + escalation. | **Chưa có.** Chỉ có in-app `GET /api/v1/ticket-notifications`. |
| `GET /api/v1/monitoring/telemetry/query_range` | Read-only PromQL/Loki proxy scoped by `asset_ref` cho War Room & kính Unity AR vẽ sparkline. | **Chưa có.** Ghi nhận thiếu ở `00-unity-integration-guide.md:85`. |
| `POST /api/v1/shift-handovers` & `GET /api/v1/shift-handovers/current` | Snapshot tự động sự cố mở, asset đang lock, ticket ưu tiên cao + ghi chú bàn giao ca. | **Chưa có.** |
| `POST/GET/PATCH/DELETE /api/v1/maintenance-schedules` | Lịch bảo trì phòng ngừa định kỳ (cron/RRULE) tự sinh Ticket & Maintenance Activity. | **Chưa có.** `maintenance.controller.ts` chỉ hỗ trợ activity đơn lẻ gắn `ticket_id`. |
| `GET /api/v1/analytics/sla` & `GET /api/v1/analytics/incidents/export?format=csv\|pdf` | Thống kê MTTR, MTTA, MTBF, tỷ lệ false positive theo Site/Room/Asset và xuất báo cáo định kỳ. | **Chưa có.** |
| `POST /api/v1/asset-topology/assets/bulk` | Bulk import CSV/NetBox, bulk placement, bulk khóa/mở bảo trì cả tủ rack (20–40 server) trong 1 giao dịch audited. | **Chưa có.** `asset-write.controller.ts` chỉ xử lý từng `asset_id`. |
| `GET /api/v1/asset-topology/qr/{value}` *(hoàn thiện)* | Bổ sung `agent_id`, `manufacturer_serial_number`, `active_incident_count`, `firing_alert_count` để quét QR 1 lần đủ dữ liệu. | **Nửa vời.** Thiếu `agent_id` & `serial`, bắt Unity gọi thêm round-trip (`00-unity-integration-guide.md:28`). |
| `GET /api/v1/audit/events/export` *(hoàn thiện)* | Stream xuất toàn bộ audit trong dải ngày (`occurred_from..to`) hỗ trợ `csv`, `ndjson`, `cef`. | **Nửa vời.** `audit.controller.ts:88-129` cắt cụt ở `page_size <= 100`. |
| `GET /api/v1/incidents/{incident_id}/drafts` | Lưu bền vững ticket draft đã chuẩn bị, không mất khi F5 hoặc đổi người trực. | **Chưa có.** `incident-war-room-view.tsx:58` giữ draft trong React `useState`. |
| `POST /api/v1/incidents/bulk-dismiss` & `GET /api/v1/incidents` *(hoàn thiện)* | Xử lý bão alert nhanh; bổ sung filter `room_id`, `rack_id`, `from`, `to`, `search`, `sort` cho Incidents & Alerts. | **Chưa có.** `listIncidentsQuerySchema` & `listAlertsQuerySchema` thiếu search, time range và sort. |

---

## 5. Top 3 điểm mạnh nhất đáng cân nhắc

- **1. Tầng Fleet Manager & Telemetry Agent (`agentctl` + OpAMP + Custom OTel) đạt chuẩn kỹ thuật rất cao:**
  - Hỗ trợ cả Windows (SCM + DPAPI) và Linux (`systemd` + `0600`), có TUI Command Center (`agentctl`), cài đặt 1 dòng.
  - **Mode B remote binary upgrade:** kiểm tra SHA-256, swap `.bak` nguyên tử và tự rollback sau 30s nếu crash.
  - **Bulk Deployment an toàn:** hỗ trợ canary / rolling waves / scheduled rollout / failure threshold / auto-rollback, bảo vệ MANUAL lock (FE bắt gõ `OVERRIDE`), kiểm tra tương thích trước khi đẩy config và tách bạch Control Plane / Data Plane (Fleet chết thì Agent vẫn chạy last-known-good config).
- **2. Thiết kế Bảo mật, Audit & Idempotency bài bản hiếm thấy ở sản phẩm mới:**
  - PKI 3-root mTLS tách biệt Core/Fleet/Ingress, Restate signed requests, NATS command ký HMAC-SHA256 chỉ chạy whitelist (không arbitrary shell execution).
  - Transactional outbox và **`Idempotency-Key` xuyên suốt gần như mọi mutation** ở Fleet, Ticket, Incident, Maintenance.
  - Audit log bất biến có **hash-chain verification (`verify_hash_chain=true`)** và xuất chuẩn SIEM (`NDJSON`/`CEF`) ngay trong `core-backend/src/modules/audit/`.
- **3. Tư duy "Asset-aware + Read-only AI Guardrails" rất đúng bài toán Data Center:**
  - Liên kết liền mạch không gian vật lý (`Site → Room Grid 2D/3D → Rack U → Asset QR → Asset Dependency Graph`) với Telemetry, Incident, Ticket và Maintenance.
  - AI SRE tuyệt đối **read-only**, đóng băng snapshot kèm SHA-256 chống sai lệch online/offline, có deterministic fallback & `abstain`.
  - **Văn hóa kỹ thuật trung thực:** tự audit, xóa baseline ảo `live_r2`, giữ `gate_passed=false` thay vì làm đẹp số liệu — nền tảng rất đáng tin nếu đội ngũ xử lý dứt điểm nhóm **Must-have** ở trên.
