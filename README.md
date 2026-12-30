# AR-IMMS Shared Documentation (`docs/shared`)

Canonical product requirements, architecture decisions, business rules, API contracts, and client integration guides shared across AR-IMMS repositories.

---

## Navigation by Role

### 1. Web Frontend Developer (DCIM Dashboard)

Read the guides in order (`00` → `05`), and generate TypeScript clients **only** from [`contracts/public-api/`](contracts/public-api/):

| Order | Guide | OpenAPI Spec (`contracts/public-api/`) | Scope |
|---|---|---|---|
| 0 | [00 — Start Here](guides/web-frontend/00-START-HERE.md) | [`core-api-baseline.openapi.yaml`](contracts/public-api/core-api-baseline.openapi.yaml) | HTTP envelope, auth, `204`/`401`/`403`/`409`/`412`, Problem Details, OpenAPI codegen |
| 1 | [01 — IAM & Account Setup](guides/web-frontend/01-iam-and-account.md) | [`iam-v1.openapi.yaml`](contracts/public-api/iam-v1.openapi.yaml) | Browser/native login, refresh/CSRF, RBAC, user admin, email account setup |
| 2 | [02 — Asset & Topology](guides/web-frontend/02-asset-topology.md) | [`asset-topology-v1.openapi.yaml`](contracts/public-api/asset-topology-v1.openapi.yaml), [`asset-graph-v1.openapi.yaml`](contracts/public-api/asset-graph-v1.openapi.yaml) | Data centers, sites, rooms, grid/ETags, racks, assets, QR, dependency graph |
| 3 | [03 — Fleet & Config](guides/web-frontend/03-fleet-and-config.md) | [`fleet-management-v1.openapi.yaml`](contracts/public-api/fleet-management-v1.openapi.yaml) | Bootstrap, invitations, summary V2, revisions, composer, deployments, policies, ops |
| 4 | [04 — Monitoring & Incidents](guides/web-frontend/04-monitoring-incident.md) | [`monitoring-incident-v1.openapi.yaml`](contracts/public-api/monitoring-incident-v1.openapi.yaml), [`ai-chat-v1.openapi.yaml`](contracts/public-api/ai-chat-v1.openapi.yaml), [`notifications-v1.openapi.yaml`](contracts/public-api/notifications-v1.openapi.yaml), [`realtime-events-v1.openapi.yaml`](contracts/public-api/realtime-events-v1.openapi.yaml) | Alerts, alert rules, incident lifecycle, AI chat, notification channels, unified SSE stream |
| 5 | [05 — Scheduling, Maintenance & Audit](guides/web-frontend/05-scheduling-and-proposal.md) | [`scheduling-v1.openapi.yaml`](contracts/public-api/scheduling-v1.openapi.yaml), [`maintenance-v1.openapi.yaml`](contracts/public-api/maintenance-v1.openapi.yaml), [`ticket-v1.openapi.yaml`](contracts/public-api/ticket-v1.openapi.yaml), [`audit-v1.openapi.yaml`](contracts/public-api/audit-v1.openapi.yaml) | Maintenance activities/windows, recurring PM, AI schedule proposals, Zammad tickets, audit log |

**Operator Handbook (DC Ops):**
[00 — Quick Start](guides/operator-handbook/00-quick-start-dc-ops.md) · [01 — Triage Incidents & AI SRE](guides/operator-handbook/01-triage-incidents-and-ai-sre.md) · [02 — Manage Alert Rules](guides/operator-handbook/02-manage-alert-rules.md) · [03 — Plan Maintenance & PM](guides/operator-handbook/03-plan-maintenance-and-pm.md) · [04 — Review AI Schedule Proposals](guides/operator-handbook/04-review-ai-schedule-proposals.md)

> Ignore `contracts/internal/` — those are backend-to-backend and agent-to-ingress contracts.

---

### 2. Unity / Mixed-Reality Developer (Meta Quest 3S)

