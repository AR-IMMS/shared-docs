# Business Flow 07 — AI Scheduling Proposals & Human-in-the-Loop Approval

> **Loại tài liệu:** Tài liệu nghiệp vụ dùng chung (đối chiếu trực tiếp mã nguồn)  
> **Phạm vi Domain:** `scheduling` (`core-backend/src/modules/scheduling/`) & `ai_runtime/scheduling` (`ar-imms-data-platform/src/ai_runtime/scheduling/`)  
> **Chủ thể chính:** Operator / IT Admin (`scheduling:manage`), IT Admin (`scheduling:override` khi phê duyệt đè hard block)  
> **Luồng liên quan:** Flow 01 — Asset & Topology; Flow 03 — Monitoring; Flow 04 — Ticket; Flow 05 — Maintenance; Flow 06 — Scheduling & Recurring PM

---

## 1. Nguyên tắc cốt lõi: Proposal-Only & Human-in-the-Loop

AI Scheduling Agent được thiết kế theo mô hình **100% Proposal-Only**:
- AI **không bao giờ** tự ý tạo `MaintenanceWindow`, `Ticket` hay `MaintenanceActivity`.
- Kết quả của Agent luôn là một `ScheduleProposal` chứa tối đa **3 khung giờ đề xuất (`candidate_slots`)** kèm điểm số, đánh giá tác động (`blast_radius_count`, `soft_warnings`), lý giải (`rationale`), checklist dự thảo (`checklist_draft`) và trích dẫn runbook (`citations`).
- Mọi đề xuất chỉ trở thành lịch bảo trì thực tế sau khi con người rà soát và thực hiện thao tác **`approve`** (hoặc từ chối qua **`reject`**).

---

## 2. Ba nguồn kích hoạt đề xuất (`ProposalTriggerSource`)

| Nguồn kích hoạt | Cách khởi tạo | Ngữ cảnh đầu vào gửi sang AI Agent |
| --- | --- | --- |
| **`ON_DEMAND`** | Kỹ sư gọi `POST /api/v1/scheduling/proposals/request` (`scheduling:manage`) với `target_asset_refs`, `duration_minutes` (`5..1440`), `search_from_utc`, `search_to_utc`, `urgency` (`ROUTINE` \| `URGENT`), tùy chọn `incident_id` / `ticket_id`. | Core tạo `ScheduleProposal` ở trạng thái `GENERATING` (TTL mặc định `SCHEDULING_PROPOSAL_TTL_MINUTES = 1440` phút), đóng gói `graph_snapshot`, `active_change_freezes`, `existing_windows`, `policy` và dispatch tới `POST /v1/scheduling/propose`. |
| **`PROACTIVE_SCAN`** | Kỹ sư bấm **"Run Scan Now"** (`POST /api/v1/scheduling/proposals/scan`, mặc định `lookback_days = 14`, `horizon_days = 7`) hoặc chạy tự động qua `ProactiveSchedulingScanWorkflow`. | Core thu thập `recurring_alerts` (tối đa 100 alert trong `lookback_days`) và `upcoming_occurrences` (trong `horizon_days`) rồi dispatch tới `POST /v1/scheduling/scan`. Agent gom nhóm theo rack/room và callback ngược lại Core bằng chế độ `CREATE_FROM_SCAN`. |
| **`PM_CONFLICT`** | Hệ thống `PmScheduleUseCases` tự động kích hoạt khi một kỳ PM (`window_policy: AUTO_CREATE`) bị `BLOCKED_CONFLICT` do Change Freeze hoặc mất dự phòng N+1. | Tìm khung giờ thay thế trong vòng 7 ngày kể từ thời điểm dự kiến ban đầu và gắn `proposal_id` vào `PmOccurrence` bị chặn để kỹ sư chọn giờ khác. |

### Cơ chế gom nhóm của Proactive Scan (`consolidator.py`)

