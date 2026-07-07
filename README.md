# Dely

Freight cost and fleet-allocation calculator for cargo transport between Brazilian state capitals. Built as an academic exercise and kept as a portfolio piece.

React 18 + TypeScript SPA, 100% client-side, deployed on Netlify. There is no backend: results are computed in the browser and the history is persisted in `localStorage`.

## What it does

- Enter a cargo (quantities per item type), a route (origin, stop, destination among Brazilian capitals), and an optional partial unload at the stop.
- The app computes the weight per leg, allocates trucks (small, medium, large) to carry it, and calculates the cost per leg and the total.
- Saved transports can be listed, removed, and exported to CSV.

## Stack

- React 18 + TypeScript
- Vite 7 (build tooling)
- Tailwind CSS
- React Router
- Recharts (charts)
- lucide-react (icons)

## Running locally

```bash
npm ci
npm run dev      # dev server
npm run build    # type-check + production build to dist/
npm run preview  # serve the production build
```

## Security

The app is a fully client-side static site (no backend, no API, no runtime network calls beyond Google Fonts), so the attack surface is small. The hardening covers the build supply chain, the hosting headers, and input robustness.

- **Reproducible builds.** `package-lock.json` is committed and the Netlify build runs `npm ci`, which installs exactly the locked versions (with integrity hashes) and fails if the lockfile drifts from `package.json`. Dependabot opens weekly dependency PRs so upgrades are reviewed instead of being pulled in silently at deploy time. The toolchain runs on Vite 7, with `npm audit` clean.
- **Security headers.** `netlify.toml` sets a Content-Security-Policy (`default-src 'self'`, with Google Fonts allowlisted), `X-Frame-Options: DENY`, `frame-ancestors 'none'`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, HSTS, and a restrictive `Permissions-Policy`.
- **Input robustness.** Cargo quantities are capped in the UI, and the truck-allocation routine guards against non-finite and absurdly large weights (computed arithmetically instead of looping), so a crafted value cannot freeze the tab.
- **CSV export hardening.** Exported CSV cells are quoted, internal quotes are escaped, and formula prefixes (`= + - @`) are neutralised to prevent CSV injection when the file is opened in a spreadsheet.
- **No secrets, no XSS sinks.** There are no environment variables or API keys in the code; rendering is entirely through React's escaped JSX (no `dangerouslySetInnerHTML`). `.gitignore` covers every `.env` variant.
