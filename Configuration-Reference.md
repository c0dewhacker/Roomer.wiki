# Configuration Reference

Roomer is configured entirely through **environment variables** (for
process-level settings like ports, secrets, SMTP) and the **`Settings` admin
UI** (for runtime-changeable things like branding, auth providers, and
allow-lists).

This page is the canonical reference for both. If a setting isn't listed
here, it's not configurable — changing it requires a code patch and a
rebuild.

## API environment variables (`apps/api`)

Validated by [`apps/api/src/env.ts`](../apps/api/src/env.ts) using Zod
on startup. **An invalid or missing required variable exits the process
with code 1** — the API refuses to boot rather than starting in a broken
state.

### Variable naming

Every variable accepts a `ROOMER_` prefix (e.g. `ROOMER_DATABASE_URL`).
`ROOMER_<NAME>` takes precedence when both forms are set. Docker Compose and
Kubernetes always inject the `ROOMER_` form; for local development the
unprefixed names in `apps/api/.env` continue to work.

### Required

| Variable | Type | Notes |
|---|---|---|
| `ROOMER_DATABASE_URL` | string | Postgres connection string. e.g. `postgresql://roomer:roomer@postgres:5432/roomer`. Used by Prisma. Unprefixed `DATABASE_URL` also accepted (for local dev). |
| `ROOMER_SESSION_SECRET` | string ≥ 32 chars | Signs the short-lived session used during OIDC/SAML handshake. Generate with `openssl rand -hex 32` (produces 64 chars). Compromise = attackers can forge state/nonce. Unprefixed `SESSION_SECRET` also accepted. |
| `ROOMER_ENCRYPTION_KEY` | 64-char hex string | AES-256-GCM key used to encrypt sensitive `AuthConfig` fields (OIDC `clientSecret`, LDAP `bindCredentials`, SAML config) at rest. Must be exactly 64 lowercase hex characters. Generate with `openssl rand -hex 32`. **Only the `ROOMER_` prefix form is accepted.** |

### Recommended per-environment

| Variable | Default | Notes |
|---|---|---|
| `NODE_ENV` | `development` | One of `development`, `production`, `test`. Controls logging format (pretty vs JSON), CSP, and defaults for `ROOMER_COOKIE_SECURE`, `ROOMER_TRUST_PROXY`, `ROOMER_ALLOW_BEARER_AUTH`, `ROOMER_SWAGGER_ENABLED`. |
| `ROOMER_CORS_ORIGIN` | `http://localhost:5173` | Exact origin of the web app. Must be a valid URL; `*` is rejected. With `credentials: true` the browser refuses wildcards anyway. |
| `ROOMER_APP_URL` | `http://localhost:5173` | Public URL used for OIDC redirect-URI validation and the links rendered into emails. Match your actual public origin. |
| `ROOMER_API_PUBLIC_URL` | `http://localhost:3001` | Public URL of the API itself. Used to render the SCIM endpoint base URL shown in *Admin → Settings → SCIM Provisioning*. Set to your public API URL (e.g. `https://roomer.example.com` if the API is proxied under the same domain, or `https://api.roomer.example.com` if separate). |
| `ROOMER_PORT` | `3001` | Fastify listen port. |
| `ROOMER_HOST` | `0.0.0.0` | Fastify bind address. Leave as `0.0.0.0` inside containers. |

### Security toggles

All take the string `"true"` / `"false"`; anything else is treated as `false`.

