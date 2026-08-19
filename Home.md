# Roomer Wiki

Welcome to the **Roomer** documentation. Roomer is a self-hosted desk, asset and
floor-plan booking platform. This wiki covers everything from installation to
day-to-day operation.

---

## For operators (install & run)

| Page | What's inside |
|---|---|
| [[Getting Started]] | A quick tour once the app is running: the first admin login, seeded data, the layout of the UI. |
| [[Development Setup]] | Clone, install, run Postgres + Mailpit in Docker, migrate, seed, and run the dev servers. |
| [[Production Deployment]] | Running Roomer via Docker Compose with pre-built images, persistent storage, and environment hardening. |
| [[TLS Configuration]] | Putting Roomer behind nginx, Caddy, Traefik, or a hardware load balancer with HTTPS. |
| [[Configuration Reference]] | Every environment variable the API and web containers accept, grouped by role. |
| [[Backup and Recovery]] | pg_dump/WAL backup strategy, uploads-volume backup, Kubernetes/Velero notes, and a restore runbook. |

## For administrators (using the app)

| Page | What's inside |
|---|---|
| [[Buildings and Floors]] | Creating your first building, adding floors, uploading floor plans (PNG, JPG, PDF, DXF), bulk-assigning users to assets. |
| [[Zones and Assets]] | Placing desks/assets on the canvas, zones, zone groups, asset categories, bulk assignment CSV. |
| [[Users Groups and Permissions]] | Role hierarchy, creating groups, building/floor access, floor managers, assigning users to desks. |
| [[Booking and Queue]] | How bookings, the waitlist queue, zone-group conflicts, permanent assignments and availability windows work. |
| [[Bulk CSV Import]] | CSV format and examples for importing buildings, floors, zones, assets, and bulk user assignments. |
| [[Enterprise Auth]] | Enabling and configuring LDAP, OIDC, SAML, SCIM provisioning, multi-provider login display. |
| [[Email Notifications]] | SMTP configuration and which events send which emails. |
| [[Webhooks]] | Outbound webhook endpoints, 18 event types, HMAC-SHA256 payload signing, delivery log and retry. |
| [[Reports and Leases]] | Booking reports (admin) and per-building lease management with document uploads. |

---

## About Roomer

Roomer is built as a pnpm/Turborepo monorepo:

- **apps/api** — Fastify + TypeScript REST API, PostgreSQL + Prisma, `pg-boss` job queue
- **apps/web** — React 19 + Vite + Tailwind + shadcn/ui SPA, Konva for canvas
- **packages/shared** — Zod schemas and shared types used by both sides

It is single-tenant: one organisation record, one set of super-admins, but as
many buildings/floors/assets/users as you like.

The source is licensed under the **GNU AGPL v3** — see [`LICENSE`](https://github.com/c0dewhacker/Roomer/blob/main/LICENSE).
You can use, modify, and self-host Roomer freely, including running it as a
hosted service — the AGPL's condition is that if you do, you must make your
version's source available to that service's users.

## Contributing & issues

- Source: https://github.com/c0dewhacker/Roomer
- Issues and feature requests: https://github.com/c0dewhacker/Roomer/issues
