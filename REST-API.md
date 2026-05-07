# REST API

Roomer's backend exposes a JSON REST API used by the web UI and available for
direct integration. This page covers authentication, conventions, error
handling, rate limits, and a reference table of every endpoint group.

## Base URL

All API routes live under `/api/v1/`. In development the API runs on port
`3001` by default; in the Docker stack it's reverse-proxied by the web
container at the same origin as the UI.

```
http://localhost:3001/api/v1/
```

## Interactive docs (Swagger UI)

When `NODE_ENV` is not `production` (or when `SWAGGER_ENABLED=true` is set)
the API serves an OpenAPI/Swagger UI at:

```
http://localhost:3001/docs
```

The JSON spec is at `/docs/json`. All endpoints are tagged by resource type
(Auth, Bookings, Queue, Assets, …) — use the tag filter in the sidebar to
browse by area.

## Authentication

### Session cookie (browser / UI)

The web UI authenticates via a **JWT stored in an HttpOnly cookie**. The
cookie is set on `POST /api/v1/auth/login` and cleared on
`POST /api/v1/auth/logout`.

The token is valid for `TOKEN_MAX_AGE` (default 8 hours). A background
`POST /api/v1/auth/refresh` extends it automatically while the tab is open.
The hard ceiling is `MAX_SESSION_SECONDS` (default 24 hours from original
login) — after that the user must log in again.

### Bearer token (direct API / SCIM)

Set `ALLOW_BEARER_AUTH=true` (default `true` in development, `false` in
production) to allow `Authorization: Bearer <jwt>` header auth on all
`/api/v1/*` routes. Obtain a token from `POST /api/v1/auth/login`.

The SCIM provisioning endpoint (`/scim/v2/`) always uses a separate,
long-lived **SCIM bearer token** generated in *Admin → Settings → SCIM
Provisioning*.

### Roles

Two layers of authorisation apply:

| Layer | Values | Checked by |
|---|---|---|
| Global role | `USER`, `SUPER_ADMIN` | Most admin endpoints — `SUPER_ADMIN` required |
| Resource role | `VIEWER`, `USER`, `FLOOR_MANAGER`, `BUILDING_ADMIN` | Floor/building scoped access |

SUPER_ADMINs bypass allow-list and assignment checks but still hit conflict
checks (double-booking etc.).

## Request format

Send `Content-Type: application/json` for all `POST`/`PUT`/`PATCH` requests.
Multipart form data is accepted only where noted (file uploads).

## Response format

All responses wrap the payload in a `data` key:

```json
{ "data": { ... } }
```

List endpoints return an array:

```json
{ "data": [ ... ] }
```

Some list endpoints include pagination metadata:

```json
{ "data": [ ... ], "total": 42, "page": 1, "limit": 50 }
```

## Errors

Errors follow a consistent shape:

```json
{
  "error": {
    "message": "Human-readable description",
    "code": "MACHINE_READABLE_CODE"
  }
}
```

Common HTTP status codes:

| Status | Meaning |
|---|---|
| `400` | Validation error or bad request body |
| `401` | Not authenticated (no valid cookie/token) |
| `403` | Authenticated but insufficient role |
| `404` | Resource not found |
| `409` | Conflict (duplicate, overlap, etc.) |
| `500` | Unexpected server error |
| `502` | Upstream failure (SMTP, LDAP, OIDC) |

Common error codes: `NOT_FOUND`, `UNAUTHORIZED`, `FORBIDDEN`,
`VALIDATION_ERROR`, `ALREADY_EXISTS`, `ASSET_CONFLICT`,
`ZONE_GROUP_CONFLICT`, `ASSET_NOT_BOOKABLE`, `ASSET_DISABLED`,
`NOT_ON_ALLOW_LIST`, `ASSET_ASSIGNED`, `GROUP_ACCESS_DENIED`,
`ALREADY_QUEUED`, `SMTP_ERROR`.

## Rate limits

Default limits (configurable via env — see [[Configuration Reference]]):

| Scope | Default |
|---|---|
| Auth endpoints (`/api/v1/auth/*`) | 20 req / minute |
| All other endpoints | 200 req / minute |

Exceeding the limit returns `429 Too Many Requests` with a
`Retry-After` header.

---

## Endpoint reference

