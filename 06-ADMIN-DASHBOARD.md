> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 06 — Admin / Ops Dashboard Spec (React + Vite)

This is "the front end" (part #2). A web console for the Orbit team to run the platform. Admin auth (separate role; service-role access server-side). Reuse brand tokens from `/packages/brand`.

## Sections / pages

### 1. Dashboard (home)
KPIs: rides today, GMV (₦), completed vs cancelled, acceptance rate, avg time-to-match, online drivers now, new signups. Simple charts (last 7/30 days).

### 2. Driver verification queue  (highest-value MVP page)
- List of `drivers` with `status='pending'`.
- Open a driver → view uploaded docs (license, vehicle reg, insurance, photos) from Storage.
- **Approve** / **Reject** (with reason) → `verify-driver`. On approve, driver can go online.
- Filters: city, service type, date.

### 3. Live rides
- Map + table of active rides (searching / accepted / in_progress).
- Click a ride → detail with full **timeline** from `ride_events`, driver/rider, fare, route, current status. Ability to flag/cancel/intervene.

### 4. Users & drivers
- Searchable tables. View profile, trip history, ratings. Suspend/ban. Reset.

### 5. Pricing rules
- CRUD on `pricing_rules` per **city × service type**: base_fare, per_km, per_min, min_fare, stop_fee, surge.
- Live "fare preview" calculator using a sample route.
- Never edit fares in code — only here.

### 6. Finance
- Transactions ledger (Paystack references, channel, status).
- Commission collected; driver net; payout batches + status.
- **Refunds** (`refund` endpoint) with reason + audit.

### 7. Disputes / support
- Tickets tied to rides; notes; resolution; link to refund.

### 8. Config
- `app_config` tunables: offer TTL, match radius, location throttle, commission tiers, serviceable cities.

## Build notes
- React + Vite + TypeScript + Tailwind; talks to the **Django Ninja API** via the generated TS client.
- Admin auth = staff Django accounts (Firebase or Django login for staff); gate every action by role; log admin actions to `ride_events` / an `admin_audit` log.
- Tables with server-side pagination/filter; don't load everything.
- All money read-only display in ₦ (convert from kobo at the view layer).
- Live rides map can subscribe to the same WebSocket groups (read-only) or poll `/admin/rides/live`.
- Never expose privileged keys in the browser bundle; privileged actions go through authenticated admin endpoints.