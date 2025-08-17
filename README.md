# RetreatsSos – COMPLETE Production Pack (Aug 15, 2025)
**Last updated:** 2025-08-15 14:47 UTC

This is a consolidated pack that includes:
- Backend (Express-style routes + services + email templates + ICS)
- DB migrations
- Frontend sample pages + components
- Postman v2 collection
- CI v2 (GitHub Actions) + Statuspage script
- Design tokens
- Import CSV template
- Documentation (Spec v2, WOW Addendum, Operational Handbook, Deployment Guide)

## Quick Start
1. Copy the contents into your repository.
2. Install dependencies (`npm install`; if split, install in frontend & backend).
3. Create database and run SQL migrations from `db/migrations/*`.
4. Create `.env` based on your existing config + new additions in `.env.additions.example`.
5. Register backend routes in your Express app (see below).
6. Wire services to your DB/ORM (replace mock arrays).
7. Run locally and test `/api/*` endpoints.
8. Configure CI secrets and push to `main` to run Postman & update Statuspage.
9. Deploy frontend (Vercel/Netlify) and backend (Render/AWS/GCP/Azure).
10. Complete Go‑Live checklist (domain, HTTPS, smoke tests, open registrations).

## Register Routes
```js
app.use('/api/inventory', require('./routes/inventory.routes'));
app.use('/api/pricing', require('./routes/pricing.routes'));
app.use('/api/comms', require('./routes/comms.routes'));
app.use('/api/reports', require('./routes/reports.routes'));
app.use('/api/portal', require('./routes/portal.routes'));
app.use('/api/discover', require('./routes/marketplace.routes'));
app.use('/api/status', require('./routes/status.routes'));
app.use('/api/reviews', require('./routes/reviews.routes'));
```

## GitHub Actions Secrets
- `API_BASE_URL`
- `STATUSPAGE_API_KEY`
- `STATUSPAGE_PAGE_ID`
- `STATUSPAGE_COMPONENT_ID` (optional)

## New ENV additions
See `.env.additions.example` for SMTP & pricing toggles.


---

## WOW‑Lite Add‑Ons (No/Low‑Code)

### What’s Included
- **Snippets** (`/snippets`): OG/Twitter meta, Plausible, Calendly button, Crisp chat, JSON‑LD Event.
- **Public Pages** (`/public`): `metrics.html`, `roadmap.html`, `faq.html`, `wall-of-love.html`.
- **React components**: `TestimonialsCarousel.jsx`, `StatusBadge.jsx`.
- **Add‑to‑Calendar**: `/api/ics/portal/booking/:id/ics` (ICS download).

### How to Enable (HTML sites)
1. In your `<head>` add:
   - `snippets/head/og-meta.html`
   - `snippets/head/plausible.html` (set `YOUR_DOMAIN.com`)
   - Optionally per event page: `snippets/head/jsonld-event.html`
2. In your `<body>` add (where relevant):
   - `snippets/body/calendly-button.html` (set your Calendly link)
   - `snippets/body/crisp-chat.html` (set your Crisp website ID)
3. Publish the static pages under your web root (`/public/*`).

### How to Enable (React/Next apps)
- Import and render `TestimonialsCarousel` and `StatusBadge` in Home or Layout.
- Copy contents of snippets into your `_document.js` (Next) or index template (CRA/Vite).

### ICS “Add to Calendar” (optional)
- Register the route:
  ```js
  app.use('/api/ics', require('./routes/ics.routes'));
  ```
- Link the button to `/api/ics/portal/booking/{id}/ics` to download an `.ics` file.

### Investor Mode
- Link from the footer/header to `/metrics.html` and `/roadmap.html`.
- Update numbers weekly (no backend required).



---

## SUPER Additions (2025-08-15 15:06 UTC)
- **Design**: `design/base.css` (tokens + base styles).
- **Public assets**: `public/robots.txt`, `public/sitemap.xml`, `public/manifest.webmanifest`, `public/og-default.png`, `public/.well-known/security.txt`.
- **Next.js samples**: `samples/next/pages/_document.jsx` (includes head/body snippets), `samples/next/pages/index.jsx`, components directory.
- **OpenAPI**: `openapi.yaml` (stub of main endpoints).
- **GitHub**: issue templates under `.github/ISSUE_TEMPLATE`.
- **Legal**: `PRIVACY.md`, `TERMS.md` (templates).
- **Docs**: `docs/lighthouse-checklist.(pdf/docx)`.

### How to Use (quick)
- Serve everything under web root; ensure `/design/base.css` is accessible.
- For Next.js, copy `samples/next/pages/_document.jsx` and merge snippets where marked.
- Replace placeholders (`YOUR_DOMAIN.com`, Calendly URL, Crisp Website ID).
- Update `public/og-default.png` later with your brand image if desired.
