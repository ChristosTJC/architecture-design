# API Design Guide — Contract Design

## Protocol Selection

| Scenario | Recommended | Rationale |
|----------|------------|-----------|
| Public API / third-party integration | REST | Widest ecosystem, mature tooling |
| Internal high-performance service calls | gRPC | Binary protocol, strong typing, streaming |
| Real-time bidirectional | WebSocket / gRPC bidirectional stream | Server push |
| Frontend-to-backend (TypeScript stack) | tRPC | End-to-end type safety, zero codegen |
| Flexible queries, multiple clients | GraphQL | Client-driven data fetching |
| Embedded / resource-constrained | Custom binary protocol | Minimal overhead |
| Event notifications | Webhook + message queue | Async decoupling |
| IoT / telemetry | MQTT | Lightweight pub-sub, unreliable networks |
| Robotics / distributed systems | DDS / ROS2 topics | Real-time pub-sub, QoS policies |

## REST

### Resource Naming
- Plural nouns: `/users`, `/orders`
- Nesting ≤ 2 levels: `/users/{id}/orders` ✅, `/users/{id}/orders/{oid}/items/{iid}` ❌
- Hyphens: `/user-profiles` ✅, `/user_profiles` ❌

### Versioning

| Strategy | Use When | Example |
|----------|---------|---------|
| URL versioning | Breaking changes rare, many clients | `/v1/users` |
| Header versioning | Frequent iteration, controlled clients | `Accept: application/vnd.api+json;version=2` |

**Signal:** Public API → URL versioning (explicit, cacheable). Internal API → header versioning OK.

### Pagination

| Method | Best For | Pros | Cons |
|--------|---------|------|------|
| Cursor | Streaming / large datasets / real-time | Consistent, stable perf | No random access |
| Offset | Small datasets / random access needed | Simple, jumpable | Poor perf at large offsets |

### Error Response

Three-layer structure: HTTP status + business error code + human message

```json
{
  "error": {
    "code": "USER_NOT_FOUND",
    "message": "User ID 12345 does not exist",
    "details": [
      {"field": "user_id", "reason": "Resource not found"}
    ]
  }
}
```

### Idempotency
- GET/PUT/DELETE: Naturally idempotent
- POST: Requires idempotency key (`Idempotency-Key` header)

## gRPC

- **Service boundaries:** One service per bounded context. No "god services."
- **Backward compatibility:** Only add fields, never remove. Use `reserved` for deprecated field numbers. Never reuse field numbers.
- **Stream types:** Unary (simple), server stream (subscriptions), client stream (uploads), bidirectional (real-time)

## GraphQL

### When to Use
- Multiple clients needing different data shapes (mobile vs web vs admin)
- Deeply nested relational data
- Rapid frontend iteration without backend changes

### When NOT to Use
- Simple CRUD with one client
- File uploads (use REST sidecar)
- Real-time with low latency needs (use WebSocket/gRPC)

### Key Patterns
- **Schema-first design:** Define schema before resolvers
- **N+1 prevention:** DataLoader for batching
- **Pagination:** Relay-style cursor connections
- **Caching:** Persisted queries + CDN, `@cacheControl` directives
- **Security:** Query depth limiting, query complexity analysis

## Event-Driven APIs

- **AsyncAPI spec:** Document event schemas (AsyncAPI 3.x)
- **Event naming:** `<domain>.<entity>.<action>` (e.g., `order.payment.completed`)
- **Idempotency:** Every event has a unique ID; consumers must be idempotent
- **Schema evolution:** Only additive changes; use schema registry (Avro/Protobuf)

## Common Patterns

### Rate Limiting

| Algorithm | Best For |
|-----------|---------|
| Fixed window | Simple, low precision needs |
| Sliding window | Smooth rate limiting |
| Token bucket | Allow burst traffic |

Headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

### Circuit Breaker
- **Trigger:** Error rate > 50% or P99 latency exceeds threshold
- **Fallback:** Cached data, default values, partial functionality
- **Half-open:** Periodic probe for recovery

### Documentation
- REST: OpenAPI 3.x, auto-generated from code
- gRPC: Proto files are the documentation
- GraphQL: Schema is self-documenting + GraphiQL/Apollo Explorer
- Events: AsyncAPI spec
- Changelog: Breaking vs non-breaking changes per version

### Design Principles
1. **Design interface before implementation** — interface is the contract
2. **Consumer-driven** — API serves callers, not implementer convenience
3. **Versioning is mandatory** — any public interface needs a version strategy
4. **Idempotency first** — networks are unreliable, retries must be safe
