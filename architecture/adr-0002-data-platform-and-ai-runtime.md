# ADR-0002: AR-IMMS Data Platform, AI Runtime, Knowledge Flywheel & MLOps

- **Status:** PROPOSED — Target Architecture (extends [ADR-0001](adr-0001-dual-mode-asset-aware-ai-sre.md))
- **Date:** 2026-12-19
- **Scope:** `ar-imms-data-platform` (Data Path, `arimms_dp`, Offline Eval/MLOps), `ai-runtime` (FastAPI + LangGraph), `core-backend` (Incident + Restate + Asset Graph + Audit), `ar-imms-infra` (OTel Gateway + LGTM + Grafana + NATS + Qdrant + R2 + MLflow).

---

## 1. Core Product Goals (3 Mandatory Engineer Questions)

The platform equips Data Center (DC) maintenance engineers with fast, verifiable answers to three operational questions:

1. **"What was abnormal before the incident?" (Retrospective Anomaly Detection)**
   - Triggered on-demand when an incident/alert fires; scans a lookback window against a clean historical baseline (excluding maintenance windows and prior incidents).
   - Orders findings chronologically by `onset_at` and normalized severity so engineers see **which signal deviated first** before cascading failures.
   - Outputs explainable evidence (`signal`, `observed`, `baseline`, `deviation`, `onset_at`, `query_ref`).
2. **"Where did it break, and why?" (Topology-Aware RCA)**
   - Maps physical and logical relationships via `core-backend` Asset Graph (`Site -> Room -> Rack -> Node -> Workload`, plus `PDU` and `COOLING`).
   - Ranks the **Top 2–3 root cause hypotheses** with confidence scores and traceable evidence references.
3. **"What should I do next?" (Cited RAG & Verified Incident Memory)**
   - Produces a concise, step-by-step **actionable checklist** grounded in internal runbooks, SOPs, and past verified incidents stored in **Qdrant** (Hybrid Dense + BM25 + metadata filters).
   - Every checklist step must cite a valid source; if evidence is insufficient, the system explicitly abstains (`insufficient_evidence`) rather than hallucinating.
   - **Continuous Knowledge Flywheel:** Only human-verified closed incidents (`verified_by_engineer`) are promoted to `incident_cases` in Qdrant (with deduplication, `infra_version` validity/`valid_to` decay) and exported to the **Golden Dataset** for offline evaluation.

---

## 2. Architectural Decisions & Invariants

| # | Decision | Rationale |
|---|---|---|
| D1 | **Single Python service `ai-runtime`** (FastAPI + LangGraph) paired with an isolated **`snapshot_builder`** package. | Low RAM (~400–600 MB), zero inter-agent network hop, keeps `ai-runtime` strictly read-only under `import-linter`. |
| D2 | **Strict Hot Path (LGTM) vs Cold Path (Parquet/DuckDB) separation.** Online `snapshot_builder` reads short windows directly from LGTM and writes immutable **`IncidentSnapshotV1`** (`manifest.json` + Parquet/JSONL URIs + SHA-256) to R2 (`snapshots/v1/`). **No DuckDB on the online hot path.** | Eliminates LGTM/Parquet boundary stitching and guarantees zero train/serve skew between Online AI and Offline Eval. |
| D3 | **Fixed Multi-Horizon Lookback:** `t_true_start = min(alert.startsAt) - 120s`, with Micro (±5m logs/traces), Meso (60m 15s metrics/events), and Macro (`T - 24h` baseline). Guardrail may emit **`EvidenceRequestV1`** (hard-capped at `round == 2`, fixed `6h` or `24h` expansion). | Avoids change-point truncation errors and prevents unbounded fetch loops. |
| D4 | **Deterministic-first (`arimms_dp`), LLM-second.** Restate dispatches asynchronously (`90s` agent deadline, `120s` Restate timeout). `IncidentBriefV1` status is strictly `ok \| degraded \| abstain`; LLM failure returns `degraded` from `arimms_dp`. | Alerts, telemetry, and deterministic RCA remain usable if LLM or Qdrant degrades. |
| D5 | **Phase 0 Topology Scope (No PDU / No `powered_by`).** Data Platform and RCA operate on `Site -> Room -> Rack -> Asset/Server/Cooling -> Workload` using 4 active edges (`contains`, `runs_on`, `depends_on`, `cooled_by`). | Prevents speculative hardware modeling and keeps RCA focused on instrumented and cooling topology. |
| D6 | **No Feast; MLflow strictly offline.** Feature definitions live in hashed YAML + one shared `arimms_dp` engine. Serving loads an immutable **`ReleaseManifestV1`** (`production \| shadow \| canary`). | MLflow outages never impact production; instant rollback via alias switch. |
| D7 | **Poisoning-proof Knowledge Flywheel & Versioned Contracts.** Contracts live under `v1/` with `VersionedModel` + centralized `compat` registry. Only `IncidentCaseV1` with `verified_by_engineer = true` enters Qdrant `incident_cases` and R2 `golden/v1/`. | Prevents unverified AI output from poisoning retrieval memory and enables reproducible eval. |

