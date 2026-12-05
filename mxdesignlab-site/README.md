# MX Design Lab website

The site for mxdesignlab.com: one scrolling homepage plus a "page not found" page, built with [Astro](https://astro.build) and meant for Cloudflare Pages.

## Run it locally

Needs Node.js 18.20 or newer.

```bash
npm install
npm run dev      # opens at http://localhost:4321
npm run build    # writes the finished site to dist/
```

## Where things live

| To change… | Edit |
|---|---|
| Email, reply time, tagline, names and roles | `src/data/site.json` |
| Services, process steps, FAQ | `src/data/content.json` |
| Colors, fonts, spacing | the tokens at the top of `src/styles/global.css` |
| Headline and section layout | `src/pages/index.astro` |
| Logo (mark + wordmark) | `src/components/Logo.astro`, favicon in `public/favicon.svg` |
| Menu links | `src/components/Header.astro` |

The phone menu works without JavaScript.

## Still to do before launch

- [ ] **Roles:** replace `[Role]` for Xavier and Mike in `src/data/site.json`.
- [ ] **Photos:** add headshots to `public/team/` and swap the `[Photo]` boxes in `index.astro` for `<img>` tags (the comment there shows how). Or use one photo of you together.
- [ ] **Reply time:** confirm "two business days" in `site.json`.
- [ ] **Logo:** the mark is built from text and CSS. If you get a finished logo file, replace `Logo.astro` and `favicon.svg` with it.
- [ ] **Social preview image:** optional. Add a 1200×630 `public/og.png` and an `og:image` tag in `src/layouts/Base.astro`.
- [ ] **Work section:** add one when the first client site launches (with their OK).

## Deploy to Cloudflare Pages

1. Push this folder to a GitHub repo, and add the other partner as a collaborator.
2. In the Cloudflare dashboard (account "MX Design Lab"): Workers & Pages → Create → Pages → Connect to Git → pick the repo.
3. Build settings: framework preset **Astro**, build command `npm run build`, output directory `dist`.
4. Deploy, then add `mxdesignlab.com` and `www.mxdesignlab.com` under the project's **Custom domains** tab. The domain is already in this Cloudflare account, so DNS is set up for you.

Every push to the main branch redeploys automatically in about a minute.

## Redirect mxdesignlabs.com

Once the site is live:

1. In the `mxdesignlabs.com` zone, add proxied placeholder DNS records: an `A` record for `@` pointing to `192.0.2.1`, and a `CNAME` for `www` pointing to `mxdesignlabs.com`.
2. Rules → Redirect Rules → create a rule for all incoming requests: dynamic redirect to `concat("https://mxdesignlab.com", http.request.uri.path)`, status **301**, preserve query string.

Leave the existing email-security records (SPF `-all`, DMARC `reject`) on mxdesignlabs.com as they are.
