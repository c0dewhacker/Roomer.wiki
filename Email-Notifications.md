# Email Notifications

Roomer sends transactional email for every user-facing lifecycle event:
bookings, queue promotions, account welcomes. All email flows through SMTP —
there is no API integration with providers like SendGrid or Postmark; just
configure your relay's SMTP endpoint.

## How notifications work

Every event also produces an **in-app notification** (visible via the bell
icon in the top bar) regardless of SMTP. SMTP failures don't roll back the
underlying event: the booking is still created, the in-app notification is
still stored, and the failed email appears in the API logs.

The flow:

1. A booking/queue event fires (e.g. `POST /bookings`, cancellation, queue
   promotion).
2. `enqueueNotification()` persists an in-app `Notification` row and pushes a
   job onto the `send-notification` queue (pg-boss, stored in Postgres).
3. A background worker picks up the job, hydrates the related records from
   the database, renders the HTML + plaintext email, and calls
   `sendEmail()`.
4. If SMTP succeeds the job is marked complete. Failed jobs are retried per
   pg-boss defaults.

## Notification types

| Type | When it fires | Who gets emailed |
|---|---|---|
| `BOOKING_CONFIRMED` | A booking is created (including from a queue claim) | The booker |
| `BOOKING_CANCELLED` | The booker cancels their own booking | The booker |
| `BOOKING_CANCELLED_BY_ADMIN` | A floor manager or SUPER_ADMIN cancels someone else's booking | The original booker |
| `QUEUE_JOINED` | User joins the queue | The user who queued |
| `QUEUE_PROMOTED` | A booking ahead of the user cancels, or a claim ahead of them expires | The user being promoted |
| `QUEUE_EXPIRED` | Their `WAITING` entry hit its `expiresAt`, or their `PROMOTED` entry expired without being claimed | The queued user. No separate email template today — in-app only. |
| `WELCOME` | A user is created (manually or on first SSO login) | The new user |

## SMTP configuration

The SMTP relay is configured via **environment variables on the API**. Every
notification job reads these when it sends.

| Variable | Default | Notes |
|---|---|---|
| `SMTP_HOST` | `localhost` | Hostname of the SMTP relay. |
| `SMTP_PORT` | `1025` | Port. Use `587` for STARTTLS, `465` for implicit TLS. |
| `SMTP_SECURE` | `false` | `true` for implicit TLS (port 465 style). Keep `false` for STARTTLS (587) or plain (1025). |
| `SMTP_USER` | *unset* | Username for authenticated relays. Leave unset for Mailpit or an open relay. |
| `SMTP_PASS` | *unset* | Password. Both user and pass must be set together. |
| `EMAIL_FROM` | `noreply@roomer.local` | `From:` address. Most relays require this match an authenticated sender — set it to your real noreply address. |
| `APP_URL` | `http://localhost:5173` | Used to build "View booking" / "Claim now" links in emails. Match your public URL. |

### Mailpit (bundled for dev & first runs)

