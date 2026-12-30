# 01 — Xử lý Alert, Triage Incident & Phối hợp AI SRE

Tài liệu hướng dẫn từng bước cho DC Ops Engineer trong quá trình theo dõi alert thời gian thực, lọc nhiễu sự cố (`CANDIDATE`), điều phối điều tra AI SRE, ghi nhận feedback, tạo Ticket Draft và đóng sự cố.

---

## 1. Theo dõi Alert & Luồng sự kiện thời gian thực (SSE)

### 1.1 Kiểm tra Alerts đã chuẩn hóa
- **Endpoint:** `GET /api/v1/monitoring/alerts` (Quyền: `monitoring:read`)
- Khi Grafana bắn webhook về Core, mỗi alert được khử trùng lặp theo `fingerprint`, gán trạng thái liên kết tài sản (`link_status`: `LINKED | UNRESOLVED`) và kiểm tra xem có đang nằm trong khung bảo trì không (`suppression_state`: `NONE | ASSET_MAINTENANCE | SCHEDULED_WINDOW`).
- **Bộ lọc hữu ích khi trực ca:**
  - `status=firing` — chỉ xem alert đang kích hoạt.
  - `link_status=UNRESOLVED` — tìm các alert chưa map được vào Asset trong topology để bổ sung nhãn hoặc kiểm tra asset.
  - `suppression_state=NONE` — ẩn bớt alert đã được suppress bởi Maintenance Window hoặc trạng thái `MAINTENANCE` của Asset.
  - `site_id`, `room_id`, `rack_id`, `asset_ref`, `signal_class` (`metric | log | trace | availability | anomaly`).
  - `from`, `to` (ISO-8601 có offset), `search` (tối đa 128 ký tự), `sort` (`alert_id_asc | last_seen_at_desc | starts_at_desc | severity_desc`).

### 1.2 Theo dõi cập nhật Live qua SSE Stream
- **Endpoint:** `GET /api/v1/incidents/stream` (Quyền: `incident:read`)
- Dashboard giữ kết nối SSE liên tục để nhận các sự kiện:
  - `incident.candidate_created`: Có episode sự cố mới ở trạng thái `CANDIDATE`.
  - `incident.status_changed`: Chuyển trạng thái (ví dụ `CANDIDATE -> OPEN`, `OPEN -> INVESTIGATING`, `RESOLVED -> CLOSED`).
  - `incident.investigation_requested`, `incident.investigation_started`, `incident.investigation_ready`, `incident.investigation_failed`.
  - `incident.recovery_observed`: Tất cả alert liên kết trong sự cố đã chuyển sang `resolved`.
  - `heartbeat`: Nhịp kiểm tra kết nối mỗi **25 giây**.
- Nếu mất mạng tạm thời, gửi header `Last-Event-ID` để server phát lại tối đa **200** sự kiện gần nhất sau `seq` đó.

---

## 2. Triage `CANDIDATE`: Confirm, Dismiss, Bulk Dismiss & Override Severity

Vòng đời trạng thái Incident:

```text
CANDIDATE ──► DISMISSED (kết thúc)
    │
    ▼ (Confirm)
   OPEN ──► INVESTIGATING ──► REMEDIATING ──► VERIFYING ──► RESOLVED ──► CLOSED (kết thúc)
    └─────────────────────────────────────────────────────────▲
```
*(Lưu ý: Từ `OPEN`, `INVESTIGATING`, `REMEDIATING`, hoặc `VERIFYING` đều có thể chuyển thẳng sang `RESOLVED` qua `/resolve`.)*

### Bước 1: Xem chi tiết Candidate trước khi quyết định
- **Endpoint:** `GET /api/v1/incidents/{incident_id}` (`incident:read`)
- Kiểm tra kỹ:
  - `alerts[]`: Danh sách alert gộp trong episode, `occurrence_count`, `starts_at`, `last_seen_at`.
  - `root_asset_ref` và `asset_refs[]`: Tài sản gốc nghi vấn và các tài sản liên quan.
  - `blast_radius_asset_refs[]`: Các node/dịch vụ chịu ảnh hưởng lan truyền theo Asset Graph.
  - `derived_severity` vs `severity`: Mức độ nghiêm trọng tự động tính toán.

