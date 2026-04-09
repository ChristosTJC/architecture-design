# Pattern Catalog — Architecture Pattern Selection

## Backend Patterns by Scenario

| Scenario | Recommended Pattern | Signals | Trade-off |
|----------|-------------------|---------|-----------|
| Simple app, team < 5 | Layered architecture | Ship fast, low complexity | Layer coupling grows with scale |
| Clear domain boundaries | Microservices | Conway's law, team autonomy | Ops complexity, distributed problems |
| Event-driven, async decoupling | Message broker (Kafka / RabbitMQ / NATS) | Async workflows, service decoupling | Message ordering, idempotency, dead-letter handling |
| Write-heavy with audit trail | Event sourcing (+ optional CQRS) | Regulatory audit, financial ledger, replay needs | Eventual consistency, replay complexity — NOT for simple async decoupling |
| High-throughput streaming | Lambda / Kappa | Real-time analytics, pipelines | Dual maintenance (Lambda) |
| Resource-constrained | Modular monolith | Deployment constraints, memory limits | Inter-module coupling risk |
| Read-heavy, complex queries | Read replicas + materialized views (or CQRS read model) | Separate read/write optimization | Data staleness, sync overhead |
| Testability, swappable infra | Hexagonal (Ports & Adapters) | Stable domain model, multiple adapters | Interface abstraction overhead |
| Multi-client frontends | BFF (Backend for Frontend) | Mobile + Web + Desktop | Multiple BFF maintenance |
| Plugin/extensible platform | Microkernel | Third-party extensions, hot-swap | Plugin API design complexity |

## Decision Tree

```
Team ≤ 5?
├─ Yes → Need independent deployment?
│         ├─ Yes → Modular monolith (clear internal boundaries, single deploy unit)
│         └─ No  → Layered architecture
└─ No  → Clear domain boundaries?
          ├─ Yes → Deployment environment?
          │         ├─ Cloud-native, K8s ready → Microservices
          │         ├─ Edge / on-prem / limited ops → Modular monolith
          │         └─ Serverless → Function-per-domain (AWS Lambda / Cloud Functions)
          └─ No  → Start with modular monolith, split after boundaries stabilize

Delivery pressure?
├─ High (< 3 months) → Simplest viable pattern, no premature splitting
└─ Low → Choose pattern that fits long-term trajectory
```

## Data Pipeline Patterns

| Pattern | Use When | Trade-off |
|---------|---------|-----------|
| ETL (batch) | Nightly reports, data warehousing | Simple, high latency |
| ELT (load-then-transform) | Cloud DWH (BigQuery, Snowflake) | Flexible transforms, raw data preserved |
| Streaming (Kafka/Flink) | Real-time dashboards, event processing | Complex, exactly-once is hard |
| Lambda (batch + stream) | Need both real-time and historical | Dual code paths to maintain |
| Kappa (stream-only) | Can reprocess from log | Simpler than Lambda, needs replayable source |

## CLI / Tool Architecture

| Pattern | Use When |
|---------|---------|
| Subcommand (cobra/clap/click) | Multiple actions (git-like) |
| Pipeline (stdin/stdout) | Unix philosophy, composable |
| Config-driven | Complex setup, many options |
| Plugin-based | Extensible by users |

## Pattern Combinations

### Effective Combinations

| Combination | Scenario |
|-------------|---------|
| Layered + Hexagonal | Monolith with clean domain isolation |
| Microservices + Event-driven | Async inter-service communication |
| BFF + Microservices | Client-specific API tailoring |
| CQRS + Event sourcing | Event stream writes, materialized read views |
| Modular monolith + Strangler fig | Gradual migration from monolith |

### Anti-Pattern Combinations (Red Flags)

| Combination | Problem |
|-------------|---------|
| Microservices + shared database | Distributed monolith, no deploy independence |
| Microservices + sync chain (> 3 deep) | Cascade failure, latency stacking |
| CQRS for simple CRUD | Over-engineering, complexity without benefit |
| Event sourcing + no snapshot strategy | Unbounded replay time |
| Microservices + team < 3 | Ops overhead exceeds autonomy benefit |
