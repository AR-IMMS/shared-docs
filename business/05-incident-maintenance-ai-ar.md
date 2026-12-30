# Business Flow 05 — Ticket-driven Maintenance & AI/MR-assisted Support

> **Document type:** Shared business-flow baseline  
> **Status:** ACCEPTED (2026-12-28 standardized baseline for BR-01, BR-02, BR-14 opt-in asset lock, evidence, and QR verification)  
> **Domain:** Maintenance  
> **Primary actor:** Maintenance Technician  
> **Related flows:** Flow 01 — Infrastructure Asset Management; Flow 03 — Monitoring & Anomaly Detection; Flow 04 — Ticket Management

## 1. Purpose

Enable a Maintenance Technician to carry out and document ticket-driven maintenance on selected infrastructure assets in the AR-IMMS proof of concept (PoC). The flow supports reviewing operational context, preparing the work, inspecting assets, performing authorized interventions when needed, and recording actual outcomes. AI provides evidence-based recommendations; mixed reality (MR) provides field context and guidance.

This document specifies **business behavior**, not APIs, persistence collections, or a specific MR implementation. It does not require the technician to successfully recover a service before the maintenance work can be marked complete.

## 2. Business outcomes

- A valid Ticket can initiate a Maintenance Activity, with the Ticket's assignee responsible for the assigned field work.
- Technicians can review relevant Ticket, Incident (when linked), Asset, and monitoring context before acting.
- An Activity can cover multiple assets and can be **inspection-only** or include corrective work.
- Authorized work and any applicable result checks are documented with truthful outcomes and relevant evidence.
- MR assists asset identification and presents context or guided steps where available; AI assists investigation, checklist drafting, and runbook selection.
- Maintenance completion, Incident resolution, and Ticket closure remain **distinct decisions** owned by their respective domains.

## 3. Scope and boundaries

### 3.1 In scope — PoC baseline

- **Initiation:** Ticket-driven only; no independent preventive-maintenance schedule.
- **Work types:** Selected software and basic-infrastructure inspection or corrective tasks that the testbed can demonstrate.
- **Assets:** One Activity may be linked to multiple registered Assets.
- **Assignment:** Reuse the assignee of the source Ticket; do not build a parallel assignment lifecycle.
- **Preparation:** Review context, select a checklist/runbook template, or review an AI-drafted checklist before using it.
- **Field work:** Identify the target Asset using QR where applicable, inspect it, execute authorized actions if required, and record findings.
- **Results:** Check the result when relevant and practicable; record the actual outcome, including `UNRESOLVED` or partial success.
- **MR:** Contextual visualization and step guidance, with QR-assisted asset lookup/identification in applicable field scenarios.
- **AI:** Evidence-based investigation and recommendations; the technician remains accountable for execution and recorded results.
- **Traceability:** Record who performed material actions, when, against which Ticket/Assets, and the resulting notes or evidence.

### 3.2 Out of scope

- Preventive-maintenance scheduling or recurring plans.
- Production-scale change approval, safety-permit, SOP/MOP/EOP workflow engines, or complex dispatch scheduling.
- Physical component repair/replacement or precise 3D repair simulation.
- Autonomous AI execution, remediation, or automatic Ticket closure/Incident resolution.
- A mandatory standalone verification stage or a requirement that every Activity include corrective action.

## 4. Participants and ownership

| Participant | Responsibility |
| --- | --- |
| **Maintenance Technician** | Reviews assigned work, selects or reviews checklist guidance, inspects/acts, and submits findings and outcome. |
| **System Monitoring Operator** | Reviews the operational situation and, where authorized, assesses Incident resolution independently of Activity completion. |
| **Ticket Owner** | Reviews work outcome and decides whether to close or continue the Ticket under Flow 04. |
| **Maintenance (Core)** | Owns Maintenance Activity lifecycle and maintenance-related records and evidence references. |
| **Ticket Management (Flow 04)** | Owns Ticket lifecycle, owner/assignee, articles, and the linkage to the source Ticket; Zammad remains the Ticket source of truth. |
| **Asset & Topology (Flow 01)** | Owns canonical Asset identity, placement, QR mapping, and Asset lifecycle. |
| **Monitoring / Incident (Flow 03)** | Owns observed conditions, Incident evidence and resolution decisions. |
| **AI Investigation** | Suggests analyses, checklists and procedures; does not authorize or perform actions. |
| **MR client** | Presents field context and guidance; does not independently change business records or decide outcomes. |

