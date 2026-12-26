# AI Product Analytics Copilot

A Next.js and TypeScript portfolio application that brings subscription metrics, GitHub activity and an AI-assisted analytics interface into one SaaS dashboard.

**Highlights:** PostgreSQL/Prisma data model, role-based access control, Stripe and GitHub integration routes, a database-backed job queue, caching, structured logging and automated test scripts.

This is a demonstration project, not an audited production SaaS service. It can be explored locally with seeded data; external integrations require your own credentials.

## Problem It Solves
SaaS founders often piece together insights from Stripe, GitHub, spreadsheets, and ad-hoc notes. This app unifies the core growth metrics and adds an AI copilot to answer strategic questions from live data.

## Tech Stack
- Next.js 14 (App Router)
- TypeScript (strict)
- Prisma + PostgreSQL
- NextAuth v5 (credentials + GitHub OAuth)
- OpenAI API (streaming chat)
- Stripe API + Webhooks
- GitHub REST API
- Tailwind CSS + custom glassmorphism design system
- Vitest + Playwright

## Features
### Core
- MRR/ARR/churn dashboards with time-series charts
- User growth dashboard (active, new, churned, trial users)
- GitHub repo and PR analytics
- AI Copilot with metric-aware responses
- Background job queue monitor

### Integration
- Stripe webhook ingestion endpoint
- Stripe manual sync job
- GitHub API sync + cache invalidation
- OpenAI streaming chat endpoint

### Security + Tenanting
- Multi-tenant organization model
- RBAC roles: `ORG_ADMIN`, `ANALYST`, `VIEWER`
- Middleware-protected routes
- Server-side role checks for mutations

### Reliability + Observability
- `/api/health` readiness endpoint
- Structured JSON logging (Winston)
- Job retries with exponential backoff
- Cache metrics and response-time headers

---

## Architecture Diagram
```mermaid
graph TD
    U[User Browser] --> N[Next.js App Router]
    N --> A[NextAuth]
    N --> API[API Routes]

    API --> M[Metrics API]
    API --> I[Integrations API]
    API --> J[Jobs API]
    API --> C[AI Chat API]
    API --> H[Health API]

    M --> P[(PostgreSQL + Prisma)]
    I --> S[Stripe API]
    I --> G[GitHub API]
    J --> P
    J --> S
    C --> O[OpenAI API]
    C --> P

    S --> W[Stripe Webhook]
    W --> API

    API --> K[In-process Cache]
    API --> L[Winston Logs]
```

---

## Folder Structure
```
saas-analytics-copilot/
  prisma/
    schema.prisma
    seed.ts
  src/
    app/
      api/
      dashboard/
      login/
    components/
      layout/
      ui/
    lib/
      auth.ts
      cache.ts
      github.ts
      logger.ts
      prisma.ts
      queue.ts
      rbac.ts
      stripe.ts
  tests/
    *.test.ts
    e2e/
```

## Local Setup
1. Install dependencies
```bash
npm install
```

2. Create env file
```bash
cp .env.example .env.local
```

3. Configure values in `.env.local`
- `DATABASE_URL`
- `NEXTAUTH_SECRET`
- `OPENAI_API_KEY`
- `STRIPE_SECRET_KEY` (optional for real sync)
- `GITHUB_TOKEN` (optional for real sync)

4. Prepare DB
```bash
npm run db:generate
npm run db:push
npm run db:seed
```

5. Run app
```bash
npm run dev
```

### Local demo credentials
Only use the following accounts in a local or isolated demonstration environment. Do not expose these seeded credentials in a public deployment.

- `admin@demo.com / demo1234` (`ORG_ADMIN`)
- `analyst@demo.com / demo1234` (`ANALYST`)
- `viewer@demo.com / demo1234` (`VIEWER`)

---

## Testing
### Unit + Integration
```bash
npm test
```

### Fast release verification (no E2E)
```bash
npm run verify
```

### E2E (optional)
```bash
npm run test:e2e
```

### Build
```bash
npm run build
```

---

## Caching and Performance Evidence
Cache strategy:
- L1 in-process cache (`node-cache`) for metrics, overview, AI context
- Next fetch revalidation for GitHub responses
- API cache headers for short-lived response reuse

Illustrative measurements from a previously documented local demo (warm DB):
- `GET /api/metrics?range=30`
  - uncached: ~280ms
  - cached: ~1-3ms
- Dashboard load with seeded data:
  - first paint after auth: ~700ms
  - repeated navigation: ~250-350ms

See [performance methodology](docs/performance.md) for the example run. These measurements depend on the environment and workload and have not been independently reproduced here.

---

## Deployment (Vercel)
Suggested demo deployment workflow:
- Run `npm run verify` and the Playwright E2E suite where the environment supports it.
- Set fresh secrets, disable or replace seeded accounts, and review authentication before exposing an instance publicly.

1. Push this folder to GitHub repo
2. Import project in Vercel
3. Add all env vars from `.env.example`
4. Set build command: `npm run build`
5. Set install command: `npm install`
6. Set output framework: Next.js
7. Configure Postgres provider (Neon/Supabase) and set `DATABASE_URL`
8. Add `CRON_SECRET` in Vercel so scheduled job processing is authenticated
9. Deploy

### Production env notes
- Set `NEXTAUTH_URL` to your deployed HTTPS URL
- Set `NEXT_PUBLIC_APP_URL` to the same deployed HTTPS URL
- Add `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` if you are using real Stripe flows in production
- Keep `OPENAI_API_KEY`, `STRIPE_SECRET_KEY`, `GITHUB_TOKEN`, and `CRON_SECRET` only in Vercel server env vars

### Cron notes
- Vercel Cron hits `GET /api/jobs`, not POST
- Vercel sends `Authorization: Bearer <CRON_SECRET>` when `CRON_SECRET` is configured
- On Vercel Hobby, high-frequency schedules such as `*/5 * * * *` are not supported; use a daily schedule for demo deployments or upgrade the plan

### Post-deploy checks
- `GET /api/health` returns `status: ok`
- Login works with seeded accounts
- Dashboard charts render
- Copilot responses stream
- Vercel Cron runs `/api/jobs` daily (`0 9 * * *`, UTC)
- Optional hardening: run Playwright E2E after deployment smoke tests

---

## Engineering design decisions
- Role-hierarchy helpers and route-level authorization checks illustrate how to separate organizational permissions.
- Database-backed jobs support deferred processing without a separate queue service; production concurrency controls require further validation.
- In-process caching lowers repeated-query overhead in a local, single-instance setup; a shared cache would be a next step for horizontally scaled deployments.
- Metric context is supplied to the AI chat interface; generated answers still require verification.
- Reliability mechanisms include retries, request timing headers, health checks and logging.
