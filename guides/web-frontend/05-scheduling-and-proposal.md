# 05 — Hướng dẫn tích hợp Web Frontend: Scheduling & AI Proposal Agent (Wave 5)

Tài liệu tích hợp đầy đủ cho toàn bộ `/api/v1/scheduling/*` trong `core-backend` (Wave 5): Scheduling Policy, Change Freezes, Maintenance Windows (bao gồm luồng xử lý N+1 `409` & Override), Recurring PM Schedules (UTC+7 `Asia/Ho_Chi_Minh`), và AI Schedule Proposals.

- **OpenAPI Contract:** [`scheduling-v1.openapi.yaml`](../../contracts/public-api/scheduling-v1.openapi.yaml)
- **Controllers đối chiếu:** 5 controllers trong `core-backend/src/modules/scheduling/presentation/`:
  - `scheduling-policy.controller.ts` (`/api/v1/scheduling/policy`)
  - `change-freeze.controller.ts` (`/api/v1/scheduling/change-freezes`)
  - `maintenance-window.controller.ts` (`/api/v1/scheduling/windows`)
  - `pm-schedule.controller.ts` (`/api/v1/scheduling/pm-schedules`)
  - `schedule-proposal.controller.ts` (`/api/v1/scheduling/proposals`)
- **Tài liệu nền tảng:** [`00-START-HERE.md`](00-START-HERE.md)
- **Sổ tay DC Ops liên quan:** [`03-plan-maintenance-and-pm.md`](../operator-handbook/03-plan-maintenance-and-pm.md), [`04-review-ai-schedule-proposals.md`](../operator-handbook/04-review-ai-schedule-proposals.md).

---

## 1. Quy ước chung, Envelope, Idempotency & RBAC

### 1.1 Meta & Múi giờ
- Mọi response của `/api/v1/scheduling/*` gắn `@ApiSchemaVersion('1.0')` -> `meta.schema_version = "1.0"`.
- **Wire format & Storage:** Toàn bộ timestamps gửi lên và nhận về API là **UTC ISO-8601 (`...Z`)** (field suffix `*_at_utc`).
- **Quy tắc hiển thị & nhập liệu:** Single-DC hoạt động theo múi giờ **`Asia/Ho_Chi_Minh` (UTC+7)** (lấy từ `policy.timezone`). Khi người dùng chọn ngày/giờ hoặc xem lịch PM định kỳ, UI phải convert hiển thị sang `Asia/Ho_Chi_Minh` (UTC+7) và gắn nhãn múi giờ rõ ràng (`UTC+7`).

### 1.2 Idempotency-Key
- Tất cả các mutation (`PUT`, `POST`, `PATCH`) đều hỗ trợ header `Idempotency-Key` (tối đa 255 ký tự, TTL **24 giờ**).
- Dùng lại `Idempotency-Key` với payload khác sẽ trả về **`409 Conflict`** (`code: "IDEMPOTENCY_CONFLICT"`).

### 1.3 RBAC Permissions

| Permission | Nhóm endpoint | Role mặc định |
|---|---|---|
| `scheduling:read` | Tất cả `GET` + `POST /api/v1/scheduling/windows/preview` | `IT_ADMIN`, `OPERATOR`, `TECHNICIAN` |
| `scheduling:manage` | `PUT /policy`, `POST /change-freezes*`, `POST /windows` & lifecycle, `POST/PATCH /pm-schedules*`, `POST /proposals/request|scan|approve|reject` | `IT_ADMIN`, `OPERATOR` |
| `scheduling:override` | Vượt `HARD_BLOCK` (`CHANGE_FREEZE_OVERLAP`, `REDUNDANCY_N_PLUS_1_LOSS`) khi tạo/extend Window hoặc approve Proposal | `IT_ADMIN` (hoặc `OPERATOR` được cấp additive grant) |

---

## 2. Single-DC Scheduling Policy (`/api/v1/scheduling/policy`)

| Method & Path | Permission | Mô tả |
|---|---|---|
| `GET /api/v1/scheduling/policy` | `scheduling:read` | Lấy singleton policy (tự tạo mặc định nếu chưa có trong DB) |
| `PUT /api/v1/scheduling/policy` | `scheduling:manage` | Cập nhật toàn bộ cấu hình policy |

