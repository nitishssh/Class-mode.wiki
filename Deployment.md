# Deployment

## Platform

**Azure Container Apps** — production at [classmode.inmodel.in](https://classmode.inmodel.in)

CI/CD via GitHub Actions. Push to `main` triggers automatic deploy.

## Workflow

`.github/workflows/cd.yml` runs on every push to `main`:

1. **build-and-push-image** (~7 min) — builds Docker image, pushes to Azure Container Registry
2. **deploy-azure** (~35s) — deploys the new image to Azure Container Apps

## Health check

```bash
curl -I https://classmode.inmodel.in
# Expect: HTTP/2 200
```

## Local Docker

```bash
npm run db:up      # Postgres + Redis in Docker
npm run migrate    # apply schema
npm run dev        # dev server on :5001
```

## Environment variables (production)

Set in Azure Container Apps environment. Required:

```
POSTGRESQL_URL
SESSION_SECRET / JWT_SECRET / REFRESH_SECRET
GOOGLE_API_KEY
GOOGLE_CLIENT_ID / GOOGLE_CLIENT_SECRET
SMTP_HOST / SMTP_USER / SMTP_PASS
```

Optional (feature flags):
```
PILOT_SCHOOL_CODE         # scopes Study Arena metrics to one school
WHATSAPP_ALERTS_ENABLED   # default off — gates all automated WhatsApp sends
ENABLE_FIREBASE_AUTH_COMPAT
```

## Release process

1. Work on a feature branch
2. `npm test` + `npm run check` + `npm run format` must pass
3. Open PR → squash merge to `main`
4. CD deploys automatically

Version is tracked in `VERSION` file and `CHANGELOG.md`. Format: `MAJOR.MINOR.PATCH.BUILD` (e.g. `1.9.4.0`).

## Rollback

Revert the squash commit on `main` → CD redeploys the previous image automatically.
