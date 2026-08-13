# Architecture

## Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React 18 + Vite 7 + TypeScript + Tailwind + shadcn/ui |
| Routing | Wouter (client) |
| Server state | TanStack Query v5 |
| Offline storage | Dexie (IndexedDB wrapper) |
| Backend | Node.js 18 + Express + TypeScript |
| Database | PostgreSQL 15 (primary, all transactional data) |
| AI | Google Gemini 2.0 Flash (primary) · OpenAI GPT-4o (fallback) |
| Auth | Self-hosted JWT + cookies · Google OAuth 2.0 (server-side) |
| Real-time | WebSockets (chat) · Daily.co (video) |
| Job queue | Redis + BullMQ (AI jobs) |
| Deployment | Azure Container Apps + GitHub Actions |

## Key architectural decisions

**Offline-first attendance** — marks are written to IndexedDB first, synced to Postgres when online. The queue uses idempotent upserts so replays are safe.

**PostgreSQL as single source of truth** — MongoDB is optional (legacy). All new features use Postgres. Schema lives in `scripts/pg-schema.sql` and is idempotent.

**Server-side Google OAuth** — avoids popup/redirect issues on mobile. Same OAuth client is reused for Google Classroom.

**No Firebase on the hot path** — auth is fully self-hosted. Firebase compat endpoint exists for backward compatibility only (`ENABLE_FIREBASE_AUTH_COMPAT`).

**Single process** — backend is `tsx server/index.ts`. No microservices on the critical path.

## Directory structure

```
client/src/
  pages/          # route-level components (attendance.tsx, study-arena.tsx, …)
  lib/            # shared utilities (attendance-queue.ts, queryClient.ts, …)
  components/     # reusable UI components

server/
  routes/         # Express route handlers (attendance.ts, auth.ts, …)
  lib/db/         # DB query functions (pg-queries.ts)
  services/       # business logic (AI, enrichment)
  tests/          # supertest integration tests

scripts/
  pg-schema.sql   # full DB schema (idempotent CREATE IF NOT EXISTS)
  metrics-weekly.ts
  seed-pilot.ts

shared/
  schema.ts       # shared Zod schemas (API contracts)
```

## Data flow — attendance mark

```
Teacher taps mark
  → IndexedDB write (Dexie) — instant, works offline
  → drainQueue() fires on online event
    → POST /api/attendance (with opId for idempotency)
    → Server: pgClaimOperation(opId, userId) → pgMarkAttendance() → pgTrackFeatureUsage()
    → Server returns { written: N }
  → markSynced() removes record from queue (CAS guard on opId)
  → Toast: "Saved N students"
```
