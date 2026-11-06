# Kubernetes Deployment

Roomer ships a Helm chart at `charts/roomer/` that deploys the API and web
(nginx) as separate Deployments, wires up an Ingress, and optionally manages
TLS via cert-manager. It also bundles PostgreSQL 18 (the official `postgres`
image) by default, for a zero-config install; for production, point it at an
external managed database instead.

## Prerequisites

| Tool | Minimum version | Notes |
|---|---|---|
| Kubernetes | 1.24 | `networking.k8s.io/v1` Ingress |
| Helm | 3.14 | `--reset-then-reuse-values` (used for upgrades) needs 3.14+ |
| An Ingress controller | any | nginx, Traefik, etc. |
| cert-manager | 1.11 *(optional)* | Required only for automated TLS via ACME |

## 1. Getting the chart

The chart has no sub-chart dependencies (since chart 0.2.0), so there is
nothing to download — install straight from a checkout of the repo:

```bash
git clone https://github.com/c0dewhacker/Roomer.git && cd Roomer
```

## 2. Minimal install (external database)

```bash
helm install roomer ./charts/roomer \
  --namespace roomer --create-namespace \
  --set ingress.host=roomer.example.com \
  --set secrets.sessionSecret=$(openssl rand -hex 32) \
  --set secrets.encryptionKey=$(openssl rand -hex 32) \
  --set postgresql.enabled=false \
  --set secrets.databaseUrl="postgresql://user:pass@db-host:5432/roomer"
```

`postgresql.enabled=false` matters: the bundled database is on by default, and
while it is on the chart ignores `secrets.databaseUrl` and connects to the
bundled server instead.

This creates:

- `roomer-api` Deployment (1 replica, port 3001)
- `roomer-web` Deployment (1 replica, nginx port 80)
- `roomer-api` and `roomer-web` Services
- `roomer` Ingress routing all traffic to the web service
- A `roomer-api-uploads` PersistentVolumeClaim (10 Gi)
- A `roomer` Secret containing the database URL and session secret

## 3. TLS with cert-manager (Let's Encrypt)

### 3a. cert-manager ClusterIssuer (recommended)

Apply a ClusterIssuer once per cluster (edit the email address):

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: ops@example.com
    privateKeySecretRef:
      name: letsencrypt-prod
    solvers:
      - http01:
          ingress:
            class: nginx
```

Then install Roomer with TLS enabled:

```bash
helm install roomer ./charts/roomer \
  --namespace roomer --create-namespace \
  --set ingress.host=roomer.example.com \
  --set ingress.tls.enabled=true \
  --set ingress.tls.certManager.enabled=true \
  --set ingress.tls.certManager.issuerName=letsencrypt-prod \
  --set secrets.sessionSecret=$(openssl rand -hex 32) \
  --set secrets.encryptionKey=$(openssl rand -hex 32) \
  --set postgresql.enabled=false \
  --set secrets.databaseUrl="postgresql://user:pass@db-host:5432/roomer"
```

The chart adds `cert-manager.io/cluster-issuer: letsencrypt-prod` to the
Ingress. cert-manager issues the certificate and stores it in the Secret named
by `ingress.tls.secretName` (default: `roomer-tls`).

### 3b. Namespace-scoped Issuer

Set `ingress.tls.certManager.issuerType: Issuer` to use a namespace-scoped
Issuer instead. The chart will add `cert-manager.io/issuer` rather than
`cert-manager.io/cluster-issuer`.

### 3c. Bring-your-own TLS secret

If you manage the TLS certificate outside cert-manager:

```bash
kubectl create secret tls roomer-tls \
  --cert=tls.crt --key=tls.key -n roomer

helm install roomer ./charts/roomer \
  --set ingress.tls.enabled=true \
  --set ingress.tls.certManager.enabled=false \
  --set ingress.tls.secretName=roomer-tls \
  ...
