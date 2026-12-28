# Bản đồ Module Hệ thống & Ma trận Phân quyền RBAC (Module Map & Roles)

> **Loại tài liệu:** Tài liệu nghiệp vụ & kiến trúc phân quyền dùng chung  
> **Trạng thái:** Đối chiếu trực tiếp với mã nguồn `core-backend` và `ar-imms-data-platform`  
> **Nguồn tham chiếu chính:**  
> - `core-backend/src/modules/iam/domain/role-permissions.ts`  
> - `core-backend/src/modules/iam/domain/permission-catalog.ts`  
> - `core-backend/src/modules/iam/application/user-administration.service.ts`  
> - Các controller trong `core-backend/src/modules/*` và `ar-imms-data-platform/src/ai_runtime/`

---

## 1. Tổng quan kiến trúc các Module chính

Hệ thống AR-IMMS được tổ chức theo kiến trúc modular monolith trên `core-backend` (tiền tố REST toàn cục `/api/v1`) kết hợp với dịch vụ AI read-only `ai_runtime` trên `ar-imms-data-platform` (`:8090`). Mọi giao tiếp nghiệp vụ liên module trong `core-backend` đi qua các port/contract nội bộ và transactional outbox; `ai_runtime` giao tiếp qua HTTP dispatch/callback có xác thực bearer token.

| Module | Phạm vi nghiệp vụ cốt lõi | Tiền tố API / Entrypoint chính |
| --- | --- | --- |
| `iam` | Xác thực người dùng (JWT, Browser OIDC/cookie, Account Setup), quản lý danh mục User, Role, Permission Catalog và kiểm soát truy cập `@RequirePermissions(...)`. | `/api/v1/auth/*`, `/api/v1/users/*`, `/api/v1/iam/*` |
| `asset-topology` | Nguồn chân lý về hạ tầng vật lý và logic (`SITE` → `ROOM` → `RACK` → `ASSET`/`WORKLOAD`), Asset Models, Placement, QR Mapping, Label Export, Asset Graph (`contains`, `runs_on`, `depends_on`, `powered_by`, `cooled_by`), Blast Radius và trạng thái bảo trì Asset (`ACTIVE` ↔ `MAINTENANCE`). | `/api/v1/asset-topology/*`, `/api/v1/asset-graph/*` |
| `agent-management` | Quản lý vòng đời Telemetry Agent/OTel Collector: enrollment invitations, bootstrap CA & scripts (`install.ps1`/`install.sh`), gắn kết Agent–Asset, cấu hình revisions, rollout/deployments, ops (snapshot/preview/restart), và chính sách reconciliation. | `/api/v1/fleet/*` |
| `monitoring` | Tiếp nhận webhook Grafana Unified Alerting, chuẩn hóa Alert, Asset-Link (`LINKED`/`UNRESOLVED`), Alert Suppression (`NONE` \| `ASSET_MAINTENANCE` \| `SCHEDULED_WINDOW`), Window Reconciliation khi đóng cửa sổ bảo trì, và quản lý Grafana Simple Alert Rules (`FULL_SIMPLE` vs `METADATA_ONLY`). | `/api/v1/monitoring/alerts*`, `/api/v1/monitoring/alert-rules*` |
| `incidents` | Tương quan Alert thành Incident (`CANDIDATE` → `OPEN` → `INVESTIGATING` → `REMEDIATING` → `VERIFYING` → `RESOLVED` → `CLOSED` hoặc `DISMISSED`), `bulk-dismiss`, override severity, persisted Ticket Draft, SSE stream, điều phối AI SRE Investigation qua Restate, và thu thập Feedback cho knowledge flywheel. | `/api/v1/incidents/*` |
| `scheduling` | Chính sách Single-DC (`Asia/Ho_Chi_Minh`, lưu trữ UTC), Change Freeze, Maintenance Window lifecycle & guardrails (`CHANGE_FREEZE_OVERLAP`, `REDUNDANCY_N_PLUS_1_LOSS`, soft warnings, `IT_ADMIN` override), Recurring PM Schedules (RRULE, occurrences, Restate), và điều phối Proposal-Only AI Scheduling. | `/api/v1/scheduling/*` |
| `maintenance` | Thực thi bảo trì gắn Ticket (`PLANNED` → `IN_PROGRESS` → `COMPLETED` \| `ABORTED` \| `CANCELLED`), checklist steps, khóa tài sản có kiểm soát (`requires_asset_lock` / `LOCK_ON_START`), hỗ trợ cả Ticket-driven và PM Schedule materialization. | `/api/v1/maintenance-activities/*` |
| `ticket` | Quản lý Ticket tích hợp **Zammad** (source of truth): tạo, phân loại, gán trách nhiệm, chuyển trạng thái, articles/nội bộ, đóng/mở lại ticket, identity mappings và thông báo ticket. | `/api/v1/tickets/*`, `/api/v1/ticket-notifications/*` |
| `audit` | Thu nhận `AuditFactV2` từ transactional outbox của toàn bộ các module và cung cấp API truy vấn nhật ký kiểm toán hệ thống cũng như Fleet audit trail. | `/api/v1/audit/events`, `/api/v1/fleet/*` (audit endpoints) |
| `ai_runtime` | Dịch vụ FastAPI read-only (`ar-imms-data-platform`, `:8090`) gồm: (1) **AI SRE Investigation** (LangGraph `≤ 2` rounds + `arimms_dp` 6-block + Qdrant RAG abstain-on-miss) và (2) **AI Scheduling Proposal Agent** (Deterministic Solver 15-min step + Batch Consolidator + Grounded RAG/LLM Synthesizer với `DETERMINISTIC_FALLBACK`). | `POST /v1/investigations`, `POST /v1/scheduling/propose`, `POST /v1/scheduling/scan` |