| Resource | Purpose |
|---|---|
| [00 — Unity Integration Guide](guides/unity-ar/00-unity-integration-guide.md) | Native auth, QR scan (`GET /asset-topology/qr/{value}`), 3D room/rack map, blast radius, live agent status/snapshots, incident SSE stream, and Prometheus/Grafana `node_id` note |
| [`asset-topology-v1.openapi.yaml`](contracts/public-api/asset-topology-v1.openapi.yaml) | QR resolution, room grid coordinates (`origin: lower-left`), rack U placement |
| [`asset-graph-v1.openapi.yaml`](contracts/public-api/asset-graph-v1.openapi.yaml) | Dependency graph and blast radius for AR overlays |
| [`fleet-management-v1.openapi.yaml`](contracts/public-api/fleet-management-v1.openapi.yaml) | Agent runtime, component diagnostics, live OTel snapshots |
| [`monitoring-incident-v1.openapi.yaml`](contracts/public-api/monitoring-incident-v1.openapi.yaml) | Firing alerts and real-time incident SSE stream |

---

### 3. Backend / DevOps / Agent Engineer

| Area | Entry Point | Scope |
|---|---|---|
| Architecture & Ownership | [Architecture Index](architecture/README.md), [Service Ownership](architecture/ownership.md), [Fleet Overview](architecture/fleet-management/overview.md), [ADR-0001](architecture/adr-0001-dual-mode-asset-aware-ai-sre.md), [ADR-0002](architecture/adr-0002-data-platform-and-ai-runtime.md) | Service boundaries, dual-mode AI SRE, Data Platform & AI Runtime, Fleet V2 control plane |
| Internal Fleet Contracts | [Fleet Internal Contract Index](contracts/internal/fleet-events-and-grpc/README.md) | mTLS gRPC (`fleet.proto`), NATS JetStream `FLEET_EVENTS` / `FLEET_COMMANDS`, OpAMP integration |
| Protobuf Definitions | [`fleet.proto`](contracts/internal/proto/arimms/fleet/v1/fleet.proto) | Canonical gRPC schema shared by `core-backend` and `fleet-manager` |
| Agent & Ingress HTTP | [`fleet-agent-http-v1.openapi.yaml`](contracts/internal/fleet-agent-http-v1.openapi.yaml) | Agent enrollment exchange, OTLP credential introspection (`node_id` + `agent_id`), self-uninstall, discovery |
| Internal AI & SRE HTTP | [`core-sre-read-v1.openapi.yaml`](contracts/internal/core-sre-read-v1.openapi.yaml), [`ai-runtime-http-v1.openapi.yaml`](contracts/internal/ai-runtime-http-v1.openapi.yaml) | Core read-only SRE endpoints (`SreAgentToken`), AI Runtime investigations/chat/scheduling/metrics |
| OpAMP & AI SRE Schemas | [OpAMP Contract](contracts/internal/opamp/README.md), [AI SRE Readonly Toolset](contracts/internal/ai-sre/readonly-toolset-v1.schema.json) | OpAMP protocol profile and AI SRE toolset JSON Schema |
| Verification Matrix | [Fleet Verification Matrix](integration/fleet-management/verification-matrix.md) | Cross-repo integration checks and invariants |
| Fleet Handoff & Runbook | [Stack Builder & Secret Injection Handoff](integration/fleet-management/handoff-stack-builder-and-secrets.md), [Fleet Operational Runbook](integration/fleet-management/runbook.md), [Cloud Monitoring Onboarding](integration/fleet-management/cloud-monitoring-onboarding.md) | Merged baseline, API/agent contracts, cloud Coolify/Tailscale deployment, day-2 ops |

---

## Product, Business Rules & Engineering Policy

- [Product Overview](PRODUCT.md) — System scope, flows, and repository map
- [Glossary](GLOSSARY.md) — Canonical domain terminology
- **Business Flows:**
  - [01 — Infrastructure & Asset Management](business/01-infrastructure-asset-management.md)
  - [02 — Agent Registration & Fleet Management](business/02-agent-registration-management.md)
  - [03 — Monitoring & Anomaly Detection](business/03-monitoring-anomaly-detection.md)
  - [04 — Ticket Management](business/04-ticket-management.md)
  - [05 — Incident, Maintenance, AI & AR](business/05-incident-maintenance-ai-ar.md)
- [AI Coding Policy](engineering/AI_CODING_POLICY.md)
- [Cross-Repo Pending Issues & Backlog Index](issues/README.md) — Categorized pending enhancements (`Batch 3`) and deferred contract items