Khi nhận yêu cầu quét chủ động, `consolidate_scan_batches` lọc và gom nhóm thông minh để giảm số lượng cửa sổ bảo trì rời rạc:
1. Chỉ chọn các alert đủ điều kiện: `occurrence_count >= 2` (`min_alert_occurrences`) **hoặc** mức độ `CRITICAL` / `HIGH`.
2. Nhóm các alert cùng `rack` (hoặc `room` nếu không có rack) vào chung một batch; nếu có các `upcoming_occurrences` thuộc cùng nhóm rack/room đó thì gộp chung vào `batch_consolidated_ids` để bảo trì một lần (gom việc).
3. Thời lượng đề xuất kẹp trong khoảng `30..240` phút (mặc định `60` phút nếu không có PM đính kèm); `urgency = URGENT` nếu nhóm có ít nhất một alert `CRITICAL`, ngược lại `ROUTINE`.
4. Giới hạn tối đa **5 proposals** mỗi lần quét (`max_proposals = 5`), ưu tiên theo độ nghiêm trọng và số lượng item gom được.

---

## 3. Kiến trúc 2 tầng: Deterministic Solver vs Grounded Synthesizer

```mermaid
flowchart LR
    REQ["Dispatch Payload từ Core<br/>(Graph + Freezes + Windows + Policy)"] --> SOLVER["Tầng 1: Deterministic Solver<br/>(solver.py)"]
    SOLVER -->|Quét bước 15 phút| GUARD{"Đánh giá Guardrails<br/>(100% parity với Core)"}
    GUARD -->|Tất cả slot dính HARD_BLOCK| ABS["abstained = True<br/>status = ABSTAINED<br/>synthesis_mode = ABSTAINED"]
    GUARD -->|Có slot an toàn| RANK["Chấm điểm & chọn Top-3 slots<br/>(cách nhau >= 30 phút)"]
    RANK --> RAG["Tầng 2a: Qdrant RAG<br/>(KnowledgeRetriever)"]
    RAG --> LLM_CHK{"LLM khả dụng &<br/>trả JSON hợp lệ?"}
    LLM_CHK -->|Có| LLM_OK["synthesis_mode = LLM_RAG<br/>fallback_reason_code = null<br/>Whitelist runbook_ref"]
    LLM_CHK -->|Không| FB["synthesis_mode = DETERMINISTIC_FALLBACK<br/>Gắn fallback_reason_code + [CẢNH BÁO]"]
    ABS --> CB["POST /api/v1/scheduling/proposals/callback"]
    LLM_OK --> CB
    FB --> CB
```

### 3.1 Tầng 1 — Deterministic Solver (`ai_runtime/scheduling/solver.py`)

Solver chịu trách nhiệm tuyệt đối về tính đúng đắn hình học và an toàn hạ tầng (LLM **không** được phép tự chọn hay bịa khung giờ):

- **Bước quét & Giới hạn:** Duyệt `[search_from_utc, search_to_utc]` với bước nhảy **15 phút** (`DEFAULT_STEP_MINUTES = 15`, tối đa `MAX_SCAN_STEPS = 2880` bước).
- **Lọc cứng 100% đồng nhất với `conflict-evaluator.ts`:** Loại bỏ hoàn toàn mọi khoảng thời gian vướng **HARD_BLOCK** (`CHANGE_FREEZE_OVERLAP` hoặc `REDUNDANCY_N_PLUS_1_LOSS`).
  - Nếu **mọi** khoảng thời gian đều bị chặn (hoặc khoảng tìm kiếm ngắn hơn `duration_minutes`), Solver trả `abstained = True` kèm `abstain_reason` liệt kê cụ thể các `freeze_id` / `downstream_asset_ref` gây chặn → Proposal nhận `status = 'ABSTAINED'`, `synthesis_mode = 'ABSTAINED'`.
