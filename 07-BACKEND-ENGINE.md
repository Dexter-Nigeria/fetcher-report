> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 07 — Backend Engine (the hard part)

The four pieces of logic that make Orbit work: **pricing**, **negotiation/offer lifecycle**, **matching/broadcast**, and the **ride state machine** — plus realtime, payments and payouts. Implement as Django services (plain Python service functions called by Ninja views), with **Channels** for realtime and **Celery** for jobs. Keep all of it server-side.

---

## 1. Pricing
**Suggested fare is an anchor, not a fixed price.** Read from `pricing_rules` (never hardcode).

```python
km   = distance_m / 1000
mins = duration_s / 60
fare = base_fare + per_km * km + per_min * mins
fare = max(fare, min_fare)
fare = round_to_nearest(fare, 1000)   # nearest ₦10 (kobo)
total = fare + stops_count * stop_fee
```
- One active rule per (city, service_type).
- `surge_multiplier` reserved for later (default 1.0).
- `POST /fares/quote` returns one quote per service type so the grid shows all four.
- Optional anti-lowball floor (e.g. offer ≥ 60% of suggested) via `app_config` — keep configurable.

---

## 2. Negotiation / offer lifecycle

```mermaid
stateDiagram-v2
  [*] --> open: POST /offers
  open --> matched: POST /rides/{id}/book
  open --> expired: TTL passes (no booking)
  open --> cancelled: rider cancels search
  matched --> [*]
  expired --> [*]
  cancelled --> [*]
```

Rules:
- One **open** offer per ride. `expires_at = now + app_config.offer_ttl_seconds` (e.g. 90s).
- Driver responses are `accept` or `counter`; `counter.amount` **must be >** `offer.amount`. One response per driver per offer (unique constraint; updatable).
- Responses are `pending` until the rider acts.
- **Booking sets the price**: `final_fare = chosen response.amount`. Chosen→`chosen`, siblings→`rejected`, offer→`matched`, ride→`accepted`.
- TTL with no booking → offer `expired`, ride `expired`; prompt rider to re-offer (usually higher). Re-offer = new offer row on the same ride (keep history).
- **Sorting for the customer:** amount asc, then eta_s asc, then rating desc. Show accepts + counters together, clearly labeled.

---

## 3. Matching / broadcast

On `POST /offers`:
```sql
-- nearby eligible drivers (GeoDjango / PostGIS)
SELECT * FROM drivers
WHERE status='approved' AND is_online=true
  AND service_type = ANY(service_types)
  AND ST_DWithin(current_location, :pickup, :match_radius_m)
ORDER BY ST_Distance(current_location, :pickup)
LIMIT :max_drivers;   -- e.g. 15
```
GeoDjango equivalent: `Driver.objects.filter(status='approved', is_online=True, current_location__dwithin=(pickup, D(m=radius))).annotate(dist=Distance('current_location', pickup)).order_by('dist')[:max_drivers]`.

Then for each candidate: `channel_layer.group_send("driver_<id>", offer_payload)` **and** FCM push (covers backgrounded apps). Driver responses fan back to `offer_<ride_id>`.

Tunables in `app_config`: `match_radius_m` (start 4000), `max_drivers`, `offer_ttl_seconds`.
**Widening:** if zero candidates, widen radius once before declaring "no drivers."
**Concurrency:** booking runs in a `transaction.atomic()` with `select_for_update()` on the ride; first wins, others 409 → "Offer closed."

> Start with this inside Django request/Channels. Only split matching into a separate worker if fan-out volume demands it — the data model doesn't change.

---

## 4. Ride state machine (the spine)

All status changes go through the `transition` service. No ad-hoc updates anywhere.

```mermaid
stateDiagram-v2
  [*] --> searching: POST /offers
  searching --> accepted: book
  searching --> expired: offer TTL
  searching --> cancelled: rider cancels
  accepted --> arriving: driver to pickup
  arriving --> arrived: driver at pickup
  arrived --> in_progress: start trip
  in_progress --> completed: complete
  accepted --> cancelled: either cancels (maybe fee)
  arriving --> cancelled: either cancels (maybe fee)
  arrived --> cancelled: either cancels (maybe fee)
  completed --> [*]
  cancelled --> [*]
  expired --> [*]
```

Allowed transitions (reject anything else with 409):
| from | to | who |
|---|---|---|
| searching | accepted | system (book) |
| searching | expired | system (Celery) |
| searching | cancelled | rider |
| accepted | arriving | driver |
| arriving | arrived | driver |
| arrived | in_progress | driver |
| in_progress | completed | driver |
| accepted/arriving/arrived | cancelled | rider or driver |

Implement as an explicit `ALLOWED = {from: {to,...}}` dict in `apps/rides/services.py`. Each transition writes a `ride_events` row. On **completed**: finalize fare, compute commission + driver_net, `trips_count += 1`, open `payments`, broadcast to `ride_<id>`. On **cancelled**: record reason, apply cancellation fee per policy (config), free the driver.

**Cancellation policy (configurable):** free before `arrived`; small fee after; driver cancel after booking dings acceptance rate.

---

## 5. Realtime (Channels)
- Groups per `01-ARCHITECTURE.md §5`: `driver_<id>`, `offer_<ride_id>`, `ride_<ride_id>`.
- Driver location during a trip: throttle to `location_throttle_s`; server fans to `ride_<ride_id>`; rider map interpolates.
- Authenticate the WS handshake; authorize group membership (driver can only join own `driver_` group; rider only own ride/offer groups).
- Reconnect: client GETs current ride state once (REST), then resumes the stream.

---

## 6. Payments (Paystack)
- `POST /payments/init` creates a `payments` (pending) + Paystack transaction for `final_fare + stops_fee`; returns `authorization_url`.
- Customer pays (cards/transfer/USSD/Opay/banks).
- **`/payments/paystack/webhook` is the source of truth** — verify `x-paystack-signature` (HMAC-SHA512 with secret), then on `charge.success` mark paid, store channel + raw, write `ride_events`.
- Capture timing: **MVP = pay on completion**; later = pre-authorize at booking, capture on completion.

### Commission & payouts
- `commission = round(final_fare * tier_rate)`; `tier_rate` from `drivers.commission_tier` (basic 8% / growth 15% — store in `app_config`, don't hardcode).
- `driver_net = final_fare - commission`.
- Payouts: Celery `payout_batch` job nightly/weekly into a payout ledger; status per driver. MVP can export from the finance page; automate later via Paystack Transfers.

---

## 7. Background jobs (Celery + Redis)
- `expire_offers` (beat ~15s): expire stale offers/rides, notify riders.
- `cleanup_stale_drivers`: offline drivers whose `location_updated_at` is too old.
- `payout_batch`: scheduled payouts.
- Paystack reconciliation retries for missed webhooks.

---

## 8. Get-it-right checklist for Claude Code
- [ ] Money is kobo integers end-to-end; convert to ₦ only at display.
- [ ] All fare/commission math in server services; clients never write it.
- [ ] Every status change via the transition service + a `ride_events` row.
- [ ] Booking is `transaction.atomic()` + `select_for_update()`; losers get 409.
- [ ] Counter must be > offer; reject otherwise (422).
- [ ] Paystack webhook verified before trusting payment.
- [ ] Object-level permissions on every endpoint; WS group authorization.
- [ ] WS cleanup on disconnect; reconnect resync.
- [ ] PostGIS GIST index on driver location; partial index on `is_online`.