## 5. Main business workflow

```mermaid
flowchart TD
    A["Assigned Ticket — Flow 04"] --> B["Create Maintenance Activity"]
    B --> C["Review Ticket, Incident and Asset context"]
    C --> D["Prepare checklist or runbook"]
    D --> E["Technician starts Activity"]
    E --> F["Identify target Asset via QR when applicable"]
    F --> G["Inspect and record findings"]
    G --> H{"Intervention required?"}
    H -->|Yes| I["Perform authorized work"]
    H -->|No| J["Record inspection outcome"]
    I --> K["Check result when applicable"]
    K --> L["Record actual outcome and evidence"]
    J --> L
    L --> M["Complete Activity"]
    M --> N["Ticket Owner reviews — Flow 04"]

    AI["AI suggestions"] -.-> C
    AI -.-> D
    MR["MR context and guidance"] -.-> F
    MR -.-> G
    MR -.-> I
```

1. An authorized user starts a Maintenance Activity from an existing Ticket. The Activity references that Ticket and the relevant Assets.
2. The technician reviews Ticket details and any available Incident/monitoring evidence, affected-asset identity and location.
3. The technician prepares a suitable checklist or runbook. AI drafts are advisory and require human review before use.
4. The technician starts work, identifies the relevant Asset (QR where applicable), and records inspection findings.
5. If action is necessary, the technician performs only work they are authorized to execute. An inspection-only Activity may proceed directly to outcome recording.
6. Where applicable, the technician checks the operational result, records what was observed, and attaches relevant evidence.
7. The technician submits an outcome and completes the Activity. Ticket Owner review and any Incident resolution occur separately.

## 6. Maintenance Activity lifecycle

```mermaid
stateDiagram-v2
    [*] --> PLANNED: Created from Ticket
    PLANNED --> IN_PROGRESS: Technician starts
    IN_PROGRESS --> COMPLETED: Submit outcome

    PLANNED --> CANCELLED: Cancel before start
    IN_PROGRESS --> ABORTED: Stop after start

    COMPLETED --> [*]
    CANCELLED --> [*]
    ABORTED --> [*]
```

| State | Business meaning |
| --- | --- |
| `PLANNED` | Activity exists; context and guidance can be prepared, and work has not started. |
| `IN_PROGRESS` | Technician is inspecting and/or performing an authorized intervention. |
| `COMPLETED` | Work has ended and its actual outcome is recorded; this does **not** assert the underlying Incident is resolved. |
| `CANCELLED` | Activity is cancelled before work starts. |
| `ABORTED` | Work started but was stopped; the reason and any safety/operational concern are recorded. |

**Deliberate simplification:** Assignment is inherited from the Ticket. Inspection, QR identification, execution, and checking results are steps **within** `IN_PROGRESS`, not independent lifecycle states. There is no mandatory `VERIFYING` or `RESUME` state in the baseline.

## 7. Business rules