The stock `docker-compose.yml` runs a [Mailpit](https://mailpit.axllent.org)
container with:

- SMTP on `localhost:1025` (no auth).
- Web UI on `http://<host>:8025` — every outbound email lands here, not in a
  real inbox.

It's the default target for fresh installs so you can verify notifications
without configuring real mail first. For **production** you almost certainly
want to swap it out — see [[Production Deployment]] "Removing Mailpit in
production".

### Testing SMTP

*Admin → Settings → Email → Send test email* fires a `POST
/api/v1/settings/test-email` which:

- Calls `sendEmail()` against the configured relay directly (bypasses the
  queue for an immediate answer).
- Sends a "Test email" to the current admin's email address.
- Returns `200` on success or `502 SMTP_ERROR` with the underlying nodemailer
  error message on failure.

Common errors:

- **`Connection refused`** — wrong host/port, or the relay isn't reachable
  from the API container. Check from inside the container:
  `docker compose exec api nc -vz <smtp-host> <port>`.
- **`535 5.7.3 Authentication unsuccessful`** — wrong username/password.
  Remember to restart the API after changing `.env` (nodemailer caches the
  transporter).
- **`450 4.7.1 Client host rejected`** — the relay doesn't allow the API's
  outbound IP. Open it up, or point the API at a relay in the same network.
- **`554 5.7.1 sender/from not accepted`** — `EMAIL_FROM` isn't an address the
  relay will send as. SendGrid / SES / most corporate relays require the
  `From` domain to be configured in advance.

## Default email layout

Every built-in template uses the same minimal inline-CSS wrapper: a white
card on a light-grey background with a purple call-to-action button. The
defaults are rendered by helper functions in
[`apps/api/src/lib/mailer.ts`](../apps/api/src/lib/mailer.ts) and are used
as the fallback when no custom template has been saved for a given type.

| Notification type | Default subject | Key content |
|---|---|---|
| `BOOKING_CONFIRMED` | `Booking confirmed — <asset>` | Asset, zone, floor, start/end, notes, CTA to the booking page. |
| `BOOKING_CANCELLED` | `Booking cancelled — <asset>` | Was-scheduled time range, link back to *My Bookings*. |
| `BOOKING_CANCELLED_BY_ADMIN` | `Booking cancelled by admin — <asset>` | Same as above but with "cancelled by an administrator" copy. |
| `QUEUE_JOINED` | `You've joined the queue — <asset>` | Queue position, wanted period, link to *My Queue*. |
| `QUEUE_PROMOTED` | `Asset available — claim now! <asset>` | Period + claim deadline (2 hours). One-click claim link. |
| `QUEUE_EXPIRED` | `Queue entry expired — <asset>` | Wanted period, link to *My Queue*. |
| `FLOOR_AVAILABLE` | `Desk available — <floor>` | Floor, zone, asset name, available date, link to the floor plan. |
| `WELCOME` | `Welcome to Roomer` | Intro + CTA to the app root. |

HTML-escaping is applied to every interpolated value so user-supplied data
(display names, asset names, notes) can't inject markup.

## Customising templates

*Admin → Settings → Email Templates* lets SUPER_ADMINs override the subject
line and full HTML body for each notification type at runtime — no code
change or rebuild required.

### How it works

1. Open *Admin → Settings → Email Templates* and choose a **Notification
   type** from the dropdown.
2. The editor loads the current template (custom if one is saved, otherwise
   the built-in default).
3. Edit the **Subject line** and **HTML body**. Both support `{{variable}}`
   placeholders — expand the *Available variables* panel to see which tokens
   are valid for the selected type.
4. Click **Save template**. The saved HTML + subject are stored in the
   `Organisation.emailTemplates` JSON column and override the built-in
   render function for every future notification of that type.

### Available variables

Variables are rendered at send time — the value in `{{braces}}` is replaced
with live data from the relevant booking/queue entry/user record. URL
variables (`bookingUrl`, `queueUrl`, `claimUrl`, `floorUrl`, `appUrl`) are
inserted verbatim; all others are HTML-escaped.

| Type | Variables |
|---|---|
| `BOOKING_CONFIRMED` | `userName`, `userEmail`, `assetName`, `zoneName`, `floorName`, `startsAt`, `endsAt`, `notes`, `bookingUrl`, `appUrl` |
| `BOOKING_CANCELLED` | `userName`, `userEmail`, `assetName`, `startsAt`, `endsAt`, `bookingsUrl`, `appUrl` |
| `BOOKING_CANCELLED_BY_ADMIN` | `userName`, `userEmail`, `assetName`, `startsAt`, `endsAt`, `bookingsUrl`, `appUrl` |
| `QUEUE_JOINED` | `userName`, `userEmail`, `assetName`, `position`, `wantedStartsAt`, `wantedEndsAt`, `queueUrl`, `appUrl` |
| `QUEUE_PROMOTED` | `userName`, `userEmail`, `assetName`, `wantedStartsAt`, `wantedEndsAt`, `claimDeadline`, `claimUrl`, `appUrl` |
| `QUEUE_EXPIRED` | `userName`, `userEmail`, `assetName`, `wantedStartsAt`, `wantedEndsAt`, `queueUrl`, `appUrl` |
| `FLOOR_AVAILABLE` | `floorName`, `zoneName`, `assetName`, `slotDate`, `floorUrl`, `appUrl` |
| `WELCOME` | `userName`, `userEmail`, `appUrl` |

### Resetting to default

Click **Reset to default** to delete the saved custom template. Future
notifications will fall back to the built-in render function. The button is
enabled whenever a custom template is saved for the selected type.

### Test send

Click **Send test email** to send a rendered copy of the current editor
content (or the saved custom template if no unsaved changes exist) to the
current admin's email address. The API substitutes realistic placeholder
values for every variable so you can verify the layout end-to-end without
triggering a real booking. This calls
`POST /api/v1/settings/email-templates/:type/test` — test emails arrive with
a `[TEST]` prefix in the subject line.

### API endpoints

| Method & path | Purpose |
|---|---|
| `GET /api/v1/settings/email-templates/:type` | Fetch the active template (custom or default) plus an `isCustom` flag. |
| `PUT /api/v1/settings/email-templates/:type` | Save a custom `{ subject, html }`. |
| `DELETE /api/v1/settings/email-templates/:type` | Delete the custom override; reverts to default. |
| `POST /api/v1/settings/email-templates/:type/test` | Send a test email. Optionally accepts `{ subject, html }` in the body to test unsaved changes. |

All four endpoints require `SUPER_ADMIN` role.

## Turning email off

There's no global switch; if SMTP is misconfigured, email simply fails
while the rest of the app carries on. To suppress email in a CI/testing
environment, point `SMTP_HOST` at a local Mailpit or use an SMTP sink
(e.g. `maildev`, `smtp4dev`) — these accept all mail silently.

## Notification retention

In-app notifications live in the `Notification` table and are not
auto-deleted. There's no pruning worker — if you need a retention policy,
run a scheduled SQL delete yourself (e.g. from an admin shell container).

The `send-notification` queue is backed by pg-boss v12 (PostgreSQL-native),
which auto-archives completed jobs after 7 days by default. Jobs and the
in-app `Notification` record they create are both written transactionally
inside the worker — if the worker has not yet run a job when the API is
stopped (e.g. during an upgrade), that notification will not be created.
See [[Production Deployment]] for the 0.3.0 pg-boss schema migration steps.
