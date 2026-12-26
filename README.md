# Deploy-Ready Demo Bundle

**Status:** internal drafts. Deploy to a free commercial static tier only after user approves the preview.

## Contents

- `demo-a-repair/` — L1 fictional repair shop landing
- `demo-b-tours/` — L2 fictional tour operator landing
- `netlify.toml` — static publish config (no build command)

## How to preview locally

Open either `index.html` in a browser, or serve this folder with any static server.

## Deploy options (free tiers, commercial use checked before choosing)

### Netlify
1. Drag-and-drop this folder in the Netlify dashboard, or connect the Git repo.
2. Publish directory: `.`; build command: none.
3. Share the generated preview link with the user before any public listing.

### Cloudflare Pages
1. Connect the Git repo or upload the folder in the Pages dashboard.
2. Framework preset: none; build command: none; output directory: `.`.

### GitHub Pages
1. Enable Pages in repo settings: Source: **GitHub Actions** (included `.github/workflows/deploy-pages.yml` builds and deploys automatically), or fallback: Deploy from a branch → `main` / root.
2. Note: GitHub Pages is static and suitable for demos; public-repo Pages is free; check Terms for commercial use.

## Before public launch (each demo)

- Replace placeholder business name, photos, reviews, and contact route with approved client facts.
- Add privacy/contact line and cookie handling if analytics or pixels are added.
- Run mobile/desktop screenshots via the Playwright test station reference.
- Confirm the chosen host allows commercial use (Vercel Hobby does not).

## Compliance note

These demos contain no real business data. Do not reuse third-party photos, reviews, or testimonials without permission.