| ID | Rule |
| --- | --- |
| **BR-01** | An Activity originates from a valid Ticket. An Incident link is optional because a Ticket can exist without an Incident. |
| **BR-02** | The assigned technician follows the Ticket assignee; Maintenance does not independently own Ticket assignment. Access and execution follow applicable authorization. |
| **BR-03** | An Activity may reference multiple Assets; each recorded action/finding must identify its applicable target when relevant. |
| **BR-04** | A checklist may come from a template/runbook or an AI draft; a user reviews AI-generated steps before using them. |
| **BR-05** | Before a physical intervention, the technician confirms the intended Asset using available identifying information; QR is supported in applicable MR field scenarios, not required for every software-only task. |
| **BR-06** | Inspection-only work is valid; no corrective action is required for completion. |
| **BR-07** | Material work, observations, actions, and actual outcome are recorded. Evidence is attached where applicable and available; do not fabricate evidence. |
| **BR-08** | `COMPLETED` means the Activity ended, not that service recovery succeeded, the Incident is `RESOLVED`, or the Ticket is `CLOSED`. |
| **BR-09** | AI may analyze and propose but cannot approve, execute, or autonomously remediate. |
| **BR-10** | MR presents context and optional guidance; it does not authorize an operation, determine asset state, or decide success. |
| **BR-11** | Maintenance does not automatically resolve an Incident or close a Ticket. Those actions remain with Flow 03 and Flow 04. |
| **BR-12** | Asset lifecycle changes, if applicable, must go through the public Asset & Topology contract; Maintenance must not directly modify Asset storage. The coordination policy remains pending as described in §10. |
| **BR-13** | An Activity can be `ABORTED` when conditions prevent safe continuation. Record the reason and escalate to the relevant Operator/Ticket Owner rather than claiming completion. |

## 8. Logical records and evidence

| Concept | Business purpose |
| --- | --- |
| **Maintenance Activity** | Source Ticket, related Assets, performer, lifecycle and overall outcome. |
| **Inspection** | Checklist responses, observations and findings where used. |
| **Maintenance Record** | Actual steps/actions performed and their outcome. |
| **Verification / result-check record** | Optional identity confirmation or operational check, where applicable; not a mandatory state transition. |
| **Runbook Document** | Reference/metadata for an external procedure or guidance document. |
| **Evidence** | Relevant notes, photos, metrics, logs or references supporting recorded findings/outcome. |

These are **logical business concepts**, not a mandate to create a separate database collection for each.

## 9. Alternate and exception flows

| Situation | Expected behavior |
| --- | --- |
| Ticket is missing, invalid or access is denied | Reject Activity creation or access; do not create an orphaned Activity. |
| Ticket has no Incident | Activity may still proceed using the Ticket and relevant Asset context. |
| Technician determines no intervention is needed | Record inspection-only findings and outcome; Activity may be `COMPLETED`. |
| QR is unavailable or not applicable | Use an authorized alternative identification method as appropriate; do not pretend an unverified QR scan occurred. |
| Referenced Asset is ambiguous or differs from the intended target | Stop intervention until the target is clarified; record the discrepancy. |
| Suggested AI step is unsuitable or unsupported | Technician disregards or revises it; no automatic execution. |
| Recovery check fails or service remains degraded | Record `UNRESOLVED` or relevant outcome; do not auto-resolve Incident/close Ticket. |
| Work cannot continue safely | Transition `IN_PROGRESS → ABORTED`; record reason and notify/escalate through the work process. |
| Activity is cancelled before start | Transition `PLANNED → CANCELLED`; no execution is implied. |
| Monitoring data is missing | Record that the result cannot be confirmed; do not infer that the asset or service is healthy. |

## 10. Cross-flow coordination and unresolved design

### 10.1 Incident, Maintenance and Ticket are independent

| Event | Owning domain and effect |
| --- | --- |
| Technician completes work | Maintenance marks Activity `COMPLETED` with an outcome. |
| Monitoring indicates improvement | Monitoring supplies evidence, not an automatic maintenance outcome. |
| Operator confirms resolution | Flow 03 may mark Incident `RESOLVED` under its own policy. |
| Ticket Owner accepts closure | Flow 04 may mark Ticket `CLOSED`. |

### 10.2 Asset maintenance-state coordination — **ACCEPTED (2026-12-28 Baseline)**

Flow 05 standardizes on **opt-in `requires_asset_lock`** using the lifecycle states `PLANNED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`, and `ABORTED`:

