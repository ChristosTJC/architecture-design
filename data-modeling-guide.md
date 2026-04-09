# Data Modeling Guide

## Storage Selection

```
What do you need?
├─ Strong consistency + complex joins      → Relational (PostgreSQL / MySQL)
├─ Flexible schema + document nesting      → Document (MongoDB)
├─ Time series + high write throughput     → Time-series (TimescaleDB / InfluxDB)
├─ Ultra-low latency + simple KV           → KV (Redis / DynamoDB)
├─ Dense graph relationships               → Graph (Neo4j)
├─ Full-text search                        → Search engine (Elasticsearch / Meilisearch)
├─ Large-scale analytics                   → Columnar (ClickHouse / BigQuery)
├─ Embedded / resource-constrained         → SQLite / LevelDB / Flash-friendly stores
└─ Frontend state persistence              → IndexedDB / localStorage / OPFS
```

**Principle:** Data model serves query patterns. Define read/write ratio before choosing engine.

## When to Introduce a Second Storage

| Signal | Action |
|--------|--------|
| Relational DB doing full-text search poorly | Add Elasticsearch for search, keep RDBMS as source of truth |
| Cache-aside pattern causing stale reads | Formalize with Redis + TTL strategy |
| Analytics queries slowing OLTP | Add read replica or OLAP store (ClickHouse) |
| Need real-time counters/leaderboards | Add Redis sorted sets, async sync to primary |

**Cross-store consistency:**
- **Source of truth:** Always designate one store as authoritative
- **Sync strategy:** CDC (Debezium), dual-write (risky), or async event-driven
- **Conflict resolution:** Last-write-wins, version vectors, or application-level merge

## Indexing Strategy

| Principle | Explanation |
|-----------|-------------|
| Query-driven | Design indexes from query patterns, not from schema |
| Write-heavy caution | Each index adds write overhead |
| Covering indexes | Include all query fields in index to avoid table lookups |
| Composite index order | Equality conditions first, range conditions last |
| Regular audit | Delete unused indexes |

## Partitioning Strategy

| Strategy | Best For | Signal |
|----------|---------|--------|
| Time partitioning | Logs, time-series data | Range queries by time |
| Hash partitioning | Even distribution, point lookups | Uniform load needed |
| Range partitioning | Ordered data, range scans | Range queries frequent |
| List partitioning | Discrete category values | Category-based queries |

## Caching Layer

### Cache Strategy Selection

| Strategy | Consistency | Best For |
|----------|------------|---------|
| Cache-Aside | Eventual | General purpose, read-heavy |
| Write-Through | Strong | Infrequent writes, consistency critical |
| Write-Behind | Eventual | High write volume, tolerate delayed persistence |
| Read-Through | Eventual | Unified cache management |

### Cache Consistency

| Need | Approach |
|------|----------|
| Near-strong consistency | Delete cache on write + fill on read (Cache-Aside) — note: small race window exists between write and invalidation; not truly linearizable |
| Eventual (seconds) | TTL + async update |
| Eventual (minutes) | TTL auto-expiry |
| True strong consistency | No cache, or distributed lock + write-through (high latency cost) |

**Cache penetration:** Bloom filter / null value caching
**Cache avalanche:** Randomized TTL offsets / multi-level cache

## Migration Strategy

**Iron rule: Every schema change must have a rollback plan.**

### Safe Migration Steps

1. **Expand:** Add new columns/tables, don't remove old ones
2. **Dual-write:** Write to both old and new simultaneously
3. **Backfill:** Migrate historical data
4. **Switch:** Move reads to new structure
5. **Cleanup:** Remove old structure after stability confirmed

### Forbidden Operations
- ❌ Direct DROP COLUMN (no rollback)
- ❌ Rename columns (breaks compatibility)
- ❌ Change column types (data loss risk)
- ✅ Add new column → dual-write → migrate → drop old column

## Data Lifecycle

| Stage | Strategy |
|-------|---------|
| Hot data | Primary DB + cache, full indexing |
| Warm data | Read replicas, partial indexing |
| Cold data | Object storage (S3/GCS), on-demand query |
| Archive | Compressed storage, delete after compliance retention period |

**Principles:** Define read/write ratio before choosing engine. Every change must have a rollback plan. Establish clear hot/warm/cold boundaries.
