# AR-IMMS Shared Architecture Index

Canonical cross-repository architecture decisions and ownership boundaries:

- [Service Ownership](ownership.md) — Repository and domain ownership across AR-IMMS services
- [Fleet Management Overview](fleet-management/overview.md) — Control plane, OpAMP, and fleet enrollment architecture
- [ADR-0001: Dual-Mode Asset-Aware AI SRE & Backend-First MVP](adr-0001-dual-mode-asset-aware-ai-sre.md) — Core Monitoring, Restate Incident Workflow, and `READ_ONLY` AI SRE contracts
- [ADR-0002: Data Platform, AI Runtime, Knowledge Flywheel & MLOps](adr-0002-data-platform-and-ai-runtime.md) — 3 ingestion paths, 5-block `ai-runtime`, 6-block `arimms_dp`, Qdrant RAG flywheel, and offline MLflow CI/CD
