> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 05 — Rider (Driver) App Spec (Flutter)

The driver-side app. Priorities: fast offer response, reliable background GPS, low battery/data use, works on cheap Android.

## Screen list
1. Driver signup + KYC
2. Verification pending
3. Home / Go online
4. Incoming offer (accept / counter)
5. Booked → navigate to pickup
6. Trip in progress (+ stops / dispatch / towing)
7. Trip complete
8. Earnings
9. Account

---

## 1. Driver signup + KYC
- Phone OTP (same auth). Then driver profile:
  - Personal: name, photo.
  - Service types they offer (multi-select): okada / car / dispatch / towing.
  - Vehicle: make, model, color, plate.
  - Upload docs → `driver_documents`: license, vehicle reg, insurance, vehicle photo.
- Submit → `drivers.status = 'pending'`.

## 2. Verification pending
- "We're reviewing your documents." Show checklist + status per doc.
- Push notification when approved/rejected (with reason).

## 3. Home / Go online
- Big **Online / Offline** toggle. Online → start background location updates (throttled, `location_throttle_s`), publish to `current_location`.
- Show today's snapshot: trips, earnings, acceptance rate.
- Service-type filter (which pools to receive offers for).
- Map of self position.

## 4. Incoming offer  (the core driver moment)
- Realtime push on `driver:{driver_id}`: card slides up with:
  - Pickup area + distance to pickup, drop area, est. trip distance/time.
  - Rider's offered **amount** + service type.
  - Dispatch/towing extra info if relevant.
  - Countdown to offer expiry.
- Two actions:
  - **Accept** → `driver-respond(accept, eta_s)`.
  - **Counter** → stepper to propose higher amount (must be > offer) + `eta_s` → `driver-respond(counter, …)`.
- After responding: "Waiting for rider…" state. If rider books someone else / offer expires → card dismisses ("Offer closed").
- Driver can keep receiving other offers while one is pending (configurable).

## 5. Booked → navigate to pickup
- On `book-driver`: full-screen "You're booked!" → rider name, pickup, agreed fare.
- **Navigate** (deep-link to Google Maps or in-app route).
- Status buttons drive `ride-transition`: **Arriving** → **Arrived (I'm here)**.
- Call rider (device dialer).

## 6. Trip in progress
- **Start trip** → `in_progress`. Live route to dropoff; handle stops in sequence (mark each reached).
- **Dispatch**: show recipient details; capture **proof of delivery** (photo + optional code) before complete.
- **Towing**: checklist (vehicle secured, condition noted) before complete.
- **Complete trip** → `completed`: server finalizes fare, commission, driver_net, increments trips.

## 7. Trip complete
- Show fare, commission, **your net**. Rate the rider (1–5). Back to Home (still online).

## 8. Earnings
- Today / week / all-time: gross, commission, net, trips. Payout status + history. Commission tier (basic 8% / growth 15% — values from config).

## 9. Account
- Profile, vehicle, documents (re-upload on expiry), commission tier, support, logout.

## Technical notes (driver-specific, important)
- **Background location** is the hardest part: use `flutter_background_geolocation` (or `geolocator` + a foreground service / `flutter_foreground_task` on Android) to keep GPS alive when backgrounded. Throttle by movement; stop when offline; buffer pings offline and flush on reconnect; send over the WebSocket (REST `/drivers/location` as fallback).
- **Battery & data:** coarse updates when idle, finer when on a trip; compress payloads.
- **Offer latency:** keep the incoming-offer card render instant; prefetch nothing heavy.
- **Push:** `firebase_messaging` so offers arrive as FCM push when the app is backgrounded; tapping opens the offer card.
- **Reliability:** if a permission/plugin fails, degrade gracefully and tell the driver plainly. `firebase_crashlytics` for crash reports (as in POF).
- **Concurrency:** if two drivers both try to be booked, server `book` is atomic — the loser sees "Offer closed."
- State management: Riverpod/Bloc; same generated Dart API client + `WebSocketService` as the customer app.
- Store FCM token on the `drivers` record.

## Edge cases
- Driver goes offline mid-search → stop receiving offers, keep any active trip.
- Driver cancels after booking → ride re-broadcasts; possible penalty to acceptance rate.
- GPS lost → last-known location + warning; rider sees "locating driver."
- Document expired → block going online until re-uploaded.