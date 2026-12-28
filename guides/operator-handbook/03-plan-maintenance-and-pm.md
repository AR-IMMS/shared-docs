# 03 — Lập lịch Maintenance Windows, Change Freeze & Recurring PM

Tài liệu hướng dẫn DC Ops Engineer thiết lập chính sách bảo trì toàn Data Center, tạo vùng đóng băng thay đổi (Change Freeze), kiểm tra xung đột N+1 trước khi tạo Maintenance Window, xử lý vượt rào cản `409`, và vận hành lịch bảo trì phòng ngừa định kỳ (Recurring PM Schedules).

> **Lưu ý về trạng thái Asset:** Tạo Maintenance Window **không** làm đổi `Asset.lifecycle_state` sang `MAINTENANCE`; nó chỉ kích hoạt chế độ triệt tiêu cảnh báo có thời hạn (`SCHEDULED_WINDOW`) và tự động đối soát alert (`reconcile`) sau khi kết thúc.

---

## 1. Cấu hình Single-DC Scheduling Policy

- **Xem Policy hiện tại:** `GET /api/v1/scheduling/policy` (`scheduling:read`)
- **Cập nhật Policy:** `PUT /api/v1/scheduling/policy` (`scheduling:manage`, hỗ trợ `Idempotency-Key`)

Các tham số cấu hình:
- `timezone`: Chỉ đọc (read-only), cấu hình từ `SCHEDULING_DC_TIMEZONE` trên server (mặc định **`Asia/Ho_Chi_Minh`**, UTC+7).
- `preferred_hours[]`: Danh sách khung giờ ưu tiên trong tuần (`day_of_week`: `0`=Chủ Nhật .. `6`=Thứ Bảy, `start_hhmm` < `end_hhmm`, tối đa 28 khung).
- `max_concurrent_windows_per_rack`: Số Maintenance Window tối đa chạy đồng thời trên cùng 1 rack (`1..50`, mặc định `2`).
- `default_lead_time_minutes`: Thời gian tạo trước cho PM (`15..43200`, mặc định `1440` = 24 giờ).
- `proactive_scan_mode`: `DISABLED` | `SCHEDULED` | `MANUAL_ONLY`.
- `proactive_scan_cron`: Biểu thức cron (bắt buộc khi `proactive_scan_mode = SCHEDULED`, ngược lại có thể `null`).

**Ví dụ `PUT /api/v1/scheduling/policy`:**
```json
{
  "preferred_hours": [
    { "day_of_week": 0, "start_hhmm": "01:00", "end_hhmm": "05:00" },
    { "day_of_week": 3, "start_hhmm": "02:00", "end_hhmm": "05:00" }
  ],
  "max_concurrent_windows_per_rack": 2,
  "default_lead_time_minutes": 1440,
  "proactive_scan_mode": "MANUAL_ONLY",
  "proactive_scan_cron": null
}
```

---

## 2. Quản lý Change Freeze (Đóng băng thay đổi)

Change Freeze chặn toàn bộ việc tạo mới hoặc gia hạn Maintenance Window chồng lấn lên phạm vi bị đóng băng (tạo ra `HARD_BLOCK` mã `CHANGE_FREEZE_OVERLAP`).

- **Xem danh sách:** `GET /api/v1/scheduling/change-freezes` (`scheduling:read`, lọc theo `status=ACTIVE|CANCELLED`, `from_utc`, `to_utc`).
- **Tạo Change Freeze:** `POST /api/v1/scheduling/change-freezes` (`scheduling:manage`) -> `201 Created`
  ```json
  {
    "title": "Tet Holiday Production Freeze",
    "reason": "Peak traffic & limited on-site staffing",
    "scope_type": "SITE",
    "scope_ids": ["site-hcm-01"],
    "starts_at_utc": "2027-02-01T17:00:00Z",
    "ends_at_utc": "2027-02-10T17:00:00Z"
  }
  ```
  *(Các `scope_type` hợp lệ: `SITE`, `ROOM`, `RACK`, `ASSET`).*
- **Hủy Change Freeze đang `ACTIVE`:** `POST /api/v1/scheduling/change-freezes/{freeze_id}/cancel` (`scheduling:manage`)
  ```json
  {
    "reason": "Emergency maintenance window authorized by DC Manager"
  }
  ```

---

## 3. Lập & Vận hành Maintenance Window

### Bước 1: Chạy Dry-Run `preview` (Bắt buộc khuyến nghị trước khi tạo)
- **Endpoint:** `POST /api/v1/scheduling/windows/preview` (`scheduling:read`)
  ```json
  {
    "scope_type": "ASSET",
    "scope_ids": ["asset-pdu-01a"],
    "starts_at_utc": "2026-12-29T19:00:00Z",
    "ends_at_utc": "2026-12-29T21:00:00Z",
    "exclude_window_id": null
  }
  ```
  *(Khi chuẩn bị **gia hạn** một window đang có, truyền `exclude_window_id` = ID của chính window đó để không tự xung đột với chính mình).*

