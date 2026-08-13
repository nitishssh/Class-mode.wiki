# Class-mode Wiki

**v1.9.4.0** · Multi-tenant school OS · Production: [classmode.inmodel.in](https://classmode.inmodel.in)

Class-mode is an AI-powered school operating system. Attendance is the wedge feature — teachers open it daily, which makes it the trust-builder for everything else.

## Pages

| Page | What it covers |
|------|---------------|
| [Quick Start](Quick-Start) | Run locally in 5 minutes |
| [Architecture](Architecture) | Tech stack, DB, deployment |
| [Attendance](Attendance) | Offline-first marking, idempotency, sync |
| [Authentication](Authentication) | JWT, Google OAuth, RBAC |
| [Study Arena](Study-Arena) | AI classroom engine |
| [Database](Database) | Schema, migrations, key tables |
| [Deployment](Deployment) | Azure Container Apps + GitHub Actions CD |

## Current Version

**v1.9.4.0** (2026-08-13) — Prove + Protect the Daily Mark

- Offline write queue (Dexie / IndexedDB) with automatic retry
- Idempotent upsert — duplicate marks are safe
- `processed_operations` table prevents replay side-effects (tenant-scoped PK)
- Honest toast: server returns real `written` row count
- Adoption matrix: `feature_usage` tracks ≥4-day/week gate
- Study Arena pilot scoping (pilot school filter)

See [CHANGELOG](https://github.com/NitishKumar-ai/Class-mode/blob/main/CHANGELOG.md) for full history.

## Roles

| Role | Access |
|------|--------|
| `admin` / `school_admin` | All school data, exports, absentee list |
| `principal` | Absentee list, attendance reports |
| `teacher` | Attendance register, Study Arena |
| `student` | Study Arena, AI tutor, tests |
| `parent` | Read-only child attendance (planned) |