---

## 3. Unified Architecture Diagram (6 Boundaries)

```mermaid
flowchart LR
  AG["Agents"] --> OTEL["OTel Gateway (node_id)"]

  subgraph HOT["1. Telemetry Hot Path"]
    LGTM[("LGTM (Prom / Loki / Tempo)")] --> GRAF["Grafana Alerting"]
    GRAF -->|"webhook"| CORE["core-backend"]
    CORE --> RESTATE["Restate"]
  end

  subgraph DATA["2. Telemetry Data Path"]
    NATS["NATS JetStream"] --> SINK["Sink"]
    SINK --> PARQ[("Parquet (Zstd)")]
    PARQ --> DUCK["DuckDB (Eval & Lookback)"]
  end

  subgraph KNOW["3. Knowledge Path"]
    KSRC["Runbook + Verified Incidents"] --> IDX["Indexer"]
    IDX --> QD[("Qdrant (Hybrid BM25 + Vector)")]
  end

  subgraph AI["4. ai-runtime (Read-Only AI)"]
    ORC["1. Orchestrator (LangGraph)"]
    INV["2. Investigation Agent"]
    RAG["3. RAG Agent"]
    VAL["4. Guardrail & Brief Builder"]

    ORC --> INV
    ORC --> RAG
    INV --> VAL
    RAG --> VAL
    VAL -.->|"missing evidence (max 2 rounds)"| ORC
  end

  subgraph DP["5. arimms_dp (Shared Anomaly & RCA - 6 blocks)"]
    ROUTER["1. Data Router & Asset-Aware Freshness"]
    P_MET["2. Metrics (15s + Z-Score / IForest)"]
    P_LOG["3. Logs (Drain3 + 60s/5m, 1s onset)"]
    P_TRC["4. Traces (Optional) & Change Events"]
    FUSE["5. Fusion: Timeline + Score [0,1] + Maint Filter"]
    RCA["6. Graph RCA Ranker (Topology + PageRank)"]

    ROUTER --> P_MET --> FUSE
    ROUTER --> P_LOG --> FUSE
    ROUTER -.-> P_TRC --> FUSE
    ROUTER -.->|"Maint Windows"| FUSE
    FUSE --> RCA
    ROUTER -.->|"Asset Graph"| RCA
  end

  subgraph MLOPS["6. Offline Eval & CI/CD (MLOps)"]
    GD[("Golden Dataset (Verified)")]
    EXP["Experiment & Eval Harness (AD / RCA / RAG)"]
    MLF["MLflow (Tracking & Registry)"]
    CICD["CI/CD Promote (Release Manifest)"]

    GD -.->|"golden labels & Q&A"| EXP
    EXP --> MLF --> CICD
  end

  OTEL --> LGTM
  OTEL --> NATS

  RESTATE -->|"async dispatch"| ORC
  LGTM -.->|"read-only"| INV
  DUCK -.->|"read-only"| INV
  QD -.->|"hybrid search"| RAG
  VAL -->|"IncidentBrief"| CORE

  INV -->|"Online: telemetry + graph + maint"| ROUTER
  RCA -->|"Online: Findings + RCA"| INV

  DUCK -->|"Offline: Parquet history"| ROUTER
  KSRC -.->|"verified cases"| GD
  RCA -->|"Offline: L3a Features + Scores"| EXP
  QD -->|"snapshots (runbooks@vX, incident_cases@vX)"| EXP
  CICD -.->|"ReleaseManifest (prod / shadow)"| ORC
```

