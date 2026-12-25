# TODO: placeholders & open decisions

The running list of everything the website still needs. Nothing here should be guessed.
When an item is done, tick it `[x]`. Anything still missing shows as a yellow `[PLACEHOLDER: ...]` box only when you run the site locally (`npm run dev`). Visitors on the live site never see these boxes.

Most items are changed in one place: `src/content/site.ts` (contact, links), the other files in
`src/content/` (page text), or `src/styles/global.css` (colors and fonts).

Last updated: 22 Dec 2026 (senior review: SEO, speed, accessibility and security fixes)

---

## 1. Must have before launch

- [x] **Web3Forms access key**: form "DMarketing Zone Contact" sends to the agency Gmail; key set in Cloudflare Pages as `PUBLIC_WEB3FORMS_KEY` (16 Dec 2026, tested).
- [x] **Hosting**: Cloudflare Pages, connected to this GitHub repo (chosen 25 Nov 2026). Steps in README.md → "Deploy on Cloudflare Pages".
- [x] **Domain DNS**: dmarketingzone.com points to Cloudflare Pages (16 Dec 2026).
- [x] **www redirect**: Cloudflare Redirect Rule "Redirect www to dmarketingzone.com" (301, keeps path and query), added 25 Dec 2026 and tested.
- [ ] **Google Search Console**: add the domain and submit https://dmarketingzone.com/sitemap-index.xml.
- [ ] **Privacy Policy**: general template only. Have it reviewed, then fill the analytics and retention placeholders. (Date set to 16 Dec 2026.)

## 2. Content to confirm or supply

- [ ] **Fonts**: temporary Bricolage Grotesque (headings) + Figtree (text), both self-hosted. Confirm or send the Canva brand kit fonts.
- [ ] **Neutral colors**: temporary warm paper `#F7F5EE` background and `#1E2B26` text.
- [ ] **How we work** (Home): confirm the 4 drafted steps (`src/content/home.ts`).
- [ ] **Values** (About): confirm the 4 drafted values.
- [ ] **Services page**: review the "Who it's for" and "What's included" drafts and the FAQ answers (`src/content/services.ts`).
- [ ] **Pricing**: package names and prices, or keep "Get a custom quote".
- [ ] **Contact form budget ranges**: confirm the drafted ranges (`src/content/contact.ts`).
- [ ] **Ramadan & Eid 2027 package** (page shows "Custom quote" until set): full list of what's included, Early-Bird price, deadline, and number of slots only if genuinely limited (`src/content/ramadan.ts`).
- [ ] **Case studies**: for each client, the challenge, what we did and real results (real numbers only).
- [x] **Fiverr profile URL**: set in `site.fiverrUrl` (25 Dec 2026); "Rated 4.9★ from 93 reviews on Fiverr" on Home links to it.
- [ ] **Strategy-call booking link** (e.g. Calendly), optional. Until set, "Book a Free Strategy Call" goes to /contact.
- [ ] **Other social accounts** (LinkedIn, TikTok, YouTube, Pinterest): set `live: true` in `src/content/site.ts` when they go live.

## 3. Done

- [x] Gold CTA color: `#C9A227` (confirmed)
- [x] Logo, favicons and link-preview image (from the supplied logo files)
- [x] Email: hello@dmarketingzone.com · WhatsApp: +880 1614-102252 (floating button, footer, contact page)
- [x] Social: Facebook, Instagram, X (@D_marketingzone)
- [x] Testimonials: 6 real Fiverr reviews, word for word
- [x] Portfolio: Kanz and A La Turca (client work, permission confirmed), Barakah Bites and Zaytoun Skincare (labelled concept projects), 4 Reels compressed to 1–4 MB each
- [x] Hebah (2 Reels) and Our Little Muslims (4 posts, 1 Reel) on the Work page (client work, permission confirmed by the owner, 25 Dec 2026)
- [x] Founder photo on the About page
- [x] Founder bio on the About page (from the founder's own text)
- [x] Pages: Home, Services, Work, About, Contact, Ramadan & Eid 2027, Privacy Policy, 404
- [x] GitHub repository: github.com/nasirulislambd/dmarketingzone.com

## 4. Later

- [x] Analytics: Google Analytics 4 (G-Z45B2DYWGL) on every page, live build only; Privacy Policy updated (25 Dec 2026).
- [ ] Meta Pixel: only after Meta Business Manager is set up under the agency name.
- [ ] Individual case study pages at `/work/<slug>` once case study details are ready.
- [ ] Lighthouse check after the site is live.
- [ ] Logo as SVG (optional, sharper).
