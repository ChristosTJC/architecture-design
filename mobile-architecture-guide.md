# Mobile Architecture Guide

## Cross-Platform Selection

```
Need native performance / platform APIs?
├─ Yes → Native (Swift/Kotlin)
├─ Shared logic, platform-specific UI?
│   └─ Kotlin Multiplatform (KMP)
├─ Single codebase, custom UI, high perf?
│   └─ Flutter (Dart)
├─ Web team building mobile?
│   └─ React Native / Expo
└─ Simple app, web skills only?
    └─ PWA or Capacitor
```

| Approach | Performance | Code Sharing | Native Access | Team Profile |
|----------|-----------|-------------|--------------|-------------|
| Native | Best | None | Full | iOS + Android specialists |
| Flutter | Near-native | ~95% | Via plugins | Dart developers |
| React Native | Good | ~85% | Via bridge/JSI | React/JS developers |
| KMP | Native UI perf | Business logic only | Full (native UI) | Kotlin developers |

**Decision signal:** If you have separate iOS/Android teams and need best UX → Native. If one team, one codebase → Flutter or RN. If sharing logic with backend → KMP.

## Architecture Patterns

| Pattern | Best For | Key Idea |
|---------|---------|---------|
| MVVM | iOS (SwiftUI), Android (Jetpack) | ViewModel mediates View ↔ Model |
| MVI | Complex state, Redux-like | Unidirectional data flow, immutable state |
| Clean Architecture | Large apps, testability focus | Domain layer independent of framework |
| BLoC | Flutter | Streams-based state management |

**Default recommendation:** MVVM for platform-native, Clean Architecture layers for apps with complex business logic.

## Offline-First Design

```
Network dependency?
├─ Always online → Standard REST/GraphQL
├─ Occasionally offline → Cache-first with sync
│   ├─ Simple data → SQLite/Room/CoreData + queue pending writes
│   └─ Collaborative data → CRDT or OT (Yjs, Automerge)
└─ Offline primary → Local-first (replicated DB)
    └─ PowerSync / ElectricSQL / Realm Sync
```

**Conflict resolution strategies:**
- Last-write-wins (simplest, data loss risk)
- Server-wins (safe, may frustrate users)
- Client-merge (CRDT-based, complex but correct)
- Manual resolution (user decides, best for collaborative)

## Performance Targets

| Metric | iOS Target | Android Target | Red Flag |
|--------|-----------|---------------|----------|
| Cold start | < 1s | < 1.5s | > 3s |
| Memory (idle) | < 50MB | < 80MB | > 200MB |
| Battery (1hr active) | < 5% drain | < 7% drain | > 15% |
| App size (download) | < 30MB | < 40MB | > 100MB |
| Frame rate | 60fps | 60fps | < 30fps (jank) |

**Optimization levers:** Lazy initialization, image caching (Kingfisher/Coil/cached_network_image), background task scheduling, pagination, memory-mapped I/O for large datasets.

## Release Strategy

| Strategy | Risk Level | Use When |
|----------|-----------|---------|
| Staged rollout (1% → 10% → 100%) | Low | Every production release |
| Feature flags | Very low | Risky features, A/B tests |
| Beta track (TestFlight / Play Console) | Low | Pre-release validation |
| Force update | Emergency only | Critical security fixes |

**CI/CD essentials:** Automated builds (Fastlane / Codemagic), screenshot testing, binary size monitoring, crash-free rate tracking (Firebase Crashlytics / Sentry).