### Auth — `/api/v1/auth`

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/login` | None | Email + password login. Sets the session cookie. |
| `POST` | `/logout` | Required | Clears the session cookie and blocklists the JWT. |
| `POST` | `/refresh` | Cookie | Issues a fresh token (preserves original `sessionStart`). |
| `GET` | `/me` | Required | Returns the current user's profile. |
| `POST` | `/me/password` | Required | Change own password. |
| `GET` | `/providers` | None | Returns configured SSO providers (for the login page selector). |
| `GET` | `/oidc/authorize` | None | Redirects to the OIDC provider. |
| `GET` | `/oidc/callback` | None | OIDC callback — exchanges code for tokens, sets session. |
| `GET` | `/saml/authorize` | None | Redirects to the SAML IdP. |
| `POST` | `/saml/callback` | None | SAML ACS — validates assertion, sets session. |

### Buildings — `/api/v1/buildings`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | List all buildings. |
| `POST` | `/` | SUPER_ADMIN | Create a building. |
| `GET` | `/:id` | Required | Get a building with its floors. |
| `GET` | `/:id/floors` | Required | List floors for a building. |
| `POST` | `/:id/floors` | SUPER_ADMIN | Add a floor to a building. |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete a building (cascades to floors, zones, assets). |
| `GET` | `/:id/access` | SUPER_ADMIN | List groups with access to this building. |
| `POST` | `/:id/building-access` | SUPER_ADMIN | Grant a group access. |
| `DELETE` | `/:id/building-access/:buildingId` | SUPER_ADMIN | Revoke group access. |
| `GET` | `/:id/floor-access` | SUPER_ADMIN | List group floor-access overrides. |
| `POST` | `/:id/floor-access` | SUPER_ADMIN | Add a floor-access override. |
| `DELETE` | `/:id/floor-access/:floorId` | SUPER_ADMIN | Remove an override. |

### Floors — `/api/v1/floors`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/:id` | Required | Floor details including zones and assets. |
| `GET` | `/:id/availability?date=YYYY-MM-DD` | Required | Per-asset availability for a date (powers the floor plan view). |
| `GET` | `/:id/floor-plan/image` | Required | Serve the floor plan image file. |
| `POST` | `/` | SUPER_ADMIN | Create a floor. |
| `PUT` | `/:id` | SUPER_ADMIN | Update floor metadata (name, display scale). |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete a floor. |
| `POST` | `/:id/floor-plan` | SUPER_ADMIN | Upload a floor plan image (multipart). |
| `DELETE` | `/:id/floor-plan` | SUPER_ADMIN | Remove the floor plan image. |
| `PATCH` | `/:id/assets` | SUPER_ADMIN / FLOOR_MANAGER | Bulk-update asset positions on the floor canvas. |

### Zones — `/api/v1/zones`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | List all zones (optionally filtered by `floorId`). |
| `POST` | `/` | SUPER_ADMIN | Create a zone. |
| `PUT` | `/:id` | SUPER_ADMIN | Update a zone. |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete a zone. |

### Zone groups — `/api/v1/zone-groups`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | List zone groups. |
| `POST` | `/` | SUPER_ADMIN | Create a zone group. |
| `PUT` | `/:id` | SUPER_ADMIN | Rename a zone group. |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete a zone group. |

### Assets — `/api/v1/assets`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | List assets (query: `floorId`, `categoryId`, `bookable`). |
| `POST` | `/` | SUPER_ADMIN | Create an asset. |
| `GET` | `/categories` | Required | List asset categories. |
| `POST` | `/categories` | SUPER_ADMIN | Create an asset category. |
| `GET` | `/my-assignments` | Required | List assets assigned to the current user. |
| `POST` | `/bulk-import` | SUPER_ADMIN | Bulk-create bookable assets on a floor. |
| `GET` | `/:id` | Required | Get a single asset. |
| `PATCH` | `/:id` | SUPER_ADMIN | Update asset metadata or booking settings. |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete an asset. |
| `GET` | `/:id/bookings` | Required | Active bookings for this asset. |
| `GET` | `/:id/availability-windows` | Required | List availability windows (for ASSIGNED assets). |
| `POST` | `/:id/availability-windows` | SUPER_ADMIN | Add an availability window. |
| `DELETE` | `/:id/availability-windows/:windowId` | SUPER_ADMIN | Remove an availability window. |
| `POST` | `/:id/make-available` | SUPER_ADMIN / FLOOR_MANAGER | Mark a specific date as available and fan-out `FLOOR_AVAILABLE` notifications. |
| `GET` | `/:id/allow-list` | Required | Users on the asset's allow list. |
| `POST` | `/:id/allow-list` | SUPER_ADMIN | Add a user to the allow list. |
| `DELETE` | `/:id/allow-list/:userId` | SUPER_ADMIN | Remove from the allow list. |
| `GET` | `/:id/tags` | Required | Tags attached to this asset. |
| `POST` | `/:id/tags` | SUPER_ADMIN | Add a tag. |
| `DELETE` | `/:id/tags/:tagId` | SUPER_ADMIN | Remove a tag. |