```

## 4. Using the bundled PostgreSQL

With `postgresql.enabled=true` (the default) the chart runs a single
PostgreSQL 18 server from the official `postgres` image, as a
`<release>-postgres` StatefulSet behind a `<release>-postgresql` Service, with
its data on a `data-<release>-postgres-0` PVC. It's fine for evaluations and
small installs, but it has no HA and the chart doesn't schedule backups — if
you run it in production, set up the `pg_dump` backups described in
[[Backup and Recovery]].

```bash
helm install roomer ./charts/roomer \
  --namespace roomer --create-namespace \
  --set ingress.host=roomer.example.com \
  --set ingress.tls.enabled=true \
  --set ingress.tls.certManager.enabled=true \
  --set ingress.tls.certManager.issuerName=letsencrypt-prod \
  --set secrets.sessionSecret=$(openssl rand -hex 32) \
  --set secrets.encryptionKey=$(openssl rand -hex 32) \
  --set postgresql.auth.password=$(openssl rand -hex 16)
```

The chart builds `DATABASE_URL` from `postgresql.auth.*` — no connection
string needed. `postgresql.auth.password` is only applied when the database is
first created; changing it later does not change the password inside
PostgreSQL.

The image tag defaults to the major version, `"18"`, so a pod restart picks up
18.x patch releases but never jumps to 19. Pin a minor
(`postgresql.server.image.tag: "18.6"`) for fully repeatable rollouts.

## 5. Values reference

All values with their defaults:

| Value | Default | Description |
|---|---|---|
| `api.image.repository` | `c0dewhacker/roomer-api` | API image |
| `api.image.tag` | `latest` | Image tag; set to `""` to use the chart's appVersion, or pin a release such as `1.4.1` |
| `api.replicaCount` | `1` | API replicas (see [Scaling](#8-scaling-beyond-one-api-replica) for >1) |
| `api.resources.requests.cpu` | `100m` | |
| `api.resources.requests.memory` | `256Mi` | |
| `api.resources.limits.cpu` | `500m` | |
| `api.resources.limits.memory` | `512Mi` | |
| `api.autoscaling.enabled` | `false` | Enable HPA for API |
| `api.autoscaling.minReplicas` | `1` | |
| `api.autoscaling.maxReplicas` | `5` | |
| `api.autoscaling.targetCPUUtilizationPercentage` | `80` | |
| `api.extraEnv` | `[]` | Extra environment variables injected into API pods |
| `web.image.repository` | `c0dewhacker/roomer-web` | nginx web image |
| `web.image.tag` | `latest` | As `api.image.tag` |
| `web.replicaCount` | `1` | |
| `web.autoscaling.enabled` | `false` | Enable HPA for web |
| `ingress.enabled` | `true` | Create the Ingress |
| `ingress.className` | `""` | `ingressClassName` (leave blank for cluster default) |
| `ingress.annotations` | `{}` | Extra annotations merged onto the Ingress |
| `ingress.host` | `roomer.example.com` | **Set this to your domain** |
| `ingress.tls.enabled` | `false` | Add TLS stanza to the Ingress |
| `ingress.tls.secretName` | `roomer-tls` | Kubernetes Secret holding the TLS cert |
| `ingress.tls.certManager.enabled` | `false` | Add cert-manager annotation |
| `ingress.tls.certManager.issuerType` | `ClusterIssuer` | `ClusterIssuer` or `Issuer` |
| `ingress.tls.certManager.issuerName` | `letsencrypt-prod` | Name of your ClusterIssuer/Issuer |
| `config.nodeEnv` | `production` | `NODE_ENV` in the API |
| `config.corsOrigin` | `https://roomer.example.com` | **Must match your public URL** |
| `config.appUrl` | `https://roomer.example.com` | Public URL for email links |
| `config.apiPublicUrl` | `https://roomer.example.com/api` | Shown in SCIM settings panel |
| `config.cookieSecure` | `"true"` | Set to `"false"` only for plain HTTP |
| `config.trustProxy` | `"true"` | Trust `X-Forwarded-For` (required behind ingress) |
| `config.swaggerEnabled` | `"false"` | Expose Swagger UI at `/docs` |
| `config.metricsEnabled` | `"false"` | Expose a Prometheus `/metrics` endpoint. Unauthenticated — protect at the network/ingress level. |
| `config.seedAdminEmail` | `admin@roomer.local` | Admin account created on first start |
| `config.seedDemoData` | `"false"` | Seed a demo building, desks and a `user@roomer.local` login. Only applied to an empty workspace — ignored once real buildings exist |
| `secrets.create` | `true` | Let Helm create the Secret from values below |
| `secrets.existingSecret` | `""` | Name of a pre-existing Secret (skips creation) |
| `secrets.databaseUrl` | `""` | PostgreSQL connection string (**required** when `postgresql.enabled=false`) |
| `secrets.sessionSecret` | `""` | Cookie signing secret, min 32 chars (**required**) |
| `secrets.encryptionKey` | `""` | 64-char hex AES-256 key for encrypting auth provider secrets at rest (**required**). Generate with `openssl rand -hex 32`. |
| `secrets.smtpUser` | `""` | SMTP username |
| `secrets.smtpPass` | `""` | SMTP password |
| `secrets.seedAdminPassword` | `""` | Admin password (random + logged if empty) |
| `secrets.s3AccessKeyId` / `secrets.s3SecretAccessKey` | `""` | S3 credentials for `storage.backend=s3`, stored in the chart's Secret. Set both or neither; leave empty to use `storage.s3.existingSecret` or the pod's own identity |
| `storage.backend` | `local` | Where uploads live: `local` (the uploads PVC below) or `s3` (an S3-compatible bucket). Chart 0.3.0+ |
| `storage.s3.bucket` | `""` | Bucket name (**required** when `storage.backend=s3`) |
| `storage.s3.region` | `us-east-1` | |
| `storage.s3.endpoint` | `""` | Custom endpoint for S3-compatible services, e.g. `http://minio.minio:9000`. Empty for AWS S3 |
| `storage.s3.forcePathStyle` | `false` | `true` for most self-hosted services |
| `storage.s3.prefix` | `""` | Optional key prefix, so one bucket can hold several installs |
| `storage.s3.existingSecret` | `""` | A Secret you manage that holds the S3 keys (Rook/Ceph ObjectBucketClaim, MinIO tenant, External Secrets, Sealed Secrets, …) |
| `storage.s3.accessKeyIdKey` | `AWS_ACCESS_KEY_ID` | Key name inside `storage.s3.existingSecret` |
| `storage.s3.secretAccessKeyKey` | `AWS_SECRET_ACCESS_KEY` | Key name inside `storage.s3.existingSecret` |
| `persistence.enabled` | `true` | Create PVC for `/app/uploads`. With `storage.backend=s3`, keep it until existing files are copied to the bucket, then set `false` |
| `persistence.storageClass` | `""` | Storage class (blank = cluster default) |
| `persistence.size` | `10Gi` | |
| `persistence.accessMode` | `ReadWriteOnce` | Use `ReadWriteMany` when `api.replicaCount > 1` with `storage.backend=local` |
| `persistence.existingClaim` | `""` | Use a pre-existing PVC (skips creation) |
| `postgresql.enabled` | `true` | Run the bundled PostgreSQL 18 server. Set `false` to use `secrets.databaseUrl` or `config.db*` |
| `postgresql.auth.username` | `roomer` | |
| `postgresql.auth.password` | `roomer` | **Change this.** Only applied when the database is first created |
| `postgresql.auth.database` | `roomer` | |
| `postgresql.server.image.repository` | `postgres` | |
| `postgresql.server.image.tag` | `"18"` | Major-version tag; pin a minor for repeatable rollouts |
| `postgresql.server.resources` | `{}` | Resource requests/limits for the PostgreSQL container |
| `postgresql.primary.persistence.enabled` | `true` | Keep data on a PVC (`false` = emptyDir, data lost on restart) |
| `postgresql.primary.persistence.size` | `10Gi` | |
| `postgresql.primary.persistence.storageClass` | `""` | Blank = cluster default |
| `postgresql.migration.enabled` | `true` | Migrate a chart 0.1.x Bitnami database on upgrade (see below) |
| `postgresql.migration.timeoutSeconds` | `1800` | Time limit for the migration dump |
| `serviceAccount.create` | `true` | |
| `imagePullSecrets` | `[]` | Pull secrets for private registries |

