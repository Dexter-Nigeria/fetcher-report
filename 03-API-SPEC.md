> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 03 — API Specification (Django Ninja + Channels)

Two surfaces:
1. **REST** — Django Ninja endpoints (auto OpenAPI at `/api/docs`). Generate Dart + TS clients from the schema.
2. **WebSocket** — Django Channels consumers for realtime (offers, responses, live location, ride status).

All amounts in **kobo**. All endpoints require auth (Firebase ID token → verified → Django session/JWT) unless noted. Anything touching money/matching is a server-side service; clients never compute fares or write payments.

Base path: `/api/v1`.

---

## Auth
- Client does Firebase phone OTP (or Termii fallback) → gets Firebase ID token.
- `POST /auth/session` `{ id_token }` → Django verifies via Firebase Admin SDK, creates/loads `users`, returns app JWT/session.
- `POST /auth/refresh`, `POST /auth/logout`.
- First login creates the `users` record; driver onboarding creates `drivers`.

---

## REST endpoints

### Fares
`POST /fares/quote`
```
body: { city, service_type?, pickup:{lat,lng}, dropoff:{lat,lng}, stops:[{lat,lng}] }
→ 200 { distance_m, duration_s,
        quotes: [ { service_type, suggested_fare, eta_min } ] }   // all types if service_type omitted
```
Calls Google Directions → applies `pricing_rules` → adds stops. Anchor only; rider may offer above/below.

### Offers (the negotiation)
`POST /offers`  — create ride (searching) + open offer, then broadcast.
```
body: { service_type, city, pickup:{address,lat,lng}, dropoff:{address,lat,lng},
        stops:[{address,lat,lng}], amount, dispatch_meta?, towing_meta? }
→ 201 { ride_id, offer_id, expires_at }
```
Side effects: create `rides` + `ride_stops` + `offers`; PostGIS query for nearby eligible online drivers; push to each `driver_<id>` group + FCM.

`POST /offers/{offer_id}/respond`  — driver accepts or counters.
```
body: { response_type:'accept'|'counter', amount, eta_s }
→ 200 { response_id, status:'pending' }
```
Validates: offer still `open` & not expired; driver eligible & online; counter.amount > offer.amount. Upserts `offer_responses` (unique per driver). Pushes to `offer_<ride_id>` group.

`GET /offers/{offer_id}/responses` — current responses (also streamed via WS).

### Rides
`POST /rides/{ride_id}/book` — rider chooses a responding driver.
```
body: { response_id }
→ 200 { ride_id, driver:{...public}, final_fare, status:'accepted' }
```
Atomic (`select_for_update`): ride still searching else 409; set driver_id + final_fare + status; offer→matched; chosen response→chosen, others→rejected; notify chosen driver + release others.

`POST /rides/{ride_id}/transition` — single guarded entry for status changes (driver/system).
```
body: { to:'arriving'|'arrived'|'in_progress'|'completed'|'cancelled', meta? }
→ 200 { status }
```
Enforces the state machine (`07`). On `completed`: finalize fare, compute commission/driver_net, increment trips, open payment. On `cancelled`: record reason + any fee.

`GET /rides/{ride_id}` — full ride (permission-checked: owner rider or assigned driver).
`GET /rides?role=rider|driver` — history.
`POST /rides/{ride_id}/stops` — add a stop (₦300).

### Drivers / onboarding
`POST /drivers` — create driver profile (service types, vehicle).
`POST /drivers/documents` — upload KYC (license, vehicle reg, insurance, photos) → storage.
`POST /drivers/online` `{ online: bool }` — go online/offline.
`POST /drivers/location` `{ lat, lng }` — REST fallback for location (primary path is WS).
`GET /drivers/me/earnings?range=today|week|all`.

### Payments (Paystack)
`POST /payments/init` `{ ride_id }` → `{ authorization_url, reference, access_code }` (amount = final_fare + stops_fee).
`POST /payments/paystack/webhook` — **no auth; verify `x-paystack-signature` (HMAC-SHA512)**. On `charge.success`: mark paid, store channel + raw, write ride_event. **Webhook is source of truth.**
`GET /payments/{ride_id}` — status (client polls until paid).

### Ratings
`POST /ratings` `{ ride_id, stars, comment? }`.

---

## WebSocket consumers (Channels)

Connect with auth token. Routing in `apps/realtime`.

| Endpoint | Who | Receives | Sends |
|---|---|---|---|
| `ws/driver/` | driver | broadcast offers, "you're booked", "offer closed" | location frames, accept/counter (or via REST) |
| `ws/offer/{ride_id}/` | rider | driver responses (accept/counter) live | — |
| `ws/ride/{ride_id}/` | both | ride status, live driver location | (driver) location during trip |

Server fans driver on-trip location to `ride_<ride_id>` throttled (`app_config.location_throttle_s`). On reconnect, client GETs current state once, then resumes.

---

## Admin endpoints (staff only)
- `GET /admin/verification-queue` ; `POST /admin/drivers/{id}/verify` `{decision, note}`
- `GET /admin/rides/live` ; `GET /admin/rides/{id}` (timeline from `ride_events`)
- `CRUD /admin/pricing-rules`
- `GET /admin/ledger` ; `POST /admin/payments/{id}/refund` `{amount, reason}`
- `POST /admin/users/{id}/suspend`
- `CRUD /admin/config` (`app_config`)

---

## Error conventions
JSON `{ error: { code, message } }`. 409 state conflicts (offer expired, ride already booked), 403 permission/eligibility, 422 bad counter amount, 402 payment issues, 401 auth.