# GENA — public landing and demo previews

This repository hosts the public face of **GENA**, a self-hosted AI assistant for Windows, plus the static demo previews used to agree on layout and copy before a client build.

**Start here:** open [`index.html`](index.html) — an overview of what GENA does, what is running today, how a request moves through the approvals gate and the audit ledger, and links to the demos.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | GENA overview page (project landing) |
| `demo-a-repair/` | Demo landing page — fictional repair shop |
| `demo-b-tours/` | Demo landing page — fictional tour operator |
| `netlify.toml` | Static publish config, no build step |
| `.github/workflows/deploy-pages.yml` | GitHub Pages deployment |

## Preview locally

Open `index.html` in a browser, or serve the folder with any static server:

```
python -m http.server 8080
```

## Publish it

- **GitHub Pages** — Settings → Pages → Source: *GitHub Actions* (the included workflow deploys on push), or *Deploy from a branch* → `main` / root.
- **Netlify / Cloudflare Pages** — drag the folder in, or connect the repo. Build command: none. Output directory: `.` — check the host's terms before any commercial use.

## Before any public client launch

1. Replace placeholder business name, photos, reviews and contact route with approved client facts.
2. Add the privacy and contact line, plus cookie handling if analytics or pixels are added.
3. Take mobile and desktop screenshots to confirm layout.
4. Confirm the chosen host permits commercial use (Vercel Hobby does not).

## Compliance note

No real business data, no third-party photos, reviews or testimonials. Demo businesses are fictional placeholders.

---

Part of the GENA project · built by [Gena](https://github.com/Gen-alpha235)