## 6. Using a values file

For production it is cleaner to keep a `my-values.yaml` rather than passing
`--set` flags:

```yaml
ingress:
  host: roomer.example.com
  tls:
    enabled: true
    certManager:
      enabled: true
      issuerName: letsencrypt-prod

config:
  corsOrigin: "https://roomer.example.com"
  appUrl: "https://roomer.example.com"
  apiPublicUrl: "https://roomer.example.com/api"
  seedAdminEmail: "admin@example.com"

secrets:
  sessionSecret: "<openssl rand -hex 32>"
  encryptionKey: "<openssl rand -hex 32>"
  databaseUrl: "postgresql://roomer:secret@db.internal:5432/roomer"
```

```bash
helm install roomer ./charts/roomer \
  --namespace roomer --create-namespace \
  -f my-values.yaml
```

## 7. Using a pre-existing Secret

If you manage secrets with Vault, Sealed Secrets, or ESO, set
`secrets.create: false` and supply the secret name:

```yaml
secrets:
  create: false
  existingSecret: roomer-secrets
```

The Secret must contain these keys: `ROOMER_DATABASE_URL`, `ROOMER_SESSION_SECRET`, `ROOMER_ENCRYPTION_KEY`. Optional
keys: `ROOMER_SMTP_USER`, `ROOMER_SMTP_PASS`, `ROOMER_SEED_ADMIN_PASSWORD`, `ROOMER_SEED_USER_PASSWORD`,
`ROOMER_S3_ACCESS_KEY_ID`, `ROOMER_S3_SECRET_ACCESS_KEY`.

