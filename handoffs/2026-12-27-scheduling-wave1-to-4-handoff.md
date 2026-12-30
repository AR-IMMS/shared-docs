# Session Handoff — Scheduling, Recurring PM & Proposal Agent (Wave 1–4.2 Done -> Wave 5 Frontend)

**Date:** 2026-12-27  
**Branch:** `epic/incident-maintenance-alert` (across all 4 backend/infra repos)  
**Next Session Focus:** **Wave 5 — `ar-imms-frontend` UI & Frontend Integration Guide** (`05-scheduling-and-proposal.md`), integrating against the verified local Docker stack (`http://localhost:18080/api/v1`).

---

## 1. Overall Checklist & Business Roadmap

### Completed
- [x] **BE 1.1 – 1.4 (Incidents & Alerts):** Persisted ticket drafts, bulk-dismiss, suppression state, filtered keyset pagination.
- [x] **Wave 1 (Contracts, IAM & Cross-Context Ports):**
  - Single-DC deployment model (`Asia/Ho_Chi_Minh`, fixed UTC+7, no DST; all DB/API/event timestamps in UTC).
  - OpenAPI `scheduling-v1.openapi.yaml` & additive fields on `maintenance-v1.openapi.yaml` (strictly compliant with the 10 Data & API Contract Golden Rules).
  - IAM `scheduling:*` permissions, `@ApiSchemaVersion`, `ConflictProblem`.
  - Monitoring alert suppression hook + `reconcileClosedWindow()` + alert query port.
  - Maintenance & Ticket inbound command ports.
- [x] **Wave 2 (`core-backend` `SchedulingModule`):**
  - Maintenance Windows, Blackout Periods, Recurring PM Schedules, Scheduling Proposals (`On-Demand AI` & `Proactive Scan`), N+1 redundancy conflict check + `IT_ADMIN` override.
  - MongoDB stores & migrations (including `20261227T040000Z_scheduling_query_indexes`).
  - Restate workflows: `SchedulingOrchestrationIngress`, `MaintenanceWindowWorkflow`, `PmScheduleWorkflow`, `ProactiveSchedulingScanWorkflow`.
  - 5 REST controllers under `/api/v1/scheduling/*` (including `GET .../:id` endpoints and single callback `POST /api/v1/scheduling/proposals/callback`).
- [x] **Wave 3 (`ar-imms-data-platform` AI Scheduling Agent):**
  - Strict/tolerant Pydantic contracts (`src/contracts/v1/scheduling.py`).
  - Deterministic solver, proactive consolidator, LLM rationale synthesizer with explicit `fallback_reason_code` (`LLM_NOT_CONFIGURED | LLM_UNAVAILABLE | LLM_INVALID_OUTPUT`) and clear non-LLM warning in `rationale`.
  - FastAPI routes mounted in `src/ai_runtime/app.py`.
- [x] **Wave 4 & 4.2 (Backend Readiness Review, Remediation & Live Stack Verification):**
  - Fixed all 9 readiness findings (`F-01`–`F-09`: `TriggerScanDto` Zod fix, env fallbacks + `compose.yaml` wiring, Restate `PmScheduleWorkflow` & `ProactiveSchedulingScanWorkflow` fixes, `expiresAtUtc` enforcement on `approve()`, Mongo query indexes, `GET .../:id` endpoints, `returnDocument: 'after'`, `ar-imms-infra` `ticket.py` / `deployment.py` updates).
  - Verified `core-backend` (`redocly lint`, `tsc --noEmit`, `eslint`, `check-architecture.mjs`, `nest build`, 44/44 Jest suites / 208 tests), `ar-imms-data-platform` (`lint-imports` 7/7, `pytest` 15/15), `ar-imms-infra` (`unittest` 38/38), and live local Docker stack (`PROFILE=ticket`, Zammad + `sre-agent` + 6 Restate services).

### Remaining — Wave 5 (`ar-imms-frontend` & Docs)
- [ ] Write/update frontend guide: `docs/shared/guides/web-frontend/05-scheduling-and-proposal.md`.
- [ ] **Maintenance Windows UI:** Create/Cancel/End-Early, display N+1 conflict `409 ConflictProblem` + `IT_ADMIN` override confirmation flow.
- [ ] **Blackout Periods UI:** CRUD / list management.
- [ ] **Recurring PM Schedules UI:** Create/Pause/Resume/Cancel, display next wakeup/occurrence in `Asia/Ho_Chi_Minh` (UTC+7).
- [ ] **Scheduling Proposals UI:** Trigger On-Demand AI & Proactive Scan (`CREATE_FROM_SCAN`), display explicit warning badge when `fallback_reason_code` is present (so engineers do not mistake deterministic fallback for active LLM reasoning), Approve/Reject + expiry countdown.
- [ ] **Frontend E2E / Smoke Verification:** Verify against live local stack (`http://localhost:18080/api/docs`).
- [ ] **Epic Merge Prep:** Open/review PRs across repos (remember: **never squash-merge**; use `--merge` or `--rebase`).

