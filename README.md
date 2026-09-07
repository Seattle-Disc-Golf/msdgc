# Mineral Springs Disc Golf Club site

Static Vue 3 single-page app, hosted on Cloudflare Pages. Content lives as
markdown/YAML in `content/collections` and is compiled to JSON at build time.
The admin panel edits that content by committing to this repo through the
GitHub API via Cloudflare Pages Functions.

## Layout

- `index.html`, `resources/js`, `resources/css` — the Vue app (Vite + Tailwind v4)
- `content/collections/*/*.md` — site content (events, sponsors, board, minutes, get involved, Monday dubs)
- `content/trees/collections/*.yaml` — optional ordering for a collection
- `scripts/build-collections.js` — turns the markdown into `public/api/collections/*.json` (generated, not committed)
- `public/` — static files, including `assets/` (uploaded images) and `images/`
- `functions/` — Cloudflare Pages Functions backing the admin panel (`/api/*`)
- `.github/workflows/deploy.yml` — builds and deploys `dist/` on every push to `main`

## Develop

```
npm install
npm run dev
```

Admin routes (`/admin/*`) need the Pages Functions, so run them with Wrangler:

```
npm run build
npx wrangler pages dev dist
```

## Deploy

Pushing to `main` triggers the GitHub Actions deploy. Repository secrets:
`CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`.

Cloudflare Pages environment variables used by `functions/`:
`GITHUB_REPO`, `GITHUB_TOKEN`, `ADMIN_PASSWORD`, `JWT_SECRET`. The allowed
admin emails are hard-coded in `functions/api/login.js`.
