# Quick Start

## Prerequisites

- Node.js ≥ 18
- PostgreSQL 15+
- Git

## Run locally

```bash
git clone https://github.com/NitishKumar-ai/Class-mode.git
cd Class-mode
cp .env.example .env        # fill in credentials (see below)
npm install
npm run migrate             # apply scripts/pg-schema.sql (idempotent)
npm run dev                 # starts on http://localhost:5001
```

## Required environment variables

```env
POSTGRESQL_URL=postgres://user:pass@localhost:5432/classmode_dev

SESSION_SECRET=any-random-string
JWT_SECRET=any-random-string
REFRESH_SECRET=any-random-string

GOOGLE_API_KEY=your-gemini-api-key          # AI features
GOOGLE_CLIENT_ID=your-oauth-client-id       # Google Sign-In
GOOGLE_CLIENT_SECRET=your-oauth-secret

SMTP_HOST=smtp.gmail.com                    # invite emails
SMTP_USER=you@gmail.com
SMTP_PASS=your-app-password
```

## Local DB with Docker

```bash
npm run db:up       # Postgres (5432) + Redis (6379)
npm run migrate
npm run dev
npm run db:down     # stop (keeps data)
npm run db:reset    # wipe and start fresh
```

## Seed pilot school data

```bash
npx tsx server/scripts/seed-pilot.ts
```

## Common commands

| Command | What it does |
|---------|-------------|
| `npm run dev` | Dev server on port 5001 |
| `npm run check` | TypeScript type check |
| `npm run lint` | ESLint |
| `npm run format` | Prettier (auto-fix) |
| `npm test` | Unit + integration tests |
| `npx playwright test` | E2E tests |
| `npm run migrate` | Apply DB schema (safe to re-run) |
