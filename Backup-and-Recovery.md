# Backup and Recovery

Roomer's persistent state lives in two places, both of which need backing up:

- **PostgreSQL** — every booking, user, asset, floor plan record, webhook config, etc.
- **The uploads volume** (`uploads_data` in Compose, `/app/uploads` in the
  container) — floor plan images/PDFs/DXF files and lease documents. With
  `ROOMER_STORAGE_BACKEND=s3` these live in the bucket instead — see Option 2
  below.

Losing the database loses all structured data. Losing the uploads volume
leaves every floor plan and lease document referenced-but-missing — the
database still has the file paths, just nothing behind them. Back up both,
on the same schedule, so a restore always pairs a DB snapshot with the
uploads that existed at the same point in time.

This page covers the Docker Compose deployment (see [[Production
Deployment]]) as the primary case, with a section for [[Kubernetes
Deployment]] below.

## PostgreSQL backups

### Logical backups (pg_dump) — do this at minimum

```bash
docker compose exec -T postgres pg_dump \
  -U "${POSTGRES_USER:-roomer}" \
  -d "${POSTGRES_DB:-roomer}" \
  --format=custom \
  > roomer-$(date +%Y%m%d-%H%M%S).dump
```

`--format=custom` supports `pg_restore`'s selective/parallel restore and is
already compressed. (The [[Production Deployment]] 0.3.0 upgrade notes use a
plain-SQL `pg_dump -U roomer roomer > file.sql` for a quick pre-upgrade
snapshot — either format works for a one-off; `--format=custom` is the
better default for a *scheduled* backup you may need to restore later.)

**Schedule it** with cron or a systemd timer on the Docker host:

```cron
# /etc/cron.d/roomer-backup — daily at 02:00
0 2 * * * root cd /path/to/roomer && docker compose exec -T postgres pg_dump -U roomer -d roomer --format=custom > /backups/roomer-$(date +\%Y\%m\%d).dump 2>> /var/log/roomer-backup.log
```

Ship the resulting file off the Docker host — a local-disk-only backup
doesn't survive a host failure.

### Point-in-time recovery (WAL archiving) — optional, for tighter RPO

A daily `pg_dump` risks losing up to a day of data if the DB fails right
before the next scheduled dump. If that's not acceptable, enable WAL
archiving so you can replay to any point in time instead of just the last
dump. This needs config changes the default compose file doesn't make —
somewhere to put WAL segments:

```yaml
# docker-compose.yml — postgres service
services:
  postgres:
    volumes:
      - postgres_data:/var/lib/postgresql
      - wal_archive:/wal-archive       # add
    command: >
      postgres
      -c wal_level=replica
      -c archive_mode=on
      -c archive_command='test ! -f /wal-archive/%f && cp %p /wal-archive/%f'

volumes:
  postgres_data:
  uploads_data:
  wal_archive:                          # add
```

With this in place, a full PITR setup is a periodic **base backup**
(`pg_basebackup` — a physical copy of the data directory, not `pg_dump`)
plus the continuously-archived WAL segments; restoring starts Postgres from
the base backup with a `recovery_target_time` and replays WAL up to that
point. This is meaningfully more operational complexity than `pg_dump` —
only take it on if your RPO actually requires it. For most self-hosted
Roomer instances, a daily `pg_dump` plus the uploads backup below is enough.

## Uploads volume backup

### Option 1: rsync/rclone to secondary storage

```bash
# Find the actual volume name first — it's prefixed with your compose
# project name, which defaults to the directory docker-compose.yml lives in
# ("roomer" if you cloned the repo as-is, but check rather than assume):
docker volume ls --filter name=uploads_data

MOUNTPOINT=$(docker volume inspect roomer_uploads_data --format '{{ .Mountpoint }}')
rsync -a "$MOUNTPOINT/" /backups/roomer-uploads/

# Or off-host via rclone, to any of its 70+ supported backends
rclone sync "$MOUNTPOINT/" remote:roomer-backups/uploads/
```

### Option 2: migrate to S3-compatible object storage

If durability matters more than the simplicity of a local volume, set
`ROOMER_STORAGE_BACKEND=s3` (Roomer 1.4.0+) and let the bucket's own
durability and replication do the work. [[Configuration Reference]] covers
the settings and the `copy-uploads-to-s3` command for moving existing files.

A bucket isn't a backup on its own: turn on **object versioning** (or the
service's equivalent) so a deleted or overwritten file can be recovered, and
replicate it elsewhere if you need off-site copies. Object keys are the
relative paths stored in the database, so a database restore still pairs
with the bucket as long as the objects from that point in time still exist.

## Kubernetes deployments

