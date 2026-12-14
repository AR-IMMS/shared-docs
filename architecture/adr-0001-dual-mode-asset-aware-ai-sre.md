# ADR-0001: Dual-Mode Asset-Aware AI SRE & Backend-First MVP Contracts

- **Status:** ACCEPTED — Backend-First MVP Contract Lock
- **Date:** 2026-12-12
- **Scope:** Bridges `ar-imms-infra` (LGTM + Grafana Alerting + `chaos-runner`), `ar-imms-data-platform` (`arimms_dp` offline/live scoring), `core-backend` (Asset Graph + Monitoring + Incident + Ticket + Maintenance Activity + Audit), and Python `sre-agent`.
- **Delivery Phase:** **Backend-First MVP** — verifies the complete end-to-end incident loop strictly via REST/JSON + SSE APIs (Web Dashboard and Meta Quest 3S MR client are deferred while locking their HTTP/SSE contracts).

---

## 1. Decision Drivers & Invariants

1. **Single Rule Evaluator (`F3-BR-03`):** Grafana Alerting is the **sole** alert rule evaluator (threshold, no-data/stale, and anomaly-score alerts). `core-backend` normalizes, deduplicates, asset-links, and correlates incoming alert webhooks; it never implements a competing rule engine.
2. **Core Owns the Asset Graph:** `core-backend` is the authoritative system of record for `Site -> Room -> Rack -> Node -> Workload` (+ `PDU`, `COOLING`). `ar-imms-data-platform` consumes versioned snapshots (`graph_version`) via `GET /api/v1/asset-graph`.
3. **One Shared Library, Two Drivers:** Live anomaly scoring (`live-scorer`), log template mining (Drain3 `<URL_HOST>` + `sha256_12`), and graph RCA rankers import the shared `arimms_dp` library using the same declarative YAML definitions (`MetricDefinition`, `FeatureSet`) and saved baseline-fit model artifacts (`models/{detector}/{feature_set_hash}.joblib`) — zero duplicated transform/detector code.
4. **Human-in-the-Loop & Read-Only AI (`F3-BR-05`, `F3-BR-09`, `BR-09`, `BR-11`):**
   - Operators confirm/dismiss `CANDIDATE` incidents and explicitly trigger Ticket creation via `TicketWorkflowLinksPort`.
   - The AI SRE Agent operates strictly with `READ_ONLY` tools (`incident:read`, `telemetry:read`), enforces `staleness_s > 90 => missing_data`, and never mutates infrastructure, assets, tickets, or lifecycle state.
   - Auto-recovery monitors contributing alerts + freshness and transitions `REMEDIATING -> VERIFYING` (`recovery_observed = true`); closure to `RESOLVED` / `CLOSED` remains an explicit human operator decision.
5. **Deterministic-First MVP Correlation:** Deduplicates by Grafana `fingerprint`, groups via temporal window (`W_join = 2m/5m`, `W_max = 15m/30m`) + Asset Graph distance (`d <= 2`), and reserves a pluggable `PairwiseAdjudicatorPort` interface for bounded COLA LLM fallback (`0.4 <= s < 0.7`) in a later evaluation milestone.

---

## 2. Target Architecture Diagram (Dual-Mode Bridge)

