# 00 — Product Requirements Document (PRD)

## 1. One-line pitch
**Fetcha** is a restaurant food-ordering + delivery app for **Warri, Nigeria**, where
restaurants need **no app or tablet** — every paid order arrives as a **WhatsApp
message**, ops drive the kitchen flow from a console, and Fetcha couriers deliver.

## 2. Problem
Warri has hungry customers and great kitchens but no dominant local delivery platform.
Existing platforms demand restaurant-side apps, tablets, and onboarding that small
Warri kitchens won't adopt. Restaurants *do* all run WhatsApp.

## 3. The wedge
Zero restaurant-side software:
- We photograph the menu and load it into the catalogue for them.
- Orders arrive on the restaurant's **WhatsApp** (prefilled wa.me message with a short
  order code, items, address, and "PAID via Fetcha ✅").
- They reply "confirmed" in chat; the **Fetcha ops team** mirrors that in the admin
  console, which drives courier dispatch.

## 4. Users
- **Customer** (Flutter app): browse Warri restaurants → menu → cart → Paystack →
  WhatsApp handoff → live tracking.
- **Courier** (Flutter app): KYC onboarding → go online → claim ready orders →
  pick up → deliver → earnings.
- **Ops** (web console): restaurant/menu management, the live orders board
  (advance statuses as restaurants reply on WhatsApp), courier verification,
  refunds/disputes/payouts.
- **Restaurant**: WhatsApp only. No software.

## 5. Money (all kobo, NGN)
- Customer pays at checkout: `subtotal + delivery_fee + service_fee` (Paystack).
- `subtotal` → restaurant (settled manually for MVP).
- `delivery_fee` → courier minus commission (`commission_rates`, basic 10%).
- `service_fee` (₦200 seed) + delivery commission → Fetcha.
- Delivery fee: `base ₦500 + ₦120/km, floor ₦600` (DeliveryPricing, ops-editable).

## 6. Order lifecycle (the state machine — docs/07 pattern)
`pending_payment → placed → confirmed → preparing → ready → picked_up → delivered`
- `placed` on Paystack webhook success (wa.me link goes live).
- `confirmed/preparing/ready` set by **ops** after the restaurant replies on WhatsApp.
- `ready` broadcasts the job to nearby online couriers; **first claim wins**.
- `picked_up/delivered` set by the assigned courier.
- Customer may cancel until `confirmed`; ops may cancel any non-terminal order.
- Unpaid checkouts expire after 30 min (`checkout_ttl_seconds`).

## 7. MVP scope
IN: catalogue + browse/search, cart/checkout, Paystack, wa.me handoff, ops board with
realtime, courier dispatch/claim/tracking, two-way ratings, disputes/refunds, courier
payout batches, marketing site with restaurant-signup leads.
OUT (later): restaurant self-serve portal, Meta WhatsApp Cloud API (auto-messaging),
promotions/loyalty, multi-city, Paystack split settlements to restaurants, scheduled orders.

## 8. Success criteria (MVP)
A real Warri customer can order from a seeded restaurant, the restaurant receives a
correct WhatsApp order without owning any software, a courier delivers it, and every
kobo of the split is visible in the ledger.