- **BR-01 (Mandatory Ticket Validation):** When `TICKET_API_ENABLED=true`, creating a Maintenance Activity **MUST** validate that `ticket_id` exists and the caller is authorized to access it; orphaned Activities are rejected.
- **BR-02 (Ticket Assignee Inheritance):** Maintenance does not maintain an independent free-form `assigned_to`. Execution actions (`start`, `recordStep`, `complete`) enforce that a `TECHNICIAN` caller matches the source Ticket's current assignee (`OPERATOR` override is permitted with an explicit audit fact).
- **BR-14 / Asset Lock Semantics:**
  - Starting work (`PLANNED → IN_PROGRESS`) with `requires_asset_lock: true` requests `ACTIVE → MAINTENANCE` for affected Assets (with compensating rollback if partial lock fails).
  - Completion (`IN_PROGRESS → COMPLETED`) requests `MAINTENANCE → ACTIVE` **only** when no other locking Activity is `IN_PROGRESS` on that Asset.
  - Abort (`IN_PROGRESS → ABORTED`) **never** auto-unlocks an Asset back to `ACTIVE`.
  - Manual `maintenance-state` transitions back to `ACTIVE` **MUST** be rejected while any locking Activity on that Asset remains `IN_PROGRESS`.
  - Cancelling `PLANNED` work does not modify Asset lifecycle.
  - All Asset transitions go through the Asset & Topology public contract.
- **Evidence & QR Verification:** Maintenance Activities reuse the Ticket signed private evidence storage for optional photo/file evidence attachments and support an optional QR verification record for field tasks. Recurring PM schedules and Shift Handover remain explicitly **out of scope** for the current baseline.

## 11. Acceptance criteria

| ID | Acceptance scenario |
| --- | --- |
| **F5-AC-01** | Authorized user can create an Activity from a valid Ticket, retaining the source Ticket reference and assignee context. |
| **F5-AC-02** | The technician can review available Ticket, Asset and, if linked, Incident context. |
| **F5-AC-03** | A checklist/runbook can be selected or an AI draft reviewed before use. |
| **F5-AC-04** | The MR field scenario resolves the intended Asset through QR and displays its relevant context. |
| **F5-AC-05** | An Activity can cover multiple Assets and associate findings/actions with the relevant target. |
| **F5-AC-06** | Inspection-only work can be completed without performing corrective action. |
| **F5-AC-07** | The technician can record actions, findings, evidence where applicable, and an outcome including unresolved or partial recovery. |
| **F5-AC-08** | The lifecycle permits `PLANNED → IN_PROGRESS → COMPLETED`, cancellation before start and abort after start; no standalone verification state is required. |
| **F5-AC-09** | Completing an Activity does not automatically resolve an Incident or close the Ticket. |
| **F5-AC-10** | AI suggestions do not autonomously execute maintenance actions; authorized human action remains required. |
| **F5-AC-11** | MR guidance does not change Ticket, Incident or Asset state by itself. |
| **F5-AC-12** | Material actions and activity outcomes remain traceable to a user, time, Ticket and relevant Assets. |

## 12. Operational practice references and limitations

The workflow takes inspiration from established operations practices, but **does not claim formal conformity or certification**:

- **Uptime Institute — The Making of a Good Method of Procedure:** emphasizes preparing, controlling, and documenting procedures for operational work. [Reference](https://journal.uptimeinstitute.com/the-making-of-a-good-method-of-procedure/).
- **Uptime Institute — Operational Sustainability:** operational management and procedures support reliable data-center operation. [Reference](https://ats.uptimeinstitute.com/tier-certification/operations).
- **Google SRE — Managing Incidents:** separates operational incident coordination and execution responsibilities. [Reference](https://sre.google/sre-book/managing-incidents/).

The PoC applies the proportional principles of preparation, authorized execution, recorded outcome and human accountability, without implementing a full production data-center operations management framework.

## 13. Open implementation decisions

1. **Asset lifecycle coordination (Flow 01 BR-14):** when `IN_PROGRESS` should set `MAINTENANCE`, and the safe return/abort policy for overlapping activities.
2. **Activity outcome vocabulary:** exact allowed outcome values and how partial recovery is represented.
3. **Controlled service restart demo:** whether it is in the committed baseline and, if so, its authorization/execution boundary.
4. **MR navigation:** optional enhancement; do not make navigation a prerequisite for baseline Activity completion.
5. **Incident resolution policy:** Flow 03 Operator resolution is independent; define detailed resolution criteria in its owning flow/integration design.

---

## 14. Bổ sung triển khai thực tế: Vòng đời Incident mở rộng, Ticket Draft & AI SRE Pipeline

> **Đối chiếu mã nguồn:**  
> - `core-backend/src/modules/incidents/` (`domain/incident.ts`, `application/incident-lifecycle.use-cases.ts`, `presentation/incidents.controller.ts`, `presentation/restate/incident-investigation.workflow.ts`, `application/feedback-outbox-nats.consumer.ts`)  
> - `core-backend/src/modules/maintenance/presentation/maintenance.controller.ts`  
> - `ar-imms-data-platform/src/ai_runtime/` (`app.py`, `orchestrator.py`, `investigation_agent.py`, `rag_agent.py`, `brief_builder.py`), `arimms_dp/pipeline.py`, `knowledge/retriever.py`

### 14.1 Vòng đời Incident & Các năng lực vận hành hoàn thiện (BE 1.1–1.4)

Trong mã nguồn `incidents`, trạng thái Incident (`IncidentStatus`) gồm 8 trạng thái đầy đủ: `CANDIDATE`, `DISMISSED`, `OPEN`, `INVESTIGATING`, `REMEDIATING`, `VERIFYING`, `RESOLVED`, `CLOSED`. Bên cạnh các thao tác đơn lẻ (`confirm`, `dismiss`, `PATCH /severity`, `resolve`, `close`) và luồng sự kiện thời gian thực (`GET /api/v1/incidents/stream` qua SSE), hệ thống đã hoàn thiện các năng lực sau:

| Năng lực / Endpoint | Quyền | Hành vi nghiệp vụ thực tế từ code |
| --- | --- | --- |
| **Bulk Dismiss Candidates**<br/>`POST /api/v1/incidents/bulk-dismiss` | `incident:manage` | Đóng hàng loạt tối đa `100` Incident `CANDIDATE` trong cùng một `UnitOfWork` transaction (hỗ trợ `Idempotency-Key`). Áp dụng **partial-success reporting**: các ID hợp lệ ở trạng thái `CANDIDATE` chuyển sang `DISMISSED` kèm `dismiss_reason` và audit (`bulk: true`); các ID không tồn tại hoặc không ở trạng thái `CANDIDATE` được liệt kê vào `skipped[]` (`NOT_FOUND` \| `STATE_CONFLICT`) mà không rollback toàn batch. |
| **Persisted Ticket Draft**<br/>`POST /api/v1/incidents/:incident_id/ticket-draft`<br/>`GET /api/v1/incidents/:incident_id/drafts` | `incident:manage` (tạo)<br/>`incident:read` (xem) | Chỉ cho phép tạo Ticket Draft khi Incident đang ở trạng thái xác nhận hoạt động (`OPEN` \| `INVESTIGATING` \| `REMEDIATING`). Draft được lưu bền vững (`draft_id`, `revision`, `title`, `description`, `asset_ids` tự suy ra từ `assetRefs` nếu không truyền) và có thể liệt kê lại toàn bộ lịch sử qua `GET /drafts` (sắp xếp mới nhất trước). |
| **Điều phối & Retry AI Investigation**<br/>`POST /api/v1/incidents/:incident_id/investigate` | `incident:manage` | Khi Operator confirm (nếu bật `INCIDENT_AUTO_INVESTIGATION_ENABLED=true`) hoặc bấm chạy lại thủ công qua `POST /investigate` (`202 Accepted`, hợp lệ khi Incident ở `OPEN` \| `INVESTIGATING` \| `REMEDIATING`), hệ thống tạo một `InvestigationRunRecord` (`REQUESTED`), ghi outbox `incidents.investigation.requested` và khởi chạy Restate workflow `IncidentInvestigationWorkflow`. Workflow chuyển Incident sang `INVESTIGATING`, đánh dấu run `RUNNING`, gửi context cho `ai_runtime` và chờ callback tối đa `INCIDENT_INVESTIGATION_TIMEOUT_SECONDS` (mặc định `120s`); nếu quá hạn hoặc dispatch lỗi sẽ ghi `TIMED_OUT` hoặc `FAILED`. |
| **Callback báo cáo AI**<br/>`POST /api/v1/incidents/:incident_id/investigations` | `SreAgentTokenGuard` | Endpoint nội bộ để `ai_runtime` nộp `InvestigationReportRecord`, chuyển run sang `COMPLETED`, gắn `root_asset_ref` (nếu chưa có), phát SSE `incident.investigation_ready` và đánh thức Restate workflow. |
| **Engineer Feedback & Flywheel**<br/>`POST /api/v1/incidents/:incident_id/feedback` | `incident:manage` | Kỹ sư đánh giá chất lượng phân tích AI với `label` (`accurate` \| `false_positive` \| `wrong_rca` \| `unhelpful_checklist`), kèm `confirmed_root_cause`, `effective_steps`, `verified_by_engineer`, `notes`. Hệ thống ghi outbox `incidents.feedback.submitted` (v1) và `FeedbackOutboxNatsConsumer` phát lên NATS JetStream subject `incidents.feedback.submitted.v1` để làm giàu kho tri thức `incident_cases`. |

### 14.2 Kiến trúc AI SRE Investigation Pipeline (`ai_runtime` + `arimms_dp` + Qdrant RAG)

Dịch vụ `ai_runtime` (`POST /v1/investigations` trên FastAPI `:8090`) tuân thủ nghiêm ngặt ranh giới **chỉ đọc (`READ_ONLY`)**, hoàn toàn không import `storage.store` và không thực thi bất kỳ hành động thay đổi trạng thái hệ thống nào:

```mermaid
flowchart LR
    CORE["core-backend<br/>Restate IncidentInvestigationWorkflow"] -->|Dispatch Context| API["ai_runtime (:8090)<br/>POST /v1/investigations"]
    subgraph LG["LangGraph Orchestrator (<= 2 rounds, deadline 80s)"]
        R1["Round 1: build_v1<br/>IncidentSnapshotV1"] --> AR["analyze_and_retrieve"]
        AR --> DP["arimms_dp (6 blocks)<br/>Metrics / Logs / Traces / Fusion / PageRank RCA"]
        AR --> RAG["Qdrant Hybrid RAG<br/>runbooks + incident_cases (abstain-on-miss)"]
        AR --> COND{"Thiếu findings /<br/>baseline fallback /<br/>thiếu metrics_meso?"}
        COND -->|Có & Round < 2 & còn deadline| R2["Round 2: expand_v2 (6h)"]
        R2 --> AR
        COND -->|Đủ dữ liệu hoặc hết Round/Deadline| BB["brief_builder<br/>Guardrail & Fallback"]
    end
    API --> R1
    BB -->|ok / degraded / abstain| CB["POST /api/v1/incidents/:id/investigations"]
    CB --> CORE
```

Các chốt chặn an toàn và độ tin cậy trong pipeline:

1. **LangGraph Hard Cap (`orchestrator.py`):** Tối đa **2 vòng (`MAX_ROUNDS = 2`)** và deadline mặc định **80 giây (`DEADLINE_SECONDS = 80`)**. Round 2 (`expand_v2` mở rộng cửa sổ 6 giờ) chỉ kích hoạt khi Round 1 không tìm thấy anomaly, phải dùng `macro_baseline_fallback`, hoặc thiếu `metrics_meso`.
2. **Engine tất định 6 khối dùng chung (`arimms_dp/pipeline.py`):** Chạy giống hệt nhau giữa Online `ai_runtime` và Offline `Eval Harness` trên `IncidentSnapshotV1` bất biến:
   - *Block 1 (Freshness Router):* Phân biệt dữ liệu thiếu (`missing_data`) với signal không áp dụng cho loại tài sản (`not_applicable`).
   - *Block 2 (Metrics):* Đối chiếu `metrics_meso` với `metrics_macro_baseline` (T-24h).
   - *Block 3 (Logs):* Drain3 log burst scoring (60s/5m burst + onset 1s, baseline strictly pre-fault).
   - *Block 4 (Traces & Events):* RED/self-time và change events (tùy chọn, thiếu không làm tắc pipeline).
   - *Block 5 (Chronological Fusion & Maintenance Filter):* Hợp nhất chuỗi thời gian và gắn cờ/lọc nhiễu trong `maintenance_windows`.
   - *Block 6 (Topology PageRank RCA):* Xếp hạng tối đa `top_k_rca = 3` root-cause candidates theo 4 loại cạnh topology (loại trừ findings đang bị maintenance suppress).
3. **Qdrant Hybrid RAG với cơ chế Abstain-on-Miss (`knowledge/retriever.py`):**
   - Tìm kiếm hybrid (Dense + Sparse BM25 RRF fusion) trên 2 collection `runbooks` và `incident_cases` với hard metadata pre-filtering (`asset_types`, `services`, `env`) và kiểm tra hạn hiệu lực `valid_to`.
   - Áp dụng đồng thời hai ngưỡng: `min_score >= 0.20` và `min_lexical_overlap >= 0.30`. Nếu không có tài liệu nào đạt ngưỡng, RAG chủ động **từ chối trả lời (`abstained = True`)** thay vì ép sinh checklist không có căn cứ.
4. **3 trạng thái đầu ra của Brief (`status: 'ok' | 'degraded' | 'abstain'` trong `brief_builder.py`):**
   - **`abstain`:** Cả telemetry (`not evidence.findings`) lẫn RAG (`knowledge.abstained`) đều không có bằng chứng -> trả `hypotheses = []`, `timeline = []`, `checklist = []`, `citations = []` kèm `abstain_reason`.
   - **`degraded`:** Có bằng chứng từ `arimms_dp` nhưng `llm` chưa được cấu hình, lỗi hoặc timeout -> tự động fallback về tóm tắt tất định (`model = 'arimms-dp-deterministic'`), giữ nguyên `hypotheses` và `timeline` từ `arimms_dp`.
   - **`ok`:** LLM (`GeminiLLMProvider`, mặc định `gemini-2.5-flash`) tổng hợp `summary`, `checklist` và `worklog_draft` từ ngữ cảnh đã kiểm chứng; mọi `evidence_query_refs` do LLM trả về đều được lọc đối chiếu whitelist với `verified_refs` thực tế để ngăn bịa đặt trích dẫn.

### 14.3 Cập nhật phạm vi Maintenance Activities cho cả Ticket-driven & Scheduled PM

Ngoài luồng Ticket-driven truyền thống, `MaintenanceController` (`/api/v1/maintenance-activities`) đã mở rộng để hỗ trợ liên kết với module `scheduling` (chi tiết xem [Flow 06](./06-scheduling-and-recurring-pm.md)):
- Mỗi Activity có thể gắn thêm `schedule_id`, `occurrence_id`, `maintenance_window_id`, `scheduled_start_at_utc`, `scheduled_end_at_utc`, `due_at_utc` và cờ `requires_asset_lock` (tương ứng `LOCK_ON_START`).
- **Quy tắc bảo vệ trạng thái Asset:** Chỉ khi `requires_asset_lock = true`, thao tác `POST /:activity_id/start` (`maintenance:execute`) mới khóa Asset sang `MAINTENANCE`; `cancel` (từ `PLANNED`) không chạm tới Asset, và `abort` (từ `IN_PROGRESS`, quyền `maintenance:manage`) **không bao giờ tự động mở khóa Asset** về `ACTIVE` để tránh đưa thiết bị chưa an toàn trở lại vận hành.
- Hoàn tất Activity (`POST /:activity_id/complete`, `maintenance:execute`) ghi nhận `outcome` và `outcome_note`, tách biệt hoàn toàn với việc đóng Ticket (Flow 04) hay `resolve`/`close` Incident (Flow 03).
