# GrantRadar

GrantRadar tracks scholarships and academic funding from official
sources, so students don't have to check dozens of university and
government pages by hand.

The rule it is built around: never invent a deadline, an amount, or an
eligibility rule. If a detail isn't confirmed by the provider, it is
shown as unconfirmed, and every record keeps the evidence it came from.

## What works today

- Search and filter discovered opportunities by level and status
- A detail view with evidence links and the full change history
- A source registry showing which sources are healthy and which aren't
- Scheduled discovery that fetches, deduplicates, and versions records
- Deadline handling that distinguishes exact dates from rolling or
  unannounced ones instead of guessing

## Status

This is an MVP. Some source adapters are only tested against fixtures
because their endpoints weren't reachable during development, so they
haven't produced live records yet — the source registry says so openly.
User accounts, saved searches, and notifications are planned but not
built. There is no public demo yet; run it locally to try it.

## Run it locally

Requirements: Node.js 20.19 or newer, npm.

```bash
npm install
npm run db:migrate:local
npm run db:seed:local
npm run dev            # frontend on :5173
npx wrangler dev       # API + frontend on :8787 (second terminal)
```

Open http://127.0.0.1:8787.

## Tests

```bash
npm test        # 39 unit/integration tests
npm run build
```

## How it's built

React and TypeScript on the front end, a Cloudflare Worker for the API
and scheduled discovery, and Cloudflare D1 (SQLite) for storage.
Secrets go through `wrangler secret put`, never into the repo.

More detail: `docs/ARCHITECTURE.md`, `docs/DATA_SOURCES.md`, and
`docs/DEPLOYMENT.md`.