### Bookings — `/api/v1/bookings`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | List current user's bookings (`status=upcoming\|past\|all`). |
| `POST` | `/` | Required | Create a booking. |
| `GET` | `/report` | SUPER_ADMIN / FLOOR_MANAGER | Admin booking report with filters. |
| `GET` | `/:id` | Required | Single booking (owner or admin). |
| `PATCH` | `/:id` | Required | Modify times or notes on a confirmed booking. |
| `DELETE` | `/:id` | Required | Cancel a booking. Triggers queue promotion. |

### Queue — `/api/v1/queue`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | Current user's `WAITING` and `PROMOTED` queue entries. |
| `POST` | `/` | Required | Join the queue for an asset + time slot. |
| `DELETE` | `/:id` | Required | Leave the queue (cancel entry). |
| `POST` | `/:id/claim` | Required | Claim a `PROMOTED` entry — creates a booking. |
| `POST` | `/claim-by-token` | None | One-click claim via the token from a `QUEUE_PROMOTED` email. |

### Subscriptions — `/api/v1/subscriptions`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | List current user's floor subscriptions. |
| `POST` | `/` | Required | Subscribe to a floor (`{ floorId, zoneIds? }`). |
| `DELETE` | `/:id` | Required | Unsubscribe. |

### Users — `/api/v1/users`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | SUPER_ADMIN | List all users (paginated; query: `search`, `role`, `status`). |
| `POST` | `/` | SUPER_ADMIN | Create a user. |
| `GET` | `/:id` | SUPER_ADMIN | Get a user. |
| `PUT` | `/:id` | SUPER_ADMIN | Update a user (role, display name, status). |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete a user. |

### Groups — `/api/v1/groups`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | List all groups. |
| `POST` | `/` | SUPER_ADMIN | Create a group. |
| `PUT` | `/:id` | SUPER_ADMIN | Update a group. |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete a group. |
| `GET` | `/:id/members` | SUPER_ADMIN | List members. |
| `POST` | `/:id/members` | SUPER_ADMIN | Add a user to the group. |
| `DELETE` | `/:id/members/:userId` | SUPER_ADMIN | Remove a user. |

### Notifications — `/api/v1/notifications`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | Required | List current user's in-app notifications (paginated). |
| `GET` | `/unread-count` | Required | Count of unread notifications. |
| `PATCH` | `/:id/read` | Required | Mark a single notification read. |
| `PATCH` | `/read-all` | Required | Mark all notifications read. |

### Analytics — `/api/v1/analytics`

All analytics endpoints require `SUPER_ADMIN` or `FLOOR_MANAGER` role.

| Method | Path | Description |
|---|---|---|
| `GET` | `/bookings` | Booking counts over a date range (by day, floor, or asset). |
| `GET` | `/utilisation` | Asset utilisation % per floor/zone. |
| `GET` | `/peak-hours` | Booking volume by hour of day. |
| `GET` | `/top-assets` | Most-booked assets. |
| `GET` | `/queue` | Queue depth and promotion stats. |
| `GET` | `/users` | Most-active bookers. |
| `GET` | `/public` | Unauthenticated summary (opt-in; off by default). |

