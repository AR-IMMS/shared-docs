# 00 — Hướng dẫn nhanh cho DC Ops Engineer (Quick Start)

Tài liệu này là sổ tay vận hành thực chiến cho **DC Ops Engineer (`OPERATOR` / `IT_ADMIN`)** trên hệ thống AR-IMMS, bao phủ 4 luồng thao tác cốt lõi từ lúc cảnh báo nổ ra đến khi lập lịch bảo trì định kỳ và duyệt lịch gợi ý từ AI.

> **Quy tắc múi giờ:** Mọi lịch bảo trì định kỳ (RRULE) và giờ ưu tiên bảo trì (`preferred_hours`) được tính theo múi giờ Data Center **`Asia/Ho_Chi_Minh` (UTC+7)**. Dữ liệu truyền qua HTTP API luôn ở chuẩn UTC (`...Z`).

---

## 1. Bản đồ 4 luồng thao tác cốt lõi

| # | Luồng thao tác | Mục tiêu chính | Tài liệu chi tiết |
|---|---|---|---|
| **1** | **Incident Triage & AI SRE** | Phân loại alert từ Grafana, xác nhận hoặc loại bỏ nhiễu (`CANDIDATE`), chạy AI SRE chẩn đoán nguyên nhân gốc (RCA), đánh giá feedback, tạo Ticket Draft, đóng sự cố. | [`01-triage-incidents-and-ai-sre.md`](01-triage-incidents-and-ai-sre.md) |
| **2** | **Quản lý Grafana Alert Rules** | Xem rule đang chạy live trên Grafana, tạm dừng (`pause`) / kích hoạt lại (`resume`), chỉnh ngưỡng đơn giản (`threshold`), `for_duration`, `severity`. | [`02-manage-alert-rules.md`](02-manage-alert-rules.md) |
| **3** | **Lập lịch Maintenance & Recurring PM** | Cấu hình Policy giờ bảo trì, đặt Change Freeze, dry-run `preview` chống mất dự phòng N+1, tạo/gia hạn/kết thúc sớm Maintenance Window, thiết lập lịch bảo trì định kỳ (PM Schedule). | [`03-plan-maintenance-and-pm.md`](03-plan-maintenance-and-pm.md) |
| **4** | **Duyệt AI Schedule Proposals** | Yêu cầu AI gợi ý khung giờ ít ảnh hưởng nhất (`request`) hoặc quét chủ động (`Run Scan Now`), kiểm tra cảnh báo fallback/guardrail, duyệt (`approve`) thành Maintenance Window hoặc từ chối (`reject`). | [`04-review-ai-schedule-proposals.md`](04-review-ai-schedule-proposals.md) |

---

## 2. Luồng liên kết End-to-End (Mermaid Sequence Flows)

### Luồng A: Incident → Maintenance Window → Đóng sự cố

```mermaid
sequenceDiagram
    autonumber
    actor Ops as DC Ops Engineer
    participant UI as AR-IMMS Dashboard
    participant Core as Core Backend (/api/v1)
    participant AI as AI SRE Agent (Read-Only)

    Note over Core: Grafana webhook -> Asset-Link & Episode Correlation
    Core-->>UI: SSE (GET /incidents/stream): incident.candidate_created
    Ops->>UI: Kiểm tra alert & blast radius (GET /incidents/:id)
    alt Nhiễu / Alert giả
        Ops->>UI: Dismiss đơn lẻ hoặc Bulk Dismiss
        UI->>Core: POST /incidents/bulk-dismiss (hoặc /:id/dismiss)
        Core-->>Ops: CANDIDATE -> DISMISSED
    else Sự cố thật
        Ops->>UI: Confirm Incident (kèm Override Severity nếu cần)
        UI->>Core: POST /incidents/:id/confirm
        Core-->>AI: Async dispatch investigation (nếu bật auto)
        Core-->>UI: SSE: incident.investigation_ready
        Ops->>UI: Review RCA, gửi Feedback & tạo Ticket Draft
        UI->>Core: POST /incidents/:id/feedback & /ticket-draft
        Ops->>UI: Tạo Maintenance Window để xử lý & tắt nhiễu alert
        UI->>Core: POST /scheduling/windows/preview -> POST /scheduling/windows
        Ops->>UI: Sau khi khắc phục -> Resolve & Close
        UI->>Core: POST /incidents/:id/resolve -> POST /incidents/:id/close
    end
```

### Luồng B: Recurring PM & AI Proposal → Maintenance Window

