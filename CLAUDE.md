# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

Medusa DTC (direct-to-consumer) starter monorepo: a Medusa v2 commerce backend (`apps/backend`) and a Next.js 15 storefront (`apps/storefront`), managed with pnpm workspaces + Turborepo.

## Commands

Run from repo root unless noted. Turborepo fans these out to both apps via `--filter`.

```bash
pnpm install                              # install all workspace deps
pnpm dev                                  # run backend + storefront dev servers together
pnpm backend:dev                          # backend only (turbo dev --filter=@dtc/backend)
pnpm storefront:dev                       # storefront only (turbo dev --filter=@dtc/storefront)
pnpm build                                # build all apps
pnpm start                                # start all apps (built)
pnpm lint                                 # lint all apps
pnpm test                                 # test all apps
pnpm backend:seed                         # seed backend DB (turbo seed --filter=@dtc/backend)
pnpm docker:up / pnpm docker:down         # docker compose up/down
```

Backend-specific (run inside `apps/backend`):

```bash
pnpm dev                                  # medusa develop (localhost:9000, admin at /app)
pnpm build                                # medusa build
pnpm medusa db:migrate                    # run DB migrations
pnpm medusa user -e <email> -p <password> # create admin user
pnpm test:unit                            # jest, matches src/**/__tests__/**/*.unit.spec.[jt]s
pnpm test:integration:modules             # jest, matches src/modules/*/__tests__/**/*.[jt]s
pnpm test:integration:http                # jest, matches integration-tests/http/*.spec.[jt]s
```

Run a single test file directly with jest, e.g.:
```bash
TEST_TYPE=unit NODE_OPTIONS=--experimental-vm-modules npx jest --runInBand path/to/file.unit.spec.ts
```

Storefront-specific (run inside `apps/storefront`):

```bash
pnpm dev                                  # next dev --turbopack -p 8000
pnpm build                                # next build
pnpm start                                # next start -p 8000
pnpm lint                                 # next lint
pnpm analyze                              # ANALYZE=true next build
```

## Environment setup

- Backend: copy `apps/backend/.env.template` to `apps/backend/.env`, set `DATABASE_URL` (Postgres). Requires Postgres v15+, Node v20+.
- Storefront: copy `apps/storefront/.env.template` to `apps/storefront/.env.local`, set `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` (from admin dashboard Settings > Publishable API key after backend is running).
- Storefront env vars: `NEXT_PUBLIC_MEDUSA_BACKEND_URL` (default `http://localhost:9000`), `NEXT_PUBLIC_DEFAULT_REGION` (default `dk`), `NEXT_PUBLIC_BASE_URL`, `NEXT_PUBLIC_STRIPE_KEY` (optional).
- First-time setup order: install deps -> configure backend env -> run migrations -> create admin user -> start backend -> grab publishable key -> configure storefront env -> start storefront.

## Architecture

### Backend (`apps/backend`) — Medusa v2 application

Standard Medusa v2 project layout under `src/`, each directory is a well-known Medusa extension point (each has its own README with framework-specific conventions):

- `src/api` — custom REST endpoints, split into `api/admin` and `api/store` route trees (Medusa file-based routing: `route.ts` per path segment).
- `src/modules` — custom commerce modules (domain models + services), each module is self-contained and registered in `medusa-config.ts` when added.
- `src/workflows` — Medusa workflow definitions (multi-step, compensable business logic) composed of steps.
- `src/subscribers` — event subscribers reacting to Medusa framework/module events.
- `src/jobs` — scheduled jobs.
- `src/links` — module link definitions (defines relations between data models across modules).
- `src/admin` — customizations to the Medusa Admin dashboard (widgets, UI routes), built with `@medusajs/admin-sdk` on Vite; has its own `src/admin/i18n`.
- `src/migration-scripts` — one-off data migration/seed scripts (e.g. `initial-data-seed.ts`).
- `medusa-config.ts` — central config: DB URL, CORS (`STORE_CORS`/`ADMIN_CORS`/`AUTH_CORS`), JWT/cookie secrets, Redis URL, admin Vite dev server settings.

This starter's `src/modules`, `workflows`, `subscribers`, `jobs`, `links` are currently at the framework-default (empty) state — only READMEs exist — so there is no existing custom domain logic to preserve; any new backend feature work starts from the Medusa scaffolding conventions in those READMEs.

### Storefront (`apps/storefront`) — Next.js 15 App Router

- `src/app/[countryCode]/...` — all storefront routes are nested under a dynamic `countryCode` segment for multi-region support (region/locale resolved via middleware).
- `src/middleware.ts` — handles region/country-code detection and redirect logic.
- `src/lib/data/*` — server-side data-fetching functions that call the Medusa Store API via `@medusajs/js-sdk` (one file per domain: `cart.ts`, `products.ts`, `customer.ts`, `orders.ts`, `regions.ts`, `payment.ts`, `fulfillment.ts`, etc.) — this is the primary integration boundary with the backend.
- `src/modules/*` — UI feature modules (`cart`, `checkout`, `account`, `products`, `store`, `collections`, `categories`, `order`, `layout`, `home`, `shipping`, `common`, `skeletons`) — each holds its own components colocated with the feature.
- `src/lib/util/*` — pure helpers (money formatting, price calculation, product sorting/filtering, address comparison).
- `src/lib/context` — React context providers (e.g. modal context).
- Payment integration uses Stripe (`@stripe/react-stripe-js`, `@stripe/stripe-js`).
- Styling: Tailwind CSS with `@medusajs/ui-preset` and `tailwindcss-radix`.

### Cross-app integration

The storefront talks to the backend only through the Medusa Store API (via `@medusajs/js-sdk`, configured with `NEXT_PUBLIC_MEDUSA_BACKEND_URL` and the publishable API key). CORS on the backend (`STORE_CORS`, `ADMIN_CORS`, `AUTH_CORS` in `medusa-config.ts`/`.env`) must include the storefront's origin.

## Docker

`docker-compose.yml` + `Dockerfile` at repo root support running the stack in containers (`pnpm docker:up` / `pnpm docker:down`). `start.sh` and `start-storefront.sh` are container entrypoint scripts.
