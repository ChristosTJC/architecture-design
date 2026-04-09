# Frontend Architecture Guide

## Rendering Strategy Selection

```
User interaction heavy + SEO not critical?
├─ Yes → SPA (React/Vue/Svelte + client router)
├─ SEO critical + dynamic content?
│   ├─ Yes → SSR (Next.js / Nuxt / SvelteKit)
│   └─ Content rarely changes? → SSG (Astro / Next.js static export)
└─ Mixed? → ISR or hybrid (per-route rendering strategy)
```

| Strategy | First Load | SEO | Complexity | Best For |
|----------|-----------|-----|-----------|----------|
| SPA | Slow (JS bundle) | Poor without SSR | Low | Dashboards, admin panels, internal tools |
| SSR | Fast (server-rendered) | Excellent | Medium | E-commerce, content sites, marketing |
| SSG | Fastest (pre-built) | Excellent | Low | Blogs, docs, landing pages |
| ISR | Fast (cached) | Excellent | Medium | Product pages with periodic updates |

**Decision signal:** If your app has < 10 routes and no SEO needs, SPA. If Google must index your content, SSR/SSG.

## State Management

```
Where does this state live?
├─ Server owns it (user data, lists, entities) → Server state (TanStack Query / SWR)
├─ URL represents it (filters, pagination, tabs) → URL state (searchParams)
├─ Single component uses it → Local state (useState / ref)
├─ Multiple components share it → Lift state or context
└─ Complex cross-cutting state (auth, theme, cart) → Global store (Zustand / Redux Toolkit / Pinia)
```

**Anti-pattern:** Putting server data in a global store. If data comes from an API, use a server-state library — it handles caching, revalidation, and loading states.

## Micro-Frontends

**Use when:**
- Multiple teams ship independently to the same app
- Teams have different tech stacks (legacy + modern)
- Deployment independence is a hard requirement

**Don't use when:**
- Single team, single tech stack
- < 5 developers
- Consistent UX is more important than team autonomy

| Approach | Integration | Shared State | Complexity |
|----------|------------|-------------|-----------|
| Module Federation | Build-time | Shared modules | Medium |
| Single-SPA | Runtime | Custom events | High |
| iframes | Strongest isolation | postMessage | Low (but UX cost) |
| Route-based splits | Simplest | Shared auth only | Low |

## Monorepo Organization

| Tool | Best For | Key Feature |
|------|---------|------------|
| Nx | Large teams, multiple apps | Computation caching, affected detection |
| Turborepo | Simpler needs, JS/TS only | Fast, minimal config |
| pnpm workspaces | Package management only | No build orchestration |

**Package split strategy:** Split by **domain** (feature), not by **layer** (components/utils/hooks). Packages that change together should live together.

## Performance Budget

| Metric | Target (good) | Red Flag |
|--------|--------------|----------|
| LCP | < 2.5s | > 4.0s |
| INP (Interaction to Next Paint) | < 200ms | > 500ms |
| CLS | < 0.1 | > 0.25 |
| JS bundle (initial) | < 200KB gzipped | > 500KB |
| TTI | < 3.5s on 4G | > 7s |

**Note:** FID (First Input Delay) was deprecated from Core Web Vitals in March 2024, replaced by INP. Always use INP for interaction responsiveness measurement.

**Strategies:** Code splitting per route, lazy-load below-fold components, tree-shaking, image optimization (WebP/AVIF + srcset), font subsetting.

## Build & Deploy

| Strategy | Use When |
|----------|---------|
| Edge rendering (Cloudflare Workers, Vercel Edge) | Global audience, latency-sensitive |
| CDN + static assets | SSG sites, SPAs |
| Preview deployments (per-PR) | Team collaboration, QA |
| Feature flags (LaunchDarkly, Unleash) | Gradual rollout, A/B testing |