### Leases — `/api/v1/leases`

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/` | SUPER_ADMIN / FLOOR_MANAGER | List leases (filter by asset, user, status). |
| `POST` | `/` | SUPER_ADMIN | Create a lease. |
| `GET` | `/:id` | SUPER_ADMIN / FLOOR_MANAGER | Single lease. |
| `PUT` | `/:id` | SUPER_ADMIN | Update a lease. |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete a lease. |
| `POST` | `/:id/documents` | SUPER_ADMIN | Attach a document file (multipart). |
| `GET` | `/:id/documents/:docId` | SUPER_ADMIN / FLOOR_MANAGER | Download an attached document. |
| `DELETE` | `/:id/documents/:docId` | SUPER_ADMIN | Remove a document. |

### Settings — `/api/v1/settings`

All settings endpoints require `SUPER_ADMIN`.

| Method | Path | Description |
|---|---|---|
| `GET` | `/` | Fetch all org settings. |
| `PATCH` | `/` | Update org settings (partial). |
| `GET` | `/auth-config` | Fetch SSO auth configuration. |
| `PUT` | `/auth-config` | Save SSO auth configuration. |
| `DELETE` | `/auth-config` | Clear SSO config. |
| `GET` | `/scim/token` | Fetch SCIM token status. |
| `POST` | `/scim/token` | Generate a new SCIM bearer token. |
| `DELETE` | `/scim/token` | Revoke the SCIM token. |
| `GET` | `/email-templates/:type` | Fetch active email template (custom or default) + `isCustom` flag. |
| `PUT` | `/email-templates/:type` | Save a custom `{ subject, html }`. |
| `DELETE` | `/email-templates/:type` | Reset to built-in default. |
| `POST` | `/email-templates/:type/test` | Send a test email to the current admin. |
| `POST` | `/test-email` | Fire a one-off SMTP connectivity test. |

### Webhooks — `/api/v1/webhooks`

All webhook management endpoints require `SUPER_ADMIN`. The events list endpoint requires any authenticated user.

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/events` | Required | List all 18 supported event type names. |
| `GET` | `/` | SUPER_ADMIN | List all configured webhook endpoints. |
| `POST` | `/` | SUPER_ADMIN | Create a webhook endpoint (`url`, `events[]`, optional `secret`, optional `enabled`). |
| `PATCH` | `/:id` | SUPER_ADMIN | Update an endpoint (URL, events, secret, enabled state). |
| `DELETE` | `/:id` | SUPER_ADMIN | Delete an endpoint. |
| `POST` | `/:id/ping` | SUPER_ADMIN | Send a test `booking.created` ping to the endpoint. |
| `GET` | `/:id/deliveries` | SUPER_ADMIN | Paginated delivery log for an endpoint (`page`, `limit`). |

See [[Webhooks]] for the complete event list, payload structure, and HMAC signature verification.

### Import — `/api/v1/import`

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/` | SUPER_ADMIN | Bulk CSV import — buildings, floors, zones, users, assets. See [[Bulk CSV Import]]. |

### Branding — `/api/v1/settings` (branding sub-routes)

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/branding` | None | Current branding config (name, colours, logo/favicon presence). |
| `POST` | `/branding/logo` | SUPER_ADMIN | Upload a logo image (multipart). |
| `DELETE` | `/branding/logo` | SUPER_ADMIN | Remove the logo. |
| `GET` | `/branding/logo/image` | None | Serve the logo image file. |
| `POST` | `/branding/favicon` | SUPER_ADMIN | Upload a favicon (multipart). |
| `DELETE` | `/branding/favicon` | SUPER_ADMIN | Remove the favicon. |
| `GET` | `/branding/favicon/image` | None | Serve the favicon file. |

### SCIM 2.0 — `/scim/v2`

SCIM provisioning for IdP-managed user sync. Requires the SCIM bearer token
in the `Authorization` header. See [[Enterprise Auth#scim-20-provisioning]] for
setup.

| Method | Path | Description |
|---|---|---|
| `GET` | `/ServiceProviderConfig` | SCIM service provider capabilities. |
| `GET` | `/Schemas` | SCIM schema definitions. |
| `GET` | `/ResourceTypes` | SCIM resource type definitions. |
| `GET` | `/Users` | List users (supports `filter`, `startIndex`, `count`). |
| `POST` | `/Users` | Provision a new user. |
| `GET` | `/Users/:id` | Get a user by SCIM ID. |
| `PUT` | `/Users/:id` | Replace a user. |
| `PATCH` | `/Users/:id` | Partial update (activate/deactivate). |
| `DELETE` | `/Users/:id` | Deprovision a user. |
| `GET` | `/Groups` | List groups. |
| `POST` | `/Groups` | Create a group. |
| `GET` | `/Groups/:id` | Get a group. |
| `PATCH` | `/Groups/:id` | Update group membership. |
| `DELETE` | `/Groups/:id` | Delete a group. |