- **Công thức chấm điểm tất định (`ScoringWeights`):**
  - Điểm nền: `100.0`
  - Phạt soft warning: `-20.0 * len(soft_warnings)`
  - Phạt bán kính ảnh hưởng: `-2.0 * blast_radius_count` (đếm các node phụ thuộc qua `runs_on`, `depends_on`, `powered_by`, `cooled_by`)
  - Thưởng gom nhóm batch: `+15.0 * len(batch_consolidated_ids)`
  - Thưởng khung giờ ưu tiên DC (`preferred_hours` theo `dc_timezone`): `+25.0`
  - Thưởng độ sớm khi `urgency == 'URGENT'`: cộng thêm tối đa `+30.0` điểm giảm dần tuyến tính từ `search_from_utc` đến `search_to_utc`.
- **Chọn Top-3:** Sắp xếp theo điểm giảm dần (hòa điểm ưu tiên slot sớm hơn) và chọn tối đa **3 slots** (`slot_index` `0..2`), bảo đảm khoảng cách giữa các slot tối thiểu **30 phút** (`DEFAULT_MIN_SLOT_SPACING_MINUTES = 30`).

### 3.2 Tầng 2 — Grounded RAG + LLM Synthesizer & Cơ chế `DETERMINISTIC_FALLBACK`

Sau khi có Top-3 `candidate_slots` từ Solver, `synthesizer.py` truy vấn `KnowledgeRetriever` (Qdrant RAG) để lấy `citations` và các bước runbook liên quan, rồi gọi `GeminiSchedulingLLMProvider` (`gemini-2.5-flash`) tổng hợp `rationale` và `checklist_draft`:

- **Chống bịa đặt trích dẫn (`LLM_RAG`):** Mọi `runbook_ref` trong `checklist_draft` do LLM sinh ra đều phải khớp với `source_id` có trong `citations` thực tế từ Qdrant; nếu không khớp sẽ bị gán `null`.
- **Cơ chế `DETERMINISTIC_FALLBACK` & Cảnh báo minh bạch:** Khi LLM không thể dùng hoặc trả kết quả lỗi, hệ thống **tuyệt đối không ngụy trang output quy tắc cứng thành phân tích AI**, mà set `synthesis_mode = 'DETERMINISTIC_FALLBACK'`, điền `fallback_reason_code` và chèn tiền tố **`[CẢNH BÁO: ...]`** ngay đầu `rationale` để kỹ sư nhận biết rõ:

| `fallback_reason_code` | Nguyên nhân kỹ thuật | Cảnh báo hiển thị cho kỹ sư trong `rationale` |
| --- | --- | --- |
| `LLM_NOT_CONFIGURED` | Chưa cấu hình `GEMINI_API_KEY`. | Cảnh báo LLM chưa cấu hình; khung giờ đề xuất chỉ được tính bởi bộ giải quy tắc cứng (Change Freeze / N+1), không phải phân tích hoặc suy luận từ LLM. |
| `LLM_UNAVAILABLE` | Lỗi mạng hoặc lỗi HTTP từ Gemini API. | Cảnh báo LLM tạm thời không khả dụng (kiểm tra API key/kết nối); khung giờ chỉ dựa trên bộ giải quy tắc cứng. |
| `LLM_INVALID_OUTPUT` | LLM trả JSON sai cấu trúc hoặc `rationale` rỗng. | Cảnh báo phản hồi LLM không hợp lệ; hệ thống tự động chuyển về chế độ quy tắc cứng. |

Trong chế độ fallback, `checklist_draft` được dựng tất định gồm bước kiểm tra N+1 trước bảo trì, bước xác nhận alert suppression, các bước trích từ RAG (nếu có), và bước kiểm tra telemetry sau bảo trì + đóng Maintenance Window để chạy reconciliation.

---

## 4. Vòng đời Proposal & Human-in-the-Loop (`approve` / `reject` / expiry)

