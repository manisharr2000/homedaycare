# Little Sprouts Home Daycare

A responsive home daycare website built with Vue and Vite SSG. The site is rendered to static HTML at build time and served by Caddy in a small multi-stage Docker image.

## Run locally

Install Node.js 22.12 or newer (or 20.19 or newer), then from `C:\homedaycare\homedaycare` run:

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite. To create and preview the production build:

```powershell
npm run build
npm run preview
```

## Run with Docker

Install Docker with Compose support, then run:

```powershell
docker compose up --build -d
```

Open `http://localhost:8080`. Stop the container with `docker compose down`.

The image uses a Node build stage and a Caddy static-file runtime; no Node server is included in the running container. Vite SSG generates the initial page as HTML for quick first paint, with Vue providing the interactive menu, tour dialog, and scroll reveals.

## Before publishing

The tour form is a front-end preview and does not transmit submissions. Connect it to a booking or form service before publishing. Replace sample program details and hours with verified information. Typography and photos currently load from Google Fonts and Unsplash. The banner video and matching poster are self-hosted in `public/media/`. The clip is [Mother and Child Sitting on the Floor](https://www.pexels.com/video/mother-and-child-sitting-on-the-floor-9346291/) by Anna Pou on Pexels, paired with [Little girl playing with her legos](https://mixkit.co/free-stock-video/little-girl-playing-with-her-legos-42196/) from Mixkit.
