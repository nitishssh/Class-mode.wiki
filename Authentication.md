# Authentication

## Methods

| Method | Flow |
|--------|------|
| Email + password | bcrypt hash · JWT access token (15m) + refresh token (30d) |
| Google OAuth 2.0 | Server-side: `/api/auth/google/start` → Google → `/api/auth/google/callback` |

Both flows set HttpOnly cookies — no tokens in localStorage.

## Session model

- **Access token**: JWT, 15-minute expiry, HttpOnly cookie
- **Refresh token**: opaque UUID, 30-day expiry, stored in `sessions` table + HttpOnly cookie
- Rotation: refresh issues a new pair and invalidates the old refresh token

## Roles

Two independent role systems that compose:

**Workspace roles** (per workspace membership): `owner`, `admin`, `member`

**System roles** (per user account): `student`, `teacher`, `parent`, `principal`, `school_admin`, `admin`

Route middleware checks both. Example: the absentee list requires `principal` OR `school_admin` system role.

## RBAC enforcement

```typescript
// server/lib/auth-workspace.ts
requireRole('teacher')          // system role gate
requireWorkspaceRole('admin')   // workspace role gate
```

## Onboarding

- Teachers get a floating quest panel (3 activation quests: create a test, set up a class, invite a student)
- Confetti fires on completion; panel auto-hides after 7 days or all quests done
- Panel never opens on `/attendance` or `/absentees` screens

## Invitation system

- Workspace admins send tokenized email invites
- Tokens are SHA-256 hashed; 7-day expiry
- Invite acceptance creates/links the user account

## Key files

| File | Role |
|------|------|
| `server/routes/auth.ts` | Login, signup, refresh, logout |
| `server/routes/onboarding.ts` | Teacher/student invite flows |
| `server/lib/auth-workspace.ts` | JWT helpers, permission middleware |
| `server/lib/google-signin.ts` | Server-side Google OAuth 2.0 |
| `server/lib/mailer.ts` | SMTP (invites, OTP, password reset) |

## Notes

- Google OAuth client is shared with Google Classroom integration — both redirect URIs must be registered in Google Cloud Console
- `ENABLE_FIREBASE_AUTH_COMPAT=true` keeps a legacy Firebase token exchange endpoint active for backward compatibility only