### `arimms_dp` Modality Separation & Refinements

- **Block 1 (`Data Router & Asset-Aware Freshness`):** Routes `Metrics`, `Logs`, `Traces/Events`, and `Topology` to dedicated pipelines. Checks freshness per asset capability: infrastructure nodes (`host`, `switch`, `PDU`, `rack`) without Distributed Traces mark Traces as `not_applicable` rather than `missing_data`.
- **Block 2 (`Metrics Pipeline`):** 15s UTC grid, causal features (`rolling_mean`, `rolling_std`, `delta`, `robust_zscore`), and `Robust Z-Score` / `Isolation Forest`.
- **Block 3 (`Logs Pipeline`):** Uses **60s / 5m sliding windows** for Drain3 (`sha256[:12]`) burst/new-pattern detection to avoid 15s sparsity noise, while preserving **1-second `onset_at`** precision for timeline alignment.
- **Block 4 (`Traces (Optional) & Change Events`):** Computes RED metrics when Traces exist and ingests deploy/config change events.
- **Block 5 (`Fusion`):** Merges all findings chronologically by `onset_at`, normalizes heterogeneous detector outputs onto a unified **`[0, 1]` severity/confidence scale** (retaining raw values in `deviation`), and applies **`suppressed=maintenance`** uniformly across Metrics, Logs, and Traces.
- **Block 6 (`Graph RCA Ranker`):** Projects normalized findings onto the 4-edge Asset Graph (`contains`, `runs_on`, `depends_on`, `cooled_by` — excluding `PDU` / `powered_by` in Phase 0), preserving non-telemetry physical ancestors (`Rack`, `Cooling`, `Room`) and combining early onset with PageRank.

---

## 4. Operating Modes

- **Real-time 24/7:** `Agents -> OTel Gateway -> LGTM -> Grafana Alerting -> core-backend` (Hot Path) and `OTel Gateway -> NATS JetStream -> Sink -> Parquet` (Data Path).
- **On-demand (per confirmed incident):** `Restate -> ai-runtime` (`Orchestrator`, `Investigation Agent`, `RAG Agent`, `arimms_dp`, `Guardrail & Brief Builder`) reading from `LGTM`, `DuckDB`, and `Qdrant` to emit `IncidentBrief`.
- **Event-driven / Scheduled:** `Indexer -> Qdrant` (on runbook update or engineer-verified incident closure) and `Offline Eval & CI/CD` on `DuckDB` + `Qdrant` snapshots.

---

## 5. Extensible Contracts Summary

All inter-component payloads share an `Envelope` (`schema: "<name>/v<major>"`, `id`, `release_id`, `created_at`, `ext: {}`) with forward-compatible schema evolution (additive fields only, unknown fields ignored, open enums with `"other"` fallback) and URI-based evidence (`prom://`, `loki://`, `tempo://`, `asset://`, `event://`, `runbook://`, `case://`).

- **`InvestigationRequest/v2` (`core-backend` -> `ai-runtime`):** `incident_id`, `investigation_id`, `first_alert_at`, bounded depth-2 `assets`/`edges`, `alerts`, `maintenance` windows, `callback_url`.
- **`EvidenceBundle` (`Investigation Agent` -> `Orchestrator`):** Chronological `AnomalyFinding[]` (`signal`, `onset_at`, `observed`, `baseline`, `deviation`, normalized `confidence`, `suppressed`), top-3 `RcaHypothesis[]`, `coverage`, `gaps`.
- **`KnowledgeAnswer` (`RAG Agent` -> `Orchestrator`):** `status` (`answered | partial | insufficient_evidence`), `checklist[]` (each step requires non-empty `citations[]`), `similar_cases[]`, `citations[]` (`quote`, `trust`, `valid`).
- **`IncidentBrief/v1` (`ai-runtime` -> `core-backend`):** `mode` (`full | partial | deterministic`), `situation`, `timeline`, `hypotheses`, `guidance`, `worklog_draft`, `coverage`, `trace_id`.
- **`ReleaseManifest/v1` (`CI/CD` -> `ai-runtime`):** `release_id`, `alias` (`production | shadow | canary`), `components` (`feature_set`, `detector`, `rca_ranker`, `prompt`, `rag_index`, `llm`, `embedder`), `flags`, `limits`, `parent_release_id`.
- **`IncidentCase` & `Feedback`:** Engineer verdicts (`correct | false_alarm | wrong_cause | not_helpful`) and human-verified cases (`trust: draft | reviewed | verified`, `valid_from`, `valid_to`, `supersedes`).