### Bước 2A: Loại bỏ nhiễu đơn lẻ hoặc hàng loạt (`Dismiss` / `Bulk Dismiss`)
- **Dismiss 1 Candidate:** `POST /api/v1/incidents/{incident_id}/dismiss` (`incident:manage`)
  ```json
  {
    "reason": "False positive during planned UPS battery self-test"
  }
  ```
- **Bulk Dismiss nhiều Candidate cùng lúc (tối đa 100 ID):** `POST /api/v1/incidents/bulk-dismiss` (`incident:manage`, hỗ trợ `Idempotency-Key`)
  ```json
  {
    "incident_ids": ["inc-001", "inc-002", "inc-003"],
    "reason": "Transient network flap across Rack R02 already recovered"
  }
  ```
  - **Cơ chế partial-success:** Server xử lý từng ID và trả về `200 OK` gồm `dismissed_incident_ids`, `dismissed_count`, `skipped_count` và `skipped[]` (ghi rõ `NOT_FOUND` nếu ID không tồn tại hoặc `STATE_CONFLICT` nếu sự cố không còn ở trạng thái `CANDIDATE`).

### Bước 2B: Xác nhận sự cố thật (`Confirm`)
- **Endpoint:** `POST /api/v1/incidents/{incident_id}/confirm` (`incident:manage`, hỗ trợ `Idempotency-Key`)
  ```json
  {
    "reason": "Confirmed packet loss on core switch tor-r01"
  }
  ```
- Hành vi hệ thống:
  - Chuyển `CANDIDATE -> OPEN`.
  - Nếu biến môi trường `INCIDENT_AUTO_INVESTIGATION_ENABLED=true`, hệ thống **tự động tạo 1 investigation run** (`REQUESTED`) và dispatch sang AI SRE Agent (sau đó tự chuyển `OPEN -> INVESTIGATING`).

### Bước 3: Điều chỉnh Severity (`Override Severity`)
- **Endpoint:** `PATCH /api/v1/incidents/{incident_id}/severity` (`incident:manage`)
- Dùng khi mức `derived_severity` chưa phản ánh đúng tác động kinh doanh thực tế (không dùng được khi Incident đã ở trạng thái kết thúc `DISMISSED` hoặc `CLOSED`):
  ```json
  {
    "severity": "CRITICAL",
    "reason": "Impacting primary database rack power feed A"
  }
  ```
- Sau khi sửa, trường `severity_overridden` chuyển thành `true` và được ghi vào Audit log.

---

## 3. Chạy & Đọc kết quả AI SRE Investigation

AI SRE Agent chạy ở chế độ **Read-Only** (chỉ đọc telemetry/graph, không tự ý sửa hệ thống hay tự tạo Ticket/Maintenance).

### 3.1 Kích hoạt chạy lại điều tra thủ công
- **Endpoint:** `POST /api/v1/incidents/{incident_id}/investigate` (`incident:manage`, hỗ trợ `Idempotency-Key`) -> trả về **`202 Accepted`**.
- **Điều kiện trạng thái:** Incident phải đang ở `OPEN`, `INVESTIGATING`, hoặc `REMEDIATING`.
- Dùng nút **"Retry Investigation"** khi lần chạy trước trong `investigation_runs[]` có `status = FAILED` hoặc `TIMED_OUT`, hoặc khi có alert mới vừa bổ sung vào sự cố.

### 3.2 Đọc báo cáo `investigations[]` trong chi tiết Incident
Khi nhận SSE `incident.investigation_ready`, kiểm tra các trường trọng yếu:
1. `status`: `ok` | `degraded` | `abstain`. Nếu `rag_abstained = true`, đọc `abstain_reason` (AI thiếu tài liệu runbook tham chiếu tin cậy).
2. `hypotheses[]`: Xếp hạng giả thuyết nguyên nhân gốc gồm `root_asset_ref`, `confidence` (`0..1`), `summary`, `evidence_refs[]`.
3. `timeline[]`: Chuỗi bất thường theo thời gian (`asset_ref`, `signal_type`, `signal_name`, `onset_at`, `score`, `deviation`).
4. `missing_data[]`: Các tín hiệu bị thiếu/cũ (`stale | missing_data | partial`, `staleness_s`) — **luôn kiểm tra mục này** để tránh tin tuyệt đối vào RCA khi agent đang mù dữ liệu.
5. `checklist_draft[]`: Gợi ý các bước kiểm tra/khắc phục kèm mức rủi ro `LOW | MEDIUM | HIGH` và `runbook_ref`.

