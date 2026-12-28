# Business Flow 06 — Lập lịch Bảo trì & Bảo trì Định kỳ (Scheduling & Recurring PM)

> **Loại tài liệu:** Tài liệu nghiệp vụ dùng chung (đối chiếu trực tiếp mã nguồn & OpenAPI contract)  
> **Phạm vi Domain:** `scheduling` (`core-backend/src/modules/scheduling/`)  
> **Contract tham chiếu:** `core-backend/docs/shared/contracts/public-api/scheduling-v1.openapi.yaml`  
> **Chủ thể chính:** Operator (`scheduling:manage`), IT Admin (`scheduling:manage` + `scheduling:override`), Technician (`scheduling:read`)  
> **Luồng liên quan:** Flow 01 — Asset & Topology; Flow 03 — Monitoring & Alert Suppression; Flow 04 — Ticket Management; Flow 05 — Maintenance; Flow 07 — AI Scheduling Proposals

---

## 1. Mục tiêu nghiệp vụ & Các bất biến cốt lõi

Module `scheduling` cho phép đội ngũ vận hành lên kế hoạch bảo trì có kiểm soát trên Data Center, ngăn ngừa rủi ro sập dịch vụ do trùng lịch hoặc mất dự phòng điện/làm mát (`N+1`), đồng thời tự động hóa việc lập lịch bảo trì phòng ngừa định kỳ (Preventive Maintenance — PM).

Các bất biến thiết kế được khóa trong mã nguồn:

1. **Single-DC Timezone Policy:** Toàn bộ phép tính lịch định kỳ (`RRULE`) và khung giờ ưu tiên (`preferred_hours`) được đánh giá theo **một múi giờ Data Center duy nhất** (`SCHEDULING_DC_TIMEZONE`, mặc định `Asia/Ho_Chi_Minh`, cố định `UTC+7`). Toàn bộ dữ liệu lưu trữ trong DB và giao tiếp qua API bắt buộc dùng chuẩn **UTC (`ISO-8601 Z`)**.
2. **Tách biệt Suppression Window và Asset Lock:** `MaintenanceWindow` chỉ kiểm soát việc **tạm nén cảnh báo theo thời gian (`SCHEDULED_WINDOW`)** trong `monitoring` và **không tự động thay đổi `Asset.lifecycle_state`**. Việc khóa vật lý Asset sang `MAINTENANCE` thuộc quyền quyết định của `MaintenanceActivity` (`asset_lock_policy: 'LOCK_ON_START'`).
3. **Ngữ nghĩa tường minh (No Boolean Traps):** Các chính sách dùng enum rõ ràng có khả năng mở rộng (`guardrail_decision`, `window_policy`, `asset_lock_policy`, `overlap_policy`, `proactive_scan_mode`, `override.acknowledgement = 'OVERRIDE'`).
4. **Kiểm toán & Idempotency:** Mọi thao tác ghi nhận qua API đều hỗ trợ `Idempotency-Key`, thực thi trong `UnitOfWork`, phát outbox event và ghi nhận `AuditFactV2`.

---

## 2. Single-DC Scheduling Policy & Change Freeze

### 2.1 Single-DC Scheduling Policy (`GET / PUT /api/v1/scheduling/policy`)

Hệ thống quản lý một bản ghi cấu hình đơn (`pol-default`). Khi chưa được cập nhật, `createDefaultSchedulingPolicy` khởi tạo giá trị mặc định:

| Trường cấu hình | Giá trị mặc định trong code | Ý nghĩa nghiệp vụ |
| --- | --- | --- |
| `timezone` | `Asia/Ho_Chi_Minh` | Múi giờ chuẩn của DC để đối chiếu `preferred_hours` và `RRULE`. |
| `preferred_hours` | T2–CN (day `0..6`): `02:00` – `05:00` | Khung giờ bảo trì ưu tiên theo giờ DC (`start_hhmm < end_hhmm`). Các cửa sổ bảo trì rơi ra ngoài khung giờ này sẽ nhận cảnh báo mềm `OUTSIDE_PREFERRED_HOURS`. |
| `max_concurrent_windows_per_rack` | `2` (giới hạn `1..50`) | Số Maintenance Window tối đa được phép chạy đồng thời trên cùng một `rack`. Vượt ngưỡng phát sinh cảnh báo mềm `RACK_CONCURRENCY_EXCEEDED`. |
| `default_lead_time_minutes` | `1440` (24 giờ; `15..43200`) | Thời gian dẫn mặc định trước khi một kỳ bảo trì được materialize. |
| `proactive_scan_mode` | `MANUAL_ONLY` (`DISABLED` \| `SCHEDULED` \| `MANUAL_ONLY`) | Chế độ quét chủ động AI Scheduling; nếu đặt `SCHEDULED` thì **bắt buộc** cung cấp `proactive_scan_cron`. |

