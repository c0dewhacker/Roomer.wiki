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

## Email layout

Every template uses the same minimal inline-CSS wrapper (~15 lines of
styles): a white card on a light-grey background, with a purple
call-to-action button. Customisation is **not** a runtime feature yet — text
and styles are hard-coded in
[`apps/api/src/lib/mailer.ts`](../apps/api/src/lib/mailer.ts). Patch the
file and rebuild the image if you want to re-brand.

| Template | Subject line | Key content |
|---|---|---|
| `renderBookingConfirmed` | `Booking confirmed — <asset>` | Asset + zone + floor, start/end, notes, CTA to the booking page. |
| `renderBookingCancelled` | `Booking cancelled — <asset>` | Was-scheduled time range + link back to *My Bookings*. |
| `renderQueueJoined` | `You've joined the queue — <asset>` | Your position, wanted period. |
| `renderQueuePromoted` | `Asset available — claim now! <asset>` | Period + **claim deadline** (2 hours from send). CTA to *My Queue*. |
| `renderWelcome` | `Welcome to Roomer` | Intro + CTA to the app root. |

HTML escaping is applied to every variable so user-provided data
(display name, asset name, notes, zones) can't introduce markup.

## Turning email off

There's no global switch; if SMTP is misconfigured, email simply fails
while the rest of the app carries on. To suppress email in a CI/testing
environment, point `SMTP_HOST` at a local Mailpit or use an SMTP sink
(e.g. `maildev`, `smtp4dev`) — these accept all mail silently.

## Notification retention

In-app notifications live in the `Notification` table and are not
auto-deleted. There's no pruning worker — if you need a retention policy,
run a scheduled SQL delete yourself (e.g. from an admin shell container).

The `send-notification` queue itself is pg-boss, which auto-archives
completed jobs per its own retention settings (default 7 days of archive).
