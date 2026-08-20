# Institute-ERP

Management platform for schools, colleges, academies, and training institutes: students, teachers, attendance, examinations, fees, accounting, payroll, and communication in one place. Offline-first PWA: every daily workflow (attendance, fee collection, marks) works without a connection and syncs when it returns.

## Stack

Next.js 16 (App Router, `src/` directory, Cache Components), React 19, TypeScript (strict), Tailwind CSS v4, Prisma 7 + Postgres, Zod 4, Dexie (offline mirror + outbox), Serwist (service worker), Vitest, Playwright.

## Prerequisites

- Node.js 20.9+ (CI runs on 22)
- Docker (local Postgres + integration-test containers)

## Quickstart

```bash
npm ci                # dependencies are pinned — always npm ci, not install
cp .env.example .env  # then set AUTH_SECRET + CRON_SECRET (any non-empty dev values); the rest is optional locally
npm run db:up         # Postgres 16 on localhost:5433 (container: institute-erp-pg)
npm run db:reset      # migrate + seed (demo institute + platform admin)
npm run dev           # http://localhost:3000
```

Seeded logins (password `Demo!Pass123`, override with `SEED_DEMO_PASSWORD`):

| Role | Email |
| --- | --- |
| Institute admin | `admin@alfalah.test` |
| Teacher | `khalid.mehmood@alfalah.test` |
| Platform super admin | `admin@platform.local` (password `ChangeMe!123`, override with `SEED_SUPER_ADMIN_PASSWORD`) |

## Testing

| Suite | Command | Needs |
| --- | --- | --- |
| Unit (Vitest, node + jsdom, fake-indexeddb) | `npm test` | nothing — no DB, no network |
| Integration (Vitest, real migrations + RLS) | `npm run test:integration` | Docker — boots a disposable `postgres:16-alpine` via testcontainers |
| E2E (Playwright, Chromium, SW enabled) | `npx playwright test` | Docker Postgres (`npm run db:up && npm run db:reset`), a production build (`npm run build`), and the app served (`npm run start`) — E2E always runs against a production build, never `next dev` |

CI (`.github/workflows/ci.yml`) runs all three plus a production build on every PR and push to `main`. **No repository secrets are required** — every job runs against local/ephemeral resources (testcontainers Postgres, compose Postgres, throwaway env values). Coverage and Playwright traces are uploaded as artifacts.

## Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` / `build` / `start` | Next.js dev server / production build (includes the service-worker compile) / serve build |
| `npm run lint` / `lint:fix` | ESLint (flat config, incl. architectural boundaries) |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` / `test:watch` | Vitest run / watch mode |
| `npm run test:integration` | Testcontainers-backed integration suite |
| `npm run format` | Prettier (with Tailwind class sorting) |
| `npm run db:up` | Start local Postgres via docker compose |
| `npm run db:migrate` / `db:reset` | Prisma migrate dev / reset (destructive) |
| `npm run db:seed` / `db:studio` | Seed database / open Prisma Studio |

## Deploying to Vercel

The app is a single Next.js deployable (Vercel + Supabase Postgres + Upstash). Full topology, environments, pooling, and release discipline: [`docs/architecture/11-deployment-scaling.md`](docs/architecture/11-deployment-scaling.md).

### Environment variables

Contract: [`.env.example`](.env.example) ⇄ [`src/lib/env.ts`](src/lib/env.ts) (Zod-validated, fail-fast at boot; empty strings count as unset).

| Variable | Required | Notes |
| --- | --- | --- |
| `DATABASE_URL` | yes | Supabase **Supavisor pooler, port 6543 (transaction mode)** with `?pgbouncer=true&connection_limit=3&pool_timeout=10` — never remove the `pgbouncer` flag, it only fails under production pool reuse |
| `DIRECT_URL` | yes | Supabase **session mode, port 5432** — used only by `prisma migrate deploy`, seeds, and dumps, never by the app at runtime |
| `AUTH_SECRET` / `AUTH_URL` | yes | Auth.js v5; `openssl rand -base64 32` |
| `CRON_SECRET` | yes | The external scheduler calls the cron routes (`/api/v1/cron/*`) with `Authorization: Bearer $CRON_SECRET`; set the same value in the Vercel project and in the scheduler jobs (see [`docs/ops/scheduler.md`](docs/ops/scheduler.md)) |
| `NEXT_PUBLIC_APP_URL` | yes | Canonical origin; inlined at build time |
| `MIN_CLIENT_SCHEMA` / `MIN_CLIENT_BUILD` | default `1` / `0` | The sync 426 gate: clients below the minimum get `426 SYNC_UPGRADE_REQUIRED` and freeze new writes until the SW updates. Raise **only** per the procedure in `docs/architecture/context/sync-decision.md` §8 (≥ 14-day offline window + fleet confirmation) — raising it early strands devices with queued work |
| `UPSTASH_REDIS_REST_URL` / `_TOKEN` | prod | Rate limits, idempotency replay, locks; in-memory fallback when unset (single-instance dev only) |
| `QSTASH_TOKEN`, `QSTASH_CURRENT_SIGNING_KEY`, `QSTASH_NEXT_SIGNING_KEY` | prod | Durable job delivery. **Leave `QSTASH_TOKEN` unset in dev:** QStash must POST its callback to the app and cannot reach `localhost`, so queued jobs would silently vanish — unset, jobs run inline |
| `SUPABASE_URL` / `SUPABASE_SERVICE_ROLE_KEY` | prod | Storage (photos/docs); service key is server-only, never `NEXT_PUBLIC` |
| `ANTHROPIC_API_KEY` | optional | AI paper generation is disabled when unset |
| `NEXT_PUBLIC_VAPID_PUBLIC_KEY` / `VAPID_PRIVATE_KEY` / `VAPID_SUBJECT` | optional | Web Push (`npx web-push generate-vapid-keys`) |
| `SMS_DRIVER` | default `log` | **Keep `log` until an SMS provider is chosen** — the notification engine renders and records every SMS but only logs it; swapping in a real aggregator driver is a config change, not a code change |
| `PII_KEY_SECRET` | optional | Dedicated PII-encryption key; falls back to `AUTH_SECRET` |

### Notes

- **Migrations before deploy:** run `prisma migrate deploy` against `DIRECT_URL` before the app deploy (the release pipeline's migrate gate, 11 §4.1). Never point migrations at the pooler URL.
- **Crons:** Vercel Hobby rejects sub-daily crons, so `vercel.json` declares none — the schedules run on cron-job.org against the same `/api/v1/cron/*` routes. One-time setup: `node scripts/setup-scheduler.mjs`; full guide in [`docs/ops/scheduler.md`](docs/ops/scheduler.md). Ticks no-op safely if they overlap (Redis locks).
- **CI needs no Vercel/Supabase secrets** — production release is a separate, manually-gated workflow per 11 §4.

## PWA

- **Install:** the app ships a web manifest + icons; Chromium browsers offer "Install app" (desktop) / "Add to Home screen" (Android). Installed or not, offline behavior is identical.
- **Offline:** a Serwist service worker precaches the app shell; Dexie mirrors reference data and queues writes in an outbox. Sync endpoints (`/api/v1/sync/*`) and API responses are **never** cached by the SW — the outbox owns replay.
- **Updates:** each deploy produces a new SW build. Clients get an update toast on the next navigation; accepting activates the new worker, reloads, and clears any sync "upgrade required" (426) block. Details: [`docs/architecture/05-offline-pwa.md`](docs/architecture/05-offline-pwa.md).

## Architecture

The architecture documents in [`docs/architecture/`](docs/architecture/) are **binding** — read `00-foundations.md` first (application shape, multi-tenancy, RBAC, naming, error contract, module list). Key points:

- Modular monolith: vertical feature modules in `src/features/<module>/`, server-only core in `src/server/`, thin routing shells in `src/app/`.
- Module boundaries are enforced by ESLint (`eslint-plugin-boundaries`): features never import each other's internals, and reach `src/server` only through their own `actions.ts` / `queries.ts`.
- `src/proxy.ts` (proxy, formerly middleware) handles request ids and optimistic redirects only; real authorization lives in the DAL.
- This repo runs Next.js 16 — conventions differ from older versions. See `docs/architecture/context/nextjs16-brief.md` and the bundled docs in `node_modules/next/dist/docs/`.
- Dependency-audit posture (what's vulnerable, why it's deferred): [`docs/architecture/notes/dependency-audit.md`](docs/architecture/notes/dependency-audit.md).
