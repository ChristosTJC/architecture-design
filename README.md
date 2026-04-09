# architecture-design

An [agent skill](https://agentskills.io) for systematic architecture design — covering web, mobile, embedded, robotics, and data systems.

## What It Does

Guides AI agents through a structured architecture design process:

**PROBE** → Read the codebase, detect project type and tech stack  
**DESIGN** → Generate 2+ candidate architectures with quantified trade-offs  
**VALIDATE** → Evidence gate (POC/benchmark for one-way doors), anti-pattern scan  
**EMIT** → Produce ADRs, C4 diagrams, module dependency graphs, migration plans  

## Coverage

| Domain | Guide File | Key Topics |
|--------|-----------|------------|
| Backend | `pattern-catalog.md` | Microservices, modular monolith, event-driven, CQRS, data pipelines |
| Frontend | `frontend-architecture-guide.md` | SPA/SSR/SSG, state management, micro-frontends, Core Web Vitals |
| Mobile | `mobile-architecture-guide.md` | Native vs Flutter vs RN, offline-first, MVVM/MVI, performance targets |
| Embedded | `embedded-systems-guide.md` | RTOS selection, HAL design, real-time scheduling, safety certification |
| Robotics | `embedded-systems-guide.md` (ROS2 section) | Executor model, QoS, zero-copy, lifecycle nodes, failsafe |
| API | `api-design-guide.md` | REST, gRPC, GraphQL, tRPC, event-driven (AsyncAPI), MQTT, DDS |
| Data | `data-modeling-guide.md` | Storage selection, multi-store consistency, caching, migrations |
| Decisions | `decision-framework.md` | ADR templates, one-way/two-way doors, reversibility cost matrix |
| NFR | `nfr-checklist.md` | Performance/scalability/reliability/security checks per domain |

## Installation

### Claude Code (recommended)
```bash
# Copy to your skills directory
cp -r architecture-design ~/.claude/skills/architecture-design
```

### Other agents
Place the `architecture-design/` directory in your agent's skill loading path. The skill follows the [Agent Skills specification](https://agentskills.io/specification).

## Usage

The skill triggers automatically when you ask structural architecture questions:

- *"Design the architecture for this project"*
- *"How should we structure this system?"*  
- *"What tech stack should we use?"*
- *"How should we split these services?"*

### Works with other skills

This skill is a **structural framework**, not a knowledge silo. It complements domain-specific skills:

```
brainstorming (explore ideas) → architecture-design (formalize structure) → writing-plans (implement)
```

## File Structure

```
architecture-design/
├── SKILL.md                        # Core process flow
├── decision-framework.md           # ADR templates + decision methodology  
├── pattern-catalog.md              # Architecture pattern selection matrix
├── nfr-checklist.md                # Non-functional requirements (multi-domain)
├── api-design-guide.md             # API contract design
├── data-modeling-guide.md          # Storage, caching, migrations
├── frontend-architecture-guide.md  # Frontend architecture
├── mobile-architecture-guide.md    # Mobile architecture
└── embedded-systems-guide.md       # Embedded/real-time + ROS2
```

## License

MIT
