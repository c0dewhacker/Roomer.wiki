# Development Setup

This page walks through running Roomer locally from source, with PostgreSQL and
a local SMTP catcher ([Mailpit](https://mailpit.axllent.org)) running in Docker.

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| [Node.js](https://nodejs.org) | ≥ 20 | Required for Vite 5 / Fastify 4 |
| [pnpm](https://pnpm.io) | ≥ 9 | `npm install -g pnpm` |
| [Docker](https://docs.docker.com/get-docker/) | any recent | For Postgres + Mailpit |
| Docker Compose | v2 (`docker compose`) | Ships with Docker Desktop and modern Docker Engine |

## 1. Clone and install

```bash
git clone https://github.com/c0dewhacker/Roomer.git roomer
cd roomer
pnpm install
```

This installs dependencies for all workspaces (`apps/api`, `apps/web`, and
`packages/shared`) via pnpm's workspace linker.

## 2. Start infrastructure containers

The root `docker-compose.yml` includes the full stack, but for development you
normally only need Postgres and Mailpit — you'll run the API and web app from
source so you get hot reloads.

```bash
docker compose up -d postgres mailpit
```

This gives you:

| Service | URL | Credentials / notes |
|---|---|---|
| PostgreSQL | `localhost:5435` | user: `roomer`, password: `roomer`, db: `roomer` |
| Mailpit SMTP | `localhost:1025` | No auth — dev relay only |
| Mailpit Web UI | http://localhost:8025 | View captured outbound emails here |

> The Postgres host port is **5435** (not 5432) so it doesn't clash with a
> system Postgres install.

## 3. Configure the API

Create `apps/api/.env`:

```env
# Required
DATABASE_URL=postgresql://roomer:roomer@localhost:5435/roomer
SESSION_SECRET=change-me-to-32-chars-or-more-please
# AES-256-GCM key for encrypting auth provider secrets (OIDC/LDAP/SAML) at rest
ROOMER_ENCRYPTION_KEY=<generate with: openssl rand -hex 32>

# Defaults — override as needed
NODE_ENV=development
PORT=3001
HOST=0.0.0.0
CORS_ORIGIN=http://localhost:5173

# Email — matches the Mailpit service above
SMTP_HOST=localhost
SMTP_PORT=1025
SMTP_SECURE=false
EMAIL_FROM=noreply@roomer.local
APP_URL=http://localhost:5173
```

`SESSION_SECRET` is used to sign JWT access tokens (HS256). It **must** be at
least 32 characters — the API refuses to boot with a shorter value. `ROOMER_ENCRYPTION_KEY`
must be exactly 64 lowercase hex characters. For both, generate proper values with:

```bash
openssl rand -hex 32
```

> All variables also accept a `ROOMER_` prefix (e.g. `ROOMER_DATABASE_URL`), and
> `ROOMER_<NAME>` takes precedence when both are set. For local dev the unprefixed
> names are fine — Docker Compose and Kubernetes always inject the `ROOMER_` form.

The full env schema is in `apps/api/src/env.ts` and is validated on startup
with Zod.

## 4. Migrate and seed

```bash
pnpm --filter api db:migrate   # apply all pending Prisma migrations
pnpm --filter api db:seed      # seed the core organisation + admin user
```

The core seed always creates a super-admin account and a blank organisation.
The admin credentials come from your environment:

| Variable | Default | Notes |
|---|---|---|
| `SEED_ADMIN_EMAIL` | `admin@roomer.local` | Admin email. |
| `SEED_ADMIN_PASSWORD` | *(random — printed to stdout)* | Set this in `apps/api/.env` before seeding so you know the password. |

| Resource | Value |
|---|---|
| Admin email | value of `SEED_ADMIN_EMAIL` |
| Admin password | value of `SEED_ADMIN_PASSWORD` (printed to stdout if unset) |
| Organisation | "My Organisation" (slug `default`) |

For demo content (building "Acme HQ", a floor, six desks across two zones,
and a test user at `user@roomer.local`), set `SEED_DEMO_DATA=true` in your
`apps/api/.env`, then re-run:

```bash
pnpm --filter api db:seed
```

The `SEED_USER_PASSWORD` variable controls the demo test user's password
(same random-fallback behaviour as `SEED_ADMIN_PASSWORD`).

Both seeds are idempotent (upsert on stable slug/email), so running them again
on an existing database is safe.

### Prisma Studio

To browse/edit the database directly:

```bash
pnpm --filter api db:studio
```

## 5. Run the app

From the repo root, Turborepo starts both processes in parallel:

```bash
pnpm dev
```

Or run them separately in two terminals:

```bash
pnpm --filter api dev    # Fastify on http://localhost:3001
pnpm --filter web dev    # Vite on   http://localhost:5173
```

Open **http://localhost:5173** and sign in with the admin credentials you
set in `SEED_ADMIN_EMAIL` / `SEED_ADMIN_PASSWORD` (or check the seed output
if you left them unset).

The Vite dev server proxies `/api` to `http://localhost:3001` (see
`apps/web/vite.config.ts`), so cookies and CORS work out of the box.

### Swagger UI

In development mode the API exposes interactive API docs at
**http://localhost:3001/docs**. Endpoints are prefixed `/api/v1/...`.

## Useful scripts

Run from the monorepo root:

| Command | Description |
|---|---|
| `pnpm dev` | Start all apps in development mode |
| `pnpm build` | Production build for all apps |
| `pnpm lint` | Lint all packages |
| `pnpm --filter api db:migrate` | Apply pending Prisma migrations |
| `pnpm --filter api db:seed` | Re-run the seed |
| `pnpm --filter api db:studio` | Open Prisma Studio |
| `pnpm --filter api test` | Run API tests |
| `pnpm --filter web test` | Run web tests |

## Repository layout

```
roomer/
├── apps/
│   ├── api/              # Fastify REST API
│   │   ├── prisma/       # schema.prisma, migrations/, seed.ts
│   │   └── src/
│   │       ├── routes/   # route handlers grouped by domain
│   │       ├── middleware/
│   │       └── lib/      # prisma, mailer, jwt, oidc, saml, ldap, storage, queue
│   └── web/              # React SPA
│       └── src/
│           ├── components/
│           ├── pages/
│           ├── hooks/
│           └── stores/
├── packages/
│   └── shared/           # Zod schemas + shared TypeScript types
├── docker-compose.yml        # Run pre-built images
├── docker-compose.build.yaml # Build images from source
└── turbo.json
```

## Troubleshooting

- **`SESSION_SECRET must be at least 32 characters`** — generate one with
  `openssl rand -hex 32`.
- **Port 5435 already in use** — a previous Postgres container is still up.
  `docker compose down` and retry.
- **PDF worker MIME errors in dev** — dev mode is served by Vite directly, so
  this is a production-only concern (the nginx image patches mime.types to add
  `.mjs` — see `apps/web/Dockerfile`).
- **File upload dialog hangs on Linux** — fixed; if you see it recur, ensure
  you're on the latest `main`.