### Ví dụ `GET` Response `200 OK` & `PUT` Request Body
```json
{
  "data": {
    "policy_id": "pol-default",
    "timezone": "Asia/Ho_Chi_Minh",
    "preferred_hours": [
      { "day_of_week": 0, "start_hhmm": "02:00", "end_hhmm": "05:00" },
      { "day_of_week": 6, "start_hhmm": "02:00", "end_hhmm": "05:00" }
    ],
    "max_concurrent_windows_per_rack": 2,
    "default_lead_time_minutes": 1440,
    "proactive_scan_mode": "MANUAL_ONLY",
    "proactive_scan_cron": null,
    "updated_by": "usr-admin-01",
    "updated_at_utc": "2026-12-28T09:00:00.000Z"
  },
  "meta": { "request_id": "req_01JEXAMPLE", "schema_version": "1.0" }
}
```

**Validation Rules cho `PUT` (chỉ gửi 5 trường cấu hình, không gửi `policy_id` hay `timezone`):**
- `preferred_hours` (max 28 items): `day_of_week` (`0..6`, `0` = Chủ Nhật), `start_hhmm` & `end_hhmm` khớp `/^([01]\d|2[0-3]):[0-5]\d$/`, và `start_hhmm < end_hhmm`.
- `max_concurrent_windows_per_rack`: `1..50`.
- `default_lead_time_minutes`: `15..43200`.
- `proactive_scan_mode`: `DISABLED | SCHEDULED | MANUAL_ONLY`.
- `proactive_scan_cron`: `string | null` (bắt buộc non-empty khi `proactive_scan_mode === "SCHEDULED"`, nếu thiếu trả `400 VALIDATION_ERROR`).

---

## 3. Change Freezes (`/api/v1/scheduling/change-freezes`)

| Method & Path | Permission | Query / Body | Status |
|---|---|---|---|
| `GET /api/v1/scheduling/change-freezes` | `scheduling:read` | Query: `cursor`, `page_size` (`1..100`), `status` (`ACTIVE \| CANCELLED`), `from_utc`, `to_utc` | `200` |
| `GET /api/v1/scheduling/change-freezes/{freeze_id}` | `scheduling:read` | Path `freeze_id`: `^frz-[A-Za-z0-9_-]+$` | `200`, `404` |
| `POST /api/v1/scheduling/change-freezes` | `scheduling:manage` | Body: `{ title, reason, scope_type, scope_ids, starts_at_utc, ends_at_utc }` | `201`, `400`, `409` |
| `POST /api/v1/scheduling/change-freezes/{freeze_id}/cancel` | `scheduling:manage` | Body: `{ "reason": string }` (`1..2000`) | `200`, `404`, `409` |

- `scope_type`: `SITE | ROOM | RACK | ASSET`, `scope_ids`: `1..100` IDs.
- `ends_at_utc` phải sau `starts_at_utc`.
- Chỉ `ACTIVE` mới hủy được (`CANCELLED` -> `409 STATE_CONFLICT`).

---

## 4. Maintenance Windows & N+1 `409` Override UI Flow (`/api/v1/scheduling/windows`)

### 4.1 Danh sách Endpoints

| Method & Path | Permission | Query / Body | Status |
|---|---|---|---|
| `GET /api/v1/scheduling/windows` | `scheduling:read` | Query: `cursor`, `page_size`, `site_id`, `room_id`, `rack_id`, `asset_id`, `status` (`SCHEDULED \| ACTIVE \| COMPLETED \| CANCELLED`), `from_utc`, `to_utc` | `200` |
| `GET /api/v1/scheduling/windows/{window_id}` | `scheduling:read` | Path `window_id`: `^win-[A-Za-z0-9_-]+$` | `200`, `404` |
| `POST /api/v1/scheduling/windows/preview` | `scheduling:read` | Body: `{ scope_type, scope_ids, starts_at_utc, ends_at_utc, exclude_window_id? }` | `200`, `400` |
| `POST /api/v1/scheduling/windows` | `scheduling:manage` | Body: `CreateMaintenanceWindowRequest` | `201`, `400`, `403`, **`409`** |
| `POST /api/v1/scheduling/windows/{window_id}/extend` | `scheduling:manage` | Body: `{ new_ends_at_utc, reason, override? }` | `200`, `400`, `403`, `404`, **`409`** |
| `POST /api/v1/scheduling/windows/{window_id}/end-early` | `scheduling:manage` | Body: `{ "reason": string }` (chỉ `ACTIVE`/`SCHEDULED`) | `200`, `404`, `409` |
| `POST /api/v1/scheduling/windows/{window_id}/cancel` | `scheduling:manage` | Body: `{ "reason": string }` (chỉ `SCHEDULED`/`ACTIVE`) | `200`, `404`, `409` |