```mermaid
flowchart TB
  subgraph OBS["Observability & Chaos Plane (ar-imms-infra)"]
    Workloads["edge-probe / fleet-sim / chaos-runner"] -->|OTLP| OTelGW["OTel Gateway"]
    OTelGW --> Prom["Prometheus (:9090)"]
    OTelGW --> Loki["Loki (:3100)"]
    OTelGW --> Tempo["Tempo (:3200)"]
    Prom & Loki & Tempo --> Grafana["Grafana Alerting (F3-BR-03 Single Evaluator)"]
  end

  subgraph LIB["Shared arimms_dp Library (ar-imms-data-platform)"]
    Defs["definitions/*.yaml + Causal Transforms + Drain3"]
    Models["Saved Baseline Models (robust_zscore / iforest)"]
    Defs --- Models
  end

  subgraph OFFLINE["Offline Batch & Evaluation Plane (ar-imms-data-platform)"]
    L0["L0 Immutable Raw (Prom / Loki / Tempo / Chaos / AssetGraph / Alerts)"]
    JS["NATS JetStream (DP_RUNS / DP_TASKS)"] --> L0
    L0 --> L1L3["L1-L3 Parquet & DuckDB (Features + Dual Labels)"]
    L1L3 --> Eval["L4 Eval Harness (AC@k, Avg@k, Grouping F1, Agent Cost)"]
    L1L3 --> Explorer["Feature Explorer (DuckDB UI / Marimo, GT-isolated)"]
    Models <-->|fit baseline & persist| L1L3
  end

  subgraph ONLINE["Online Real-Time Incident & HITL Loop (core-backend + sre-agent)"]
    Scorer["live-scorer (15s tick)"] -->|arimms_anomaly_score via OTLP| OTelGW
    Grafana -->|POST /monitoring/alerts/grafana| Mon["Core Monitoring: Normalize -> Dedup -> Asset-Link"]
    AssetGraph["Core Asset Graph (Site->Room->Rack->Node->Workload)"] -->|deterministic lookup| Mon
    Mon -->|d<=2, W_join + PairwiseAdjudicatorPort| Inc["Core Incident + Restate Workflow"]
    Inc -->|SSE & REST API| API["Backend-First API / Future Web & MR"]
    Inc -->|trigger on OPEN| Agent["sre-agent (READ_ONLY MCP Toolset, max 12 calls)"]
    Agent -.->|POST InvestigationReport & Checklist Draft| Inc
    API -->|confirm / draft ticket (F3-BR-05, F3-BR-09)| Ticket["Core Ticket (Zammad) + Maintenance Activity"]
    RecWatch["Recovery Watcher"] -->|alerts clear & fresh| Inc
  end

  LIB -.->|imported by| Scorer
  LIB -.->|imported by| Agent
  AssetGraph -->|GET /api/v1/asset-graph snapshot| L0
  Prom -.->|sliding query_range| Scorer
  Prom & Loki & Tempo -.->|read-only evidence, stale>90s| Agent
  Inc -->|resolved episodes write-back| L0
```

> **Cross-cutting Audit Note:** All operator confirmations, severity overrides, Draft Ticket promotions, Maintenance Activity outcomes, Investigation Reports, and Incident closures emit transactional Outbox events (`PlatformEventsModule`) into `AuditModule` (`audit_records`) without bypassing domain boundaries.

---

## 3. Backend-First E2E Sequence Diagram

```mermaid
sequenceDiagram
  autonumber
  participant Chaos as chaos-runner / edge-probe
  participant Graf as Grafana Alerting
  participant Mon as Core Monitoring + Correlator
  participant Inc as Core Incident (Restate)
  participant Op as Operator / Tech (REST API)
  participant SRE as sre-agent (READ_ONLY)
  participant Tick as Core Ticket + Maintenance

  Chaos->>Graf: Inject fault (SCN-02 OOM / SCN-06 Latency)
  Graf->>Mon: POST /api/v1/monitoring/alerts/grafana (webhook)
  Mon->>Mon: Normalize -> Dedup(fingerprint) -> Asset-Link(agent_id/host) -> Group(d<=2)
  Mon->>Inc: Create/update Episode -> Incident [CANDIDATE]
  Op->>Inc: POST /api/v1/incidents/{id}/confirm [OPEN -> INVESTIGATING]
  Inc->>SRE: Dispatch Investigation (asset_ref, incident_id, window)
  SRE->>Graf: Read-only queries (Prom/Loki/Tempo/Core Graph/Runbooks, stale>90s guard)
  SRE-->>Inc: POST /api/v1/incidents/{id}/investigations (hypotheses + checklist_draft)
  Op->>Inc: POST /api/v1/incidents/{id}/ticket-draft (review draft + select assignee)
  Op->>Tick: Create Ticket (via TicketWorkflowLinksPort) & Maintenance Activity [PLANNED]
  Inc-->>Inc: Transition to [REMEDIATING]
  Op->>Tick: POST /maintenance-activities/{id}/start -> /steps/{s} -> /complete (BR-08)
  Graf-->>Mon: Resolved alert webhook + freshness OK for hold window
  Mon->>Inc: Recovery observed -> auto-transition [VERIFYING] (BR-11)
  Op->>Inc: POST /incidents/{id}/resolve -> /close [RESOLVED -> CLOSED + Audit + Learn]
```

---

## 4. Reconciled Incident, Ticket & Maintenance State Machine

