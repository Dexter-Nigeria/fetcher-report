# 02 — Data Model (source of truth)

> These map to **Django models** (PostgreSQL + PostGIS via `django.contrib.gis`).
> Enums below = Django `TextChoices`. `geography(Point,4326)` = `PointField(geography=True)`.
> If code and this doc disagree, one of them is wrong — reconcile, don't diverge.
> Money is **kobo** (BigInteger). Fresh schema as of the Fetcha pivot (DB: `fetcha`).

## Enums
```sql
order_status   : 'pending_payment' | 'placed' | 'confirmed' | 'preparing' | 'ready'
               | 'picked_up' | 'delivered' | 'cancelled' | 'expired'
payment_status : 'pending' | 'paid' | 'failed' | 'refunded'
payout_status  : 'pending' | 'processing' | 'paid' | 'failed'
dispute_status : 'open' | 'investigating' | 'resolved' | 'rejected'
courier_status : 'pending' | 'approved' | 'rejected' | 'suspended'
doc_type       : 'license' | 'vehicle_reg' | 'insurance' | 'profile_photo' | 'vehicle_photo'
city           : 'warri' (extend later)
```

## Tables

### users  (`apps/accounts`)
| id uuid pk | phone text unique null (+234…, OTP users) | firebase_uid text unique null | full_name | email text unique null (email/SSO login) | avatar_url | default_city | fcm_token | is_active | is_staff | created_at |
> Identity resolution on login: firebase_uid → email → phone (account-linking).

### couriers
| id uuid pk | user_id 1:1 | status courier_status | vehicle_make/model/color | plate_number | rating_avg dec(2,1) | deliveries_count | commission_tier ('basic' 10% / 'growth' 15%) | is_online bool | current_location geography null (GiST) | location_updated_at | review_note / reviewed_at / reviewed_by (verification audit) | created_at |

### courier_documents
| id | courier_id fk | doc_type | file (media kyc/) | verified bool | reviewed_by | created_at |

### restaurant_leads  (marketing-site signups)
| id | business_name | contact_name | phone | city | message | created_at |

### restaurants  (`apps/restaurants`)
| id uuid pk | name | description | cuisine text | city | address | location geography | **whatsapp_number** (wa.me target) | phone | logo image null | opening_hours jsonb | is_open bool (taking orders now) | is_active bool (listed) | rating_avg | orders_count | prep_time_min | created_at |

### menu_items
| id | restaurant_id fk | category text (groups the menu) | name | description | price int(kobo) | image null | available bool | position | created_at |

### orders  (`apps/orders`)
| id uuid pk | **code** text unique (FT-XXXXX, for WhatsApp/support) | customer_id fk | restaurant_id fk | courier_id fk null | status order_status | city | dropoff_address | dropoff_location geography | distance_m / duration_s (restaurant→dropoff) | subtotal | delivery_fee | service_fee | total | note | placed_at | paid_at | confirmed_at | ready_at | picked_up_at | delivered_at | cancelled_at | cancel_reason |
> `total = subtotal + delivery_fee + service_fee`, all server-computed.

### order_items
| id | order_id fk | menu_item_id fk null (SET_NULL) | name snapshot | unit_price snapshot | qty | note |
> Snapshots make history immune to menu edits.

### order_events  (immutable audit / timeline)
| id | order_id fk | type (status_change/payment/dispatch/flag/dispute/refund) | actor (customer/courier/ops/system/admin) | data jsonb | created_at |

### ratings
| id | order_id fk | rater_id | ratee_id | stars 1–5 | comment | created_at | unique (order, rater) |
> Two-way (customer↔courier). Restaurant ratings: later.

### disputes / dispute_notes
| dispute: id | order_id fk | raised_by | subject | description | status | resolution | assigned_to | timestamps | resolved_by |
| note: id | dispute_id fk | author | body | created_at |

### payments  (`apps/payments`)
| id | order_id 1:1 | amount (= order.total) | status | provider 'paystack' | paystack_reference unique | channel | **delivery_fee_gross** | **commission** (service_fee + delivery cut) | **courier_net** | **restaurant_net** (= subtotal) | paid_at | raw jsonb | payout_id fk null |
> Webhook (`charge.success`) is the source of truth; it computes the split and
> transitions the order to `placed`. Dev: DEBUG + no key → autopay on init.

### payout_batches / payouts
| batch: id | created_by | status payout_status | total_amount | reference | note | created_at | paid_at |
| payout: id | batch_id fk | courier_id fk | amount (Σ courier_net) | status | paid_at |
> A run groups PAID payments with `payout_id IS NULL` by courier; stamped so never paid twice.

### delivery_pricing  (`apps/pricing` — NEVER hardcode fees)
| id | city | base_fee | per_km | min_fee | active | unique(city) where active |
> `fee = round(max(min_fee, base_fee + per_km·km), fee_round_kobo)`.

### app_config  (key/value tunables)
`serviceable_cities, service_fee_kobo, fee_round_kobo, dispatch_radius_m,
dispatch_radius_widen_m, max_couriers, commission_rates, checkout_ttl_seconds,
location_throttle_s`

## Access control
- Customers: own orders/payments/ratings. Couriers: own profile/documents, assigned
  orders, ready-order pool. Restaurants/menus: public read; **all writes staff-only**.
- All money-touching writes go through server-side services; every status change goes
  through `apps/orders/transitions.py`.

## Indexing notes
- GiST on `couriers.current_location`; partial index on `couriers.is_online`.
- `orders(status)`; `payments(paystack_reference)` unique.

## Seed data
`manage.py seed_admin` (staff +2340000000000/admin12345) and `manage.py seed_warri`
(3 restaurants + menus, Warri delivery pricing, app_config defaults, a demo online courier).
