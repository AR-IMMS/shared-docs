# 04 — Đánh giá & Duyệt AI Schedule Proposals

Scheduling Agent hoạt động theo nguyên tắc **100% Proposal-Only**: AI chỉ phân tích đồ thị phụ thuộc tài sản (Asset Graph), lịch sử alert, Change Freeze, các Maintenance Window hiện có và giờ ưu tiên (`preferred_hours`) để đề xuất tối đa **3 khung giờ ứng viên (`candidate_slots`)**. AI **không bao giờ** tự ý tạo Maintenance Window hay khóa thiết bị nếu không có thao tác duyệt của con người.

---

## 1. Hai cách kích hoạt AI gợi ý lịch

### 1.1 Yêu cầu gợi ý theo nhu cầu (`Request Proposal`)
Dùng khi vừa có Incident, Ticket sửa chữa hoặc cần bảo trì một nhóm tài sản cụ thể:
- **Endpoint:** `POST /api/v1/scheduling/proposals/request` (`scheduling:manage`, hỗ trợ `Idempotency-Key`) -> trả về **`202 Accepted`** với trạng thái ban đầu `GENERATING`.
  ```json
  {
    "target_asset_refs": ["asset:tor-r01", "asset:srv-02"],
    "duration_minutes": 60,
    "search_from_utc": "2026-12-29T17:00:00Z",
    "search_to_utc": "2027-01-02T17:00:00Z",
    "urgency": "URGENT",
    "incident_id": "inc-9a12b",
    "ticket_id": 1045
  }
  ```
  - `urgency`: `ROUTINE` | `URGENT`.
  - `incident_id` và `ticket_id` là tùy chọn. Lưu ý: nếu `ticket_id` có giá trị, khi bạn bấm **Approve**, hệ thống sẽ tự tạo **cả Maintenance Window lẫn Maintenance Activity** gắn vào Ticket đó.

### 1.2 Quét chủ động toàn Data Center (`"Run Scan Now"`)
Dùng để AI tìm các cụm alert lặp lại (`recurring_alerts`) và các kỳ PM sắp tới (`upcoming_occurrences`) để gộp nhóm bảo trì (*batch consolidation*):
- **Endpoint:** `POST /api/v1/scheduling/proposals/scan` (`scheduling:manage`, hỗ trợ `Idempotency-Key`) -> trả về **`202 Accepted`** (`{ "scan_id": "scan-...", "triggered_at_utc": "..." }`).
  ```json
  {
    "lookback_days": 14,
    "horizon_days": 7
  }
  ```
  - `lookback_days`: `1..90` (mặc định `14`).
  - `horizon_days`: `1..30` (mặc định `7`).
  - Sau khi scan xong, các proposal mới (nếu có) sẽ xuất hiện trong `GET /api/v1/scheduling/proposals?trigger_source=PROACTIVE_SCAN`.

---

## 2. Đọc hiểu trạng thái Proposal & Cảnh báo Fallback

Lấy danh sách: `GET /api/v1/scheduling/proposals` (`scheduling:read`, lọc theo `status`, `trigger_source`: `ON_DEMAND | PROACTIVE_SCAN | PM_CONFLICT`, `incident_id`).  
Xem chi tiết: `GET /api/v1/scheduling/proposals/{proposal_id}`.

### 2.1 Ý nghĩa các `status` của Proposal

| `status` | Ý nghĩa | Hành động của DC Ops |
|---|---|---|
| `GENERATING` | AI Runtime đang tính toán đồ thị & chấm điểm slot | Chờ vài giây và tải lại (polling) |
| `PROPOSED` | Đã có 1..3 `candidate_slots` hợp lệ | Rà soát slot, thời hạn `expires_at_utc` -> Approve hoặc Reject |
| `ABSTAINED` | AI chủ động từ chối đề xuất (ví dụ không tìm thấy slot nào tránh được Change Freeze/N+1) | Đọc `abstain_reason`, nới rộng khoảng tìm kiếm hoặc Reject |
| `FAILED` | Lỗi gọi AI Runtime hoặc xử lý | Tạo yêu cầu mới (`/request`) hoặc tự lập lịch thủ công |
| `APPROVED` | Đã duyệt thành công | Có thể truy cập `approved_window_id` vừa tạo |
| `REJECTED` | Đã bị DC Ops từ chối | Chỉ xem lịch sử (`rejected_reason`) |
| `EXPIRED` | Quá hạn `expires_at_utc` (TTL mặc định 1440 phút = 24h) | Không thể Approve; bấm request lại nếu vẫn cần |