- Quyền truy cập: `GET` yêu cầu `scheduling:read`; `PUT` yêu cầu `scheduling:manage`.

### 2.2 Change Freeze (`/api/v1/scheduling/change-freezes`)

Change Freeze dùng để phong tỏa thay đổi trong các giai đoạn nhạy cảm (cao điểm, sự kiện, kiểm toán hạ tầng):

- **Phạm vi (`scope_type`):** `SITE` | `ROOM` | `RACK` | `ASSET`, kèm danh sách `scope_ids` (`1..100` phần tử) và khoảng `[starts_at_utc, ends_at_utc]` (`ends_at_utc > starts_at_utc`).
- **Trạng thái (`ChangeFreezeStatus`):** `ACTIVE` → `CANCELLED` (qua `POST /api/v1/scheduling/change-freezes/:freeze_id/cancel` kèm `reason` bắt buộc).
- **Tác động:** Mọi `MaintenanceWindow` giao cắt thời gian và phạm vi tài sản với Change Freeze `ACTIVE` đều bị chặn bởi **HARD_BLOCK (`CHANGE_FREEZE_OVERLAP`)**.

---

## 3. Bộ kiểm tra Guardrails & Cơ chế N+1 Redundancy

Trước khi tạo mới, gia hạn (`extend`), materialize PM (`AUTO_CREATE`) hoặc kiểm tra thử (`preview`), `evaluateWindowGuardrails` (`conflict-evaluator.ts`) phân giải `scope_type` + `scope_ids` qua cạnh `contains` của `AssetGraph` thành `resolved_asset_refs`, sau đó đánh giá 6 luật:

| Mức độ | Mã lỗi (`GuardrailFindingCode`) | Điều kiện phát hiện trong code | Hành vi hệ thống |
| --- | --- | --- | --- |
| `HARD_BLOCK` | `CHANGE_FREEZE_OVERLAP` | Khoảng thời gian và `resolved_asset_refs` (hoặc scope trực tiếp) chồng lấn với Change Freeze `ACTIVE`. | **Chặn** (`409 SCHEDULING_GUARDRAIL_BLOCKED`, `override_eligibility: REQUIRES_OVERRIDE_PERMISSION`). Chỉ cho phép tiếp tục nếu có `override` từ người dùng có quyền `scheduling:override`. |
| `HARD_BLOCK` | `REDUNDANCY_N_PLUS_1_LOSS` | Trên đồ thị `powered_by` hoặc `cooled_by`: một tài sản downstream có `>= 2` nguồn cấp (supply parents), nhưng toàn bộ nguồn cấp còn lại (siblings) cũng nằm trong target scope, đang ở trạng thái `MAINTENANCE`, hoặc bị che phủ bởi một window `SCHEDULED`/`ACTIVE` chồng lấn thời gian → mất dự phòng N+1. | **Chặn** (`409 SCHEDULING_GUARDRAIL_BLOCKED`). Chỉ cho phép đi tiếp nếu có `override` hợp lệ từ `IT_ADMIN` (`scheduling:override`). |
| `SOFT_WARNING` | `DIRECT_SCOPE_OVERLAP` | Trùng trực tiếp `resolved_asset_refs` với một window `SCHEDULED`/`ACTIVE` khác. | Cho phép tạo/gia hạn, gán `guardrail_decision = 'SOFT_WARNING_ACKNOWLEDGED'`. |
| `SOFT_WARNING` | `BLAST_RADIUS_OVERLAP` | Tài sản mục tiêu có quan hệ `runs_on` hoặc `depends_on` giao với phạm vi của window `SCHEDULED`/`ACTIVE` khác. | Cho phép đi tiếp với `SOFT_WARNING_ACKNOWLEDGED`. |
| `SOFT_WARNING` | `RACK_CONCURRENCY_EXCEEDED` | Tổng số window đồng thời trên cùng `rack` vượt quá `max_concurrent_windows_per_rack`. | Cho phép đi tiếp với `SOFT_WARNING_ACKNOWLEDGED`. |
| `SOFT_WARNING` | `OUTSIDE_PREFERRED_HOURS` | Khoảng bảo trì nằm ngoài `preferred_hours` theo múi giờ DC (`dc_timezone`) hoặc vắt qua ngày. | Cho phép đi tiếp với `SOFT_WARNING_ACKNOWLEDGED`. |

### Chính sách Override của `IT_ADMIN`