---

## 2. Sơ đồ liên kết luồng giữa các Module

```mermaid
flowchart LR
    subgraph Observability["Quan sát & Thu thập"]
        OTEL["OTel / Collectors"]
        GRAF["Grafana Unified Alerting"]
    end

    subgraph Core["core-backend (/api/v1)"]
        IAM["iam<br/>RBAC & Identity"]
        AT["asset-topology<br/>Assets, Racks, Graph"]
        FLEET["agent-management<br/>Fleet & Bootstrap"]
        MON["monitoring<br/>Alerts, Suppression & Rules"]
        INC["incidents<br/>Correlation, Drafts & Feedback"]
        SCH["scheduling<br/>Windows, PM, Freezes & Proposals"]
        TKT["ticket<br/>Zammad Gateway"]
        MNT["maintenance<br/>Activities & Checklists"]
        AUD["audit<br/>Immutable Audit Log"]
    end

    subgraph DataPlatform["ar-imms-data-platform (:8090)"]
        AI_SRE["ai_runtime: SRE Investigation<br/>LangGraph + arimms_dp + Qdrant RAG"]
        AI_SCH["ai_runtime: Scheduling Agent<br/>Solver + Consolidator + Synthesizer"]
        NATS["NATS JetStream<br/>Knowledge Flywheel"]
    end

    OTEL --> FLEET
    FLEET --> AT
    GRAF -->|Webhook / Provisioning API| MON
    MON -->|Resolve target & lifecycle| AT
    MON <-->|Suppression eval & Closed-window reconcile| SCH
    MON -->|Correlate unsuppressed alerts| INC
    INC -->|Blast radius & Asset Graph| AT
    INC -->|Dispatch / Callback| AI_SRE
    INC -->|incidents.feedback.submitted.v1| NATS
    NATS --> AI_SRE
    INC -->|Ticket Draft -> Create Ticket| TKT
    TKT -->|Ticket-driven Activity| MNT
    MNT <-->|Link REMEDIATING| INC
    MNT -->|Lock / Unlock Asset| AT
    SCH -->|PM Materialize: Ticket + Activity| TKT
    SCH -->|PM / Approved Proposal Activity| MNT
    SCH -->|Dispatch / Callback| AI_SCH
    SCH -->|Graph & Alert history| AT
    SCH -->|Recurring alerts| MON

    IAM -.->|Guard @RequirePermissions| Core
    Core -.->|Transactional Outbox AuditFactV2| AUD
```