```mermaid
sequenceDiagram
    autonumber
    actor Ops as DC Ops Engineer
    participant UI as AR-IMMS Dashboard
    participant Core as Core Backend (/api/v1)
    participant Agent as Scheduling Proposal Agent

    Ops->>UI: Tạo lịch bảo trì định kỳ (RRULE theo UTC+7)
    UI->>Core: POST /scheduling/pm-schedules
    Note over Core: Đến lead_time_minutes trước giờ chạy -> tạo PM Occurrence
    alt Không xung đột
        Core-->>Ops: Occurrence MATERIALIZED (tự tạo Ticket/Window theo policy)
    else Đụng Change Freeze / Mất N+1 (BLOCKED_CONFLICT)
        Core-->>Agent: Tự tạo Proposal (trigger_source = PM_CONFLICT)
    end

    opt Hoặc Ops chủ động gọi AI / bấm "Run Scan Now"
        Ops->>UI: POST /scheduling/proposals/request hoặc /scan
        UI->>Core: 202 Accepted (GENERATING / scan_id)
        Agent->>Core: POST /scheduling/proposals/callback (PROPOSED | ABSTAINED)
    end

    Ops->>UI: Review candidate_slots[], synthesis_mode, expires_at_utc
    alt Chấp nhận 1 slot
        Ops->>UI: 1-click Approve (POST /scheduling/proposals/:id/approve)
        Core-->>Ops: Tạo Maintenance Window (và Activity nếu có ticket_id)
    else Không phù hợp
        Ops->>UI: Reject kèm lý do (POST /scheduling/proposals/:id/reject)
    end
```

---

## 3. Bảng tra nhanh quyền (RBAC Permissions Matrix)

Tham chiếu trực tiếp từ `role-permissions.ts` và các controller `monitoring`, `incidents`, `scheduling`:

| Quyền (`PermissionCode`) | Phạm vi thao tác | `IT_ADMIN` | `OPERATOR` (mặc định) | `TECHNICIAN` |
|---|---|:---:|:---:|:---:|
| `monitoring:read` | Xem danh sách alerts (`GET /monitoring/alerts`) và danh sách/chi tiết alert rules (`GET /monitoring/alert-rules*`) | Có | Có | Có |
| `monitoring:manage` | Sửa rule (`PATCH /monitoring/alert-rules/:uid`), tạm dừng (`pause`), kích hoạt lại (`resume`) | Có | **Cần cấp thêm** | Không |
| `incident:read` | Xem danh sách/chi tiết Incident, xem Ticket Drafts (`GET /incidents/:id/drafts`), nghe SSE stream (`/incidents/stream`) | Có | Có | Có |
| `incident:investigate` | Quyền nghiệp vụ tham gia điều tra sự cố | Có | Có | Không |
| `incident:manage` | Confirm, Dismiss, Bulk Dismiss, Override Severity, Retry Investigate, Submit Feedback, Prepare Ticket Draft, Resolve, Close | Có | Có | Không |
| `scheduling:read` | Xem Policy, Change Freezes, Maintenance Windows, dry-run `preview`, PM Schedules & Occurrences, AI Proposals | Có | Có | Có |
| `scheduling:manage` | Sửa Policy, tạo/hủy Change Freeze, tạo/extend/end-early/cancel Window, tạo/sửa PM Schedule, Request/Scan/Approve/Reject AI Proposal | Có | Có | Không |
| `scheduling:override` | **Quyền đặc biệt:** Vượt rào cản `HARD_BLOCK` (Change Freeze overlap hoặc mất dự phòng N+1) khi tạo/extend Window hoặc approve Proposal | Có | **Cần cấp thêm** (additive grant) | Không |

> **Lưu ý quan trọng cho DC Ops:**
> - Nếu bạn đăng nhập bằng tài khoản `OPERATOR` chuẩn và gặp lỗi **`403 Forbidden`** khi chỉnh Alert Rule (`monitoring:manage`) hoặc khi vượt rào cản N+1 / Change Freeze (`scheduling:override`), hãy liên hệ `IT_ADMIN` để cấp quyền bổ sung (*additive permission*) trên user thay vì tự ý bỏ qua cảnh báo.
> - Tài liệu tích hợp kỹ thuật dành cho Frontend tương ứng: [`04-monitoring-incident.md`](../web-frontend/04-monitoring-incident.md) và [`05-scheduling-and-proposal.md`](../web-frontend/05-scheduling-and-proposal.md).