### 4.2 Dry-Run `preview` trước khi submit

Gọi `POST /api/v1/scheduling/windows/preview` khi người dùng chọn scope & khung giờ trên form (debounce hoặc nút "Check Guardrails"):
- **Request:**
```json
{
  "scope_type": "ASSET",
  "scope_ids": ["pdu-01a"],
  "starts_at_utc": "2026-12-29T19:00:00Z",
  "ends_at_utc": "2026-12-29T21:00:00Z",
  "exclude_window_id": null
}
```
- **Response `200 OK`:**
```json
{
  "data": {
    "guardrail_decision": "SOFT_WARNING_ACKNOWLEDGED",
    "resolved_asset_refs": ["asset:pdu-01a"],
    "hard_blocks": [],
    "soft_warnings": [
      {
        "code": "OUTSIDE_PREFERRED_HOURS",
        "severity": "SOFT_WARNING",
        "message": "Scheduled interval falls outside DC preferred maintenance hours (Asia/Ho_Chi_Minh)",
        "downstream_asset_ref": null,
        "conflicting_ids": [],
        "affected_asset_refs": ["asset:pdu-01a"]
      }
    ]
  },
  "meta": { "request_id": "req_01JEXAMPLE", "schema_version": "1.0" }
}
```
- Hiển thị `soft_warnings[]` dưới dạng banner cảnh báo màu vàng (không chặn tạo).
- Nếu `hard_blocks.length > 0` (`CHANGE_FREEZE_OVERLAP` hoặc `REDUNDANCY_N_PLUS_1_LOSS`), hiển thị panel cảnh báo đỏ chi tiết `downstream_asset_ref`, `conflicting_ids[]`, `affected_asset_refs[]`.

### 4.3 Luồng xử lý `409 GuardrailConflict` & Override trên UI