---

## 3. Vai trò hệ thống (Human Roles) & Cơ chế cấp quyền bổ sung

Theo `core-backend/src/modules/iam/domain/role-permissions.ts`, hệ thống định nghĩa cố định **3 vai trò người dùng (`IAM_ROLE_CODES`)**:

| Role Code | Mô tả nghiệp vụ (theo `user-administration.service.ts`) | Số quyền baseline | Nguyên tắc phân tách trách nhiệm |
| --- | --- | --- | --- |
| `IT_ADMIN` | Toàn quyền quản trị hệ thống, tuân thủ các bất biến IAM và nghiệp vụ. | **29 / 29** quyền | Vai trò duy nhất mặc định sở hữu quyền quản trị user (`user:*`), quản lý cấu hình hạ tầng (`asset:manage`, `fleet:config:write`, `fleet:rollout:execute`, `fleet:policy:write`, `monitoring:manage`), xem audit (`audit:read`) và ghi đè guardrail lập lịch (`scheduling:override`). |
| `OPERATOR` | Điều phối sự cố, ticket và lập kế hoạch bảo trì. | **17 / 29** quyền | Xử lý Incident (`incident:investigate`, `incident:manage`), điều phối Ticket (`ticket:create`, `ticket:manage`, `ticket:work`, `ticket:close`), lập kế hoạch bảo trì & lịch (`maintenance:manage`, `maintenance:verify`, `scheduling:manage`), vận hành collector (`fleet:ops:execute`). **Không** được sửa cấu hình rule Grafana, **không** được tạo/xóa Asset, **không** được override Change Freeze/N+1. |
| `TECHNICIAN` | Đọc ngữ cảnh vận hành và thực hiện công việc bảo trì hiện trường được giao. | **9 / 29** quyền | Chỉ đọc ngữ cảnh Asset/Fleet/Monitoring/Incident/Scheduling (`*:read`), cập nhật tiến độ Ticket được giao (`ticket:work`) và thực thi Activity bảo trì (`maintenance:execute`). **Không** được tạo/đóng Ticket, **không** được xác nhận/hủy Incident, **không** được tạo/sửa lịch hay bảo trì. |

### Quy tắc cấp quyền bổ sung (`resolveEffectivePermissions`)

- Một User ngoài quyền baseline của vai trò có thể được `IT_ADMIN` (`user:grant`) cấp thêm quyền rời trong `IAM_PERMISSION_CODES`.
- **Ràng buộc bất biến:**
  1. Quyền bổ sung phải thuộc `IAM_PERMISSION_CODES`, không được trùng lặp hoặc trùng với quyền đã có trong baseline của vai trò.
  2. **Cấm tuyệt đối** cấp `user:manage` hoặc `user:grant` cho vai trò khác `IT_ADMIN` (`OPERATOR` và `TECHNICIAN` không bao giờ nhận được quyền quản trị IAM).

---

## 4. Ma trận Phân quyền RBAC chi tiết (29 Permissions)

Bảng dưới đây đối chiếu 100% với `IAM_PERMISSION_CODES` trong `permission-catalog.ts` và `rolePermissions` trong `role-permissions.ts`:

| Module | Permission Code | Ý nghĩa năng lực (`user-administration.service.ts`) | `IT_ADMIN` | `OPERATOR` | `TECHNICIAN` | Controller / Endpoint tiêu biểu bảo vệ bởi quyền này |
| --- | --- | --- | :---: | :---: | :---: | --- |
| `iam` | `user:read` | Xem danh sách và chi tiết quản trị user | ✅ | — | — | `GET /users`, `GET /users/:id`, `GET /iam/roles`, `GET /iam/permissions` |
| `iam` / `ticket` | `user:manage` | Tạo, cập nhật, khóa/xóa user và identity mappings | ✅ | — | — | `POST/PATCH/DELETE /users/*`, `GET/PUT /tickets/identity-mappings` |
| `iam` | `user:grant` | Gán vai trò và quyền bổ sung cho user | ✅ | — | — | `POST/DELETE /users/:id/permissions` (và thay đổi role) |
| `asset-topology` | `asset:read` | Xem phân cấp Site/Room/Rack/Asset, Models, QR, Graph | ✅ | ✅ | ✅ | `GET /asset-topology/*`, `GET /asset-graph/*` |
| `asset-topology` | `asset:manage` | Tạo, sửa, đặt vị trí, retire/purge Asset, Rack, Graph, QR, Labels | ✅ | — | — | `POST/PATCH/DELETE /asset-topology/*`, `POST/DELETE /asset-graph/*` |
| `agent-management` | `agent:manage` | Cấp bootstrap token và quản lý enrollment Agent (catalog IAM) | ✅ | — | — | Quyền cấp danh mục trong `IAM_PERMISSION_CODES` (kết hợp cùng nhóm `fleet:*`) |
| `agent-management` / `audit` | `fleet:read` | Xem Fleet agents, revisions, deployments, diagnostics, policies, fleet audit | ✅ | ✅ | ✅ | `GET /fleet/agents*`, `GET /fleet/invitations`, `GET /fleet/operations`, `GET /fleet/audit*` |
| `agent-management` | `fleet:config:write` | Tạo, validate, khởi tạo template và compile Collector config revisions | ✅ | — | — | `POST/PUT /fleet/templates*`, `POST /fleet/configs*` |
| `agent-management` | `fleet:rollout:execute` | Gán cấu hình, rollback, release lock, tạo/hủy invitations, bulk rollout | ✅ | — | — | `POST /fleet/invitations*`, `POST /fleet/rollouts*`, `POST /fleet/asset-associations*` |
| `agent-management` | `fleet:ops:execute` | Chụp telemetry snapshot live, chạy preview cô lập, restart Collector | ✅ | ✅ | — | `POST /fleet/agents/:id/snapshot`, `POST /fleet/agents/:id/restart` |
| `agent-management` | `fleet:policy:write` | Tạo, sửa, bật/tắt và xóa chính sách Fleet reconciliation | ✅ | — | — | `POST/PATCH/DELETE /fleet/policies*` |
| `monitoring` | `monitoring:read` | Xem danh sách alert chuẩn hóa và danh sách/chi tiết Grafana alert rules | ✅ | ✅ | ✅ | `GET /monitoring/alerts`, `GET /monitoring/alert-rules`, `GET /monitoring/alert-rules/:rule_uid` |
| `monitoring` | `monitoring:manage` | Sửa tham số đơn giản (`threshold`, `for_duration`, `severity`, `state`), pause/resume alert rules | ✅ | — | — | `PATCH /monitoring/alert-rules/:rule_uid`, `POST .../pause`, `POST .../resume` |
| `incidents` | `incident:read` | Xem danh sách/chi tiết Incident, SSE stream, và Ticket Drafts | ✅ | ✅ | ✅ | `GET /incidents`, `GET /incidents/stream`, `GET /incidents/:id`, `GET /incidents/:id/drafts` |
| `incidents` | `incident:investigate` | Quyền danh mục cho ghi nhận/yêu cầu AI investigation | ✅ | ✅ | — | Quyền trong catalog & `OPERATOR` baseline (lưu ý: endpoint `POST /incidents/:id/investigate` hiện kiểm tra `incident:manage`) |
| `incidents` | `incident:manage` | Confirm, dismiss, `bulk-dismiss`, override severity, retry `investigate`, gửi `feedback`, tạo `ticket-draft`, `resolve`, `close` | ✅ | ✅ | — | `POST /incidents/bulk-dismiss`, `POST /incidents/:id/confirm\|dismiss\|investigate\|feedback\|ticket-draft\|resolve\|close`, `PATCH /incidents/:id/severity` |
| `ticket` | `ticket:read` | Xem danh sách, chi tiết, articles và thông báo Ticket | ✅ | ✅ | ✅ | `GET /tickets`, `GET /tickets/:id`, `GET /ticket-notifications*` |
| `ticket` | `ticket:create` | Tạo Ticket mới (hoặc từ Ticket Draft đã review) | ✅ | ✅ | — | `POST /tickets`, `POST /tickets/from-draft` |
| `ticket` | `ticket:manage` | Phân loại, cập nhật thông tin, liên kết và gán trách nhiệm Ticket | ✅ | ✅ | — | `PATCH /tickets/:id/*` (assign, classify, links, reopen) |
| `ticket` | `ticket:work` | Ghi nhận tiến độ xử lý và internal Articles trên Ticket | ✅ | ✅ | ✅ | `POST /tickets/:id/articles`, cập nhật trạng thái xử lý theo scope |
| `ticket` | `ticket:close` | Kết luận và đóng Ticket theo chính sách owner | ✅ | ✅ | — | `POST /tickets/:id/close` |
| `maintenance` | `maintenance:read` | Xem danh sách và chi tiết Maintenance Activities & checklists | ✅ | ✅ | ✅ | `GET /maintenance-activities`, `GET /maintenance-activities/:activity_id` |
| `maintenance` | `maintenance:manage` | Lập kế hoạch, tạo, hủy (`cancel`), dừng khẩn cấp (`abort`) Activity; chuyển trạng thái bảo trì Asset thủ công | ✅ | ✅ | — | `POST /maintenance-activities`, `POST /maintenance-activities/:id/abort\|cancel`, `POST /asset-topology/assets/:asset_id/maintenance-state` |
| `maintenance` | `maintenance:execute` | Bắt đầu (`start`), ghi nhận từng bước checklist (`PATCH .../steps/:step_id`) và hoàn tất (`complete`) Activity | ✅ | — | ✅ | `POST /maintenance-activities/:id/start\|complete`, `PATCH /maintenance-activities/:id/steps/:step_id` |
| `maintenance` | `maintenance:verify` | Xác minh kết quả bảo trì | ✅ | ✅ | — | Quyền baseline cho `OPERATOR` & `IT_ADMIN` trong catalog IAM |
| `audit` | `audit:read` | Truy vấn bản ghi Audit toàn hệ thống | ✅ | — | — | `GET /audit/events` |
| `scheduling` | `scheduling:read` | Xem policy, change freezes, maintenance windows, `preview`, PM schedules/occurrences và AI proposals | ✅ | ✅ | ✅ | `GET /scheduling/policy`, `GET /scheduling/change-freezes*`, `GET/POST /scheduling/windows(/preview)`, `GET /scheduling/pm-schedules*`, `GET /scheduling/proposals*` |
| `scheduling` | `scheduling:manage` | Cập nhật policy, tạo/hủy change freeze, tạo/gia hạn/kết thúc sớm/hủy window, tạo/cập nhật PM schedule, yêu cầu/scan/approve/reject AI proposal | ✅ | ✅ | — | `PUT /scheduling/policy`, `POST /scheduling/change-freezes*`, `POST /scheduling/windows*`, `POST/PATCH /scheduling/pm-schedules*`, `POST /scheduling/proposals/request\|scan\|:id/approve\|:id/reject` |
| `scheduling` | `scheduling:override` | Ghi đè **HARD_BLOCK** (`CHANGE_FREEZE_OVERLAP` hoặc `REDUNDANCY_N_PLUS_1_LOSS`) kèm `acknowledgement: 'OVERRIDE'` và `reason` bắt buộc (được audit) | ✅ | — | — | Kiểm tra bổ sung tại runtime trong `MaintenanceWindowUseCases.enforceGuardrails` (áp dụng khi tạo/gia hạn Window hoặc `approve` Proposal có `override`) |

> **Lưu ý về các endpoint nội bộ / công khai (`@PublicRoute()`):**
> - Các endpoint tiếp nhận từ hạ tầng/agent không dùng `HumanAccessToken`, mà dùng guard riêng:
>   - `POST /api/v1/monitoring/alerts/grafana` → `GrafanaWebhookGuard`
>   - `POST /api/v1/incidents/:incident_id/investigations` → `SreAgentTokenGuard`
>   - `POST /api/v1/scheduling/proposals/callback` → `SchedulingAgentTokenGuard`
>   - `GET /api/v1/fleet/bootstrap/*` → công khai cho node mới tải CA & script cài đặt
>   - `GET /health/live`, `GET /health/ready` → health probe không gắn tiền tố `/api/v1`.