---

## 4. Gửi Feedback để huấn luyện Knowledge Flywheel

Sau khi đã kiểm chứng nguyên nhân thật, DC Ops nên đánh giá chất lượng phân tích của AI SRE:

- **Endpoint:** `POST /api/v1/incidents/{incident_id}/feedback` (`incident:manage`, hỗ trợ `Idempotency-Key`) -> trả về `201 Created`.
- **Payload mẫu:**
  ```json
  {
    "investigation_id": "inv-9b1deb4d",
    "label": "accurate",
    "confirmed_root_cause": "Faulty SFP+ transceiver on tor-r01 port Eth1/48",
    "effective_steps": [
      "Verify optical RX power via telemetry",
      "Replace SFP+ module during maintenance window"
    ],
    "verified_by_engineer": true,
    "notes": "RCA matched physical inspection."
  }
  ```
- **Các giá trị `label` hợp lệ:** `accurate` | `false_positive` | `wrong_rca` | `unhelpful_checklist`.
- **Lưu ý quan trọng:** Chỉ những bản ghi có **`"verified_by_engineer": true`** mới được pipeline hậu kiểm (Learn flywheel) đưa vào kho tri thức vector Qdrant (`incident_cases`) cho các sự cố tương lai.

---

## 5. Tạo & Xem Ticket Drafts

Khi cần bàn giao xử lý chính thức sang quy trình Ticket (Flow 04) / Maintenance Activity:

### 5.1 Tạo Ticket Draft đã rà soát
- **Endpoint:** `POST /api/v1/incidents/{incident_id}/ticket-draft` (`incident:manage`, hỗ trợ `Idempotency-Key`) -> trả về `201 Created`.
- **Điều kiện trạng thái:** Chỉ cho phép khi Incident đang ở trạng thái đã confirm và còn hoạt động (`OPEN`, `INVESTIGATING`, `REMEDIATING`).
- **Payload mẫu:**
  ```json
  {
    "title": "[R01] Replace degraded SFP+ on tor-r01 Eth1/48",
    "description": "AI SRE confirmed RX power drop (-19 dBm). Need physical swap.",
    "asset_ids": ["asset-tor-r01"]
  }
  ```
  *(Nếu không truyền `asset_ids`, hệ thống tự trích xuất các ID từ `asset_refs` có prefix `asset:` trên Incident).*
- Response trả về `draft_id` và `revision` (dùng để promote thành Ticket chính thức ở module Ticket).

### 5.2 Xem danh sách Ticket Drafts của Incident
- **Endpoint:** `GET /api/v1/incidents/{incident_id}/drafts` (`incident:read`)
- Trả về mảng các draft đã lưu theo thứ tự **mới nhất trước**.

---

## 6. Resolve & Close Incident

1. **Resolve (`-> RESOLVED`):** Khi sự cố đã được khắc phục xong (có thể thực hiện từ `OPEN`, `INVESTIGATING`, `REMEDIATING`, hoặc `VERIFYING`):
   - **Endpoint:** `POST /api/v1/incidents/{incident_id}/resolve` (`incident:manage`)
   ```json
   {
     "resolution_summary": "Replaced SFP+ transceiver on tor-r01 Eth1/48; link CRC errors returned to 0."
   }
   ```
   - Nên kiểm tra cờ `recovery_observed: true` (hoặc xác nhận thủ công nếu alert đang trong thời gian chờ tự resolve).
2. **Close (`RESOLVED -> CLOSED`):** Hoàn tất thủ tục đóng hồ sơ sự cố để ghi nhận vào Audit và kho học tập:
   - **Endpoint:** `POST /api/v1/incidents/{incident_id}/close` (`incident:manage`)
   ```json
   {
     "closure_note": "Post-incident review completed and feedback submitted."
   }
   ```
