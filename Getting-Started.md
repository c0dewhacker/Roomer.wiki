# Getting Started

This page assumes Roomer is running and you can reach it in a browser. If you
haven't installed it yet, jump to [[Development Setup]] (for local work) or
[[Production Deployment]] (for a real server).

## First login

The seed step creates a super-admin account using the `SEED_ADMIN_EMAIL` and
`SEED_ADMIN_PASSWORD` environment variables. If you didn't set them:

- **Email:** `admin@roomer.local` (the default)
- **Password:** a random value generated at seed time — check the API logs:
  ```
  docker compose logs api | grep "seed"
  # or, for dev:
  pnpm --filter api db:seed
  ```
  The generated password is printed once to stdout.

Sign in, then **change the password immediately** from the user menu in the
top-right corner.

If you started with `SEED_DEMO_DATA=true`, there is also a regular test user
(`user@roomer.local`, password from `SEED_USER_PASSWORD` or logged if unset)
and a demo building ("Acme HQ") with a floor, two zones and six desks — handy
for exploring the UI without setting everything up by hand.

## The layout

Once you're signed in you'll see three regions:

- **Left sidebar** — top-level navigation.
- **Top bar** — notifications bell, user menu (profile, sign out), optional
  header banner (set in Settings).
- **Main area** — content for the page you're on.

The sidebar groups navigation like this:

### Everyone

| Item | Page |
|---|---|
| **My Bookings** | Upcoming and past bookings, with quick-cancel actions. |
| **My Queue** | Waitlist entries you've joined, and any claims that are ready to confirm. |
| **My Assets** | Physical assets assigned to you (laptops, phones) or desks you permanently own. |
| **Buildings** ▸ | Expandable tree of buildings you can access → floors. Click a floor to see its plan and book. |

### Super admin only

| Item | Page |
|---|---|
| **Buildings** (admin) | Create, edit, delete buildings and their floors. |
| **Users** | User directory, per-user role, provider, activation/deactivation. |
| **Assets** | Non-bookable asset registry (inventory, assignments, serial numbers). |
| **Leases** | Per-building lease records and document uploads. |
| **Access Groups** | Groups, memberships, per-building/per-floor access and resource roles. |
| **Reports** | Booking report: filter by date/user/asset/floor/building/status, paginated. |
| **Settings** | Organisation settings, branding, SMTP test, SSO configuration (OIDC/SAML/LDAP). |

### Floor managers

Users who have been granted the `FLOOR_MANAGER` role for one or more floors see
a "Floor Manager" section with shortcuts to the floors they manage, plus the
**Assets** admin view.

## The "happy path" first-time setup

A good order to follow when you're setting up a fresh instance:

1. **Change the admin password** (top-right menu → *Profile*).
2. **Set your organisation name and branding** in *Admin → Settings* — this
   controls the sidebar title, colours, optional header/footer banners, logo
   and favicon.
3. **Configure SMTP** (*Admin → Settings → Email*) so booking confirmations
   and queue notifications actually go out. There's a *Send test email*
   button to verify it. See [[Email Notifications]].
4. **Configure SSO** if you want it (OIDC / SAML / LDAP / SCIM) — see
   [[Enterprise Auth]]. You can skip this and stay on local passwords.
   If you enable an SSO provider, also visit *Settings → Authentication →
   Login Display* to set the default provider and decide whether to show a
   provider selector or auto-redirect users.
5. **Create your first building** — see [[Buildings and Floors]].
6. **Add a floor** under that building and upload a floor plan (PNG, JPG,
   PDF or DXF).
7. **Create zones** on the floor (e.g. "Window Row", "Team A").
8. **Place assets** on the zones — either one-by-one, via CSV
   ([[Bulk CSV Import]]), or via the per-floor bulk import dialog.
9. **Invite users** — in *Admin → Users* or by letting them log in via SSO.
10. **(Optional) Create access groups** to restrict certain buildings or
    floors to certain teams — see [[Users Groups and Permissions]].

## What a regular user sees

Once assets are set up, an ordinary user's flow is:

1. Sidebar → **Buildings** → expand a building → click a floor.
2. The floor plan renders with asset markers over the plan. Each marker is
   coloured by its zone and labelled with the asset name.
3. Hover a marker to see the status for the selected date:
   *available / mine / booked / queued / promoted / restricted / assigned / disabled / zone conflict*.
4. Click an available asset → pick a time range → **Book**.
5. If the asset is already booked, click **Join Queue** instead. You'll be
   notified if it frees up and have 2 hours to claim it.
6. Confirmed bookings appear under **My Bookings**, and can be cancelled from
   there.

See [[Booking and Queue]] for the full breakdown of what each status means and
how queues work.

## Next

- [[Buildings and Floors]] — creating your first building and uploading a plan.
- [[Users Groups and Permissions]] — role hierarchy, groups, access restrictions.
- [[Configuration Reference]] — every env var, grouped by service.