---

## 6. MLOps Promote/Rollback & 3-Layer Auditability

- **Two Separate Eval Inputs, One Manifest:** Anomaly/RCA changes flow through `DuckDB + Golden Dataset -> arimms_dp -> Experiment & Eval Harness`; RAG changes consume immutable Qdrant snapshots (`runbooks@vX`, `incident_cases@vX`) directly in `Experiment & Eval Harness`. Both log to `MLflow` and promote via an immutable `ReleaseManifest` alias switch.
- **Minimum Eval Gates:** Anomaly (*Onset Hit@3*, *Lead Time*, *False Alarm Rate*, *Maintenance Suppression ≥ 99%*), RCA (*AC@1/AC@3*, *Evidence Validity = 100%*), RAG (*Citation Precision ≥ 0.95*, *Recall@5*, *Abstain ≥ 0.9*), System (*p95 ≤ 60s*, *budget compliance*).
- **3-Layer Auditability:**
  1. **Business & Compliance:** `core-backend` MongoDB `audit_records` (hash-chained `IncidentBrief`, `release_id`, operator confirmations, engineer feedback).
  2. **Runtime & Evidence:** Tempo OTel traces + `query_ref` URIs in every `AnomalyFinding` for one-click re-execution.
  3. **Offline Data & Model Lineage:** `_MANIFEST.json` SHA-256 checksums, NATS `DP_EVENTS`, and `MLflow` run metadata (`git_sha`, `dataset_id`, `feature_set_hash`).

---

## 7. Phased Rollout

1. **P0 — Foundation:** Create `ai-runtime` service (`Dockerfile.agent`), v2 Pydantic/JSON contracts, R2 `Store` backend, align Restate timeout (`120s`), static `ReleaseManifest`, OTel tracing.
2. **P1 — End-to-End MVP:** Fixed LangGraph flow (1 round), `arimms_dp` 4 refinements (60s/5m logs + 1s onset, `[0,1]` score normalization, Fusion maintenance filter, optional Traces), Qdrant hybrid search on runbooks, citation validator, deterministic fallback, 3-button feedback.
3. **P2 — Knowledge Flywheel & MLOps:** Draft/approve/promote `IncidentCase` to Qdrant + Golden Dataset, Planner auto-chaining to L4, MLflow tracking, alias-based `ReleaseManifest` promote/rollback.
4. **P3 — Shadow & Intelligence:** Shadow mode comparison, 2-round dynamic planning, `PairwiseAdjudicatorPort` LLM fallback (`0.4 <= s < 0.7`), Drain3 + change-event anomaly scoring.
5. **P4 — Scale & Drift:** Site-level canary, weekly drift detection & automated re-eval, optional proactive `live-scorer`.

---

## 8. 2026-12-28 Standardization Addendum

1. **Positioning:** AI SRE operates strictly as a **Read-Only On-Demand Investigation Copilot** triggered on Incident confirmation (or manual `Investigate`). Autonomous remediation remains out of scope.
2. **Change-Event Correlation:** Implement `EventsQueryClient` to supply recent Fleet Rollout deployments and Maintenance Activity history into `arimms_dp` Block 4 correlation.
3. **Pluggable LLM Provider Interface:** Abstract `llm.py` behind a provider interface supporting both **Gemini** and **OpenAI-compatible / on-prem local endpoints** (e.g., vLLM / Ollama) so regulated or air-gapped deployments do not depend on a single cloud API.
4. **Production Promotion Gates:** `sre-agent` and `qdrant` are promoted into `compose.production.yaml` only after:
   - Offline eval gate passes on expanded healthy + real fault sets (`rca_top1 >= 0.60`, `normal_false_alarm_rate <= 0.25`).
   - Full live Docker E2E verification succeeds against populated Prometheus/Loki/Tempo telemetry (no empty `abstain` smoke).
