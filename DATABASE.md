# Database

## Primary: PostgreSQL

All transactional data lives in PostgreSQL. Schema is in `scripts/pg-schema.sql` — idempotent (`CREATE TABLE IF NOT EXISTS`), safe to re-run.

```bash
npm run migrate    # applies pg-schema.sql against POSTGRESQL_URL
```

## Optional stores

| Store | Purpose | Required? |
|-------|---------|-----------|
| PostgreSQL | Everything — users, attendance, tests, SIS | Yes |
| MongoDB | Legacy test/question content | No |
| Cassandra (Astra DB) | MessagePal chat history | No (falls back to MongoDB) |
| Redis | BullMQ AI job queue | No (AI jobs disabled without it) |

## Key tables

### Core identity

| Table | Purpose |
|-------|---------|
| `users` | All accounts (students, teachers, admins, …) |
| `schools` | School records, linked to `users.school_code` |
| `sessions` | Refresh token store (JWT rotation) |
| `otps` | OTP brute-force protection (`attempts` counter) |
| `workspaces` | Multi-tenant containers |
| `workspace_memberships` | User ↔ workspace role mapping |
| `workspace_invites` | Tokenized invite links (SHA-256, 7-day expiry) |

### Attendance (v1.9.4.0)

| Table | Purpose |
|-------|---------|
| `attendance` | Daily per-student mark — upsert, last-write-wins |
| `processed_operations` | Replay guard — `(op_id, user_id)` PK prevents duplicate side-effects |
| `feature_usage` | Adoption tracking (used_at + feature + school_code) |

```sql
CREATE TABLE attendance (
  school_code  text        NOT NULL,
  class_id     integer     NOT NULL,
  student_id   integer     NOT NULL,
  date         date        NOT NULL,
  status       text        NOT NULL,  -- 'present' | 'absent' | 'late'
  marked_by    integer     NOT NULL,
  updated_at   timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (school_code, class_id, student_id, date)
);

-- Tenant-scoped replay guard (op_id alone is not unique across teachers)
CREATE TABLE processed_operations (
  op_id      text        NOT NULL,
  user_id    integer     NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (op_id, user_id)
);

CREATE TABLE feature_usage (
  id          bigserial   PRIMARY KEY,
  user_id     integer     NOT NULL,
  feature     text        NOT NULL,
  school_code text,
  used_at     timestamptz NOT NULL DEFAULT now()
);
```

### Assessment

| Table | Purpose |
|-------|---------|
| `tests` | Test definitions |
| `questions` | Per-test questions |
| `test_attempts` | Student submissions |
| `answers` | Individual answers with AI scoring |
| `test_assignments` | Teacher → student distribution |
| `analytics` | Per-student per-test AI insights |

### Study Arena

| Table | Purpose |
|-------|---------|
| `interaction_log` | All Study Arena events (plays, completions, AI interactions) |

### Dynamic SIS

`dynamic_bases`, `dynamic_tables`, `dynamic_fields`, `dynamic_records`, `dynamic_views` — workspace-scoped Airtable-like student information system. All on PostgreSQL via JSONB.

### Other

| Table | Purpose |
|-------|---------|
| `audit_events` | Immutable audit log |
| `lms_connections` | Google Classroom OAuth tokens per user |
| `invites` | School-level invite links (legacy) |
| `school_classes` | Class/section records |
| `subscriptions` | Billing tier + Stripe IDs |

## Query layer

- `server/lib/db/pg-queries.ts` — all named, typed Postgres queries
- `server/lib/pg-dynamic-sis.ts` — Dynamic SIS queries
- Connection pooling via `pg.Pool` (`server/lib/db/pool.ts`)

## Migrations

Schema is applied once with `npm run migrate`. There is no migration framework — `pg-schema.sql` is the single source of truth and is safe to re-run.

Column additions require manual `ALTER TABLE` (documented in `DATABASE_MIGRATION_CHECKLIST.md`). All DDL is `IF NOT EXISTS`.

## Upsert guard (attendance)

`pgMarkAttendance` uses a last-write-wins guard:

```sql
ON CONFLICT (school_code, class_id, student_id, date)
DO UPDATE SET status     = EXCLUDED.status,
              marked_by  = EXCLUDED.marked_by,
              updated_at = EXCLUDED.updated_at
WHERE attendance.updated_at <= EXCLUDED.updated_at
```

The server clamps the client-supplied `markedAt` timestamp to within ±5 minutes of server time before using it as `updated_at`, so offline clock drift can't win against a fresh online mark.
