# Little Sprouts project instructions

## Project

This is a Vue 3 single-page daycare site rendered as static HTML with Vite SSG. Caddy serves the production build from `dist/`; the form has no backend and does not submit requests.

## Commands

- Install dependencies: `npm ci`
- Start development server: `npm run dev`
- Build and prerender: `npm run build`
- Run the production preview: `npm run preview`
- Run the container: `docker compose up --build`

There are currently no lint or automated test scripts. Do not claim they passed.

## Working guidelines

- Keep the site static and lightweight. Do not add a backend, analytics, booking integration, or external service without the user's approval.
- Do not invent daycare facts such as licensing, capacity, caregiver ratios, safety practices, prices, hours, or location. Use only details verified by the owner.
- Be explicit that the tour form is a preview until a real submission destination is configured. Do not collect or transmit family information without approval and a clear privacy notice.
- Preserve keyboard access, semantic markup, useful image alt text, responsive layouts, and reduced-motion behavior.
- Keep the hero video's CC BY-SA 4.0 attribution and license link if the clip remains in use.
- Put static assets in `public/`; verify that the Docker build copies them into the served output.
- Make focused changes, update directly related documentation, and run `npm run build` after code changes.