With `postgresql.enabled=true` (the default) the chart runs PostgreSQL 18 from
the official `postgres` image as a `<release>-postgres` StatefulSet with its
own PVC, plus a separate PVC for uploads — see [[Kubernetes Deployment]]. The
chart doesn't schedule backups itself.

```bash
# Postgres dump — replace <release> with your Helm release name ("roomer" by
# default). Local socket connections inside the pod need no password.
kubectl exec -n roomer <release>-postgres-0 -c postgresql -- \
  pg_dump -U roomer -d roomer --format=custom \
  > roomer-$(date +%Y%m%d-%H%M%S).dump

# Uploads — copy out of the PVC via the running API pod
kubectl cp -n roomer <api-pod-name>:/app/uploads ./roomer-uploads-backup/
```

> **Chart 0.1.x (Bitnami sub-chart, Roomer 1.2.x and earlier):** the pod was
> `<release>-postgresql-0` and needed the app user's password from the mounted
> secret — dump as the app user, not `postgres`, whose stored password often
> drifts from the real one:
> `kubectl exec -n roomer <release>-postgresql-0 -- bash -c 'PGPASSWORD="$(cat /opt/bitnami/postgresql/secrets/password)" pg_dump -U roomer -d roomer --format=custom' > roomer.dump`

**If you already run [Velero](https://velero.io/)** in the cluster, hook
Roomer's backups into your existing Velero schedule instead of a separate
cron job. A raw PVC snapshot of a live Postgres data directory isn't safely
restorable on its own, so run `pg_dump` as a
[pre-backup hook](https://velero.io/docs/main/backup-hooks/) first and back up
the dump rather than the live data directory. The chart doesn't expose pod
annotations for the database, so define the hook in the `Backup`/`Schedule`
spec itself:

```yaml
spec:
  hooks:
    resources:
      - name: roomer-pg-dump
        includedNamespaces: [roomer]
        labelSelector:
          matchLabels:
            app.kubernetes.io/component: postgresql
        pre:
          - exec:
              container: postgresql
              command: ["sh", "-c", "pg_dump -U roomer -d roomer --format=custom -f /var/lib/postgresql/backup.dump"]
              timeout: 10m
```

The dump lands on the database PVC next to the data directory, so include
that volume in the backup; it's what you restore from, not the live files.

## Restore runbook

1. **Stop the API** so nothing writes to the DB mid-restore:
   ```bash
   docker compose stop api        # Compose
   kubectl scale deploy roomer-api -n roomer --replicas=0   # Kubernetes
   ```
2. **Restore the database** into a fresh/empty DB:
   ```bash
   docker compose exec -T postgres pg_restore \
     -U "${POSTGRES_USER:-roomer}" -d "${POSTGRES_DB:-roomer}" \
     --clean --if-exists < roomer-20260101-020000.dump
   ```
   On Kubernetes, stream the dump into the database pod:
   ```bash
   kubectl exec -i -n roomer <release>-postgres-0 -c postgresql -- \
     pg_restore -U roomer -d roomer --clean --if-exists < roomer-20260101-020000.dump
   ```
   `--clean --if-exists` drops existing objects first so the restore doesn't
   collide with whatever's currently in the target DB.
3. **Restore the uploads volume** — copy the backed-up files back into the
   volume's mountpoint (or `docker cp`/`kubectl cp` into the running
   container if the volume itself wasn't recreated).
4. **Start the API back up** and watch the logs — it runs `prisma migrate
   deploy` on boot, which no-ops if the restored DB is already current, or
   applies any migrations newer than the backup if you're restoring an
   older dump onto a newer image.
5. **Verify data integrity** — log in, spot-check a few floor plans actually
   render (confirms the uploads restore matches the DB restore), check the
   most recent bookings/audit log entries match what you'd expect from the
   backup's timestamp.
6. **Re-seed only if restoring into a genuinely empty environment** (no
   backup at all) — the idempotent seed (`seed.js`) that creates the admin
   account runs on every boot and doesn't touch pre-existing rows, so it's
   safe to leave running against a freshly-restored DB regardless.

## Recommended frequency and retention

Scale this to how much data loss your organisation can tolerate and how
large the deployment is. A reasonable starting point:

| | Frequency | Retention |
|---|---|---|
| `pg_dump` | Daily | 30 days local, 90 days offsite |
| Uploads sync | Daily (paired with the DB dump) | Same as DB — mismatched ages between the two make restores confusing |
| Base backup + WAL (if using PITR) | Weekly base backup, continuous WAL | 7–14 days of WAL |

**Test a restore periodically** — a backup you've never restored from is a
hope, not a plan. Quarterly is a reasonable cadence for most deployments; do
it in a scratch environment, not production.
