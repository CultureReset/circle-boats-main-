# circle-boats-main-

**What it is:** the public website and owner dashboard for **Beachside Circle Boats**, a boat rental business. **What it does:** visitors see the fleet, pick a date and time slot on a live availability calendar, add extras, sign a waiver and pay by card. The owner logs in to `dashboard.html` to manage bookings, availability, inventory, the site content and more. **Status:** working static site. The last functional change was on 2026-05-13. Since then the only commits have been a README (2026-11-11) and the Vercel Web Analytics snippet (2026-11-29).

## Where it fits

This site is a tenant of the older **CyberCheck** platform, the business-network side of the product line. It is not part of the Ghost box stack.
- All booking, availability, payment-config and site data come from the CyberCheck API deployed at `cybercheck-api-database.vercel.app` (repo `cybercheck-api-database`). The business is identified by `subdomain=beachside-circle-boats`.
- The owner dashboard reads and writes a Supabase project directly.
- `cybercheck-dashboard` carries a copy of this site.
- `check-mate-/site/` holds an older copy.

## How it works

**Public pages** (`index.html`, `booking.html`, `links.html`, `checkout.html`, `confirmation.html`, `waiver-form.html`, `review.html`):
1. `js/load-site-data.js` calls `GET {API}/api/site-data` and fills in the business content.
2. Booking scripts call `/api/public/...?subdomain=beachside-circle-boats` for `fleet`, `availability`, `blackout-dates` and `hold`, which places a temporary hold on a slot. They then post to `bookings` and use `contact` for the contact form.
3. Payment: the page fetches `/api/public/payment-config` and then takes the card in one of two ways.
   - **Square** (`square.js`, then `POST /api/square/create-payment`): `checkout.html`, `links.html` and `index.html`.
   - **Stripe** (`/api/stripe/publishable-key`, then `create-payment-intent`, then `confirmCardPayment`): `index.html`.
   
   On failure the page calls `/api/public/bookings/:id/payment-failed`.
4. Waivers come from `GET /api/dashboard/waivers/template` and are posted to `/api/public/waiver`.
5. `index.html` also has:
   - an AI chat that posts to `/api/public/chat`
   - an OpenWeather forecast (`WEATHER_API_KEY` is blank in the code)
   - `tracking.js`, which sends page views and sessions to the API (`localhost:3001` in development)

`API_BASE` switches to localhost when the page itself is served from localhost.

**Owner dashboard** (`login.html` and `dashboard.html`):
1. `login.html` loads Supabase JS, `js/supabase-client.js` (project URL and anon key hard-coded) and `js/cc.js`. It also loads the Google and Facebook sign-in SDKs.
2. `dashboard.html` loads 44 external scripts. `config.js` resolves the business:
   - first from the `?user=` URL parameter, using `BUSINESS_MAP`, which maps `beachside-circle-boats` to a fixed site UUID
   - otherwise from the Supabase session, through `CC.getSession()`
   
   It then pushes the values into the shared store in `shared-data.js`.
3. `js/router.js` switches between sidebar sections by hash (`#bookings` and so on). The sections are overview, profile, bookings, availability, blackout-dates, inventory, addons, customers, coupons, reviews, waivers, waitlist, messaging, staff, locations, media, pages, site-editor, website-content, theme, seo, social, qr-codes, domain, connections, billing, analytics, publish and faq.
4. Each section's logic lives in `js/<name>.js`. Module plumbing is in `js/module-loader.js`, `js/module-registry.js` and `js/modules/core-*.js`.

## What's inside

| Path | Contents |
|---|---|
| `index.html` | Main public site (about 5,600 lines): hero, fleet, calendar, cart, Stripe and Square checkout, chat, weather. |
| `index-no-video.html`, `index-v1-backup.html` | Older, shorter copies of the home page (2,621 and 1,714 lines). They load no external scripts. |
| `booking.html`, `checkout.html`, `confirmation.html` | Booking flow: slot hold, waiver, Square payment, confirmation. |
| `links.html` | A link-in-bio page with its own booking and checkout. |
| `waiver-form.html`, `review.html`, `privacy.html`, `terms.html`, `404.html` | Supporting public pages. |
| `login.html`, `dashboard.html` | Owner login and dashboard. |
| `config.js`, `shared-data.js` | Multi-tenant config (`USER_CONFIG`, `BUSINESS_MAP`) and the shared `CyberCheck` data store. |
| `tracking.js` | Analytics beacon to the CyberCheck API. |
| `js/` (101 files) | Dashboard modules: bookings, availability, inventory, customers, coupons, reviews, waivers, page builder, site editor, SEO, social, QR codes, billing, payments, voice notes, SMS automations, AI assistant and more. Also `api-client.js` (default base `http://localhost:3000/api`), `supabase-client.js`, `auth.js`, `router.js` and `tabler.min.js` (vendored). |
| `js/modules/` | `core-billing`, `core-connections`, `core-domain`, `core-overview`, `core-profile`, `core-publish` and `rental-booking`. |
| `css/` | `dashboard.css`, `ai-assistant.css` and `analytics-seo-social.css`. |
| `images/` (39 files) | `goboat/` (boat photos), `logo/` and `uploads/` (empty except `.gitkeep`). |
| `vercel.json` | Static deploy settings: no build, `cleanUrls`, rewrites for `/login` and `/dashboard`, and no-cache headers on HTML and JS. |

## Run / deploy

```bash
npx serve .            # or any static server
```
On localhost, the public pages call `http://localhost:3001` (tracking) or a local API. In production they call `https://cybercheck-api-database.vercel.app`. Deployment is to Vercel as-is (`vercel.json`; no build). Vercel Web Analytics (`/_vercel/insights/script.js`) is on the public pages.

There are no env vars. Configuration is hard-coded in the files: `SUPABASE_URL` and `SUPABASE_ANON_KEY` in `js/supabase-client.js`, `API_BASE` in each page, `SUBDOMAIN` in `tracking.js`, and `BUSINESS_MAP` in `config.js`. There are no tests.

## Last month

- **2026-11-11** `93e0d0d`: added the previous README (docs only).
- **2026-11-29** `483a645` (by `vercel[bot]`, merged from `vercel/vercel-web-analytics-integrati-iq2g5c`): added the Vercel Web Analytics script tag to 10 public HTML pages.

Other branches:
- `claude/repo-code-analysis-y4n1k7` (2026-09-30) adds an earlier README only.
- `sms-fix` (March 2026) is an old, diverged line: 120 files differ from `main`, mostly deletions. Do not merge it.

## Gaps and risks

- **Committed key:** a Supabase **anon** JWT and the project URL are in `js/supabase-client.js`. Anon keys are public by design, but this one is tied to a live project, so its security depends on the RLS policies.
- **Hard-coded tenancy:** `BUSINESS_MAP` holds one fixed site UUID, and `SUBDOMAIN` is fixed in `tracking.js` and the pages. Reusing the site for another business means editing code.
- **Two payment paths:** `index.html` has both Stripe and Square code, while `checkout.html` and `links.html` use Square only. Which one is live depends on `/api/public/payment-config`.
- **Duplication:**
  - `index-v1-backup.html` and `index-no-video.html` are stale copies.
  - `js/` overlaps heavily with the CyberCheck dashboard repos (`cybercheck-dashboard`, `check-mate-`).
  - `menu-*`, `rooms.js`, `portfolio.js` and `voice-*` serve other business types and are not used by a boat rental.
- `api-client.js` defaults to `http://localhost:3000/api`. That works only where a caller overrides the base.
- The weather widget is inactive because `WEATHER_API_KEY` is empty.