Hệ thống trả về `guardrail_decision`, `resolved_asset_refs[]`, `hard_blocks[]` và `soft_warnings[]`:
- **`HARD_BLOCK` (Chặn tạo trừ khi có Override hợp lệ):**
  - `CHANGE_FREEZE_OVERLAP`: Chồng lấn khung Change Freeze đang `ACTIVE`.
  - `REDUNDANCY_N_PLUS_1_LOSS`: Cả hai nguồn cấp dự phòng (`powered_by` hoặc `cooled_by`) cho cùng một thiết bị downstream (`downstream_asset_ref`) cùng lúc rơi vào bảo trì/ngừng hoạt động (ví dụ: bảo trì `PDU-A` trong khi `PDU-B` đang `MAINTENANCE` hoặc nằm trong một window khác trùng giờ).
- **`SOFT_WARNING` (Cho phép tạo, ghi nhận `guardrail_decision = SOFT_WARNING_ACKNOWLEDGED`):**
  - `DIRECT_SCOPE_OVERLAP`, `BLAST_RADIUS_OVERLAP`, `RACK_CONCURRENCY_EXCEEDED`, `OUTSIDE_PREFERRED_HOURS`.

### Bước 2: Tạo Maintenance Window
- **Endpoint:** `POST /api/v1/scheduling/windows` (`scheduling:manage`) -> `201 Created`
  ```json
  {
    "title": "PDU-01A Firmware Upgrade",
    "reason": "Apply critical power metering firmware patch",
    "scope_type": "ASSET",
    "scope_ids": ["asset-pdu-01a"],
    "starts_at_utc": "2026-12-29T19:00:00Z",
    "ends_at_utc": "2026-12-29T21:00:00Z",
    "ticket_id": 1042,
    "incident_id": null,
    "override": null
  }
  ```
  - Nếu `starts_at_utc <= now` (và `ends_at_utc > now`), trạng thái khởi tạo là **`ACTIVE`** ngay lập tức; nếu ở tương lai sẽ là **`SCHEDULED`**.

### Bước 3: Xử lý lỗi xung đột `409 Conflict` (N+1 hoặc Change Freeze)
Nếu gặp `HARD_BLOCK` mà không truyền `override`, API trả về **`409 Conflict`**:
```json
{
  "code": "SCHEDULING_GUARDRAIL_BLOCKED",
  "message": "Loss of N+1 powered_by redundancy for downstream \"asset:srv-01\"",
  "override_eligibility": "REQUIRES_OVERRIDE_PERMISSION",
  "conflicts": [
    {
      "code": "REDUNDANCY_N_PLUS_1_LOSS",
      "severity": "HARD_BLOCK",
      "message": "Loss of N+1 powered_by redundancy for downstream \"asset:srv-01\"",
      "downstream_asset_ref": "asset:srv-01",
      "conflicting_ids": ["win-abc123"],
      "affected_asset_refs": ["asset:pdu-01a", "asset:pdu-01b"]
    }
  ]
}
```
**Cách xử lý cho DC Ops:**
1. **Phương án an toàn (khuyến nghị):** Đổi giờ bảo trì sang lúc nguồn dự phòng (`pdu-01b`) đã hoạt động trở lại (kiểm tra bằng `/windows/preview`).
2. **Phương án khẩn cấp (Override):** Chỉ thực hiện khi đã xác nhận rủi ro mất dự phòng N+1 hoặc đã chuyển tải. Gửi lại request kèm `override` (yêu cầu user có quyền **`scheduling:override`**, nếu thiếu quyền server trả `403 Forbidden`):
   ```json
   "override": {
     "acknowledgement": "OVERRIDE",
     "reason": "Downstream srv-01 has been drained and powered down for emergency swap"
   }
   ```
   *(Lưu ý: `override.reason` bắt buộc tối thiểu **10 ký tự**; `acknowledgement` phải là đúng chuỗi `"OVERRIDE"`).*

### Bước 4: Gia hạn, Kết thúc sớm hoặc Hủy Window
- **Gia hạn (`SCHEDULED` hoặc `ACTIVE`):** `POST /api/v1/scheduling/windows/{window_id}/extend`
  ```json
  {
    "new_ends_at_utc": "2026-12-29T22:00:00Z",
    "reason": "Firmware verification took 30 extra minutes",
    "override": null
  }
  ```
  *(Kiểm tra lại guardrail cho khoảng gia hạn; có thể trả `409` nếu bước sang khung Change Freeze hoặc đụng N+1).*
