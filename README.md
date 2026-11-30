# SalesBridge

A responsive, static **Coming Soon** page for SalesBridge. Built with semantic HTML, CSS, and an original SVG bridge illustration. There is no application backend or visitor data collection.

## Local preview

Requires Node.js 22 or newer.

```powershell
npm ci
npm run dev
```

Open <http://localhost:4502>. Cloudflare Pages serves the contents of [`public/`](./public/), including its security headers. Google Fonts supplies DM Sans and Manrope; system sans-serif fonts are the fallback.

## Deployment

Cloudflare project: `salesbridge`.

Production branch: `main`. Build command: none. Output directory: `public`.

For a manual production deployment after authenticating with Cloudflare:

```powershell
npx wrangler login
npm run deploy
```

Keep credentials out of the repository. See the deployment configuration in [`wrangler.jsonc`](./wrangler.jsonc).

## Editing

- [`public/index.html`](./public/index.html): page copy, metadata, and bridge illustration.
- [`public/styles.css`](./public/styles.css): layout, typography, responsive styling, and reduced-motion support.
- [`public/favicon.svg`](./public/favicon.svg): SalesBridge mark.
- [`public/_headers`](./public/_headers): browser security policy.

The page intentionally has no launch date, countdown, or signup form until those details are available.
