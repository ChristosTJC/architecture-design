# Decision Framework — ADR Templates & Methodology

## ADR Template

Every architecture decision must produce an ADR:

```markdown
# ADR-NNN: <Decision Title>

## Status
[Proposed | Accepted | Deprecated | Superseded by ADR-NNN]

## Context
<What triggered this decision?>
- Current pain point or requirement
- Relevant constraints (hard/soft)
- Stakeholder concerns

## Decision
<What we chose — one sentence>

## Alternatives

| Option | Pros | Cons | Rejection Reason |
|--------|------|------|-----------------|
| Option A | ... | ... | Selected |
| Option B | ... | ... | Specific reason (never "not suitable") |

## Consequences
- **Positive:** <concrete benefits>
- **Negative:** <known costs>
- **Risks:** <items to monitor>

## Reversibility
[One-way door / Two-way door] — <rollback cost explanation>
```

## One-Way vs Two-Way Doors

| Type | Characteristics | Decision Approach |
|------|----------------|-------------------|
| **One-way door** | High rollback cost (data formats, public APIs, core architecture) | More evidence, peer review, thorough analysis |
| **Two-way door** | Low rollback cost (internal impl, tool choices, config) | Decide fast, experiment, iterate with data |

**How to classify:**
1. If wrong, how long to reverse? (Hours → two-way, Months → one-way)
2. Does reversal affect external users/systems? (Yes → one-way)
3. Does reversal require data migration? (Yes → one-way)

## Decision Velocity

| Door Type | Time Budget | Evidence Required |
|-----------|------------|-------------------|
| Two-way | < 1 day | Quick spike or prototype |
| One-way, low-stakes | < 1 week | Comparison matrix + team input |
| One-way, high-stakes | < 2 weeks | POC + benchmark + stakeholder review |

**Anti-pattern:** Treating every decision as one-way. Most internal decisions are two-way — decide and move.

## Trade-off Analysis Framework

Every option must be quantified on these dimensions:

| Dimension | Quantified Example |
|-----------|-------------------|
| **Latency** | P99 < 100ms, cold start < 3s |
| **Cost** | Monthly cloud < $500, dev effort < 20 person-days |
| **Complexity** | ≤ 3 services, ≤ 2 external deps |
| **Team fit** | Team has 3yr Go experience, no K8s ops experience |

**Banned phrases:**
- ❌ "High performance" → ✅ "P99 < 50ms"
- ❌ "Scalable" → ✅ "Horizontal scale to 10 instances"
- ❌ "Simple" → ✅ "1 service, 2 external deps"

## Reversibility Cost Matrix (Real Examples)

| Decision | Door Type | Reversal Cost | Example |
|----------|-----------|--------------|---------|
| Database engine (Postgres → Mongo) | One-way | Months: schema rewrite, data migration | Switching from SQL to NoSQL after 6 months of data |
| API response format (JSON fields) | One-way | High: all clients must update | Renaming `user_name` to `username` in public API |
| Internal service language (Go → Rust) | Two-way | Medium: rewrite one service | Internal microservice, no external contracts |
| CI provider (GitHub Actions → GitLab CI) | Two-way | Days: migrate config files | No data migration needed |
| Auth token format (JWT → opaque) | One-way | High: all clients + token rotation | Existing tokens become invalid |

## ADR Management

- Number sequentially: ADR-001, ADR-002, ...
- Index maintained in `docs/architecture/README.md`
- Superseded ADRs marked `Superseded → ADR-NNN`, preserved (never deleted)
- Review ADR list quarterly, flag stale decisions
