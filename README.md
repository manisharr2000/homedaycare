# Bloomora Home Childcare

The Vue site builds to static HTML in **dist**. The four tabs use URL fragments, so no server routing or database is needed.

## Build and check

Use Node 24.24.0 with npm. From the repository root run:

    npm ci
    npm run check:cloudflare

The check runs a production build and a Wrangler dry run without publishing. For local editing run npm run dev. To serve the production build locally run npm run preview.

## Cloudflare Workers — existing project

Keep the existing Worker identifier little-sprouts-daycare in wrangler.jsonc if it matches the dashboard. It is an internal deployment target. Verify the name and account before deploying. Cloudflare must have the updated source branch, feat/inital_changes, or a branch containing these changes.

- Root directory is the repository root.
- Leave the dashboard build command empty. Wrangler already runs npm run build and serves dist.
- Deploy command is npm run deploy:cloudflare.
- For manual deployment after the check, authenticate with npx wrangler login and run npm run deploy:cloudflare.
- Check the assigned URL and the phone link on all four tabs. Domain and DNS settings remain separate. The canonical URL is https://bloomorahomechildcare.com/.

## Cloudflare Pages — alternative

For a Pages direct-upload project, upload Bloomora-Cloudflare-Pages.zip through the dashboard. The ZIP contains index.html at its root, plus assets and media. Do not upload the source ZIP as a static site. Rebuild after editing and package the contents of dist again.

## Run with Docker

Install Docker with Compose support, then run:

```powershell
docker compose up --build -d
```

Open `http://localhost:8080`. Stop the container with `docker compose down`.

The image uses a Node build stage and a Caddy static-file runtime; no Node server is included in the running container. Vite SSG generates the initial page as HTML for quick first paint, with Vue providing the interactive menu, click-to-call links, and scroll reveals.

## Before publishing

The site does not collect or send family information. The enrollment banner links to the business phone number. Only add confirmed age eligibility, availability, and schedule options there. Optional content shapes are `educator: { name, biography, image?, imageAlt? }`, `gallery: [{ src, alt, caption? }]`, `testimonials: [{ quote, attribution }]`, and `socialLinks: [{ label, url }]`; each section stays hidden until its content is supplied. Use educator-approved details, images with appropriate family consent, and testimonials shared with permission.

Typography and illustrative photos currently load from Google Fonts and Unsplash. The banner video and matching poster are self-hosted in `public/media/`. The clip is [Mother and Child Sitting on the Floor](https://www.pexels.com/video/mother-and-child-sitting-on-the-floor-9346291/) by Anna Pou on Pexels, paired with [Little girl playing with her legos](https://mixkit.co/free-stock-video/little-girl-playing-with-her-legos-42196/) from Mixkit. Their source pages provide the applicable license details.