```mermaid
stateDiagram-v2
  [*] --> CANDIDATE: Episode crosses threshold (>=1 critical or >=2 fingerprints)
  CANDIDATE --> DISMISSED: Operator dismiss (audit)
  CANDIDATE --> OPEN: Operator confirm (F3-BR-05)
  OPEN --> INVESTIGATING: Auto-dispatch read-only sre-agent
  INVESTIGATING --> REMEDIATING: Operator promotes Draft Ticket & creates Maintenance Activity (F3-BR-09)
  REMEDIATING --> VERIFYING: Auto on resolved alerts + freshness OK (hold=60s)
  VERIFYING --> REMEDIATING: Alert refires before resolution
  VERIFYING --> RESOLVED: Operator explicit resolve (BR-11)
  RESOLVED --> CLOSED: Operator closure + Learn write-back
  DISMISSED --> [*]
  CLOSED --> [*]
```

---

## 5. Cross-Cutting Operational Constraints

- **Sharding & Bounded Cost:** Alert ingestion partitions by `{site_id}.{room_id}` (`DP` NATS subject `dp.alert.{site}.{room}`). Correlator state lives per partition so incident lookups never scan globally. LLM fallback in `PairwiseAdjudicatorPort` (Phase 2+) triggers only when deterministic similarity `0.4 <= s < 0.7`, capped at 3 calls/episode.
- **No-Data Integrity (`F3-BR-01`):** Any telemetry tool reporting `staleness_s > 90` or empty series must return `coverage.status = stale | missing_data`. Availability alerts group onto the target `asset_ref` but carry `signal_class = availability` and cannot be selected as the hardware/software root cause on their own.
- **Memory Budget (~6 GB local host):** `live-scorer` (~200 MB) and `sre-agent` (~300 MB) run lightweight Python loops reusing `arimms_dp`; Core hosts the Asset Graph read-model and deterministic correlator in existing Node/MongoDB containers; LLM inference runs via external API so no GPU/local-LLM RAM footprint is added.
- **Backend-First Contract References:**
  - [asset-graph-v1.openapi.yaml](../contracts/public-api/asset-graph-v1.openapi.yaml)
  - [monitoring-incident-maintenance-v1.openapi.yaml](../contracts/public-api/monitoring-incident-v1.openapi.yaml)
  - [readonly-toolset-v1.schema.json](../contracts/internal/ai-sre/readonly-toolset-v1.schema.json)

---

## 6. Phase 3 Realization (`core-backend` + Restate + `sre-agent`)

When auto-investigation is enabled (`INCIDENT_AUTO_INVESTIGATION_ENABLED=true`):

1. **Outbox-Driven Durable Dispatch:** `POST /api/v1/incidents/{id}/confirm` persists the `CANDIDATE -> OPEN` transition, records an `InvestigationRun` (`REQUESTED`), and writes `incidents.investigation.requested` (`v1`) to `platform_event_outbox` in the same MongoDB transaction.
2. **Restate Durable Workflow:** `InvestigationDispatchConsumer` submits an HMAC-signed request to public `IncidentInvestigationIngress`, starting private `IncidentInvestigationWorkflow` (`OPEN -> INVESTIGATING`, build depth-2 bounded `InvestigationContext` with explicit `assets[].telemetry` mappings, dispatch `POST /v1/investigations` to `sre-agent`, wait on durable `ctx.promise('report')` vs. timeout).
3. **3-Stage Read-Only `sre-agent` Budget (12 calls / 60s max):**
   - **Stage 1 — Deterministic Prefetcher (`4` calls, `0` LLM):** `get_incident`, `get_asset_graph`, `get_asset_health` (`staleness_s > 90` or missing series locked into `missing_data[]` before LLM invocation), and `get_rca_ranking` (`arimms_dp.rca.topology_pagerank` over Asset Graph edges).
   - **Stage 2 — Read-Only Investigator Loop (up to `7` calls):** `gemini-2.5-flash` (when `GEMINI_API_KEY` is configured) or `deterministic-baseline-v1` queries Prometheus/Loki/Tempo/Drain3/anomaly scores over GET-only HTTP with host allowlisting; hallucinated `evidence_refs` or out-of-subgraph `root_asset_ref`s are dropped with deterministic top-3 RCA fallback.
   - **Stage 3 — BM25 Checklist Generator (`1` call, `0` LLM):** Okapi BM25 over static human-action Markdown runbooks in `definitions/runbooks/*.md` produces `checklist_draft[]`.
4. **Callback & Signal:** `sre-agent` posts the schema-validated `InvestigationReport` to `POST /api/v1/incidents/{id}/investigations`, marks the `InvestigationRun` `COMPLETED`, emits SSE `incident.investigation_ready`, and signals Restate `IncidentInvestigationIngress.signalReport`.
