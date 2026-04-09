# NFR Checklist — Non-Functional Requirements

**Rule: Unquantified NFR = no NFR.** Every claim must have a number.

## Select checks by project type. Not all sections apply to every project.

---

## 1. Performance

### Backend / API

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| P99 latency target | e.g., < 100ms | No latency target |
| Throughput target | e.g., > 1000 QPS | "High throughput" with no number |
| Hot path identification | List top 3 hot paths | Don't know where hot paths are |
| Resource budget | CPU/memory/bandwidth caps | No resource constraints |
| Cold start time | e.g., < 5s | Serverless without cold start plan |

### Frontend

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| LCP (Largest Contentful Paint) | < 2.5s | > 4.0s |
| INP (Interaction to Next Paint) | < 200ms | > 500ms |
| CLS (Cumulative Layout Shift) | < 0.1 | > 0.25 |
| JS bundle size (initial) | < 200KB gzipped | > 500KB |
| TTI (Time to Interactive) | < 3.5s on 4G | > 7s |

### Mobile

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| Cold start time | < 1s (iOS), < 1.5s (Android) | > 3s |
| Memory (idle) | < 50MB (iOS), < 80MB (Android) | > 200MB |
| Frame rate | 60fps | < 30fps (visible jank) |
| App download size | < 30MB (iOS), < 40MB (Android) | > 100MB |
| Battery drain (1hr active) | < 5% (iOS), < 7% (Android) | > 15% |

### Embedded / Real-Time

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| Deterministic latency | Jitter < X μs (specify) | No jitter spec |
| Memory ceiling | Static allocation budget | Dynamic allocation in hot path |
| Power budget | mW per component, total runtime | No power budget |
| MTBF | e.g., > 10,000 hours | No reliability target |
| Worst-case execution time | WCET per task cycle | Untimed critical paths |

---

## 2. Scalability

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| Horizontal scale points | Which components can scale out | All components are stateful |
| Stateful/stateless split | Label each component | State scattered everywhere |
| Data sharding strategy | Shard key, shard method | Single DB with no shard plan |
| Scale target | e.g., 10x current traffic | No quantified scale target |

---

## 3. Reliability

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| Availability target | e.g., 99.9% (< 8.76h downtime/yr) | "High availability" with no number |
| RTO | e.g., < 30min | No recovery time target |
| RPO | e.g., < 5min | No data recovery point target |
| Degradation strategy | Fallback per dependency | HA claims with no degradation plan |
| Fault isolation | Bulkhead / circuit breaker boundaries | Unidentified single points of failure |

---

## 4. Observability

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| Key metrics | Define RED (Rate/Error/Duration) or USE | No metrics defined |
| Logging standard | Structured logging, level conventions | printf debugging |
| Distributed tracing | Cross-service trace ID | Distributed system without tracing |
| Alerting rules | Thresholds + response playbooks | User-reported incidents only |

---

## 5. Security

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| Authentication model | JWT / OAuth2 / mTLS | No auth plan |
| Authorization model | RBAC / ABAC | Coarse-grained or no authorization |
| Data classification | Sensitive / Internal / Public | Sensitive data unencrypted / unclassified |
| Attack surface | List of public endpoints | No attack surface analysis |
| Compliance | GDPR / HIPAA / SOC2 / industry standards | Compliance needs unconfirmed |

---

## 6. Evolvability

| Check | Quantify As | Red Flag |
|-------|------------|----------|
| One-way doors identified | List all one-way door decisions | Every decision treated as one-way |
| Extension points | Explicit extension interfaces | Must modify core to extend |
| Tech debt tolerance | Accepted debt boundaries | No tech debt management strategy |
| API versioning strategy | Version compatibility plan | No versioning strategy |

---

## Quick Scoring Matrix

Score each option 1-5, compare:

| Dimension | Option A | Option B | Weight |
|-----------|---------|---------|--------|
| Performance | ? | ? | Set by domain |
| Scalability | ? | ? | |
| Reliability | ? | ? | |
| Observability | ? | ? | |
| Security | ? | ? | |
| Evolvability | ? | ? | |
| **Weighted Total** | | | |

Weights depend on domain — real-time systems weight performance highest, financial systems weight reliability highest, consumer apps weight frontend performance.

Work from: /home/tjc/.claude/skills/architecture-design/
