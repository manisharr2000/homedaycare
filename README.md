# Little Sprouts Home Daycare

A responsive home daycare website built with Vue and Vite SSG. The site is rendered to static HTML at build time and served by Caddy in a small multi-stage Docker image.

## Run locally

Install Node.js 22.19 or newer, then from `C:\homedaycare\homedaycare` run:

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite. To create and preview the production build:

```powershell
npm run build
npm run preview
```

## Deploy to Cloudflare Workers

The Wrangler configuration runs `npm run build` before deployment and serves the generated `dist/` directory as static assets. Run `npm run deploy:cloudflare` from the repository root; it runs `npx wrangler deploy`, which executes the configured build command. Wrangler must be authenticated to the intended Cloudflare account. In Cloudflare Workers Builds, use `npx wrangler deploy` as the production deploy command and leave its separate Build command blank to avoid building twice.

For Cloudflare Worker Preview builds, set the Workers Builds Build command to `npm run build` and Preview command to `npx wrangler preview`; the required `previews` configuration block is present in `wrangler.jsonc`. Keep `assets` and `compatibility_date` at the top level. A Preview is separate from production deployment.

The canonical and Open Graph URLs use `https://bloomorahomechildcare.com/`. The deployment does not attach a custom domain or change DNS. Once the domain is active in the same Cloudflare account, open the deployed Worker under **Workers & Pages → Settings → Domains & Routes → Add Custom Domain**, add `bloomorahomechildcare.com`, and wait for Cloudflare to provision the DNS record and edge certificate. Verify the hostname resolves to the Worker. Do not point the domain at an origin IP unless you have separately configured and verified that server. This Worker deployment does not use the Caddy Docker host.

## Run with Docker

Install Docker with Compose support, then run:

```powershell
docker compose up --build -d
```

Open `http://localhost:8080`. Stop the container with `docker compose down`.

The image uses a Node build stage and a Caddy static-file runtime; no Node server is included in the running container. Vite SSG generates the initial page as HTML for quick first paint, with Vue providing the interactive menu, visit information dialog, and scroll reveals.

## Before publishing

The site does not collect or send family information. Visit buttons explain that no contact method is configured; add a verified email in `src/site-content.js` to enable direct email links. Only add confirmed age eligibility, availability, and schedule options there. Optional content shapes are `educator: { name, biography, image?, imageAlt? }`, `gallery: [{ src, alt, caption? }]`, `testimonials: [{ quote, attribution }]`, and `socialLinks: [{ label, url }]`; each section stays hidden until its content is supplied. Use educator-approved details, images with appropriate family consent, and testimonials shared with permission.

Typography and illustrative photos currently load from Google Fonts and Unsplash. The banner video and matching poster are self-hosted in `public/media/`. The clip is [Mother and Child Sitting on the Floor](https://www.pexels.com/video/mother-and-child-sitting-on-the-floor-9346291/) by Anna Pou on Pexels, paired with [Little girl playing with her legos](https://mixkit.co/free-stock-video/little-girl-playing-with-her-legos-42196/) from Mixkit. Their source pages provide the applicable license details.
