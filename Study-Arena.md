# Study Arena

AI-powered classroom engine. Teachers run interactive lessons; students watch, participate, and get real-time AI feedback.

## Features

- **Real-time lesson playback** — TTS narration, whiteboard, animated slides
- **Whisper ASR** — voice input from students
- **PBL (Project-Based Learning)** — structured project flows
- **AI tutor** — subject-aware Q&A with markdown + LaTeX rendering
- **Persistent AI jobs** — Redis + BullMQ so long-running generation survives server restarts

## Pilot scoping

Study Arena metrics are optionally scoped to a single school via `PILOT_SCHOOL_CODE`:

```typescript
const ARENA_SCHOOL_JOIN = PILOT_SCHOOL_CODE
  ? `JOIN users _u ON _u.id = il.student_id AND _u.school_code = '${PILOT_SCHOOL_CODE}'`
  : "";
```

The env var is validated against `/^[A-Za-z0-9_-]{1,64}$/` before SQL interpolation. Set in production Azure environment only when running a controlled pilot.

## Key files

| File | Role |
|------|------|
| `client/src/pages/study-arena.tsx` | Main classroom UI |
| `server/routes/study-arena.ts` | Lesson + AI session endpoints |
| `server/services/` | AI generation, whiteboard orchestration |
| `scripts/metrics-weekly.ts` | Weekly adoption + engagement metrics |

## Interaction log schema

All Study Arena events are written to `interaction_log`:

```sql
CREATE TABLE interaction_log (
  id          bigserial   PRIMARY KEY,
  student_id  integer     NOT NULL,
  kind        text        NOT NULL,  -- 'lesson_play' | 'ai_query' | 'pbl_step' | ...
  payload     jsonb,
  school_code text,
  created_at  timestamptz NOT NULL DEFAULT now()
);
```

Weekly metrics query joins `interaction_log` against `users` (for school filter) and aggregates by student and week.

## Access control

Study Arena requires a school with `PILOT_SCHOOL_CODE` set, or a workspace with `arena_enabled` flag. Roles with access: `teacher`, `student`, `school_admin`. `admin` has full access.
