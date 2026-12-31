# Eastern Palms for Agriculture — Cloudflare Pages Package

## Files Included
- `index.html` — Complete self-contained Arabic-first (RTL) & English (LTR) website (all 18 plants + studio & nursery photography inlined, 3D turntable rotation, cart, checkout demo, receipt, customer reviews, gold scroll progress bar, opening leaf shower).
- `_headers` — Security headers (`nosniff`, `SAMEORIGIN`, `strict-origin-when-cross-origin`) and smart caching rules for Cloudflare Pages.
- `_redirects` — SPA route fallback (`/* /index.html 200`).
- `404.html` — Branded Arabic/English 404 fallback page.
- `robots.txt` & `sitemap.xml` — Replace `YOUR-DOMAIN.com` with your live domain.

## How to Deploy on Cloudflare Pages (2 Minutes)
1. Log in to **Cloudflare Dashboard** → **Workers & Pages** → **Create** → **Pages**.
2. Choose **Upload assets** (Direct Upload).
3. Name your project (e.g. `eastern-palms`).
4. **Drag & drop** the unzipped contents of this folder (or upload this ZIP directly).
5. Click **Deploy site**.
6. You get an instant global HTTPS URL (`eastern-palms.pages.dev`) with fast Riyadh/MENA edge delivery!
7. Optional: Add your custom domain under **Custom domains** inside the project settings.

## Production Checklist (Before Live Customer Payments)
- Replace sample SAR prices inside `PLANTS` in `index.html` with confirmed nursery prices.
- Replace the sample IBAN inside the Bank Transfer panel with your official business account.
- Connect a licensed Saudi payment gateway (Moyasar / Tap / PayTabs / HyperPay) via a **Cloudflare Worker** backend before accepting real card payments (never store API keys inside `index.html`).
