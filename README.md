# JPS main website (jpscups.com)

Static, dependency-free English one-page site for **jpscups.com**.

## What is included

- Positioning: Custom Coffee Packaging Supplier / Packaging Supply Partner
- Working directly with vetted partner factories in China
- Factory-direct pricing — more competitive than local distributors
- Factory video frames, product print examples and an original packaging illustration
- Honest "Are you a factory?" answer
- Contact form that opens the visitor's email client to `bo@jpscups.com`

## Image selection / brand safety

The website uses neutral factory/production-line footage and generic seasonal cup/packaging photos with no visible customer brand:

- `hero-cups.jpg` — generic seasonal clear-cup scene
- `hot-cups.jpg` — generic seasonal paper-cup example
- `iced-cups.jpg` — generic clear PET iced-cup example
- `packaging.jpg` — generic Santa/reindeer seasonal gift bags
- `packaging-1.jpg` — generic Christmas cake gift carrier
- `packaging-2.jpg` — generic bear-motif kraft Christmas bag
- `packaging-3.jpg` — generic Merry Christmas bakery bag
- `packaging-4.jpg` — generic red/green Santa and tree gift bags
- `packaging-5.jpg` — generic pistachio Christmas tree bag
- `packaging-6.jpg` — generic Merry Bakery Christmas bag
- `packaging-7.jpg` — generic BREAD takeaway bag and cup set
- `packaging-8.jpg` — generic Sweet Day Christmas dessert boxes
- `packaging-9.jpg` — generic Lovely Cakes takeaway bags
- `cup-3percent.jpg` — generic 3% paper hot-cup print sample
- `factory.mp4` — muted factory production-floor clip
- `packaging.svg` — original illustration for bags, boxes and sleeves
- `factory.jpg` — production-line frames from the JPS factory footage
- `logo.jpg` — JPS logo

The following image types from the supplied RAR were **not** used: customer-brand graphics (e.g. BeenFresh, MUFLOW, PANPAN, SOD COFFEE), printed brand-name cups, recognizable licensed characters, and any image whose rights were unclear. Generic Santa/reindeer seasonal packaging was kept because it has no visible customer trademark. Re-check the source RAR before adding customer work in the future; a signed permission or an un-branded mockup is safer.

## Deploy for free

### Option A — Cloudflare Pages (recommended for a flat domain)

1. Cloudflare Dashboard → Workers & Pages → Create → Pages.
2. Choose **Direct Upload**.
3. Upload this `JPS_Website` folder or `JPS_Website.zip`.
4. Open the project → Custom domains → add `jpscups.com` and `www.jpscups.com`.
5. Let Cloudflare create the DNS records. Remove any old A/CNAME records that point to a parked page.

### Option B — Vercel

1. Vercel Dashboard → Add New → Project.
2. Import this folder from a Git repository or deploy with `vercel`.
3. Project → Settings → Domains: add `jpscups.com` and `www.jpscups.com`.
4. Point DNS to Vercel and remove parking records.

## Current DNS note

At the time this site was built, `jpscups.com` resolved to an SOA but had no A/CNAME records for `jpscups.com` or `www.jpscups.com`. The blank page is therefore likely a **DNS/custom-domain issue**, not only a missing HTML file. A deploy alone will not fix it until the root domain and `www` are pointed at the new Pages/Vercel project.

## Contact form

The form is intentionally zero-backend: it opens a `mailto:` draft to `bo@jpscups.com`. If you later want submissions saved to a database or a CRM, replace the form handler with Formspree/Cloudflare Pages Functions/Supabase.

## Avoid promising unconfirmed things

The site says food-contact reports depend on the selected product and partner factory. Do not add "FDA certified" or "LFGB certified" claims unless you have the matching reports for the exact finished product and destination before publishing.