### 2.2 Cảnh báo `synthesis_mode = DETERMINISTIC_FALLBACK`
Luôn quan sát hai trường `synthesis_mode` và `fallback_reason_code` trên màn hình chi tiết Proposal:
- **`LLM_RAG`:** AI đã tổng hợp giải thích (`rationale`), checklist (`checklist_draft[]`) và trích dẫn runbook (`citations[]`) đầy đủ bằng mô hình ngôn ngữ + RAG.
- **`DETERMINISTIC_FALLBACK`:** Các khung giờ (`candidate_slots`) **vẫn chính xác về mặt toán học/guardrail** do thuật toán xác định (deterministic solver) tính toán, nhưng phần giải thích/checklist do fallback sinh ra vì:
  - `LLM_NOT_CONFIGURED`: Hệ thống chưa cấu hình LLM.
  - `LLM_UNAVAILABLE`: LLM tạm thời gián đoạn hoặc timeout.
  - `LLM_INVALID_OUTPUT`: Đầu ra LLM không đạt schema validation nên bị hệ thống từ chối để đảm bảo an toàn.
- **`ABSTAINED`:** Hệ thống từ chối đưa ra gợi ý.

> **Quy tắc kiểm tra khi thấy badge `DETERMINISTIC_FALLBACK`:** DC Ops vẫn có thể duyệt slot nếu khung giờ hợp lý, nhưng **bắt buộc tự kiểm tra kỹ `checklist_draft[]` và `soft_warnings[]`** trước khi bấm Approve vì không có giải thích ngữ cảnh đầy đủ từ LLM/RAG.

---

## 3. Duyệt (`Approve`) hoặc Từ chối (`Reject`)

### 3.1 Rà soát `candidate_slots[]` trước khi duyệt
Mỗi slot (`slot_index`: `0`, `1`, hoặc `2`) gồm:
- `starts_at_utc`, `ends_at_utc` (hiển thị cho người dùng theo giờ địa phương UTC+7).
- `score`: Điểm ưu tiên slot.
- `blast_radius_count`: Số lượng tài sản/dịch vụ downstream bị ảnh hưởng.
- `soft_warnings[]`: Các cảnh báo mềm (như `OUTSIDE_PREFERRED_HOURS`, `RACK_CONCURRENCY_EXCEEDED`).
- `batch_consolidated_ids[]`: Danh sách alert/occurrence được gộp xử lý cùng lúc trong khung giờ này.

### 3.2 Duyệt 1-click (`Approve`)
- **Endpoint:** `POST /api/v1/scheduling/proposals/{proposal_id}/approve` (`scheduling:manage`, hỗ trợ `Idempotency-Key`) -> `200 OK`
- **Chỉ duyệt được khi:** `status === "PROPOSED"` và chưa quá `expires_at_utc`.
  ```json
  {
    "selected_slot_index": 0,
    "adjusted_starts_at_utc": null,
    "adjusted_ends_at_utc": null,
    "override": null
  }
  ```
- **Tùy chỉnh giờ nhẹ:** Nếu muốn dời giờ của slot đã chọn, truyền `adjusted_starts_at_utc` và/hoặc `adjusted_ends_at_utc`.
- **Xử lý khi gặp `409 SCHEDULING_GUARDRAIL_BLOCKED` lúc Approve:** Từ lúc AI gợi ý đến lúc bạn bấm Approve, nếu có người khác vừa tạo Change Freeze hoặc Maintenance Window mới gây mất N+1, server sẽ trả `409`. Lúc này hãy:
  - Chọn `selected_slot_index` khác, hoặc
  - Gửi kèm `override: { "acknowledgement": "OVERRIDE", "reason": "..." }` (nếu có quyền `scheduling:override`).

### 3.3 Từ chối (`Reject`)
- **Endpoint:** `POST /api/v1/scheduling/proposals/{proposal_id}/reject` (`scheduling:manage`, hỗ trợ `Idempotency-Key`) -> `200 OK`
- Áp dụng được cho Proposal ở trạng thái `PROPOSED` hoặc `ABSTAINED`.
  ```json
  {
    "reason": "Need to bundle with scheduled switch firmware upgrade next week"
  }
  ```
