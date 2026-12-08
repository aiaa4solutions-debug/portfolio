# Herimalala Ranaivoarisoa — Portfolio

[![CI](https://github.com/aiaa4solutions-debug/portfolio/actions/workflows/ci.yml/badge.svg)](https://github.com/aiaa4solutions-debug/portfolio/actions/workflows/ci.yml)

Personal portfolio of a full stack developer working with JavaScript, TypeScript and
Python: modern web applications, workflow automation and AI integration.

Built with Next.js 16 (App Router), TypeScript, Tailwind CSS, shadcn/ui, CSS scroll animations
and next-themes.

## Featured project: real-time BTC feed

The portfolio includes a live demo at `/projects/btc-realtime`: Bitcoin trades from
Binance, Coinbase and Bitfinex, compared in real time.

- **Shared server hub**: one WebSocket connection per exchange for all visitors, with
  automatic reconnection (exponential backoff and jitter).
- **SSE route** `/api/metrics`: backpressure, keep-alive and per-second statistics.
- **Table, curves and spread views**: six curves (buy and sell per exchange), a window of
  30 seconds, 2 minutes or 10 minutes, pause, CSV export and a keyboard-accessible tooltip.
- **Spread between exchanges**: Binance prices (USDT) are converted to USD with the
  USDT/USD rate read from Coinbase.
- **Resilience on display**: per-exchange status, latency, reconnects and dropped
  messages, an automatic fallback to simulated data when the exchanges are unreachable,
  and a button that simulates a client-side outage.

```mermaid
flowchart LR
  B[Binance] --> H
  C[Coinbase] --> H
  F[Bitfinex] --> H
  H[Server hub<br/>reconnection, USDT to USD,<br/>simulation fallback] --> R[SSE route<br/>/api/metrics]
  R --> E[EventSource<br/>50 ms buffer]
  E --> U[React<br/>table, curves, spread]
```

| Choice | Reason |
| --- | --- |
| SSE instead of a browser WebSocket | The feed is one-way, and `EventSource` reconnects natively. |
| One shared connection per exchange | Without it, upstream connections grow with the audience. |
| 50 ms client buffer | Dozens of messages per second, but a single React render per batch. |
| One curve point every 500 ms, last price carried forward | The six lines stay continuous despite very different event rates. |
| Backpressure | A slow client loses trades (they are counted) instead of filling server memory. |
| Trade side read from the aggressor | Binance `m = true` is a sell; Coinbase `side` is the **maker** side, so it is inverted; Bitfinex uses the sign of the amount. |

The code lives in `lib/market` (parsers, analytics, hub, simulator),
`components/market` (dashboard, chart, hook) and `app/api/metrics/route.ts`.

## Stack

- **Next.js 16**: App Router, `next/font`, metadata API, route handlers
- **TypeScript**: strict mode
- **Tailwind CSS 4**: custom Slate / Indigo / Cyan design tokens
- **shadcn/ui**: Button, Card, Badge, Separator primitives
- **CSS**: progressive scroll animations with reduced-motion support
- **Recharts 3**: live charts for the BTC demo
- **lucide-react**: icons
- **next-themes**: dark/light mode with system preference
- **Vitest and Playwright**: unit and end-to-end tests

## Getting started

Requirements: Node.js 24.19.0 (see `.nvmrc`) and npm 11.9.0.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The BTC demo is at
[http://localhost:3000/projects/btc-realtime](http://localhost:3000/projects/btc-realtime).

### Scripts

| Script | Purpose |
| --- | --- |
| `npm run dev` | Development server |
| `npm run build` / `npm run start` | Production build and server |
| `npm run lint` | ESLint (`next/core-web-vitals`) |
| `npm run typecheck` | TypeScript, no emit |
| `npm run test:unit` | Vitest: parsers, analytics, hub |
| `npm run test:e2e` | Playwright, in simulation mode (no network needed) |

Before the first end-to-end run, install the browser once with
`npx playwright install chromium`.

### Environment variables

All variables are optional.

| Variable | Purpose |
| --- | --- |
| `MARKET_MODE` | `auto` (default): live data with a fallback to simulation after 10 s of silence. `live`: live data only. `replay`: simulated data only. |
| `BINANCE_WS_URL` | Alternative Binance WebSocket endpoint. Defaults to `wss://data-stream.binance.vision/ws/btcusdt@trade` (public market data over port 443). |

If Binance stays in `reconnecting` while the other exchanges are live, check the
server logs (`[hub:BINANCE]`) and the hosting provider's outbound WebSocket policy.
Allow `data-stream.binance.vision` on port 443. An existing `BINANCE_WS_URL` overrides
the default: remove an obsolete value using port 9443, or set an accessible official
Binance endpoint, then restart/redeploy the server. A network or regional access
restriction cannot be resolved by reconnecting indefinitely.

## Project structure

```
app/
  layout.tsx            Root layout, fonts, SEO metadata, JSON-LD
  page.tsx              Home page, composes all sections
  globals.css           Design tokens (light + dark)
  sitemap.ts / robots.ts
  api/metrics/          SSE route for the BTC demo
  projects/btc-realtime/  Demo page, case study and Open Graph image
components/
  navbar.tsx, footer.tsx, theme-toggle.tsx, theme-provider.tsx
  sections/             Hero, About, Skills, Experience, Projects, Technologies, Contact
  market/               BTC dashboard, live chart, stream hook, architecture diagram
  ui/                   shadcn-style primitives (Button, Card, Badge, Separator)
data/
  experience.ts, projects.ts, skills.ts   Content, kept separate from markup
lib/
  utils.ts              `cn` class-merging helper
  market/               Parsers, analytics, server hub, simulator and their tests
e2e/                    Playwright tests
.github/workflows/      CI: lint, typecheck, unit and end-to-end tests
```

## Editing content

All copy for skills, experience and projects lives in `data/*.ts`. Update those files
rather than the components to change content. A project with an `href` becomes a link to
its page and shows a "Live demo" badge; `featured: true` makes its card full width.

## Testing and CI

GitHub Actions runs on every push to `main` and on every pull request: lint, type
check, unit tests, then the Playwright suite against a production build. The workflow sets
`MARKET_MODE=replay`, so the results never depend on the exchanges being reachable.

## Deployment

The site is deployed on [Netlify](https://www.netlify.com) from the `main` branch with
its native Next.js runtime (see `netlify.toml`). Keep that runtime enabled: the app
uses dynamic route handlers and SSE, so it must not be deployed as a static export.
[Operations](docs/operations.md) lists the checks, settings and rollback steps.

The site origin is defined once, in `site.url` in `lib/seo.ts`. Metadata, the sitemap,
`robots.txt`, structured data and social images all read it. To use another domain,
update that constant (see `docs/project-impact.md`) and the URLs in `e2e/seo.spec.ts`.

Notes on the BTC demo in production:

- The hub lives in the server process, so each serverless instance has its own hub and
  each SSE connection is capped by the hosting runtime's function duration. The
  `maxDuration` export in `app/api/metrics/route.ts` (60 seconds) is a Vercel setting
  that Netlify ignores. The browser reconnects on its own, but after a deployment,
  open the demo and watch the "Client reconnects" metric: if it climbs much faster
  than expected, the connections are being cut too early for the current plan or
  runtime. For a large audience, move the hub to a small long-running Node service and
  keep the route as a relay.
- Some exchanges refuse connections from some countries, including from some hosting
  regions. Choose a function region that is not restricted, or set `BINANCE_WS_URL`. When
  no exchange answers, `auto` mode switches to clearly labeled simulated data.
- The data is public and shown for technical demonstration only. It is not financial
  advice, and the spread ignores fees and order book depth.

## Languages and contact details

The portfolio and BTC demo support English and French. On the first visit, the
browser’s preferred language selects French (`fr`, including regional variants)
or English as the fallback. The EN/FR control overrides detection and remembers
the preference in local storage. The document language updates for accessibility.
French translations live in `lib/i18n/fr.json`.

Public contact details are centralized in `lib/contact.ts`. WhatsApp uses the
international number without a leading `+` in the `wa.me` URL. The meeting button
links to `https://calendly.com/aiaa4solutions`. To override this public booking URL,
set `NEXT_PUBLIC_CALENDLY_URL` and rebuild/redeploy. Setting it to an empty string
uses a clearly labelled email meeting request instead.
No Google Calendar credentials are needed or exposed by the portfolio.

For E2E tests with an existing Chromium installation:
`PLAYWRIGHT_CHROMIUM_EXECUTABLE_PATH=/usr/bin/chromium MARKET_MODE=replay npm run test:e2e`.

## Delivery and operations

See [operations](docs/operations.md) for CI checks, Netlify configuration, required
repository protections, smoke tests and rollback. Use the Node version in `.nvmrc`
and npm 11.9.0 for local development and CI.

## Project demo visuals

The AI document assistant, workflow automation, CRM and marketing project cards
include generated concept mockups with fictional data, not screenshots of deployed
applications. Original PNG assets are in `public/images/projects/`; Next.js serves
responsive optimized images. Click a visual to open its project details; Escape closes the route modal. Captions, alternative text and dialog controls are localized in EN/FR.

The Bitcoin project cover is a screenshot of the actual interface in simulation
mode. Its image and primary call-to-action both open the interactive dashboard.

## Project routes

Project URLs under `/projects/[slug]` render full pages on direct navigation or
refresh. Client navigation from the portfolio is intercepted by
`app/@modal/(.)projects/[slug]`, which renders details in the root layout's parallel
`@modal` slot while preserving the portfolio and its scroll position. The native
dialog supports Escape, a close button and browser back/forward. The default,
root and catch-all slot pages return null so navigation does not leave a stale
modal open. The full-page link deliberately performs a document navigation.
The Bitcoin route shares its dashboard content with the intercepted view.

## SEO and performance

See [SEO and performance](docs/seo-performance.md) for measured results, metadata,
structured data, audit commands and Search Console setup.