---

## 2. Repositories, Branches & Key Commits

All repositories are on branch **`epic/incident-maintenance-alert`** and pushed to `origin` (except the 1-line `TicketCommandsBridgeModule` fix noted below):

| Repository | Latest Pushed Commits | Notes |
| :--- | :--- | :--- |
| `core-backend/docs/shared` (submodule) | `9e5e0b7` `docs(contracts): add scheduling-v1 OpenAPI spec and additive maintenance schedule fields`<br>`63e1a37` `docs(contracts): add incident drafts, bulk-dismiss, suppression state, and list filters` | This handoff doc is committed on top of `9e5e0b7`. |
| `core-backend` | `23585c7` `feat(app): wire SchedulingModule, bridges, migrations, and shared contracts`<br>`123eae5` `feat(scheduling): implement SchedulingModule engine, Restate workflows, and API`<br>`0cfa83e` `feat(maintenance,ticket): expose scheduling command ports and schedule fields`<br>`a91541f` `feat(monitoring): add window suppression hook, reconciliation, and alert query port`<br>`af75597` `feat(platform,iam): add scheduling RBAC permissions, @ApiSchemaVersion, and conflict problem details`<br>`6ca8ab5` `docs(scheduling): add Single-DC design spec and 5-wave implementation plan` | **Uncommitted local fix:** `src/app/ticket-commands-bridge.module.ts` (fixed `UnknownExportException` when `TICKET_API_ENABLED=true` by exporting `TicketModule` only; verified with `tsc`, `lint`, `lint:architecture`, `build`, and running in Docker). Commit & push together with `docs/shared` submodule pointer when ready. |
| `ar-imms-data-platform` | `a7c6e0d` `feat(ai-runtime): add deterministic Scheduling Proposal Agent, proactive consolidator, and FastAPI routes`<br>`d436f71` `feat(contracts): add strict/tolerant Scheduling Proposal v1 Pydantic contracts` | Clean. |
| `ar-imms-infra` | `091c46a` `feat(infra): wire scheduling agent env vars, Restate services, and sre-agent in ticket profile` | Clean (local `.env` files are gitignored). |

---

## 3. Local Docker Stack & Environment Notes

- **Current State:** Full `PROFILE=ticket` stack is running and smoke-checked (`PASS: ticket + Zammad stack readiness and registration`).
  - Core API Docs: `http://localhost:18080/api/docs`
  - Core Health Ready: `http://localhost:18080/health/ready`
  - Restate Admin: `http://localhost:9070/deployments` (all 6 Core services registered)
- **Notes for Next Session:**
  - `MONITORING_GRAFANA_WEBHOOK_TOKEN` in `ar-imms-infra/deploy/.env` was synced with `deploy/env/core.env` so `python scripts/bootstrap.py up --profile ticket` runs cleanly.
  - If rebuilding after fresh Restate state changes on `http://core-backend:9080`, reconcile Restate deployment if `bootstrap.py` reports partial registration.

---

## 4. Key References (Do Not Duplicate)

- Master Plan: `core-backend/docs/superpowers/plans/2026-12-27-scheduling-and-proposal-agent-plan.md`
- Public API Contracts:
  - `core-backend/docs/shared/contracts/public-api/scheduling-v1.openapi.yaml`
  - `core-backend/docs/shared/contracts/public-api/maintenance-v1.openapi.yaml`
- Frontend Guides Root: `core-backend/docs/shared/guides/web-frontend/00-START-HERE.md`

---

## 5. Suggested Skills for Next Session

- **`fk`** (`C:\Users\pvduc\.agents\skills\fk\SKILL.md`) — For designing and implementing Wave 5 UI components, UX states, and accessibility in `ar-imms-frontend`.
- **`context7-mcp`** (`C:\Users\pvduc\.agents\skills\context7-mcp\SKILL.md`) — For up-to-date frontend framework/library API references.
- **`pr`** (`d:\Study\FPTU\FPTU\WDP301\projects\ar-imms\core-backend\.agents\skills\pr\SKILL.md`) — When authoring PR descriptions at epic completion.