- Khi gặp `HARD_BLOCK`, người dùng phải gửi kèm object `override: { acknowledgement: "OVERRIDE", reason: "<tối thiểu 10 ký tự>" }`.
- Backend kiểm tra quyền `scheduling:override` trong `principal.effectivePermissions`:
  - Thiếu `override` → `409 Conflict` (`SCHEDULING_GUARDRAIL_BLOCKED`).
  - Có `override` nhưng người dùng là `OPERATOR` / `TECHNICIAN` (không có `scheduling:override`) → `403 Forbidden` (`SchedulingOverrideForbiddenError`).
  - Có quyền `scheduling:override` (`IT_ADMIN`) → Cho phép thực thi, đặt `guardrail_decision = 'HARD_BLOCK_OVERRIDDEN'`, lưu `override_reason` và ghi audit riêng `SCHEDULING_HARD_BLOCK_OVERRIDDEN`.

---

## 4. Vòng đời Maintenance Window (`/api/v1/scheduling/windows`)

```mermaid
stateDiagram-v2
    [*] --> SCHEDULED: Tạo với starts_at_utc > now
    [*] --> ACTIVE: Tạo với starts_at_utc <= now
    SCHEDULED --> ACTIVE: Restate timer đạt starts_at_utc
    SCHEDULED --> COMPLETED: end-early
    SCHEDULED --> CANCELLED: cancel
    ACTIVE --> COMPLETED: Restate timer đạt ends_at_utc hoặc end-early
    ACTIVE --> CANCELLED: cancel (kích hoạt reconciliation)
    COMPLETED --> [*]
    CANCELLED --> [*]
```

### Các thao tác chính trên Maintenance Window

| Endpoint | Quyền | Hành vi nghiệp vụ & Tích hợp Restate / Monitoring |
| --- | --- | --- |
| `GET /api/v1/scheduling/windows`<br/>`GET /api/v1/scheduling/windows/:window_id` | `scheduling:read` | Liệt kê (lọc theo `site_id`, `room_id`, `rack_id`, `asset_id`, `status`, `from_utc`, `to_utc`) và xem chi tiết window (bao gồm `resolved_asset_refs`, `suppressed_alert_count`, `reconciled_alert_count`, `reconciled_at_utc`). |
| `POST /api/v1/scheduling/windows/preview` | `scheduling:read` | **Dry-run:** Không tạo dữ liệu, trả về ngay `guardrail_decision`, `resolved_asset_refs`, `hard_blocks[]`, `soft_warnings[]` để UI hiển thị cảnh báo trước khi gửi lệnh tạo. |
| `POST /api/v1/scheduling/windows` | `scheduling:manage` (+ `scheduling:override` nếu có hard block) | Tạo Window (`source: 'MANUAL'` \| `'PM_SCHEDULE'` \| `'PROPOSAL'`), phát `scheduling.window.created`, đồng thời submit `MaintenanceWindowWorkflow` lên Restate để tự động kích hoạt (`activate`) và tự động đóng (`completeFromTimer`) đúng hạn. |
| `POST /api/v1/scheduling/windows/:window_id/extend` | `scheduling:manage` (+ `scheduling:override` nếu có hard block) | Gia hạn `new_ends_at_utc` (phải lớn hơn `ends_at_utc` hiện tại) cho window ở trạng thái `SCHEDULED` hoặc `ACTIVE`. Đánh giá lại toàn bộ guardrails cho khoảng thời gian mới và gửi signal `extend` tới Restate workflow. |
| `POST /api/v1/scheduling/windows/:window_id/end-early` | `scheduling:manage` | Kết thúc sớm window (`SCHEDULED` hoặc `ACTIVE` → `COMPLETED`, cập nhật `ends_at_utc = now` nếu chưa qua), gửi signal `end_early`, phát `scheduling.window.completed` và kích hoạt `ReconcileClosedWindowUseCase` trong `monitoring`. |
| `POST /api/v1/scheduling/windows/:window_id/cancel` | `scheduling:manage` | Hủy window (`SCHEDULED` hoặc `ACTIVE` → `CANCELLED`), gửi signal `cancel`. Nếu window trước đó đang `ACTIVE`, hệ thống **vẫn kích hoạt `reconcileClosedWindow`** để giải phóng các alert đang firing bị nén bởi window này. |

---

## 5. Bảo trì Định kỳ (Recurring PM Schedules & Occurrences)

> **API gốc:** `/api/v1/scheduling/pm-schedules` (`scheduling:read` để xem; `scheduling:manage` để tạo/cập nhật).

### 5.1 Cấu hình PM Schedule (`PmScheduleStatus`: `ACTIVE` | `PAUSED` | `ARCHIVED`)