Ngay cả khi UI đã preview, race condition vẫn có thể xảy ra lúc gọi `POST /windows` hoặc `POST /windows/{id}/extend`. Luôn xử lý **`409 Conflict`** khi `error.code === "SCHEDULING_GUARDRAIL_BLOCKED"`:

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
      "conflicting_ids": ["win-01J9OTHER"],
      "affected_asset_refs": ["asset:pdu-01a", "asset:pdu-01b"]
    }
  ]
}
```

**Flow UX chuẩn trên Frontend:**
1. Kiểm tra `error.code === "SCHEDULING_GUARDRAIL_BLOCKED"` (phân biệt với `IDEMPOTENCY_CONFLICT` và `STATE_CONFLICT`).
2. Render modal cảnh báo liệt kê từng phần tử trong `conflicts[]` (highlight `downstream_asset_ref` nếu là lỗi N+1, hoặc ID Change Freeze trong `conflicting_ids`).
3. Kiểm tra `error.override_eligibility === "REQUIRES_OVERRIDE_PERMISSION"`:
   - Nếu user **có** quyền `scheduling:override` trong `effective_permissions`: hiển thị option **"Override Guardrail"** kèm textarea bắt buộc nhập `override.reason` (**tối thiểu 10 ký tự**, tối đa 1000). Khi user xác nhận, gọi lại API với **cùng payload** (nhớ tạo `Idempotency-Key` **mới** vì payload đã thay đổi!) và đính kèm:
     ```json
     "override": {
       "acknowledgement": "OVERRIDE",
       "reason": "Downstream srv-01 drained to secondary cluster prior to PDU work"
     }
     ```
   - Nếu user **không có** `scheduling:override` (hoặc nhận `403 FORBIDDEN` khi submit): ẩn/disable nút Override và hướng dẫn đổi giờ hoặc liên hệ `IT_ADMIN`.

---

## 5. Recurring PM Schedules (`/api/v1/scheduling/pm-schedules`)

### 5.1 Danh sách Endpoints

| Method & Path | Permission | Query / Body | Status |
|---|---|---|---|
| `GET /api/v1/scheduling/pm-schedules` | `scheduling:read` | Query: `cursor`, `page_size`, `status` (`ACTIVE \| PAUSED \| ARCHIVED`) | `200` |
| `GET /api/v1/scheduling/pm-schedules/{schedule_id}` | `scheduling:read` | Path `schedule_id`: `^pms-[A-Za-z0-9_-]+$` | `200`, `404` |
| `POST /api/v1/scheduling/pm-schedules` | `scheduling:manage` | Body: `CreatePmScheduleRequest` | `201`, `400`, `409` |
| `PATCH /api/v1/scheduling/pm-schedules/{schedule_id}` | `scheduling:manage` | Body: `UpdatePmScheduleRequest` | `200`, `400`, `404`, `409` |
| `GET /api/v1/scheduling/pm-schedules/{schedule_id}/occurrences` | `scheduling:read` | Query: `cursor`, `page_size`, `status` (`SCHEDULED \| MATERIALIZED \| BLOCKED_CONFLICT \| SKIPPED_OVERLAP \| OVERDUE \| COMPLETED`) | `200`, `404` |

### 5.2 Hiển thị RRULE & Thời gian theo UTC+7 (`Asia/Ho_Chi_Minh`)

Backend (`rrule-calculator.ts`) đánh giá RRULE theo múi giờ **`Asia/Ho_Chi_Minh` (UTC+7)** với subset chuẩn sau:
- `FREQ`: `DAILY | WEEKLY | MONTHLY`
- `INTERVAL`: `1..365`
- `BYDAY`: `SU,MO,TU,WE,TH,FR,SA`
- `BYMONTHDAY`: `1..28` hoặc `-1` (ngày cuối tháng — không cho `29..31` để tránh lệch tháng)
- `BYHOUR`: `0..23`, `BYMINUTE`: `0..59` (**giờ địa phương DC UTC+7**, không phải giờ UTC!)
- `COUNT` / `UNTIL`

**Lưu ý UI/Validation:**
- Form builder RRULE nên cho người dùng chọn trực tiếp theo **giờ VN (UTC+7)** và gắn chú thích *"Lịch định kỳ chạy theo múi giờ Data Center: Asia/Ho_Chi_Minh (UTC+7)"*.
- Các trường `next_run_at_utc`, `scheduled_start_at_utc`, `scheduled_end_at_utc`, `due_at_utc` trả về từ API vẫn là UTC (`Z`) -> dùng formatter `timeZone: 'Asia/Ho_Chi_Minh'` (`Intl.DateTimeFormat`) để hiển thị đúng giờ VN bất kể trình duyệt user đang đặt ở timezone nào.

### 5.3 Ví dụ `POST /api/v1/scheduling/pm-schedules` & Occurrences

```json
{
  "title": "Monthly UPS Battery Impedance Check",
  "description": "Quarterly/Monthly cell resistance measurement",
  "scope_type": "RACK",
  "scope_ids": ["rack-r01"],
  "rrule": "FREQ=MONTHLY;INTERVAL=1;BYMONTHDAY=1;BYHOUR=2;BYMINUTE=0",
  "lead_time_minutes": 1440,
  "duration_minutes": 60,
  "overlap_policy": "SKIP_IF_PREVIOUS_OPEN",
  "window_policy": "AUTO_CREATE",
  "asset_lock_policy": "NONE",
  "checklist_template": [
    { "step_id": "step-1", "title": "Measure battery string voltage", "runbook_ref": "runbook://ups/impedance" }
  ],
  "default_business_owner_user_id": "usr-ops-01",
  "default_assignee_user_id": "usr-tech-01",
  "assignee_role": "TECHNICIAN",
  "priority_id": 2
}
```

Khi render danh sách Occurrences (`GET .../occurrences`), xử lý trạng thái:
- `MATERIALIZED`: Hiển thị link tới `ticket_id`, `activity_id`, và `window_id` (nếu có).
- `BLOCKED_CONFLICT`: Hiển thị cảnh báo từ `conflict_findings[]` và nếu `proposal_id !== null`, gắn nút **"Review AI Alternative Proposal"** điều hướng tới `/scheduling/proposals/{proposal_id}`.

---

## 6. AI Schedule Proposals (`/api/v1/scheduling/proposals`)

| Method & Path | Permission | Mô tả | Status |
|---|---|---|---|
| `GET /api/v1/scheduling/proposals` | `scheduling:read` | Query: `cursor`, `page_size`, `status` (`GENERATING \| PROPOSED \| ABSTAINED \| APPROVED \| REJECTED \| EXPIRED \| FAILED`), `trigger_source` (`ON_DEMAND \| PROACTIVE_SCAN \| PM_CONFLICT`), `incident_id` | `200` |
| `GET /api/v1/scheduling/proposals/{proposal_id}` | `scheduling:read` | Path `proposal_id`: `^prp-[A-Za-z0-9_-]+$` | `200`, `404` |
| `POST /api/v1/scheduling/proposals/request` | `scheduling:manage` | Yêu cầu AI gợi ý on-demand (`GENERATING`) | **`202`**, `400` |
| `POST /api/v1/scheduling/proposals/scan` | `scheduling:manage` | "Run Scan Now" (`{ lookback_days?: 1..90, horizon_days?: 1..30 }`) | **`202`**, `400` |
| `POST /api/v1/scheduling/proposals/{proposal_id}/approve` | `scheduling:manage` | 1-click approve tạo Maintenance Window (+ Activity nếu có `ticket_id`) | `200`, `400`, `403`, `404`, **`409`** |
| `POST /api/v1/scheduling/proposals/{proposal_id}/reject` | `scheduling:manage` | Body: `{ "reason": string }` | `200`, `404`, `409` |

> `POST /api/v1/scheduling/proposals/callback` được bảo vệ bởi `SchedulingAgentTokenGuard` (dành riêng cho AI Runtime, Frontend không gọi).

### 6.1 Polling trạng thái `GENERATING` & Request/Scan Payloads

1. **On-Demand Request (`POST /proposals/request` -> `202 Accepted`):**
   ```json
   {
     "target_asset_refs": ["asset:tor-r01"],
     "duration_minutes": 60,
     "search_from_utc": "2026-12-29T17:00:00Z",
     "search_to_utc": "2027-01-02T17:00:00Z",
     "urgency": "URGENT",
     "incident_id": "inc-01J9ABC",
     "ticket_id": 1045
   }
   ```
   Response trả về `ScheduleProposal` với `status: "GENERATING"`. Frontend poll `GET /api/v1/scheduling/proposals/{proposal_id}` (ví dụ mỗi 2–3s) cho đến khi `status` thoát khỏi `GENERATING` (`PROPOSED | ABSTAINED | FAILED`).
2. **Proactive Scan (`POST /proposals/scan` -> `202 Accepted`):**
   ```json
   { "lookback_days": 14, "horizon_days": 7 }
   ```
   Response trả `{ "data": { "scan_id": "scan-...", "triggered_at_utc": "..." }, "meta": ... }`. Sau đó UI refresh/poll `GET /api/v1/scheduling/proposals?trigger_source=PROACTIVE_SCAN`.

### 6.2 Các thành phần UI bắt buộc trên Proposal Detail

1. **Badge cảnh báo `synthesis_mode` & `fallback_reason_code`:**
   - Khi `synthesis_mode === "DETERMINISTIC_FALLBACK"`, hiển thị **Warning Banner/Badge** rõ ràng kèm lý do từ `fallback_reason_code`:
     - `LLM_NOT_CONFIGURED`: *"AI LLM chưa được cấu hình — khung giờ được tính bởi bộ giải xác định (deterministic solver)."*
     - `LLM_UNAVAILABLE`: *"AI LLM tạm gián đoạn — vui lòng kiểm tra kỹ checklist và ghi chú trước khi duyệt."*
     - `LLM_INVALID_OUTPUT`: *"Đầu ra LLM không đạt kiểm định schema — đã chuyển về kết quả fallback an toàn."*
   - Khi `status === "ABSTAINED"` (`synthesis_mode === "ABSTAINED"`), hiển thị `abstain_reason` và nút "Request Again" với khoảng thời gian rộng hơn.
2. **Expiry Countdown (`expires_at_utc`):**
   - Hiển thị đồng hồ đếm ngược đến `expires_at_utc` (mặc định TTL 24 giờ kể từ lúc tạo).
   - Nếu `now > expires_at_utc` (hoặc `status === "EXPIRED"`), **khóa nút Approve** (vì server sẽ từ chối với `409 STATE_CONFLICT`).
3. **Chọn Slot & 1-Click Approve (`POST /proposals/{proposal_id}/approve`):**
   - Cho chọn `selected_slot_index` (`0 | 1 | 2`), hiển thị `score`, `blast_radius_count`, `soft_warnings[]`, `batch_consolidated_ids[]`, cùng `checklist_draft[]` và `citations[]`.
   - Hỗ trợ tùy chọn chỉnh nhẹ `adjusted_starts_at_utc` / `adjusted_ends_at_utc` (hoặc gửi `null`).
   ```json
   {
     "selected_slot_index": 0,
     "adjusted_starts_at_utc": null,
     "adjusted_ends_at_utc": null,
     "override": null
   }
   ```
   - **Xử lý `409 SCHEDULING_GUARDRAIL_BLOCKED` khi Approve:** Áp dụng đúng flow Override ở **Mục 4.3** (mở modal xác nhận N+1 / Change Freeze và gửi lại kèm `override` nếu user có quyền `scheduling:override`).
