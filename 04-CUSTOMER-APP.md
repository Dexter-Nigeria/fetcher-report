> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 04 — Customer App Spec (Flutter)

Built from your screenshots. Bottom nav: **Ride** | **Account** (drop the floating dev toolbar from the prototype — that was the builder UI).

## Screen list
1. Onboarding / Phone OTP
2. Home — "Where to today?"
3. Set destination & stops
4. Choose ride + set offer
5. Drivers near you (responses)
6. Driver en route (tracking)
7. In trip
8. Payment (Paystack)
9. Trip complete + rate
10. Account / history / saved places

---

## 1. Onboarding / OTP
- Enter `+234` phone → OTP → verify → name (first time).
- Location permission primer (why we need it).
- Store the FCM token on the user/driver record (Firebase Cloud Messaging).

## 2. Home — "Where to today?"  (screenshot 1)
- Purple gradient header: brand dot + "ORBIT RIDE", "Where to today?", subtitle "Set your price. Drivers accept what works."
- Google map with current-location pin (A).
- Two fields: **Current location** (auto, editable) + **"Where to? (e.g. Lekki Phase 1)"**.
- **+ Add stop (₦300)** link.
- **Choose a ride** grid: Okada / Orbit Car / Dispatch / Towing — each card shows icon, name, "X min away", and a quote (greyed until destination set). Selected card = purple border.
- Bottom nav: Ride / Account.

Behavior: before a destination is set, show **base/illustrative quotes**; after destination set, call `compute-fare` and show real per-type quotes.

## 3. Set destination & stops  (screenshot 5)
- Google Places autocomplete for destination + stops.
- After route resolves: show **distance + duration** chip ("14.6 km · 22 min drive").
- Re-render quotes per service type.
- Dispatch selected → expand fields: sender name, recipient name + phone, item description.
- Towing selected → expand fields: vehicle make/model, condition, "can it roll?".

## 4. Choose ride + set offer  (screenshots 2 & 5)
- Service grid (as above), selected highlighted.
- **"Your offer"** card:
  - "Suggested ₦5,910", badge **"Negotiable"**.
  - Big editable amount with **– / +** steppers (step e.g. ₦100/₦200). Shows "Matches suggested" / "Below suggested" / "Above suggested" hint.
  - Allow typing a custom amount.
  - **"Send offer to drivers →"** primary gradient button → calls `create-offer`.
- After send: transition to the responses list; start a countdown to `expires_at`.

## 5. Drivers near you  (screenshot 2 lower half)
- Live list, each row: avatar initial, name, ⭐ rating · trips · ETA, and the response:
  - **"Accepts"** (green) + **Book** button (your price).
  - **"Counter ₦6,010"** → tappable to accept the counter (or leave it).
- Rows stream in via realtime on `offer:{ride_id}`; sort by best (price asc, then ETA, then rating).
- Empty/timeout state: "No drivers yet — raise your offer?" with quick re-offer.
- Tapping **Book** → `book-driver` → go to tracking.

## 6. Driver en route  (screenshots 3 & 4)
- Map with route, driver marker moving, pickup (A) / drop (B).
- Card: **"DRIVER EN ROUTE — 23 min"**, **Cancel** button.
- Driver row: name, ⭐ rating · trips · vehicle · plate (e.g. Toyota Corolla · LAG-241-XR), **call** button (device dialer; masking later).
- **Stops** card: list of stops, "₦300 per stop", + Add stop.
- **Fare** card + **"Pay with Paystack"** (payment can be at end; see roadmap) showing channels: Cards · Bank transfer · USSD · Opay · GTBank · Access · Zenith · Wema.
- Status updates via `ride:{ride_id}`: arriving → arrived → in_progress.

## 7. In trip
- Live map, ETA to destination, fare, driver/plate, call. Cancel disabled or fee-bearing once moving.

## 8. Payment (Paystack)  (screenshot 4 shows the not-configured error to fix)
- On completion (or pre-trip if you choose prepay), `paystack-init` → open Paystack checkout (web view / SDK).
- Listen for completion, but **trust the webhook** for final state; poll `payments` until `paid`.
- Handle the "PAYSTACK_SECRET_KEY not set" case → that's a backend env fix, surfaced as a friendly retry, never a raw error toast.

## 9. Trip complete + rate
- Receipt: fare breakdown (base, distance, stops, total), driver, route.
- Rate driver 1–5 + optional comment → `ratings`.

## 10. Account
- Profile, saved places (home/work), trip history + receipts, payment methods, help, logout.

## State & data (Flutter)
- State management: **Riverpod** (or Bloc) for the active-ride machine mirroring server `ride_status`.
- Networking: generated Dart API client (from Ninja OpenAPI) + a `WebSocketService` wrapping `web_socket_channel` for `ride_`, `offer_`, `driver_` groups.
- Maps: `google_maps_flutter` + `google_polyline_algorithm`; `geolocator`/`geocoding` for location & Places.
- Auth: `firebase_auth` (phone OTP); `firebase_messaging` (FCM); `firebase_crashlytics`.
- Payments: open Paystack checkout via the Flutter Paystack package or a WebView on `authorization_url`; confirm via webhook-backed polling of `GET /payments/{ride_id}`.
- Subscribe/unsubscribe to WS groups per screen; dispose on widget teardown.
- Never hold money-related state as truth on device; always reflect server.

## Edge cases to handle
- No drivers respond before TTL → re-offer flow.
- Driver cancels after booking → re-broadcast automatically, notify rider.
- Lost connection → reconnect to `ride:{ride_id}`, resync status.
- Destination same as pickup / unserviceable city → block with message.