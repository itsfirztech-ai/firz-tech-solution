# Firz Tech Solution

Complete 15-page responsive digital agency website. Uses plain HTML, CSS, JavaScript and an optional dependency-free Node.js server. The HTML is already generated; no build or npm install is necessary to run it.

## Run locally
1. Extract the ZIP and open the `firz-tech-solution` folder in VS Code.
2. Install Node.js 20 or newer if necessary.
3. Open a terminal in the folder and run `npm start`.
4. Visit `http://localhost:3000`.

You can also double-click `public/index.html` for a static preview. On static hosting or file previews, forms offer an email draft fallback rather than falsely reporting that an inquiry was received.

## Project layout
- `public/`: 15 complete HTML pages and public assets.
- `public/assets/style.css`: shared design, breakpoints, reduced-motion support.
- `public/assets/app.js`: mobile navigation, counters, scroll reveals, filters, slider, map and form handling.
- `public/assets/logo.svg`: original vector monogram; embedded variants also appear in navbar and footer.
- `src/build.py`: shared header, footer, card and form templates; all page copy, service listings, sample projects and blog posts. Run `npm run build` with Python 3 installed to regenerate HTML after editing templates. On Windows, if `python3` is unavailable, use `py -3 src/build.py`.
- `server.js`: HTTP server and `/api/submit` endpoint.

## Forms
With the Node server running, valid contact, consultation and newsletter requests are appended to `data/submissions.jsonl` (outside the public folder, excluded from Git). The server validates fields, checks request origin when present, limits request size and rate, and acknowledges successful storage. It does **not** email the business, send newsletters, or include an admin dashboard. Use a persistent private storage volume, review submissions securely, and configure a production email/CRM provider and stronger abuse protection before accepting live customer data. The optional `DATA_DIR` must be outside `public`; `PORT` defaults to 3000, `HOST` defaults to 127.0.0.1. For hosted Node containers configure HOST=0.0.0.0 and HTTPS at the reverse proxy. Do not publish or commit the data directory.

## Hosting
For static hosting (including Vercel), set the output/publish directory to `public` and use no build command. The Node server is not automatically deployed by a static host; forms will provide the email-draft fallback. To accept live submissions, deploy the Node server to a persistent Node host or replace `/api/submit` with a production form integration. Do not rely on local files on ephemeral/serverless platforms. Set the final domain, canonical URLs and XML sitemap after choosing the domain.

## Before publishing
- Replace illustrative statistics, portfolio examples and sample testimonials with approved, substantiated content. Confirm business history, team biographies, certifications and support commitments.
- Confirm service offerings, pricing/package scope, business hours and actual office location. Pricing is quote-based, budgets are sample PKR ranges, and the map shows Pakistan rather than an unverified office address.
- Replace the disabled social icons with verified profile links. Confirm newsletter consent/opt-out workflow. No social profile URLs were supplied.
- Review privacy and terms with appropriate legal guidance; these are drafts, not compliance guarantees.
- Confirm Unsplash image suitability, rights and availability; replace with owned images for production. Remote fonts/images have local CSS/system or SVG fallbacks. Images and map depend on external connectivity. The map loads only on demand.
- Accessibility features include semantic markup, labels, focus states, reduced-motion support and contrast-oriented colors. A full WCAG AA audit is not included. Run cross-browser/device, accessibility and production security tests before launch.
- Optional dark-mode toggle was omitted in favor of the requested consistent light/dark design.

## Checks
`npm run check` verifies JavaScript syntax. All 15 HTTP pages, local HTML page links, unique IDs, one H1 per page, server-side form storage and invalid-email rejection were checked. Browser navigation was restricted in the build environment, so full visual and end-to-end browser QA must be completed locally.
