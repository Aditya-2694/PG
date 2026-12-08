# RentShield — Playful Housing Marketplace

A responsive, interactive static prototype for a student-housing trust platform.

## Project Structure

- `web/` — Static web application (`index.html`, `app.js`, `styles.css`, `assets/`)
- `slides/` — Pitch deck reference screenshots
- `vercel.json` — Configures Vercel to serve the `web/` directory directly with no build step

## Run Locally

```bash
python3 -m http.server 4173 --directory web
```

Then visit `http://localhost:4173`.

## Deploy on Vercel

1. Push or upload this folder to a GitHub repository.
2. Import the repository in Vercel — `vercel.json` automatically serves `web/` with no extra configuration.
