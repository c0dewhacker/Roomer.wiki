# Kubernetes Deployment

Roomer ships a Helm chart at `charts/roomer/` that deploys the API and web
(nginx) as separate Deployments, wires up an Ingress, and optionally manages
TLS via cert-manager. An optional Bitnami PostgreSQL sub-chart is included for
development; for production use an external managed database.

## Prerequisites

| Tool | Minimum version | Notes |
|---|---|---|
| Kubernetes | 1.24 | `networking.k8s.io/v1` Ingress |
| Helm | 3.10 | OCI registry support required for Bitnami sub-chart |
| An Ingress controller | any | nginx, Traefik, etc. |
| cert-manager | 1.11 *(optional)* | Required only for automated TLS via ACME |

## 1. Download sub-chart dependencies

The Bitnami PostgreSQL sub-chart is not bundled in git — download it before
installing or upgrading:

```bash
helm dependency update ./charts/roomer
```

This writes `charts/roomer/charts/postgresql-*.tgz` (gitignored) and pins the
resolved version in `Chart.lock`.

## 2. Minimal install (external database)

```bash
helm install roomer ./charts/roomer \
  --namespace roomer --create-namespace \
  --set ingress.host=roomer.example.com \
  --set secrets.sessionSecret=$(openssl rand -hex 32) \
  --set secrets.encryptionKey=$(openssl rand -hex 32) \
  --set secrets.databaseUrl="postgresql://user:pass@db-host:5432/roomer"
```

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

## 4. Using the bundled PostgreSQL (development only)

The Bitnami sub-chart can be enabled for quick evaluations. Do **not** use it
for production — there is no backup strategy and the single-pod setup has no
HA. If you do run it in production anyway, see [[Backup and Recovery]] for
how to back up the bundled Postgres and uploads PVCs.

```bash
helm install roomer ./charts/roomer \
  --namespace roomer --create-namespace \
  --set ingress.host=roomer.example.com \
  --set ingress.tls.enabled=true \
  --set ingress.tls.certManager.enabled=true \
  --set ingress.tls.certManager.issuerName=letsencrypt-prod \
  --set secrets.sessionSecret=$(openssl rand -hex 32) \
  --set secrets.encryptionKey=$(openssl rand -hex 32) \
  --set postgresql.enabled=true \
  --set postgresql.auth.password=changeme
```

When `postgresql.enabled=true` and `secrets.databaseUrl` is empty, the chart
auto-constructs `DATABASE_URL` from the sub-chart's auth values — no manual
connection string required.

## 5. Values reference

All values with their defaults:

| Value | Default | Description |
|---|---|---|
| `api.image.repository` | `c0dewhacker/roomer-api` | API image |
| `api.image.tag` | *(Chart.appVersion)* | Image tag; empty = chart appVersion |
| `api.replicaCount` | `1` | API replicas (see storage note below for >1) |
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
| `web.image.tag` | *(Chart.appVersion)* | |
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
| `config.seedDemoData` | `"false"` | Seed demo buildings/desks/users on first start |
| `secrets.create` | `true` | Let Helm create the Secret from values below |
| `secrets.existingSecret` | `""` | Name of a pre-existing Secret (skips creation) |
| `secrets.databaseUrl` | `""` | PostgreSQL connection string (**required** when `postgresql.enabled=false`) |
| `secrets.sessionSecret` | `""` | Cookie signing secret, min 32 chars (**required**) |
| `secrets.encryptionKey` | `""` | 64-char hex AES-256 key for encrypting auth provider secrets at rest (**required**). Generate with `openssl rand -hex 32`. |
| `secrets.smtpUser` | `""` | SMTP username |
| `secrets.smtpPass` | `""` | SMTP password |
| `secrets.seedAdminPassword` | `""` | Admin password (random + logged if empty) |
| `persistence.enabled` | `true` | Create PVC for `/app/uploads` |
| `persistence.storageClass` | `""` | Storage class (blank = cluster default) |
| `persistence.size` | `10Gi` | |
| `persistence.accessMode` | `ReadWriteOnce` | Use `ReadWriteMany` when `api.replicaCount > 1` |
| `persistence.existingClaim` | `""` | Use a pre-existing PVC (skips creation) |
| `postgresql.enabled` | `false` | Enable bundled Bitnami PostgreSQL (dev only) |
| `postgresql.auth.username` | `roomer` | |
| `postgresql.auth.password` | `""` | |
| `postgresql.auth.database` | `roomer` | |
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
keys: `ROOMER_SMTP_USER`, `ROOMER_SMTP_PASS`, `ROOMER_SEED_ADMIN_PASSWORD`, `ROOMER_SEED_USER_PASSWORD`.

## 8. Scaling beyond one API replica

The API is stateless for authentication (JWT cookies signed with
`SESSION_SECRET`). To run multiple replicas:

1. Set `api.replicaCount: 2` (or use `api.autoscaling.enabled: true`).
2. Switch `persistence.accessMode` to `ReadWriteMany` and choose a storage class
   that supports it (NFS, AWS EFS `efs.csi.aws.com`, GCP Filestore, etc.).

Without a `ReadWriteMany` volume, the second API pod will fail to start because
the `ReadWriteOnce` PVC is already bound to the first node.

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
# Pull the latest chart (if consuming from a repo) or just use local path.
helm dependency update ./charts/roomer

helm upgrade roomer ./charts/roomer \
  --namespace roomer \
  -f my-values.yaml
```

The API container runs `prisma migrate deploy` on startup, so schema migrations
are applied automatically. No manual migration step is required.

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