- **Kết thúc sớm (`ACTIVE -> COMPLETED`):** `POST /api/v1/scheduling/windows/{window_id}/end-early`
  ```json
  { "reason": "Work finished ahead of schedule, device verified healthy" }
  ```
  -> Tự động chạy đối soát lại alert (`reconciled_alert_count`, `reconciled_at_utc`) ngay lập tức.
- **Hủy (`SCHEDULED | ACTIVE -> CANCELLED`):** `POST /api/v1/scheduling/windows/{window_id}/cancel`
  ```json
  { "reason": "Maintenance postponed due to hardware delivery delay" }
  ```
  -> Nếu window đang `ACTIVE`, hệ thống cũng chạy đối soát alert ngay lập tức.

---

## 4. Lập & Quản lý Recurring PM Schedules

Lịch bảo trì phòng ngừa định kỳ dùng chuẩn RRULE (RFC 5545 subset), được tính toán **theo múi giờ `Asia/Ho_Chi_Minh` (UTC+7)**.

### 4.1 Các quy tắc RRULE được hỗ trợ
- `FREQ`: `DAILY` | `WEEKLY` | `MONTHLY` (bắt buộc)
- `INTERVAL`: `1..365` (mặc định `1`)
- `BYDAY`: `SU,MO,TU,WE,TH,FR,SA`
- `BYMONTHDAY`: `1..28` hoặc `-1` (ngày cuối tháng) — không dùng `29, 30, 31`
- `BYHOUR` (`0..23`), `BYMINUTE` (`0..59`) — tính theo giờ Việt Nam (UTC+7)
- `COUNT` (>= 1) hoặc `UNTIL` (UTC ISO hoặc `YYYYMMDDTHHMMSSZ`)
- **Ví dụ hợp lệ:** `FREQ=MONTHLY;INTERVAL=1;BYMONTHDAY=15;BYHOUR=2;BYMINUTE=0` (02:00 sáng ngày 15 hàng tháng giờ VN, tức `19:00Z` ngày 14).

### 4.2 Tạo PM Schedule
- **Endpoint:** `POST /api/v1/scheduling/pm-schedules` (`scheduling:manage`) -> `201 Created`
  ```json
  {
    "title": "Monthly Cooling Unit Filter Inspection",
    "description": "Inspect differential pressure and clean air filters",
    "scope_type": "ROOM",
    "scope_ids": ["room-hcm-01-a"],
    "rrule": "FREQ=MONTHLY;INTERVAL=1;BYMONTHDAY=15;BYHOUR=2;BYMINUTE=0",
    "lead_time_minutes": 1440,
    "duration_minutes": 90,
    "overlap_policy": "SKIP_IF_PREVIOUS_OPEN",
    "window_policy": "AUTO_CREATE",
    "asset_lock_policy": "NONE",
    "checklist_template": [
      {
        "step_id": "step-1",
        "title": "Check filter differential pressure gauge",
        "runbook_ref": "runbook://cooling/crac-filter-check"
      }
    ],
    "default_business_owner_user_id": "usr-ops-lead",
    "default_assignee_user_id": "usr-tech-01",
    "assignee_role": "TECHNICIAN",
    "priority_id": 2
  }
  ```

### 4.3 Cập nhật, Tạm dừng (`PAUSED`) hoặc Lưu trữ (`ARCHIVED`)
- **Endpoint:** `PATCH /api/v1/scheduling/pm-schedules/{schedule_id}` (`scheduling:manage`)
- Cho phép đổi `title`, `description`, `rrule`, `lead_time_minutes`, `duration_minutes`, `overlap_policy`, `window_policy`, `asset_lock_policy`, hoặc `status` (`ACTIVE` | `PAUSED` | `ARCHIVED`).

### 4.4 Theo dõi Occurrences
- **Endpoint:** `GET /api/v1/scheduling/pm-schedules/{schedule_id}/occurrences` (`scheduling:read`)
- Lọc theo `status`:
  - `SCHEDULED`: Đã lên lịch, chưa đến `lead_time_minutes`.
  - `MATERIALIZED`: Đã sinh Ticket/Maintenance Activity (và Window nếu `window_policy = AUTO_CREATE`), có kèm `ticket_id`, `activity_id`, `window_id`.
  - `BLOCKED_CONFLICT`: Đến hạn nhưng dính Change Freeze hoặc mất N+1! Hệ thống lưu `conflict_findings[]` và có thể tự động sinh một AI Proposal (`proposal_id`, `trigger_source = PM_CONFLICT`) để bạn chọn khung giờ thay thế.
  - `SKIPPED_OVERLAP`: Bị bỏ qua do `overlap_policy = SKIP_IF_PREVIOUS_OPEN` khi kỳ trước chưa xong.
  - `OVERDUE`: Quá `due_at_utc` chưa hoàn thành.
  - `COMPLETED`: Đã hoàn tất.
