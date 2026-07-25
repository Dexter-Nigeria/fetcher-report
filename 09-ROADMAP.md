# 09 — Build Roadmap (Fetcha)

The Orbit→Fetcha conversion phases. Each ends in something testable; stop and demo
between phases. (Pre-pivot Orbit phases live in git history at `orbit-ride-final`.)

## Phase F0 — Backend + docs  ✅
Domain conversion: `restaurants` app (catalogue), `orders` app (checkout math, state
machine, wa.me links, courier dispatch/claim), Driver→Courier, payments split
(restaurant/courier/platform), realtime groups, ops console API (restaurants CRUD,
orders board, verification, finance), fresh `fetcha` DB + migrations, seeds
(`seed_admin`, `seed_warri`), clients regenerated (`@fetcha/api-client`,
`fetcha_api_client`), CLAUDE.md + core docs rewritten.
**Done when:** full test suite green; curl smoke = order → pay(dev) → wa.me link →
ops advance → claim → deliver → earnings/ledger correct. (Verified.)

## Phase F1 — Admin console (ops run the show)
Warri-Red rebrand; **Restaurants** page (CRUD + menu editor); **Orders board**
(realtime via ws/admin/live, detail w/ timeline + wa.me link, advance/cancel buttons);
courier verification; metrics relabel (orders/GMV/couriers); finance intact.
**Done when:** in the browser — create a restaurant + menu item; a curl-placed order
appears live; ops advance it to ready; cancel works; payouts generate.

## Phase F2 — Customer app
Rebrand (Fetcha, red theme); home = restaurant list; restaurant/menu screen with
cart; checkout (address picker reusing places proxy + delivery quote + Paystack or
dev-autopay); order-placed screen with **“Send to restaurant on WhatsApp”**
(url_launcher); order tracking (status timeline + courier location WS). Auth/profile/
settings carry over.
**Done when:** on the sim — browse seeded restaurants → cart → pay (dev) → WhatsApp
button opens wa.me with the right text → tracking updates as ops advance.

## Phase F3 — Courier app
`apps/rider` → `apps/courier`; rebrand; onboarding/KYC (no service types); online
home receives `new_delivery` jobs → claim → picked up → delivered; earnings screen
(delivery-fee net).
**Done when:** two-sided sim run — customer orders, ops mark ready, courier claims and
delivers, customer sees it live, ledger/payout reflect courier_net.

## Phase F4 — Marketing + wrap
Fetcha landing (Warri, “restaurants: join on WhatsApp” lead form → restaurant_leads);
kill remaining Orbit references; full tests + builds; final commit “Fetcha v0.1”.

## Post-MVP backlog
Meta WhatsApp Cloud API (auto-send + restaurant reply-to-confirm), restaurant
self-serve portal, Paystack split settlements, promos, scheduled orders, multi-city,
TestFlight/Play distribution, real device GPS for couriers.
