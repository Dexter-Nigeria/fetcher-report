> **LEGACY — describes Orbit Ride (pre-pivot).** This codebase is now **Fetcha** (see CLAUDE.md, 00-PRD, 02-DATA-MODEL, 09-ROADMAP). Structural patterns still apply; domain specifics do not.

# 10 — Marketing Website Spec

Public site at the Orbit domain. Two jobs: **convert riders to download the app** and **recruit drivers**. React + Vite (or Next.js for SEO/SSR — prefer Next if organic search matters). Reuse `/shared/brand` tokens (`08-DESIGN-SYSTEM.md`).

## Pages
1. **Home / Landing**
   - Hero: violet gradient, "Set your price. Drivers accept what works.", App Store + Google Play buttons.
   - How it works (3 steps: name your price → drivers respond → ride).
   - The four services (Okada, Car, Dispatch, Towing) as cards.
   - Coverage (Abuja now, Lagos next), trust (verified drivers, Paystack), social proof.
   - Footer: links, socials, contact.
2. **For Drivers** (recruitment)
   - "Earn on your terms — accept the jobs and prices that work."
   - Requirements (vehicle, documents), earnings explainer, commission tiers.
   - **Driver sign-up CTA** → app download or a lead form (`POST /api/v1/leads` or similar) that lands in the backend / a sheet. (Note: like POF's vendor landing, wire the form to a real backend endpoint — don't leave it inert.)
3. **Services** — deeper pages per service type (esp. Dispatch & Towing, which are differentiators).
4. **Cities** — coverage + per-city pages for SEO.
5. **Legal** — Terms, Privacy, driver agreement.
6. **Support / FAQ / Contact.**

## Build notes
- Mobile-first; fast on Nigerian networks (optimize images, lazy-load).
- Real app-store links: reuse the pattern from POF's site.
- SEO: per-city + per-service pages, metadata, sitemap.
- Analytics (PostHog/GA) on download clicks and driver-form submits.
- Any form must hit a real backend endpoint and validate server-side.