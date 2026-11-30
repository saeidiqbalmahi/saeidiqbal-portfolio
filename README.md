# Saeid Iqbal — Portfolio and CV

Personal portfolio and CV site for Saeid Iqbal, Digital Business & Technology Professional — General Manager, E-commerce & Digital Operations at Marks Avenue, and Founder of BestVideoEdit.com and Phone Pacts.

Live site: https://saeidiqbal.com (deploy via Vercel from this repo)

## Contents

- `index.html` — the whole homepage in one static page: animated hero (GSAP + Lenis via CDN), services, experience timeline, ventures, about, life & travel gallery, and a contact form that prepares a message to copy. No email or phone is published on the site.
- `assets/photos/` — Saeid's edited photos (WebP + JPG): hero, about, office, outdoor, travel and life shots, plus `og-saeid-iqbal.jpg` for social cards.
- `og-saeid-iqbal.jpg` — social sharing image at the site root (also in `assets/photos/` for the service pages).
- `favicon.ico`, `favicon-180.png` — site favicon made from the hero headshot.
- Service pages (one folder each, standalone HTML with Service schema):
  - `video-editing-service/` — best video editor in Bangladesh
  - `digital-marketing-service/` — best digital marketer in Dhaka
  - `seo-service/` — best SEO expert in Bangladesh
  - `web-design-service/` — best web designer in Bangladesh
  - `ecommerce-consultant/` — e-commerce consultant in Bangladesh
- `robots.txt`, `sitemap.xml` — sitemap lists the homepage + all 5 service pages.
- `vercel.json` — `cleanUrls: true`, so `/video-editing-service/` serves its `index.html`.

No build step — deploy the repo root as a static site.