| Variable | Default | Effect |
|---|---|---|
| `ROOMER_COOKIE_SECURE` | `true` in production, `false` elsewhere | Adds the `Secure` flag to the `access_token` cookie — browsers only send it over HTTPS. Set to `true` in any HTTPS-served environment, including staging. |
| `ROOMER_TRUST_PROXY` | `true` in production, `false` elsewhere | Honours `X-Forwarded-For`. Required behind a reverse proxy so rate limits / audit logs see the real client IP. Must be `false` if the API is directly internet-facing, otherwise attackers spoof the header. |
| `ROOMER_ALLOW_BEARER_AUTH` | `false` in production, `true` elsewhere | When `true`, `Authorization: Bearer <jwt>` is accepted alongside the cookie. Opt in for machine-to-machine clients that can't store cookies (CI, mobile). |
| `ROOMER_SWAGGER_ENABLED` | `false` in production, `true` elsewhere | Exposes `/docs` (Swagger UI) and the OpenAPI schema. Leave disabled in public production deployments. |
| `ROOMER_METRICS_ENABLED` | `false` | Exposes a Prometheus `/metrics` endpoint (process + HTTP request duration metrics). Disabled by default. When enabled, the endpoint is **unauthenticated** — protect it at the network or ingress level (e.g. allow only the Prometheus scraper's IP). |

### File uploads & storage

| Variable | Default | Notes |
|---|---|---|
| `ROOMER_STORAGE_BACKEND` | `local` | Where uploaded files live: `local` (under `ROOMER_FILE_STORAGE_PATH`) or `s3` (an S3-compatible bucket). See [S3 file storage](#s3-file-storage) below. |
| `ROOMER_FILE_STORAGE_PATH` | `./uploads` | Directory for floor plans, floor-plan thumbnails, branding images, asset category icons and lease documents when `ROOMER_STORAGE_BACKEND=local`. Should be an absolute path on a persistent volume in production. The Docker image uses `/app/uploads`. Paths are sandboxed — requests escaping this root return `400`. |
| `ROOMER_MAX_FILE_SIZE_MB` | `20` | Per-file upload limit (multipart). Anything larger is rejected by Fastify before hitting a route. |
| `ROOMER_S3_BUCKET` | — | Bucket name. **Required** when `ROOMER_STORAGE_BACKEND=s3`. |
| `ROOMER_S3_REGION` | `us-east-1` | Bucket region. |
| `ROOMER_S3_ENDPOINT` | — | Endpoint for S3-compatible services (MinIO, Ceph RGW, Garage, Cloudflare R2, …). Leave unset for AWS S3. Must be a URL. |
| `ROOMER_S3_FORCE_PATH_STYLE` | `false` | Put the bucket in the URL path rather than the hostname. Most self-hosted services need `true`. |
| `ROOMER_S3_ACCESS_KEY_ID` / `ROOMER_S3_SECRET_ACCESS_KEY` | — | Static credentials — set both or neither. With neither, the AWS default credential chain is used (`AWS_*` env vars, IRSA / EKS Pod Identity, instance profile). |
| `ROOMER_S3_PREFIX` | — | Optional key prefix, so one bucket can hold several installs. |

#### S3 file storage

With `ROOMER_STORAGE_BACKEND=s3` (Roomer 1.4.0+), uploads go to an
S3-compatible bucket instead of local disk. The API can then run as several
replicas without a shared ReadWriteMany volume, and the bucket's own
durability covers backups of uploaded files.

- **Files are still served through the API.** Permission checks, URLs and
  security headers are unchanged, and the bucket can (and should) stay
  private — there are no presigned redirects.
- **Permissions:** the API needs `s3:GetObject`, `s3:PutObject` and
  `s3:DeleteObject` on the bucket, plus `s3:ListBucket` so the startup check
  can tell a missing bucket from a permissions problem.
- **Fails fast:** the API checks the bucket at startup and refuses to start
  with a clear reason (missing bucket, access denied, no credentials) rather
  than failing on the first upload.
- **Object keys are the relative paths the database already stores**, so
  switching backends needs no database change — only a file copy.

```bash
# Docker Compose (.env)
ROOMER_STORAGE_BACKEND=s3
ROOMER_S3_BUCKET=roomer-uploads
ROOMER_S3_ENDPOINT=http://minio:9000     # omit for AWS S3
ROOMER_S3_FORCE_PATH_STYLE=true          # most self-hosted services
ROOMER_S3_ACCESS_KEY_ID=...
ROOMER_S3_SECRET_ACCESS_KEY=...
```

For Helm, see the `storage.*` values in [[Kubernetes Deployment]].

**Moving an existing install from local disk to S3.** The API image
includes a copy command that skips anything already in the bucket at the
same size, so it's safe to run more than once:

1. Copy while still on local storage, passing the S3 settings for this one run:
   ```bash
   docker compose exec -e ROOMER_S3_BUCKET=roomer-uploads -e ROOMER_S3_ENDPOINT=http://minio:9000 \
     -e ROOMER_S3_FORCE_PATH_STYLE=true -e ROOMER_S3_ACCESS_KEY_ID=... -e ROOMER_S3_SECRET_ACCESS_KEY=... \
     api node dist/scripts/copy-uploads-to-s3.js          # add --dry-run to preview
   ```
   On Kubernetes, `kubectl exec` can't set environment variables, so prefix
   the command with `env`:
   `kubectl -n roomer exec deploy/roomer-api -- env ROOMER_S3_BUCKET=... ROOMER_S3_ENDPOINT=... ROOMER_S3_FORCE_PATH_STYLE=true ROOMER_S3_ACCESS_KEY_ID=... ROOMER_S3_SECRET_ACCESS_KEY=... node dist/scripts/copy-uploads-to-s3.js`
   (the Deployment is `<release>-api` when the release name contains
   "roomer", otherwise `<release>-roomer-api`).
2. Switch to `ROOMER_STORAGE_BACKEND=s3` and restart (Helm: set
   `storage.backend: s3`, keeping `persistence.enabled: true` for now).
3. Run the copy once more to pick up anything uploaded in between — the S3
   settings are now in the environment:
   `docker compose exec api node dist/scripts/copy-uploads-to-s3.js`. With
   Helm, the upgrade's notes print the exact `kubectl exec` command.
4. Check floor plans and branding still load, then drop the local volume
   (Helm: `persistence.enabled: false`).

### Email (SMTP)

All SMTP settings are read per-job by the notification worker — see
[[Email Notifications]] for behaviour and troubleshooting.

| Variable | Default | Notes |
|---|---|---|
| `ROOMER_SMTP_HOST` | `localhost` | Relay hostname. Docker Compose sets this to `mailpit` by default. |
| `ROOMER_SMTP_PORT` | `1025` | Port. Use `587` for STARTTLS or `465` for implicit TLS. |
| `ROOMER_SMTP_SECURE` | `false` | `true` for implicit TLS (465 style). `false` for STARTTLS or plain. |
| `ROOMER_SMTP_USER` | *(unset)* | Username for authenticated relays. Optional — leave unset for Mailpit / open relays. |
| `ROOMER_SMTP_PASS` | *(unset)* | Password. Pair with `ROOMER_SMTP_USER`. |
| `ROOMER_EMAIL_FROM` | `noreply@roomer.local` | `From:` header. Most relays (SES, SendGrid, Postmark) require this match a verified sender domain. |

### Data seeding

The seed script (`prisma db seed`) always runs a **core seed** (admin account +
blank organisation) and optionally a **demo seed** (sample building, floor,
zones, desks, and test user).

| Variable | Default | Notes |
|---|---|---|
| `ROOMER_SEED_ADMIN_EMAIL` | `admin@roomer.local` | Email address for the super-admin account created by the core seed. |
| `ROOMER_SEED_ADMIN_PASSWORD` | *(random)* | Password for the super-admin account. If unset, a cryptographically random password is generated at seed time and printed **once** to stdout — check the container logs. |
| `ROOMER_SEED_DEMO_DATA` | `false` | When `"true"`, runs the demo seed: creates building "Acme HQ" with a floor, two zones and six sample desks, creates a test user, and renames the organisation to "Acme Corp" if it still has its default name. Only applied to an empty workspace — ignored once any other building exists, so it's safe to leave on, but there's no reason to in production. |
| `ROOMER_SEED_USER_PASSWORD` | *(random)* | Password for the demo test user (`user@roomer.local`). Only used when `ROOMER_SEED_DEMO_DATA=true`. Same random-fallback behaviour as `ROOMER_SEED_ADMIN_PASSWORD`. |

## Web environment variables (`apps/web`)

Vite reads `VITE_*` variables at **build time** — changing them requires a
rebuild of the web image. They end up baked into the JS bundle, so never put
secrets here.

| Variable | Default | Notes |
|---|---|---|
| `VITE_APP_VERSION` | `dev` | Displayed in the top bar and `About` dialog. Set from CI to a git tag / release version. |
| `VITE_APP_REPO_URL` | *(empty)* | If set, the top bar version number links to it (typically a GitHub repo URL). |

## Runtime nginx variables (web container)

The web container is nginx serving the Vite build plus reverse-proxying the
API. Settings come from the container's env, not a rebuild.

| Variable | Default | Notes |
|---|---|---|
| `API_URL` | `http://api:3001` | Where nginx proxies `/api/*`. Defaults to the Docker Compose service name + port. Change if the API lives elsewhere. |

The web container's external port is controlled by the Compose file, not the
image — `WEB_PORT` in `.env` maps to container port 80. See
[[Production Deployment]].

## Docker Compose top-level variables

These are read by `docker-compose.yml` from the shell / `.env` file in the
project root, *not* by the API directly. They are injected into the `api`
container using the `ROOMER_` prefix.

| Variable | Default | Notes |
|---|---|---|
| `POSTGRES_USER` | `roomer` | Postgres role used by the API. |
| `POSTGRES_PASSWORD` | `roomer` | **Change for any real deployment.** |
| `POSTGRES_DB` | `roomer` | Database name. |
| `ROOMER_SESSION_SECRET` | *(required)* | Cookie signing secret injected as `ROOMER_SESSION_SECRET` into the API container. |
| `ROOMER_ENCRYPTION_KEY` | *(required)* | AES-256 encryption key injected into the API container. Generate with `openssl rand -hex 32`. |
| `APP_ORIGIN` | `http://localhost` | Used as both `ROOMER_CORS_ORIGIN` and `ROOMER_APP_URL` on the API container. Set to your HTTPS URL in production. |
| `ROOMER_COOKIE_SECURE` | `true` | Passed through to the API. |
| `ROOMER_EMAIL_FROM` | `noreply@roomer.local` | Passed through to the API. |
| `ROOMER_SEED_ADMIN_EMAIL` | `admin@roomer.local` | Passed to the API seed step. See **Data seeding** above. |
| `ROOMER_SEED_ADMIN_PASSWORD` | *(random)* | Passed to the API seed step. If unset, a random password is printed to the API logs. |
| `ROOMER_SEED_DEMO_DATA` | `false` | Passed through to the API's seed step. |
| `ROOMER_SEED_USER_PASSWORD` | *(random)* | Passed to the API seed step. Only relevant when `ROOMER_SEED_DEMO_DATA=true`. |
| `WEB_PORT` | `8999` | Host port mapped to the web container's port 80. |

## Ports and exposed services

| Service | Container port | Exposed on | Purpose |
|---|---|---|---|
| postgres | 5432 | **host 5435** | Dev convenience — connect with psql / GUI. Bind to `127.0.0.1:5435` in production or remove the mapping. |
| mailpit | 1025 (SMTP) / 8025 (UI) | host 1025 / 8025 | Dev SMTP sink. **Remove for production** — see [[Production Deployment]]. |
| api | 3001 | expose-only | Not published to the host. Reachable within the Compose network by service name `api`. |
| web (nginx) | 80 | host `$WEB_PORT` (default `8999`) | Serves the SPA and proxies `/api/*` to `api:3001`. |

## JWT & session constants

Not environment-configurable today — change in
[`apps/api/src/lib/jwt.ts`](../apps/api/src/lib/jwt.ts) and rebuild if you
need different values.

| Constant | Value | Purpose |
|---|---|---|
| `TOKEN_MAX_AGE` | 8 hours | Lifetime of the `access_token` cookie / JWT. Refresh extends it by another 8 hours. |
| `MAX_SESSION_SECONDS` | 24 hours | Hard ceiling from original login — refresh cannot extend past this. User must re-authenticate. |
| `ROLE_HIERARCHY` | `VIEWER=0 < USER=1 < FLOOR_MANAGER=2 < BUILDING_ADMIN=3` | Resource role comparison. |
| `GLOBAL_ROLE_HIERARCHY` | `USER=0 < SUPER_ADMIN=1` | Global role comparison. |

## Rate limits

Set in [`apps/api/src/app.ts`](../apps/api/src/app.ts). Not
environment-configurable.

| Scope | Limit |
|---|---|
| Global (all routes) | **300 requests / 1 minute** per IP. |
| `/api/v1/auth/*` (credential-accepting) | **20 requests / 15 minutes** per IP. `/me` and `/providers` are exempt (they're polled on every page load). |

Rate-limit IP keying uses `request.ip` which respects `X-Forwarded-For`
**only** when `TRUST_PROXY=true` — otherwise attackers could spoof the
header to bypass limits.

## Background worker schedules

Set in [`apps/api/src/lib/queue.ts`](../apps/api/src/lib/queue.ts) using
pg-boss v12 cron. Not environment-configurable. Workers re-register on
every API startup.

| Worker | Schedule | Purpose |
|---|---|---|
| `send-notification` | On-demand | Renders + sends emails as jobs are enqueued. |
| `expire-claim-deadlines` | `*/5 * * * *` (every 5 min) | Promoted queue entries past their 2-hour claim window → `EXPIRED` + next-waiter promoted. |
| `expire-queue-entries` | `*/15 * * * *` (every 15 min) | Waiting entries past their `expiresAt` → `EXPIRED`. |
| `auto-complete-bookings` | `*/30 * * * *` (every 30 min) | `CONFIRMED` bookings whose `endsAt` is in the past → `COMPLETED`. |
| `prune-revoked-tokens` | `*/30 * * * *` (every 30 min) | Removes expired JWT blocklist entries from the `RevokedToken` table. |

## Runtime-configurable settings (admin UI)

These live in the database, are edited via *Admin → Settings*, and do NOT
require a restart. The API caches aggressively but invalidates on save.

| Area | Where | What's stored |
|---|---|---|
| **Branding** | *Admin → Settings → Branding* | App name, logo, favicon, primary colour. Logo/favicon files land under `FILE_STORAGE_PATH/branding/`. |
| **Date format** | *Admin → Settings → Organisation* | Display format for all dates and times in the UI. Stored as a format string (e.g. `DD/MM/YYYY`, `MM/DD/YYYY`, `YYYY-MM-DD`). Applied client-side via `dayjs`; API dates are always ISO 8601. |
| **Authentication** | *Admin → Settings → Authentication* | OIDC / SAML / LDAP configuration, group mappings. See [[Enterprise Auth]]. |
| **Login Display** | *Admin → Settings → Authentication → Login Display* | Default login provider; whether to show the provider selector or auto-redirect users to the default. See [[Enterprise Auth#login-page-display]]. |
| **SCIM Provisioning** | *Admin → Settings → Authentication → SCIM Provisioning* | Enable/disable SCIM; generate or revoke the bearer token used by the IdP. See [[Enterprise Auth#scim-20-provisioning]]. |
| **Email** | *Admin → Settings → Email* | SMTP connectivity (host, port, TLS, credentials, from-address). Changes take effect immediately; no restart needed. See [[Email Notifications#smtp-configuration]]. |
| **Email templates** | *Admin → Settings → Email Templates* | Per-notification-type subject line and full HTML body. Select a template type from the dropdown, edit the subject and HTML, save. A **Reset to default** button restores the built-in template. A **Send test email** button sends a rendered copy (with placeholder data) to the current admin's inbox. See [[Email Notifications#customising-templates]]. |

## What's deliberately not configurable

These are hard-coded on purpose — changing them risks correctness. Patch and
rebuild if you really need to.

- **Claim deadline** — 2 hours after queue promotion
  ([`queue.ts`](../apps/api/src/routes/queue.ts)).
- **Zone colour palette** — 10-colour rotation used when a CSV import omits
  `zone_colour` ([`import.ts`](../apps/api/src/routes/import.ts)).
- **Default asset placement** — CSV imports drop assets at
  `x=50, y=50, width=3, height=2, rotation=0`.
- **Bulk-import row caps** — 2000 for global import, 500 for per-floor.
- **Working-hour and advance-booking defaults** — intentionally left out (see above).
- **LDAP search filter default** — `(mail={{email}})`; override per-deployment
  in the admin UI, not via env.
- **Working-hour and advance-booking defaults** — the time-picker on the
  booking dialog shows a 9-17 window and lets the user pick any date within
  14 days of today. These are UI-side defaults only; the API doesn't reject
  bookings outside working hours or further into the future.

## Adding a new setting

1. **Per-environment (secrets, endpoints)** → add to `apps/api/src/env.ts`
   with a Zod validator + sensible default. Document here.
2. **Operator-changeable at runtime (branding, SSO, email templates)** →
   add to the `Settings` / `AuthConfig` tables, surface in the admin UI,
   invalidate any caches on save.

Don't mix the two — runtime-changeable things don't belong in `.env`, and
secrets don't belong in the DB.
