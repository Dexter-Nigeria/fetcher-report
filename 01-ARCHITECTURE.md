> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 01 — System Architecture

Stack mirrors **Pot of Food**: Flutter apps, a Django + Django Ninja API, Firebase (auth/push/crash), Paystack, PostgreSQL/PostGIS. The ride-hailing-specific addition is a **realtime layer (Django Channels + Redis)** for the bidding loop and live location, plus **Celery** for background jobs.

## 1. High-level shape

```mermaid
flowchart TB
  subgraph Clients
    C[Customer App\nFlutter]
    R[Rider App\nFlutter]
    A[Admin Dashboard\nReact + Vite]
    M[Marketing Site\nReact / Next]
  end

  subgraph Backend [Django]
    API[Django Ninja\nREST API]
    WS[Django Channels\nWebSockets]
    CEL[Celery workers\nbackground jobs]
  end

  PG[(PostgreSQL + PostGIS)]
  RD[(Redis\nchannel layer + broker + cache)]
  FB[Firebase\nAuth · FCM · Crashlytics]
  PS[Paystack]
  GM[Google Maps Platform]

  C -->|REST| API
  R -->|REST| API
  A -->|REST| API
  M -->|static + forms| API
  C <-->|WebSocket| WS
  R <-->|WebSocket| WS
  API --> PG
  WS --> RD
  CEL --> RD
  API --> PG
  CEL --> PG
  API --> PS
  PS -->|webhook| API
  C --> FB
  R --> FB
  API --> FB
  C --> GM
  R --> GM
```

## 2. Why this stack
- **Same as POF** → the team (Emmanuel on backend, Isaac as lead) already ships Flutter + Django + Firebase + Paystack. No new learning curve.
- **Django Ninja** gives fast, typed, async-capable REST with auto OpenAPI docs — we generate Dart and TS clients from that schema so contracts never drift.
- **Django Channels + Redis** provides the WebSocket realtime the bidding loop needs (broadcast offers to drivers, stream responses to riders, live driver location). Redis also serves as the Celery broker and cache.
- **PostgreSQL + PostGIS** handles "drivers near me" geo-queries natively.
- **Firebase Auth** = phone OTP (same as POF); **FCM** = push when apps are backgrounded; **Crashlytics** = crash reporting (POF already does this).
- **Flutter** = one codebase per app, great on cheap Android, mature maps + background-location plugins.

> NG SMS note: Firebase Phone Auth can be costly/flaky in Nigeria. Keep **Termii** (or Africa's Talking) as a drop-in SMS-OTP fallback behind the same auth interface.

## 3. Repo layout (monorepo)

```
orbit-ride/
├── CLAUDE.md
├── docs/
├── backend/                         # Django project
│   ├── orbit/                       # settings, asgi.py (Channels), celery.py, urls
│   ├── apps/
│   │   ├── accounts/                # users, drivers, KYC, Firebase token verify
│   │   ├── rides/                   # rides, stops, state machine
│   │   ├── offers/                  # offers, responses, matching
│   │   ├── pricing/                 # pricing_rules, fare calc
│   │   ├── payments/                # Paystack init + webhook, ledger
│   │   └── realtime/                # Channels consumers + routing
│   ├── manage.py
│   └── requirements.txt
├── apps/
│   ├── customer/                    # Flutter
│   └── rider/                       # Flutter
├── web/
│   ├── admin/                       # React + Vite (ops console)
│   └── marketing/                   # React/Next (public site)
└── shared/
    ├── openapi.json                 # generated from Ninja
    └── clients/                     # generated Dart + TS API clients
```

Flutter app internal structure (both apps): `lib/{core,data,domain,features}` with a repository layer wrapping the generated API client + a WebSocket service.

## 4. How the bidding loop flows through the system

```mermaid
sequenceDiagram
  participant Cust as Customer (Flutter)
  participant API as Django Ninja
  participant WS as Channels (Redis)
  participant DB as Postgres
  participant Drv as Rider apps (nearby)

  Cust->>API: POST /fares/quote (pickup, dropoff, type)
  API-->>Cust: suggested fare
  Cust->>API: POST /offers (price, type, route)
  API->>DB: insert ride(searching) + offer
  API->>WS: broadcast offer to nearby drivers
  WS-->>Drv: new offer (also FCM push if backgrounded)
  Drv->>API: POST /offers/{id}/respond (accept|counter, eta)
  API->>DB: insert offer_response
  API->>WS: push response to customer
  WS-->>Cust: driver row (Accepts / Counter)
  Cust->>API: POST /rides/{id}/book (response_id)
  API->>DB: ride=accepted, assign driver, reject others (atomic)
  API->>WS: notify chosen driver + release others
  WS-->>Drv: booked / offer closed
```

## 5. Realtime design (Django Channels)
WebSocket consumers + group names:
- `driver_<driver_id>` — a driver's inbox for broadcast offers.
- `offer_<ride_id>` — customer subscribes to driver responses for their open offer.
- `ride_<ride_id>` — both parties: ride status + live driver location during the trip.
- Driver app sends location frames over its socket while online/on-trip; server fans the on-trip ones to `ride_<ride_id>` (throttled). Backgrounded clients get FCM pushes for the important events.
- Always design for reconnect: on resubscribe, the client does one REST fetch of current ride state, then resumes the stream.

## 6. Background jobs (Celery + Redis)
- `expire_offers` (beat, ~every 15s): expire stale offers/rides, notify riders to re-offer.
- `cleanup_stale_drivers`: mark drivers offline if location too old.
- `payout_batch`: scheduled driver payouts.
- Paystack reconciliation retries.

## 7. Environments & secrets
- `dev`, `staging`, `prod` (separate Django settings + DBs + Firebase projects).
- Secrets in env (django-environ) / secret manager, never in client bundles:
  `PAYSTACK_SECRET_KEY`, `PAYSTACK_PUBLIC_KEY`, `GOOGLE_MAPS_API_KEY` (separate restricted keys per platform), `FIREBASE_*`, `DATABASE_URL`, `REDIS_URL`, `DJANGO_SECRET_KEY`.
- Hosting: same approach as POF's Django backend (e.g. Render/Railway/DO/AWS) + managed Postgres + managed Redis.

## 8. Security baseline
- Auth = Firebase phone OTP; client sends Firebase ID token; Django verifies it (Firebase Admin SDK) and issues/uses its own session/JWT for API + WebSocket auth.
- **Object-level permissions** in Django: riders see only their rides; drivers only assigned/own; admin via staff role. (This replaces Supabase RLS.)
- All money math server-side; clients never compute/write fares, commission, or payments.
- Paystack webhook signature verified (HMAC-SHA512) before trusting events.
- Google Maps keys restricted by platform + API + bundle id/referrer.
- WebSocket connections authenticated; consumers authorize group membership per ride/driver.