# Savoney

A personal finance platform for tracking income, spending, budgets and savings goals — built as a TypeScript monorepo with an Express/MongoDB API and a React 19 dashboard.

<p align="center">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.9-3178c6?logo=typescript&logoColor=white">
  <img alt="React" src="https://img.shields.io/badge/React-19-087ea4?logo=react&logoColor=white">
  <img alt="Node" src="https://img.shields.io/badge/Node-22-5fa04e?logo=node.js&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-8-47a248?logo=mongodb&logoColor=white">
</p>

## Live demo

**[Open Savoney](https://savoney-web.onrender.com/)** · [API docs](https://savoney-web.onrender.com/api/docs/) · [Service status](https://savoney-web.onrender.com/api/ready)

Sign in with the shared demo account to explore a year of sample transactions, five budgets and three savings goals.

| Email              | Password            |
| ------------------ | ------------------- |
| `demo@savoney.app` | `savoney-demo-2026` |

> **Use sample data only.** Anyone with the demo login can see and edit the records. After a period of inactivity, the first visit can take about a minute while the API starts.

---

## What it does

- **Ledger** — income and expense transactions with categories, tags, notes, recurrence, case-insensitive substring search, faceted filtering, sorting and pagination
- **Budgets** — per-category spending limits with live spend, burn-rate projection, a safe daily allowance, and at-risk/over-budget states
- **Goals** — savings targets with contributions, withdrawals, and the monthly amount needed to hit a deadline
- **Analytics** — aggregated totals, savings rate, period-over-period deltas, category breakdowns and bucketed trends over any date range
- **CSV import/export** — export the ledger and import transactions with row-level error reporting
- **Accounts** — registration, rotating sessions, password change, global sign-out, password recovery with optional SMTP delivery, data reset and account deletion

---

## Engineering decisions

The parts of this project worth reading, and why they are the way they are.

### Money in minor units

The ledger stores integer amounts. For example, ₹12.34 is 1,234 paise. The [shared money helpers](shared/src/money.ts) parse decimal strings and round to the precision of the selected currency. The JSON API expects whole minor units. CSV files use decimal amounts in major units.

Changing the account currency can rescale amounts when the two currencies have different precision. The [currency service](server/src/modules/auth/currency.service.ts) applies no exchange rate.

### Sessions and token rotation

- The server hashes passwords with Argon2id. The browser keeps its access token in memory. The default access lifetime is 15 minutes.
- The refresh token uses an HTTP-only cookie scoped to `/api/auth` with a default lifetime of 30 days. The [auth routes](server/src/modules/auth/auth.routes.ts) use SameSite=Lax in development. Production enables Secure and defaults to SameSite=Strict.
- The server stores a digest of the refresh token identifier. Each refresh rotates the token. Reuse of a rotated token revokes the session family.
- The [API client](client/src/lib/api.ts) shares one pending refresh across concurrent requests. This prevents multiple dashboard requests from reusing the same refresh token.

### Aggregation in the database, not in Node

The [analytics service](server/src/modules/analytics/analytics.service.ts) uses MongoDB aggregation pipelines for totals, category breakdowns and time series. It groups transactions before looking up category names and buckets dates with `$dateTrunc`.

Budget spend is **computed at read time**, never denormalised onto the budget document. A stored counter must be updated on every transaction create, edit, delete, category move and date change; miss one path and the number is silently wrong forever — which, for a budget, is worse than useless.

### Indexes follow the queries

[Transaction indexes](server/src/modules/transactions/transaction.model.ts) start with the user ID and support date, type, category, tag and recurrence queries.

Pagination sorts include `_id` as a tiebreaker — without it, two transactions sharing a date can swap places between page 1 and page 2, so a record is shown twice or skipped.

### One schema, validated on both sides

`@savoney/shared` holds the Zod schemas. The server validates requests against them; the client drives its forms from the same objects via `@hookform/resolvers`; the OpenAPI document at `/api/docs` is **generated** from them. Route definitions and OpenAPI registrations still need to stay in sync.

### Other things that mattered

- **Fail-fast config** — the process refuses to boot on an invalid environment, and rejects a production start where the two JWT secrets match or a `localhost` CORS origin is configured
- **Search** — the API escapes the search string before matching it against titles, notes and tags
- **CSV** — the [CSV utility](server/src/lib/csv.ts) handles quoting and prefixes formula-like cells before export
- **Recurrence without a scheduler** — due occurrences are materialised lazily on read, bounded twice over; no cron to operate or keep in sync across replicas
- **Graceful shutdown** — SIGTERM drains in-flight requests before closing the database, so a rolling deploy doesn't abort a write mid-flight
- **Accessibility** — money and status never rely on colour alone; native `<dialog>` for real focus trapping; `aria-sort` on sortable columns; visible focus rings; `prefers-reduced-motion` respected

---

## Architecture

```
┌──────────────────────────────────────────────────────────────┐
│  client/  React 19 · Vite · Tailwind v4 · TanStack Query      │
│                                                              │
│  pages/          route-level screens                         │
│  features/       one folder per domain: hooks + components    │
│  components/ui/  design-system primitives                     │
│  lib/api.ts      fetch wrapper · single-flight token refresh  │
└───────────────────────────┬──────────────────────────────────┘
                            │  JSON over HTTP
                            │  Bearer access token
                            │  httpOnly refresh cookie → /api/auth
┌───────────────────────────┴──────────────────────────────────┐
│  server/  Express 5 · Mongoose 9 · Zod · Pino                 │
│                                                              │
│  routes  →  validate(schema)  →  service  →  model            │
│                    │               │                          │
│              req.validated    business logic,                 │
│              (typed, safe)    aggregations                    │
│                                                              │
│  middleware/  authenticate · validate · rate-limit · errors   │
│  modules/     auth · transactions · categories · budgets ·    │
│               goals · analytics                               │
└───────────────────────────┬──────────────────────────────────┘
                            │
                     ┌──────┴───────┐
                     │  MongoDB 8   │
                     └──────────────┘

┌──────────────────────────────────────────────────────────────┐
│  shared/  @savoney/shared — imported by BOTH sides            │
│  Zod schemas · inferred types · integer-money utilities        │
└──────────────────────────────────────────────────────────────┘
```

Routes stay thin: parse and validate, delegate to a service, shape a response. Services hold the business logic and own all database access. Handlers fail by `throw`ing an `ApiError`; one error middleware decides how every failure reaches the client, and anything unrecognised becomes a generic 500 with a `requestId` that ties the user's report to the real stack trace.

---

## Quick start

Use Node.js 22.12+ with npm and a dedicated MongoDB instance. The [CI workflow](.github/workflows/ci.yml) uses Node 22.

```bash
git clone https://github.com/ujjawal-bansal/Savoney.git
cd Savoney
npm ci
cp server/.env.example server/.env
```

Set `MONGO_URI` in `server/.env`. The example uses a local database on port 27017. Set `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET` to different random values of at least 32 characters. Run this command twice to generate them locally.

```bash
node -e "console.log(require('crypto').randomBytes(48).toString('base64url'))"
```

Run `npm run dev` at the repository root. Open [the dashboard](http://localhost:5173) and check [API readiness](http://localhost:4000/api/ready). Vite proxies `/api` to port 4000.

For a demo account, run `npm run seed` against a development database. This replaces the existing demo account's sample records and refresh tokens. Use the local sign-in details printed by the seed script to explore a year of transactions, budgets and savings goals.

### With Docker

[Compose](docker-compose.yml) runs MongoDB, the production API and the client behind Nginx. Create a separate `.env` in the repository root. Set `MONGO_PASSWORD` to a URL-safe random value, provide distinct `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET` values, and set `CORS_ORIGINS` to the actual browser origin.

**Set the origin explicitly.** Compose defaults to `http://localhost:8080`, which [production validation](server/src/config/env.ts) rejects. For a local container check, use `CORS_ORIGINS=http://127.0.0.1:8080` and open that exact address. Use HTTPS to test production session cookies. The Vite setup above is the simplest way to test sign-in locally.

```bash
docker compose up --build
```

## Deployment

The live app runs on Render. A static site serves the React dashboard and forwards `/api/*` to the Express web service. This keeps the refresh cookie on the same origin as the dashboard. MongoDB Atlas stores the data.

To deploy your own instance, follow the [deployment guide](DEPLOYMENT.md) and use the [Render Blueprint](render.yaml). The guide also covers hosting the frontend on Vercel with the API on Render.

Email password resets are disabled on the live site. To enable them on your own deployment, configure `SMTP_URL`, `MAIL_FROM` and the public `APP_URL`.

---

## Scripts

Run from the repository root.

| Command             | What it does                                   |
| ------------------- | ---------------------------------------------- |
| `npm run dev`       | Shared build, then API and client together     |
| `npm run build`     | Build all three workspaces                     |
| `npm test`          | Server and client test suites                  |
| `npm run typecheck` | Typecheck every workspace                      |
| `npm run lint`      | ESLint across the monorepo                     |
| `npm run format`    | Prettier write                                 |
| `npm run seed`      | Reseed the demo account                        |
| `npm run verify`    | Format check, lint, typecheck, tests and build |

---

## Testing

The server suite runs against a real in-memory MongoDB (`mongodb-memory-server`) — real aggregation pipelines, real indexes, real unique constraints. A mocked Mongoose would happily pass tests for pipelines that cannot actually run.

```bash
npm test                              # everything
npm run test:server                   # API only
npm run test:coverage -w @savoney/server
```

What is actually covered:

- **Auth** — registration, breached-password rejection, identical error text for wrong-password vs. unknown-account, cookie flags, refresh rotation, **session-family revocation on token replay**, password change invalidating live sessions, and that the refresh cookie alone cannot authorise a request
- **Tenant isolation** — reads, writes and deletes across accounts all return `404` rather than `403`, because confirming existence is itself a leak
- **Money** — exact-integer sums across 10,000 additions, half-away-from-zero rounding, rejection of fractional amounts on the wire
- **Filtering** — inclusive date bounds, mid-word search, regex metacharacters treated literally, stable pagination with no duplicated or skipped rows, page-size caps
- **Analytics** — exact totals, null savings rate when there is no income, equal-length period comparison, category percentages as a share of _all_ spending rather than the visible top five
- **Budgets** — live spend, recomputation after a transaction is deleted, threshold states, one-budget-per-category-per-period
- **Client** — transparent token refresh, single-flight refresh collapsing, retry-once-only, and that deltas render an explicit sign rather than relying on colour

---

## API

When `ENABLE_DOCS=true` (the default), the API serves [Swagger UI](https://savoney-web.onrender.com/api/docs/) at `/api/docs/` and the [OpenAPI document](https://savoney-web.onrender.com/api/openapi.json) at `/api/openapi.json`.

|                                                            |                                                   |
| ---------------------------------------------------------- | ------------------------------------------------- |
| `POST /api/auth/register` · `login` · `refresh` · `logout` | Sessions                                          |
| `GET/PATCH /api/auth/me`, `POST /api/auth/change-password` | Profile                                           |
| `GET/POST/PATCH/DELETE /api/transactions`                  | Ledger, plus `/export`, `/import`, `/bulk-delete` |
| `GET/POST/PATCH/DELETE /api/categories`                    | Classification, plus `/:id/archive`               |
| `GET/POST/PATCH/DELETE /api/budgets`                       | Limits with live progress                         |
| `GET/POST/PATCH/DELETE /api/goals`                         | Targets, plus `/:id/contribute`                   |
| `GET /api/analytics/summary` · `breakdown` · `trend`       | Reporting                                         |
| `GET /api/health` · `/api/ready`                           | Liveness and readiness                            |

Collection routes support listing and creation. Use `/:id` for PATCH and DELETE. The [auth router](server/src/modules/auth/auth.routes.ts) also exposes logout across devices, password recovery, currency changes, data reset and account deletion. Production password recovery requires `SMTP_URL` and a browser-facing `APP_URL`.

---

## Project structure

```
savoney/
├── shared/                    @savoney/shared — the contract
│   └── src/
│       ├── money.ts           integer money: parsing, arithmetic, formatting
│       └── schemas/           Zod schemas + inferred types
├── server/
│   ├── src/
│   │   ├── config/            env validation, logger
│   │   ├── db/                connection, seed
│   │   ├── lib/               ApiError, tokens, password, csv, recurrence, pagination
│   │   ├── middleware/        authenticate, validate, rate-limit, error handler
│   │   ├── modules/           auth · transactions · categories · budgets · goals · analytics
│   │   ├── docs/openapi.ts    spec generated from the shared schemas
│   │   └── app.ts             middleware assembly
│   └── tests/                 unit + integration (in-memory MongoDB)
├── client/
│   └── src/
│       ├── components/ui/     Button, Card, Input, Dialog, Progress, Skeleton…
│       ├── components/charts/ theme-aware Recharts wrappers
│       ├── features/          per-domain hooks and components
│       ├── pages/             route screens
│       └── lib/               api client, formatting, query client, theme
├── docker-compose.yml
└── .github/workflows/ci.yml
```

---

## License

MIT