```mermaid
stateDiagram-v2
    [*] --> GENERATING: ON_DEMAND / PM_CONFLICT request
    [*] --> PROPOSED: PROACTIVE_SCAN callback (CREATE_FROM_SCAN)
    [*] --> ABSTAINED: PROACTIVE_SCAN callback khi mọi slot bị chặn
    GENERATING --> PROPOSED: Callback có candidate_slots
    GENERATING --> ABSTAINED: Callback mọi slot bị chặn
    GENERATING --> FAILED: Dispatch lỗi hoặc callback FAILED
    PROPOSED --> APPROVED: Kỹ sư POST /approve (chưa quá hạn)
    PROPOSED --> REJECTED: Kỹ sư POST /reject
    PROPOSED --> EXPIRED: Quá expires_at_utc (chặn approve)
    ABSTAINED --> REJECTED: Kỹ sư POST /reject
    APPROVED --> [*]
    REJECTED --> [*]
    EXPIRED --> [*]
    FAILED --> [*]
```

### 4.1 1-Click Approve (`POST /api/v1/scheduling/proposals/:proposal_id/approve`)

- **Quyền bắt buộc:** `scheduling:manage` (và `scheduling:override` nếu phải đè hard block mới phát sinh).
- **Điều kiện hợp lệ:** Proposal phải ở trạng thái `PROPOSED`, chưa hết hạn (`now <= expires_at_utc`), và `selected_slot_index` (`0..2`) phải tồn tại trong `candidate_slots`. Kỹ sư có thể giữ nguyên khung giờ của slot hoặc tinh chỉnh `adjusted_starts_at_utc` / `adjusted_ends_at_utc`.
- **Re-validate Guardrails tại thời điểm Approve:**
  - Hệ thống không tin tưởng mù quáng vào trạng thái lúc AI mới quét, mà gọi lại `MaintenanceWindowUseCases.create(...)` (`source = 'PROPOSAL'`, `source_ref_id = proposal_id`) để **kiểm tra lại toàn bộ Change Freeze và N+1 Redundancy ngay tại thời điểm nhấn Approve**.
  - Nếu trong khoảng thời gian chờ duyệt có Change Freeze mới hoặc Window khác gây xung đột `HARD_BLOCK`, thao tác Approve sẽ bị chặn (`409 SCHEDULING_GUARDRAIL_BLOCKED`), trừ khi `IT_ADMIN` cung cấp `override` hợp lệ.
- **Materialize kết quả sau khi qua Guardrails:**
  1. Tạo `MaintenanceWindow` và gán `approved_window_id` lên Proposal (`status = 'APPROVED'`, `approved_by = actor.id`).
  2. Nếu Proposal có gắn `ticket_id`, hệ thống tự động gọi `maintenanceCommands.createScheduledActivity(...)` để tạo `MaintenanceActivity` liên kết với `maintenance_window_id`, mang theo `checklist_draft` của Proposal (với `requires_asset_lock = false`).
  3. Phát outbox event `scheduling.proposal.approved` và ghi audit `SCHEDULING_PROPOSAL_APPROVED`.

### 4.2 Reject & Truy vấn Proposal

- **`POST /api/v1/scheduling/proposals/:proposal_id/reject`** (`scheduling:manage`): Cho phép từ chối proposal ở trạng thái `PROPOSED` hoặc `ABSTAINED` kèm `reason` bắt buộc → `REJECTED`, ghi audit `SCHEDULING_PROPOSAL_REJECTED`.
- **`GET /api/v1/scheduling/proposals`** & **`GET /api/v1/scheduling/proposals/:proposal_id`** (`scheduling:read`): Xem danh sách (lọc theo `status`, `trigger_source`, `incident_id`) và chi tiết đầy đủ `synthesis_mode`, `fallback_reason_code`, `candidate_slots[]`, `rationale`, `checklist_draft[]`, `citations[]`, `abstain_reason`, `approved_window_id`.