### S3 file storage

Set `storage.backend: s3` to keep uploads in an S3-compatible bucket (see
[[Configuration Reference]] for how it works, required permissions and how to
move an existing install over):

```yaml
storage:
  backend: s3
  s3:
    bucket: roomer-uploads
    endpoint: http://minio.minio:9000    # omit for AWS S3
    forcePathStyle: true
```

The chart takes S3 credentials in **one** of three ways:

- `secrets.s3AccessKeyId` / `secrets.s3SecretAccessKey`, stored in the
  chart's Secret.
- `storage.s3.existingSecret`: the name of a Secret you manage. Keys default
  to `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` (what ObjectBucketClaims
  and MinIO tenants write); change them with `storage.s3.accessKeyIdKey` /
  `storage.s3.secretAccessKeyKey`. Pods aren't restarted when that Secret
  changes — roll the API deployment after rotating keys.
- Neither, so the API uses the pod's own identity. For IRSA, add the
  `eks.amazonaws.com/role-arn` annotation under `serviceAccount.annotations`;
  EKS Pod Identity and EC2 instance roles need nothing in the chart.

The chart fails at render time on ambiguous credentials: only one of the two
keys set, keys in values *and* `storage.s3.existingSecret`, or keys in values
with `secrets.create=false` (put them in `secrets.existingSecret` instead).

## 8. Scaling beyond one API replica

The API is stateless for authentication (JWT cookies signed with
`SESSION_SECRET`). To run multiple replicas:

