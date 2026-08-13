# Attendance

The attendance register is the wedge feature — teachers open it every school day. The "prove + protect" work (v1.9.4.0) makes it reliable under real-world conditions: slow networks, shared devices, duplicate taps, and lost acknowledgements.

## How it works

### Marking flow

1. Teacher opens `/attendance` → page loads roster from server
2. Teacher taps Present/Absent/Late for each student
3. **Instant local write** → `attendanceQueueDb` (Dexie / IndexedDB)
4. `drainQueue()` fires immediately (or on reconnect if offline)
5. `POST /api/attendance` with `{ marks, markedAt, opId }`
6. Server writes to `attendance` table, returns `{ written: N }`
7. Queue entry deleted; toast shows "Saved N students"

### Offline behaviour

If the device is offline at step 4, the record stays in the queue with `status: "pending"`. When connectivity returns, the browser fires an `online` event which triggers `drainQueue()` automatically.

Failed requests (5xx, network error) get exponential backoff retries. Terminal errors (4xx except 401) mark the record `failed` — shown to the teacher as a red badge.

## Idempotency

Each save generates a UUID `opId` stored in the queue record. The server uses `pgClaimOperation(opId, userId)` to insert into `processed_operations`:

```sql
INSERT INTO processed_operations (op_id, user_id)
VALUES ($1, $2)
ON CONFLICT (op_id, user_id) DO NOTHING
```

If `rowCount = 0`, the operation was already processed — side effects (`pgMarkAttendance`, `pgTrackFeatureUsage`) are skipped. The response still returns `{ written: 0, replay: true }` so the client knows the ack arrived.

The `processed_operations` table is scoped per `(op_id, user_id)` so two teachers at the same school can independently use the same opId without collision (different `user_id`).

## CAS guard (drain race)

`markSynced(key, opId)` only deletes the queue record if the stored `opId` matches:

```typescript
const rec = await attendanceQueueDb.saves.get(key);
if (rec && rec.opId === opId) await attendanceQueueDb.saves.delete(key);
```

This prevents a second drain call from deleting a newer edit that got a different `opId`.

## Roster seeding

The page seeds the initial mark state from the queue (if a `pending` record exists) rather than from server data. This means a teacher who marks offline sees their own edits immediately on reload — no flicker to blank-then-queued state.

Failed (`status: "failed"`) records do NOT seed the UI, so a terminal failure doesn't mislead the teacher into thinking the previous save is still pending.

## Adoption tracking

`pgTrackFeatureUsage(userId, 'attendance_marked', schoolCode)` is called on every successful non-replay mark. This feeds the adoption matrix:

- **Gate**: ≥60% of teachers marking ≥4 days/week by Sep 30 2026
- Weekly metrics script (`scripts/metrics-weekly.ts`) queries `feature_usage` for the rolling count

## Key files

| File | Role |
|------|------|
| `client/src/pages/attendance.tsx` | UI — register, save mutation, toast |
| `client/src/lib/attendance-queue.ts` | Queue CRUD, `syncRecord`, `drainQueue` |
| `server/routes/attendance.ts` | POST handler, claim + mark + track |
| `server/lib/db/pg-queries.ts` | `pgMarkAttendance`, `pgClaimOperation`, `pgTrackFeatureUsage` |
| `scripts/pg-schema.sql` | `attendance`, `processed_operations`, `feature_usage` tables |

## Schema (key tables)

```sql
-- Daily mark (upsert, last-write-wins with updated_at guard)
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

-- Replay guard (tenant-scoped)
CREATE TABLE processed_operations (
  op_id      text        NOT NULL,
  user_id    integer     NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (op_id, user_id)
);

-- Adoption tracking
CREATE TABLE feature_usage (
  user_id      integer     NOT NULL,
  feature      text        NOT NULL,
  school_code  text,
  used_at      timestamptz NOT NULL DEFAULT now()
);
```
