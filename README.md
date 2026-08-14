# Serller

> Web3 social, built on Stellar. Your wallet is your identity — post, follow, and tip creators in real XLM.

![Serller Logo](public/serller-logo.png)

Serller is a social network where a Stellar wallet **is** your account. No passwords, no seed-phrase forms — connect [Freighter](https://www.freighter.app), sign a challenge (SEP-53), and you're in. Posts, likes, comments, and follows live in a fast off-chain database, while the things that should be verifiable go on-chain: **XLM tips** (native Stellar payments) and **content notarization** (a Soroban contract that proves authorship).

- 🔐 **Wallet identity** — sign in with your Stellar public key; private keys never leave your wallet
- ⚡ **Real XLM tipping** — one-tap tips with ~zero fees, settled in seconds
- 📜 **Content notarization** — optionally anchor posts on-chain as proof of authorship and integrity
- 🖼️ **IPFS media** — images pinned via Pinata (CID-referenced, content-addressed)
- 🧵 **Full social graph** — feed, follows, likes, comments, replies, mentions, hashtags, search, discover
- 🔔 **Notifications** — likes, follows, comments, mentions, and tips
- 🛡️ **Moderation** — report, block, and mute
- 📱 **Android** — shipped as a Capacitor webview shell
- 🌐 **Testnet-first** — fully runnable on Stellar Testnet with Friendbot funding (mainnet locked behind an env flag pending security review)

---

## Architecture at a glance

A single Next.js application (App Router) serves both the web frontend and the REST API, backed by PostgreSQL (SQLite for local dev), plus two satellite services: a **blockchain indexer** (Node) and the **Soroban content-notary contract** (Rust).

```
                 ┌────────────────────────────┐
                 │         USERS              │
                 │   browser / Android shell  │
                 └──────────────┬─────────────┘
                                │ HTTPS
                 ┌──────────────▼─────────────┐
                 │   Next.js (web + API)      │   <- single deployable unit
                 │  app/ (routes, components) │
                 └──────┬────────────┬────────┘
                        │            │
          ┌─────────────▼──┐    ┌────▼────────────────────┐
          │  PostgreSQL    │    │  Media: IPFS (Pinata)   │
          │  (Prisma ORM)  │    │  + dev local fallback   │
          └─────────────┬──┘    └─────────────────────────┘
                        │            ┌─────────────────────────┐
                        │            │  Indexer (Node, tails    │
                        │            │  Horizon + Stellar RPC)  │
                        │            └────────────┬────────────┘
                        └──────────────┬───────────┘
                                       ▼
                            ┌────────────────────┐
                            │   Stellar network  │
                            │  Horizon / RPC     │
                            │  (Testnet first)   │
                            └────────────────────┘
```

**Wallet path** — signing never touches Serller servers; private keys stay in the wallet:

```
Frontend ──(challenge)──► API ──► Stellar (Horizon/RPC)
   ▲                          │
   │ signMessage (SEP-53)     │
   └── Freighter wallet ◄─────┘  (private key stays in wallet)
```

**What's on-chain vs off-chain:**

| Feature | Where |
|---|---|
| XLM tips | **On-chain** — native Stellar payments |
| Content ownership / integrity (notarization) | **On-chain** — Soroban `content-notary` contract |
| Profile, posts, comments, likes, follows | **Off-chain** — PostgreSQL |
| Media blobs | **Off-chain** — IPFS (CID in DB) |

---

## Tech stack

| Layer | Tech |
|---|---|
| Web + API | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS 4 |
| Database | PostgreSQL (prod) / SQLite (dev) via Prisma |
| Auth | Wallet signature (SEP-53) → JWT in httpOnly cookie (`jose`) |
| Wallet | `@stellar/freighter-api` behind a small `lib/wallet.ts` abstraction |
| Stellar | `@stellar/stellar-sdk` (Horizon, RPC, transaction building) |
| Media | IPFS via Pinata Files API v3 (+ clearly-marked local dev fallback) |
| Contracts | Rust, `soroban-sdk` — `content-notary` |
| Indexer | Node, tails Horizon payments into `blockchain_events` |
| Validation | Zod (`lib/validation.ts`) |
| Tests | Vitest (unit + integration), Playwright (E2E), `cargo test` (contracts) |
| Mobile | Capacitor wrapping the web app (Android) |

---

## Repository layout

```
app/                Next.js App Router — pages, routes, and all API route handlers (/api/*)
components/         React components (feed, composer, post card, wallet, tip dialog, ...)
lib/                Shared logic: auth, storage, social graph, Stellar, validation, rate limiting
prisma/             Prisma schema (SQLite + generated Postgres variant) and seed script
contracts/          Soroban smart contract (content-notary) + deploy script
indexer/            Blockchain indexer — tails Horizon into the database
scripts/            Dev tooling: env setup, schema sync, deployment helpers
docs/               Product & architecture documentation (personas, flows, API, DB, security, ...)
```

---

## Getting started

### Prerequisites

- **Node.js ≥ 18.18**
- **Rust toolchain** (≥ 1.84, with `wasm32v1-none` target) — only for contract work
- **Freighter** browser extension — for wallet sign-in

### 1. Install & configure

```bash
npm install
npm run setup        # generates a local .env (see scripts/setup-env.mjs)
```

Review `.env` — key values are pre-filled for Testnet and SQLite:

| Variable | Default | Purpose |
|---|---|---|
| `STELLAR_NETWORK` | `testnet` | `testnet` \| `mainnet` (locked, see `.env.example`) |
| `STELLAR_HORIZON_URL` | testnet Horizon | Network endpoint |
| `STELLAR_RPC_URL` | testnet RPC | Soroban / contract calls |
| `AUTH_SECRET` | generated | Signs JWTs (generate your own for prod) |
| `DATABASE_URL` | `file:./dev.db` | SQLite locally, Postgres in prod |
| `STORAGE_DRIVER` | `local` | `pinata` in prod, `local` is a DEV MOCK |
| `PINATA_JWT` / `PINATA_GATEWAY_URL` | — | Pinata credentials for IPFS uploads |
| `NOTARY_CONTRACT_ID` | — | Deployed notary contract (see below) |

### 2. Set up the database

```bash
npm run db:push      # create schema (SQLite for local dev)
npm run db:seed      # optional: seed data
```

### 3. Run the dev server

```bash
npm run dev          # http://localhost:3000
```

Open the app, connect Freighter (Testnet), and claim a username. Fund your wallet with 10,000 test XLM directly from the **/wallet** page via Friendbot — no secrets involved.

---

## Useful scripts

| Command | Purpose |
|---|---|
| `npm run dev` / `build` / `start` | Next.js dev server / production build / serve |
| `npm run lint` | ESLint |
| `npm run typecheck` | TypeScript (`tsc --noEmit`) |
| `npm test` | Vitest unit + integration tests |
| `npm run e2e` | Playwright end-to-end tests |
| `npm run db:push` / `db:migrate` / `db:studio` | Prisma schema push / migrate / GUI |
| `npm run db:sync:prod` | Regenerate + validate the Postgres schema |
| `npm run indexer` | Run the blockchain indexer |
| `npm run contract:build` | Build the Soroban contract to WASM |
| `npm run contract:test` | Run Rust contract tests (`cargo test`) |

---

## Blockchain components

### Content notary contract (`contracts/content-notary`)

A Soroban contract that records `(author, content_hash, timestamp, uri)` — a public, immutable proof of authorship that doesn't depend on Serller's database.

```bash
npm run contract:build   # requires wasm32v1-none target
npm run contract:test

# Deploy to Testnet (prints NOTARY_CONTRACT_ID → paste into .env)
node contracts/scripts/deploy-testnet.mjs
```

Key functions: `register` (author-authenticated), `get_record`, `is_registered`, `authority`, `transfer_authority`. See [docs/architecture/contracts.md](docs/architecture/contracts.md) for the full design.

### Indexer (`indexer/`)

Tails Horizon payments and writes `blockchain_events` rows (checkpointed, idempotent by `(txHash, opIndex)`), powering tip history and on-chain verification.

```bash
npm run indexer
```

See [indexer/README.md](indexer/README.md) for environment variables and architecture.

---

## Testing

```bash
npm run lint && npm run typecheck && npm test   # the standard pre-commit check
npm run e2e                                     # browser E2E (Playwright)
npm run contract:test                           # Soroban contract unit tests
```

Test suites cover wallet signature verification, auth challenges, the social graph, tip transaction building/verification, and contract authorization/storage/events.

---

## API overview

All routes live under `/api` (Next.js route handlers), JSON everywhere, errors as `{ "error": { "code", "message" } }`, pagination via `?cursor=`. Highlights:

| Area | Endpoints |
|---|---|
| Auth | `POST /api/auth/challenge`, `POST /api/auth/verify`, `GET /api/auth/me`, `POST /api/auth/logout` |
| Posts | `POST /api/posts`, `GET /api/posts?feed=`, `GET/PATCH/DELETE /api/posts/[id]`, like, comments |
| Social | users, follow, search, discover, notifications, reports, block, mute |
| Payments | `POST /api/transactions/tip` (server builds XDR), `POST /api/transactions/submit` (re-verified), `GET /api/transactions` |
| Contract | `GET /api/contract/notary`, `POST /api/contract/notary/verify` |
| Media | `POST /api/media` → IPFS (or local fallback) |
| Health | `GET /api/health` |

Full reference: [docs/architecture/api.md](docs/architecture/api.md)

---

## Security model

- **Private keys never touch Serller** — no code requests, stores, logs, or transmits secret keys. Wallets sign; the server verifies (SEP-53) over single-use, 5-minute challenges.
- **The client never builds money-moving transactions** — the server builds tip transactions and re-verifies recipient/amount/asset before submission; the wallet only signs.
- **JWT sessions in httpOnly, SameSite=Lax cookies** — XSS-resistant; CSRF header checks on state-changing calls.
- **Media uploads validated server-side** — MIME allowlist, size cap (5 MB), magic-number sniffing, rate limited.
- **Rate limiting** on auth and upload paths; **Zod validation** everywhere; parameterized queries via Prisma.
- **Testnet-first** — mainnet is locked behind an env flag until a security review passes.

See [SECURITY.md](SECURITY.md) for the vulnerability reporting policy and [docs/architecture/](docs/architecture/) for detailed threat models.

---

## Documentation

The `docs/` directory holds the full product and architecture specs:

- **Product** — [personas](docs/product/user-personas.md), [user flows](docs/product/user-flows.md)
- **Architecture** — [system](docs/architecture/system-architecture.md), [API](docs/architecture/api.md), [auth](docs/architecture/authentication.md), [database](docs/architecture/database.md), [storage](docs/architecture/storage.md), [blockchain](docs/architecture/blockchain.md), [contracts](docs/architecture/contracts.md)
- **Research** — [Stellar ecosystem findings](docs/research/ecosystem.md)

---

## Contributing

Please read [CONTRIBUTING.md](CONTRIBUTING.md) first — it contains non-negotiable ground rules:

1. **Never handle private keys** (Rule 3)
2. **No fake Web3** — mocks must be clearly marked (Rule 2)
3. **Testnet first** — no mainnet paths without a security review (Rule 5)
4. **Blockchain where it makes sense** — most data lives in Postgres (Rule 4)

## License

[MIT](LICENSE)
