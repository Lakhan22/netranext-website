# NetraNext — Landing Page (Production)

Marketing site for **NetraNext**, a smart attendance & travel tracking platform for field teams, synced with ERPNext HRMS. Single static page — plain HTML/CSS/JS, **no build step, no dependencies**.

## Files

| File | Purpose |
|---|---|
| `index.html` | The complete site (all styles/scripts inline) |
| `config.js` | **The one file to edit** — endpoints, product links, analytics IDs |
| `robots.txt`, `sitemap.xml` | SEO (canonical domain mirrors `config.js → siteUrl`) |
| `.gitignore` | Excludes ZCode deploy internals |

## Configuration (`config.js`)

- `siteUrl` — canonical production origin (update canonical tag, OG url, sitemap together).
- `links` — existing product routes (login, register, privacy, terms, delete-account).
- `demoForm.endpoint` — **empty by default; no backend is connected.** See below.
- `analytics.ga4MeasurementId` / `gtmContainerId` — GA4/GTM scripts load only when an ID is set. No fake IDs shipped.
- Google Search Console: paste its meta-verification tag into `<head>` of `index.html` when the token is available.

## Demo form — backend still required ⚠️

The form currently **does not submit anywhere** and says so honestly. To enable it:

1. Create a server-side endpoint (recommended: a Frappe Web Form or whitelisted API method on your ERPNext instance) that:
   - accepts `POST` JSON: `{name, email, company, phone, size, industry, message, erpnext}`
   - **validates server-side** (email, phone, lengths) and runs spam checks: hidden `website` field must be absent/empty; reject submissions < 2s after page load
   - stores the lead (e.g. ERPNext **Lead** doctype) and responds `2xx` on success
2. Set `demoForm.endpoint` in `config.js`.

Client-side already implemented: required-field + email/phone validation, inline error messages, honeypot, timing trap, duplicate-submit lock, loading state, error state preserving entered data, success only after backend confirms.

## Deploy

Any static host (GitHub Pages, Vercel, Netlify, Cloudflare Pages):

- **GitHub Pages**: Settings → Pages → branch `main`, root `/`.
- **Vercel / Netlify / Cloudflare Pages**: import repo → preset "Static/Other" → output `/`.

## Go-live checklist

- [ ] Confirm production domain → update `siteUrl` in `config.js`, `<link rel=canonical>`, OG `og:url`/`og:image`, JSON-LD URLs, `sitemap.xml`, `robots.txt`
- [ ] Create `og-image.png` (1200×630) and host it at the domain root
- [ ] Implement & connect the demo-request endpoint (above), then set `demoForm.endpoint`
- [ ] Add GA4 / GTM IDs in `config.js` (optional)
- [ ] Add Search Console verification meta tag (optional)
- [ ] Publish real Privacy Policy, Terms, Delete-Account pages at the routes in `config.js` (placeholder legal content is **not** included — write actual policies covering face recognition & location tracking before go-live)
- [ ] Submit `sitemap.xml` in Search Console
- [ ] Final smoke test on production URL (form, filters, mobile nav)
