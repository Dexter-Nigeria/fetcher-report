> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 08 — Design System

Derived from the prototype screens. Orbit Ride's identity is a **violet/purple gradient** with clean rounded cards on near-white. (This is its own brand — not POF's red/yellow/teal.)

## Color tokens
> Approximate from screenshots; tune to final brand. Define once in `/packages/brand`.

| Token | Hex (approx) | Use |
|---|---|---|
| `primary` | `#7C3AED` | brand violet, buttons, active state |
| `primary-600` | `#6D28D9` | gradient end / pressed |
| `primary-400` | `#A78BFA` | accents, selected borders |
| `gradient` | `linear-gradient(135deg, #7C3AED, #A855F7)` | header, primary buttons |
| `surface` | `#FFFFFF` | cards |
| `bg` | `#FAF8F5` / `#F6F4FB` | app background (warm off-white in shots) |
| `field` | `#F2EFFB` | input pills |
| `text` | `#1A1626` | primary text |
| `text-muted` | `#6B7280` | secondary text |
| `success` | `#16A34A` | "Accepts" |
| `border` | `#ECE9F5` | card outlines |
| `negotiable-badge` | bg `#EDE7FC`, text `#6D28D9` | "Negotiable" pill |

## Typography
- The prototype reads as a clean geometric sans. Use **Inter** (or **Public Sans** if standardizing across your products) for both apps and admin.
- Scale: display 28–32 (screen titles like "Where to today?"), h2 20–22 ("Choose a ride"), body 15–16, caption 12–13, big-fare numeral ~34 bold.

## Core components (build in `/packages/ui`)
- **GradientHeader** — violet gradient block with brand dot + title + subtitle.
- **FieldPill** — rounded location input with leading icon (pin / arrow).
- **ServiceCard** — icon, name, "X min away", quote; selected = `primary-400` border + light fill. (Okada=bike icon, Car, Dispatch=truck, Towing=wrench.)
- **OfferCard** — "Your offer", suggested line, Negotiable badge, big amount with – / + steppers, primary CTA.
- **DriverRow** — avatar initial (violet circle), name, ⭐ rating · trips · ETA, right side = "Accepts"+Book or "Counter ₦X".
- **PrimaryButton** — full-width gradient pill ("Send offer to drivers →", "Pay with Paystack").
- **StatusCard** — "DRIVER EN ROUTE — 23 min" with Cancel.
- **MapView** wrapper — markers A/B, route polyline (violet), driver marker.
- **BottomNav** — Ride / Account (icons).

## Layout language
- Rounded cards (radius ~16–20), soft shadows, generous padding, pill-shaped inputs and buttons.
- Map sits under the gradient header on home; sheets/cards stack below.
- One primary gradient CTA per screen; everything else secondary/ghost.

## Iconography
Simple line icons (Lucide). Service icons match shots: bike, car, box-truck, wrench.

## Money formatting
Always display `₦` + thousands separators, no decimals for whole naira (₦5,910). Store kobo; format at the view layer only.

## Assets to produce
App icon + splash (violet), service-type icons, marker pins (A pickup, B drop, car/bike/truck driver markers), empty-states, Paystack channel logos strip.