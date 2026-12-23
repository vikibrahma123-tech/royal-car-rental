# Royal Car Rental — Website

Single-page website for **Royal Car Rental**, Mushalpur, Baksa, Assam.
Self-drive and chauffeur-driven hatchbacks, sedans, and SUVs.

- **Phone / WhatsApp:** +91 69014 78986
- **Instagram:** [@royal_car_rental_rcr_](https://www.instagram.com/royal_car_rental_rcr_/)

## Tech

- One self-contained `index.html` (HTML + inline CSS + inline JS, no build step)
- Car photos in `images/` (optimised JPEGs, white studio backgrounds)
- Booking form opens WhatsApp with a pre-filled message — no backend needed
- Fonts loaded from Google Fonts (Cormorant Garamond + Jost) with system fallbacks

## Project structure

```
.
├── index.html        # the entire website
├── images/           # car photos (hero, about, fleet cards)
│   ├── baleno.jpg    # hero feature car
│   ├── scorpio.jpg   # about section
│   ├── swift.jpg
│   ├── creta.jpg
│   ├── nexon.jpg
│   ├── ertiga.jpg
│   ├── xuv-700.jpg
│   └── xl6.jpg
├── vercel.json       # clean URLs + cache/security headers for Vercel
├── .gitignore
└── README.md
```

## Run locally

Just open `index.html` in a browser. For a local server (recommended so
relative paths behave like production):

```bash
npx serve .
```

## Deploy on Vercel

The repo is ready to deploy as a plain static site — no build command needed.

**Option A — Vercel dashboard (auto-deploy on every push)**

1. Go to <https://vercel.com/new> and import this GitHub repository.
2. Framework preset: **Other**.
3. Build command: leave empty. Output directory: leave default (`./`).
4. Click **Deploy**. Every push to `main` redeploys automatically.

**Option B — Vercel CLI**

```bash
npm i -g vercel
vercel          # preview deployment
vercel --prod   # production deployment
```

`vercel.json` adds clean URLs (no `.html` suffix), long-lived caching for
`images/`, and basic security headers.

## Customising

| What | Where |
| --- | --- |
| Headings, copy, addresses | `index.html` |
| Cars and daily rates | `index.html` → `id="fleet"` section (`.car-card` blocks) |
| Car photos | replace files in `images/` (keep the same names, or update `src`) |
| WhatsApp number for the booking form | `BOOKING_WHATSAPP` in the `<script>` at the bottom of `index.html` |
| Colours and fonts | CSS variables in `:root` near the top of `<style>` |

Rates shown are indicative starting rates from the Royal Car Rental rate
poster — confirm the latest rate card before publishing changes.