Mỗi lịch PM định kỳ gồm:
- **Phạm vi & Thời lượng:** `scope_type`, `scope_ids`, `duration_minutes` (`5..1440`), `lead_time_minutes` (`15..43200`).
- **Quy tắc lặp (`rrule`):** Tập con nghiêm ngặt của RFC 5545 (`parseRrule`), hỗ trợ `FREQ` (`DAILY` \| `WEEKLY` \| `MONTHLY`), `INTERVAL` (`1..365`), `BYDAY` (`SU..SA`), `BYMONTHDAY` (`1..28` hoặc `-1`), `BYHOUR` (`0..23`), `BYMINUTE` (`0..59`), `COUNT`, `UNTIL` — tính toán theo múi giờ DC (`dc_timezone`).
- **3 chính sách vận hành:**
  1. `overlap_policy`:
     - `SKIP_IF_PREVIOUS_OPEN`: Nếu kỳ (`PmOccurrence`) gần nhất vẫn đang `MATERIALIZED` hoặc `OVERDUE`, kỳ mới sẽ bị bỏ qua với trạng thái `SKIPPED_OVERLAP` (và kỳ trước nếu quá `due_at_utc` sẽ được chuyển thành `OVERDUE`) để tránh chồng chất công việc chưa làm xong.
     - `ALLOW`: Vẫn tạo kỳ mới bất kể trạng thái kỳ trước.
  2. `window_policy`:
     - `AUTO_CREATE`: Khi materialize kỳ PM, hệ thống kiểm tra guardrails trước; nếu sạch hoặc chỉ có soft warning sẽ tự động tạo `MaintenanceWindow` (`source = 'PM_SCHEDULE'`) bao trùm kỳ bảo trì.
     - `NONE`: Chỉ tạo Ticket + Maintenance Activity, không mở Maintenance Window.
  3. `asset_lock_policy`:
     - `LOCK_ON_START`: Khi Technician bấm `start` trên `MaintenanceActivity`, Asset sẽ chuyển sang `MAINTENANCE`.
     - `NONE`: Thực hiện bảo trì không khóa trạng thái Asset.
- **Thông tin kế thừa sang Ticket/Activity:** `checklist_template[]`, `default_business_owner_user_id`, `default_assignee_user_id`, `assignee_role`, `priority_id`.

### 5.2 Quy trình Materialize từng kỳ (`PmScheduleWorkflow` & `PmOccurrenceStatus`)

```mermaid
flowchart TD
    WF["Restate PmScheduleWorkflow<br/>Đánh thức trước next_run_at_utc đúng lead_time_minutes"] --> CHK_TIME{"end_utc <= now<br/>(bỏ lỡ do downtime)?"}
    CHK_TIME -->|Có| OVD["Tạo Occurrence: OVERDUE<br/>Tiến con trỏ next_run_at_utc"]
    CHK_TIME -->|Không| CHK_OV{"overlap_policy = SKIP_IF_PREVIOUS_OPEN<br/>và kỳ trước còn MATERIALIZED/OVERDUE?"}
    CHK_OV -->|Có| SKIP["Tạo Occurrence: SKIPPED_OVERLAP<br/>Tiến con trỏ next_run_at_utc"]
    CHK_OV -->|Không| CHK_WP{"window_policy = AUTO_CREATE?"}
    CHK_WP -->|Có| EVAL["Đánh giá Guardrails<br/>(Change Freeze / N+1)"]
    EVAL -->|Có HARD_BLOCK| BLK["Tạo Occurrence: BLOCKED_CONFLICT<br/>Gọi AI Proposal (trigger_source = PM_CONFLICT)<br/>Gắn proposal_id để kỹ sư chọn giờ khác"]
    EVAL -->|An toàn| MAT["Tạo Ticket (Zammad)<br/>+ MaintenanceWindow (nếu AUTO_CREATE)<br/>+ MaintenanceActivity"]
    CHK_WP -->|NONE| MAT
    MAT --> DONE["Lưu Occurrence: MATERIALIZED<br/>Phát scheduling.pm.occurrence_materialized"]
```

- Khi cập nhật PM Schedule (`PATCH /api/v1/scheduling/pm-schedules/:schedule_id`) sang `PAUSED` hoặc `ARCHIVED`, Restate workflow nhận signal `pause`/`archive` và dừng vòng lặp; khi cập nhật `rrule` hoặc kích hoạt lại `ACTIVE`, workflow nhận signal `recompute` để tính lại mốc đánh thức tiếp theo.
- Lưu ý điều kiện phụ thuộc: Việc materialize PM thành `MATERIALIZED` bắt buộc `TicketCommandsPort` (`TICKET_API_ENABLED=true`) khả dụng để tuân thủ bất biến mọi `MaintenanceActivity` đều gắn với một `Ticket` hợp lệ; nếu tích hợp Ticket tắt, hệ thống trả lỗi `503 TICKET_INTEGRATION_UNAVAILABLE`.