1. Set `api.replicaCount: 2` (or use `api.autoscaling.enabled: true`).
2. Give every replica access to the same uploads, either:
   - **S3 (simplest):** set `storage.backend: s3` (see [S3 file
     storage](#s3-file-storage)) and `persistence.enabled: false`, or
   - **Shared volume:** keep `storage.backend: local`, switch
     `persistence.accessMode` to `ReadWriteMany` and choose a storage class
     that supports it (NFS, AWS EFS `efs.csi.aws.com`, GCP Filestore, etc.).

With local storage and a `ReadWriteOnce` volume, the second API pod will fail
to start because the PVC is already bound to the first node.

## 9. Health probes and Prometheus metrics

### Health probes

The API exposes two dedicated health endpoints used by the Helm chart's Kubernetes probes:

| Endpoint | Probe type | What it checks |
|---|---|---|
| `/health/live` | Liveness + Startup | Process is running — always returns 200. A failure here restarts the pod. |
| `/health/ready` | Readiness | Database is reachable (`SELECT 1`) — returns 200 or 503. A failure removes the pod from the load balancer without restarting it. |

The `/health` path remains available as a backward-compatible alias for `/health/ready`.

### Prometheus metrics

Set `config.metricsEnabled: "true"` to expose a Prometheus `/metrics` endpoint. The endpoint is **unauthenticated** — restrict scrape access via a `NetworkPolicy` or ingress annotations.

Example scrape config:

```yaml
scrape_configs:
  - job_name: roomer-api
    static_configs:
      - targets: ['roomer-api.roomer.svc.cluster.local:3001']
    metrics_path: /metrics
```

Available metrics include Node.js process metrics (memory, CPU, event loop lag) and an `http_request_duration_seconds` histogram labelled by `method`, `route`, and `status_code`.

## 10. Upgrading

```bash
git pull
helm upgrade roomer ./charts/roomer \
  --namespace roomer \
  -f my-values.yaml
```

If you installed with `--set` flags rather than a values file, use
`--reset-then-reuse-values` to keep your settings while picking up the new
chart's defaults. Avoid plain `--reuse-values` across chart versions: it
freezes the old chart's defaults and drops new ones.

The API container runs `prisma migrate deploy` on startup, so schema migrations
are applied automatically. No manual migration step is required.

### Upgrading from chart 0.1.x to 0.2.0 (bundled PostgreSQL leaves Bitnami)

Chart 0.1.x bundled PostgreSQL through the Bitnami sub-chart, which now only
publishes a floating `latest` tag. Chart 0.2.0 (Roomer 1.3.0) runs the
official `postgres:18` image and **migrates the data automatically** during
`helm upgrade`. Nothing to do if you use an external database
(`postgresql.enabled: false`).

```bash
helm upgrade roomer ./charts/roomer -n roomer \
  --reset-then-reuse-values --wait --timeout 15m      # or: -f my-values.yaml
```

What happens:

1. A pre-upgrade Job makes the old database read-only, closes its connections
   and `pg_dump`s it onto the new server's volume. It logs in as the
   application user (`postgresql.auth.username`), not `postgres` — Bitnami's
   stored `postgres-password` often drifts from the real one on long-lived
   installs.
2. The Bitnami StatefulSet is replaced by `<release>-postgres`, whose init
   container restores the dump before the server first starts. If the restore
   fails, the pod keeps failing rather than starting an empty database.
3. The API reconnects — the Service name and credentials are unchanged.

Writes are refused for roughly 15–30 seconds; no committed data is lost. Check
the result with:

```bash
kubectl -n roomer logs job/roomer-postgres-migrate-from-bitnami
kubectl -n roomer logs roomer-postgres-0 -c restore-migration-dump
```

Notes:

- **Large databases:** raise `--timeout` (the dump runs inside it) and
  `postgresql.migration.timeoutSeconds`.
- **If the dump fails** the database is made writable again and the upgrade
  aborts with the old server untouched — fix the cause and re-run the upgrade.
- **The old volume `data-<release>-postgresql-0` is kept**, untouched and
  read-only, so you can roll back. Delete it once you're happy:
  `kubectl -n roomer delete pvc data-roomer-postgresql-0`. The new volume also
  keeps the dump as `migration/roomer.dump.restored`; it's safe to delete.
- **Rolling back:** run `helm rollback`, then straight away make the old
  database writable again — the exact command is printed in the upgrade's
  notes (`helm get notes roomer -n roomer`). Before upgrading again, delete the
  finished migration Job and the stale `data-<release>-postgres-0` PVC, which
  the notes also list.
- **To migrate by hand** instead, set `postgresql.migration.enabled=false`.

### Upgrading from 0.2.x to 0.3.0 (pg-boss reset)

If you are upgrading an existing deployment from 0.2.x, the internal job queue
schema must be reset before the new image starts. See the
[[Production Deployment]] page for the full procedure — it applies equally to
Kubernetes deployments (use `kubectl exec` in place of `docker compose exec`).

## 11. Uninstalling

```bash
helm uninstall roomer --namespace roomer
```

PersistentVolumeClaims are **not** deleted by Helm. To remove them:

```bash
kubectl delete pvc -l app.kubernetes.io/instance=roomer -n roomer
```
