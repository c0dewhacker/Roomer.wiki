# Production Deployment

Roomer ships as two Docker images: `c0dewhacker/roomer-api` and
`c0dewhacker/roomer-web`. Together with PostgreSQL they form the complete
runtime. This page covers running them with Docker Compose; for TLS termination
see [[TLS Configuration]]. To deploy on Kubernetes, see [[Kubernetes Deployment]].

## Published images

| Image | Description |
|---|---|
| [`c0dewhacker/roomer-api`](https://hub.docker.com/r/c0dewhacker/roomer-api) | Fastify API on Node 24 Alpine. Runs `prisma migrate deploy` and the idempotent seed on startup, then starts the API. |
| [`c0dewhacker/roomer-web`](https://hub.docker.com/r/c0dewhacker/roomer-web) | Vite production build served by nginx 1.27. Proxies `/api/` to the API service at the URL given in `API_URL`. |

Both images are published as Linux AMD64 and ARM64.

## Two compose files

Roomer ships two compose files in the repo root:

| File | Purpose |
|---|---|
| `docker-compose.yml` | Pulls pre-built images from Docker Hub — the default way to run Roomer. |
| `docker-compose.build.yaml` | Builds both images locally from source. Useful for CI, patches, or air-gapped installs. |

## Recommended: pre-built images

### 1. Create a `.env` alongside `docker-compose.yml`

```env
# ── Required ─────────────────────────────────────────────────────────────────
ROOMER_SESSION_SECRET=<generate with: openssl rand -hex 32>
ROOMER_ENCRYPTION_KEY=<generate with: openssl rand -hex 32>

# ── Common overrides ────────────────────────────────────────────────────────
APP_ORIGIN=https://roomer.example.com  # full public URL (scheme + host, no path)
ROOMER_COOKIE_SECURE=true              # set to false only for plain HTTP testing
WEB_PORT=80                            # host port for the web container
ROOMER_EMAIL_FROM=noreply@example.com

# ── Optional ────────────────────────────────────────────────────────────────
POSTGRES_USER=roomer
POSTGRES_PASSWORD=<change me>
POSTGRES_DB=roomer
ROOMER_SEED_DEMO_DATA=false            # flip to true for initial demo content
```

### 2. Bring the stack up

```bash
docker compose up -d
```

This starts four containers:

| Service | Purpose | Port |
|---|---|---|
| `postgres` | Postgres 18 database | `5435:5432` host-mapped (local admin only) |
| `mailpit` | Dev SMTP catcher | `1025`/`8025` host-mapped |
| `api` | Fastify API | internal `3001` only |
| `web` | nginx serving the SPA and proxying `/api/` | `${WEB_PORT}:80` |

> **Heads up on Mailpit** — the bundled compose file uses Mailpit so email
> notifications "just work" out of the box in a captured inbox at
> `http://<host>:8025`. For real delivery, edit the `api` service's
> `SMTP_*` env vars (or remove Mailpit entirely — see below).

### 3. First-run admin login

The API container automatically:

1. Runs `prisma migrate deploy` so the schema is always up to date.
2. Runs the idempotent seed (`seed.js`) which creates the default organisation
   and the super-admin account using `ROOMER_SEED_ADMIN_EMAIL` (default:
   `admin@roomer.local`) and `ROOMER_SEED_ADMIN_PASSWORD`.

If `ROOMER_SEED_ADMIN_PASSWORD` is **not** set in your `.env`, a random password is
generated and printed once to the API container logs:

```bash
docker compose logs api | grep "seed"
```

Set `ROOMER_SEED_ADMIN_PASSWORD` in your `.env` before first start to use a known
password instead. Either way, **change it immediately** after first login via
the profile menu.

If you want starter demo content (building, floor, desks, a test user), set
`ROOMER_SEED_DEMO_DATA=true` in your `.env` before first start. Demo data is
only ever added to an empty workspace: once any real building exists the flag
is ignored, so it can't mix demo desks and a test login into live data. To add
it to a deployment that has no buildings yet, run
`docker compose exec -e ROOMER_SEED_DEMO_DATA=true api node seed.js`.

## Build from source

```bash
docker compose -f docker-compose.build.yaml up --build -d
```

Both Dockerfiles are multi-stage and built from the monorepo root so they can
pull in `packages/shared`. No extra args are required; the resulting images are
identical in behaviour to the published ones.

## Persistent storage

Two named volumes are created by the compose files:

| Volume | Mounted at | What it holds |
|---|---|---|
| `postgres_data` | `/var/lib/postgresql` (postgres container) | All application data |
| `uploads_data` | `/app/uploads` (api container) | Floor plan originals/rendered images/thumbnails, lease documents, branding assets |

For production you almost certainly want both on durable storage. Ways to do it:

- **External volume** — create the volume ahead of time (`docker volume create roomer_db`) and reference it in `docker-compose.override.yaml`.
- **Bind mount** — replace the named volume with `./data/db:/var/lib/postgresql`. Ensure the directory is owned by uid `999` (the postgres user inside the image).
- **Network storage** — for multi-host deployments point `uploads_data` at NFS/EFS so the API can scale horizontally.
- **S3-compatible bucket** — set `ROOMER_STORAGE_BACKEND=s3` to keep uploads in a bucket instead of `uploads_data` (Roomer 1.4.0+). See [[Configuration Reference]] for settings and how to move existing files over.

## Scaling the API horizontally

The API is stateless for user auth: session tokens are **JWT HS256** cookies
signed with `ROOMER_SESSION_SECRET`. Any container that has the same secret
will accept any valid token, so there is no session-affinity requirement.

Requirements for adding a second API replica:

1. **Same `ROOMER_SESSION_SECRET`** on every replica.
2. **Same `ROOMER_ENCRYPTION_KEY`** on every replica (used to decrypt auth provider secrets from the DB).
3. **Shared `ROOMER_DATABASE_URL`** — all replicas point at the same Postgres.
4. **Shared uploads** — every replica must read and write the same floor
   plans, lease documents and branding images. Either set
   `ROOMER_STORAGE_BACKEND=s3` (see [[Configuration Reference]]), or replace
   the local `uploads_data` volume behind `ROOMER_FILE_STORAGE_PATH` with
   network storage (NFS, EFS, etc.).

Revoked JWTs (from logout) are stored in the `RevokedToken` table, which is
shared via Postgres, so logout propagates across replicas.

### Behind a hardware load balancer (NetScaler / BIG-IP / HAProxy / ALB)

Roomer does not need sticky sessions. A round-robin VIP in front of the API
service works. Recommended config:

- Health check: `GET /health` on the API (returns `{status:"ok"}`).
- Forward `X-Forwarded-For` / `X-Forwarded-Proto`. Set `TRUST_PROXY=true` on
  the API so rate limiting reads the real client IP rather than the LB.
- Terminate TLS at the LB and forward to HTTP (or re-encrypt).
- Set `ROOMER_COOKIE_SECURE=true` on the API and make sure the LB sends
  `X-Forwarded-Proto: https`.

## Removing Mailpit in production

Mailpit is useful for first runs but is not a real MTA. To swap it for your
real relay, drop it from compose and set `SMTP_*` on the API to your outbound
server (e.g. a corporate relay, SendGrid, Amazon SES, Postmark):

```yaml
api:
  environment:
    ROOMER_SMTP_HOST: smtp.example.com
    ROOMER_SMTP_PORT: "587"
    ROOMER_SMTP_SECURE: "false"       # true only for implicit-TLS (port 465)
    ROOMER_SMTP_USER: <username>
    ROOMER_SMTP_PASS: <password>
    ROOMER_EMAIL_FROM: noreply@example.com
```

See [[Email Notifications]] for what Roomer actually sends.

## External Postgres

If you have a managed Postgres (RDS, Cloud SQL, Azure DB, Crunchy, etc.), drop
the `postgres` service from the compose file and set `DATABASE_URL` on the API
to the full connection string (include `?sslmode=require` if your provider
needs it).

Roomer runs `prisma migrate deploy` on every startup — the user in your
connection string needs schema-modify rights (or pre-migrate the DB with a
privileged account once, then downgrade the runtime user).

## Upgrading

1. `docker compose pull` (for the Docker Hub images).
2. `docker compose up -d` — existing containers are recreated; migrations run
   automatically.

Migrations are additive and always idempotent. If you need to roll back,
restore your Postgres volume from backup before starting the older image —
downward migrations are **not** automated.

### Upgrading from 0.2.x to 0.3.0 — pg-boss schema reset required

0.3.0 upgrades the internal job queue from **pg-boss v10 to v12**. The two
versions use incompatible Postgres schemas (v10 schema version 24 vs v12
schema version 30), and pg-boss v12 cannot auto-migrate the old layout. The
`pgboss` schema must be reset before the new API container starts.

**What data is at risk**

| Data | At risk? | Notes |
|---|---|---|
| Bookings, queue entries, users, floors — all Prisma data | **No** | Lives in your main application tables, untouched. |
| In-progress `send-notification` jobs | **Yes** | Jobs queued but not yet processed (emails not yet sent, in-app notifications not yet created). Window is typically seconds to a few minutes. |
| Cron schedules (`expire-claim-deadlines`, `expire-queue-entries`, `prune-revoked-tokens`) | **No** | Re-registered automatically on every API startup. |

**Migration steps**

```bash
# 1. Take a database backup first (always).
docker compose exec postgres pg_dump -U roomer roomer > roomer_backup_pre_0.3.0.sql

# 2. Stop the API to prevent new jobs being enqueued.
docker compose stop api

# 3. Wait a minute for any in-flight send-notification workers to finish,
#    then drop the old pgboss schema.
docker compose exec postgres psql -U roomer -d roomer \
  -c "DROP SCHEMA IF EXISTS pgboss CASCADE;"

# 4. Pull the 0.3.0 images and restart everything.
docker compose pull
docker compose up -d
```

The API will create the fresh pg-boss v12 schema on first start, register all
workers, and resume normal operation. No further manual steps are needed.

**If zero notification loss is required**

Before step 2, export any pending `send-notification` jobs so you can
re-enqueue them after the upgrade:

```bash
docker compose exec postgres psql -U roomer -d roomer -t -A -F',' \
  -c "SELECT data FROM pgboss.job WHERE name = 'send-notification' AND state = 'created';" \
  > pending_notifications.json
```

After bringing up 0.3.0, call `POST /api/v1/internal/requeue` for each
exported payload — or simply accept the small notification gap, since all
underlying booking and queue records are intact.

## Production checklist

- [ ] `ROOMER_SESSION_SECRET` is a fresh 32+ character random value (`openssl rand -hex 32`).
- [ ] `ROOMER_ENCRYPTION_KEY` is a fresh 64-char hex value (`openssl rand -hex 32`). **Store it safely — losing it makes encrypted auth provider configs unreadable.**
- [ ] `APP_ORIGIN` is set to your **full public URL** (scheme included).
- [ ] `ROOMER_COOKIE_SECURE=true` and you're serving Roomer over HTTPS.
- [ ] `TRUST_PROXY=true` on the API (set by the compose file already).
- [ ] Admin password changed at first login (set `ROOMER_SEED_ADMIN_PASSWORD` in `.env`, or check the API logs for the generated value).
- [ ] `uploads_data` and `postgres_data` volumes are on durable storage with
      backups — see [[Backup and Recovery]].
- [ ] SMTP configured to your real relay, not Mailpit.
- [ ] (Optional) LDAP/OIDC/SAML configured — see [[Enterprise Auth]].
