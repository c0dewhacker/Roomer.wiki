# TLS Configuration

Roomer does **not** terminate TLS itself. The `web` container serves plain HTTP
on port 80 and proxies `/api/` to the API on port 3001. You always put a
reverse proxy or load balancer in front that owns the certificate.

This page shows three common setups and lists the Roomer-side settings that
need to be right for cookies and CORS to work over HTTPS.

## Roomer-side settings for HTTPS

The following need to be set on the `api` service whenever Roomer is reached
over HTTPS (whether via nginx, Caddy, Traefik, NetScaler, BIG-IP, ALB, etc.):

| Variable | Value | Why |
|---|---|---|
| `COOKIE_SECURE` | `true` | Marks the session cookie `Secure`. Browsers refuse to send `Secure` cookies over plain HTTP, and refuse to accept them from a non-HTTPS origin. |
| `CORS_ORIGIN` | `https://roomer.example.com` | Must be the **exact** public origin, including `https://`. Wildcards are rejected. |
| `APP_URL` | `https://roomer.example.com` | Used in outbound email links and for the OIDC `redirectUri` check. |
| `TRUST_PROXY` | `true` | Lets Fastify trust `X-Forwarded-For`/`X-Forwarded-Proto` from your reverse proxy. Rate-limit keys the real client IP instead of the proxy. |

All four are already set correctly by the stock `docker-compose.yml` when you
set `APP_ORIGIN` and `COOKIE_SECURE` in the root `.env`. You should also
ensure the web container's `API_URL` still points at the **internal** API
service (`http://api:3001`) — the reverse proxy only fronts the web
container, not the API.

## Option A — nginx (sidecar)

A minimal nginx vhost that serves TLS and forwards everything to the Roomer
web container on port 80:

```nginx
server {
    listen 443 ssl http2;
    server_name roomer.example.com;

    ssl_certificate     /etc/letsencrypt/live/roomer.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/roomer.example.com/privkey.pem;

    # HSTS — opt-in after you're happy the cert chain is valid
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;

    client_max_body_size 25m;

    location / {
        proxy_pass http://127.0.0.1:8999;       # matches WEB_PORT in .env
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_pass_header Set-Cookie;
    }
}

server {
    listen 80;
    server_name roomer.example.com;
    return 301 https://$host$request_uri;
}
```

Certbot (Let's Encrypt) is the usual pair for this setup:

```bash
sudo certbot --nginx -d roomer.example.com
```

## Option B — Caddy (automatic certs)

Caddy is the easiest path: put this in `/etc/caddy/Caddyfile` and it will
fetch/renew the cert for you.

```
roomer.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8999 {
        header_up X-Forwarded-For   {remote_host}
        header_up X-Forwarded-Proto {scheme}
    }
}
```

## Option C — Traefik (docker-native)

Add Traefik labels to the `web` service in a compose override. This assumes
you already have Traefik running with a `web` (HTTP) and `websecure` (HTTPS)
entrypoint and a certresolver called `letsencrypt`.

```yaml
services:
  web:
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.roomer.rule=Host(`roomer.example.com`)"
      - "traefik.http.routers.roomer.entrypoints=websecure"
      - "traefik.http.routers.roomer.tls.certresolver=letsencrypt"
      - "traefik.http.services.roomer.loadbalancer.server.port=80"
```

Remove the host port mapping (`ports: - "${WEB_PORT}:80"`) when running behind
Traefik — the service joins Traefik's network directly.

## Option D — Hardware LB (NetScaler / BIG-IP / F5)

Terminate TLS on the VIP, then backend over HTTP to `http://<webhost>:<WEB_PORT>`.
Minimal settings:

- **Health check**: `GET /` on the web container (nginx always returns 200 for the SPA index).
- **Forwarded headers**: make sure the LB sends `X-Forwarded-For` and
  `X-Forwarded-Proto: https`. With NetScaler/BIG-IP this is "Insert Client IP"
  / "X-Forwarded-For" on the profile.
- **Session affinity**: **not required**. Roomer uses JWT cookies so you can
  round-robin across multiple `web`/`api` replicas.
- Set `COOKIE_SECURE=true` and `APP_ORIGIN=https://...` as per the table at
  the top of this page.

## Option E — Cloudflare / CDN in front of the LB

This is fine. Enable "Full (strict)" mode on Cloudflare so the CDN validates
your origin certificate. If the CDN is the only thing talking TLS to the
outside world, you still want `COOKIE_SECURE=true` because the browser sees
HTTPS.

## Testing after you turn TLS on

1. Visit `https://roomer.example.com/login` — should load the login page.
2. Sign in. Check in DevTools → Application → Cookies that `access_token` has:
   - `Secure` ✓
   - `HttpOnly` ✓
   - `SameSite=Strict` ✓
   - `Domain` matches your host
3. Reload — you should stay signed in (the cookie persists).
4. Log out — the cookie is cleared and the JWT is added to `RevokedToken`; a
   second request with the old token will return 401.

## Troubleshooting

- **Login POST returns 200 but the next page shows "Authentication required"**
  — the cookie isn't being set by the browser. Almost always one of:
  - `COOKIE_SECURE=true` but the reverse proxy is delivering over plain HTTP.
  - Mismatch between `APP_ORIGIN`/`CORS_ORIGIN` and the URL in the browser
    (e.g. `http://` vs `https://`, or `www.` vs non-`www.`).
- **CORS error in the browser console** — `CORS_ORIGIN` must be the exact
  origin, no trailing slash, no wildcard.
- **OIDC redirect fails with `redirectUri must originate from the application URL`**
  — the `redirectUri` stored in the OIDC config has to start with `APP_URL`.
  Update one or the other so they match.
- **Rate limits triggering per-proxy rather than per-client** — `TRUST_PROXY`
  is not `true`, so the API sees the LB's IP for every request. Flip it on.
