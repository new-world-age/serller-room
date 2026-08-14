# Serller — Production Deployment

> How to run Serller in production: **PostgreSQL** for all off-chain state, **IPFS via Pinata**
> for media, the **Stellar network** for payments/notarization, and the **indexer** as a
> satellite service. The web app itself is a single **Next.js standalone** server.

This guide assumes you have read [docs/architecture/system-architecture.md](docs/architecture/system-architecture.md)
and [docs/architecture/database.md](docs/architecture/database.md). If you just want to run the
app locally for development, see the [README](README.md#getting-started) instead.

---

## 1. What a production deployment consists of

| Component | Runs as | Notes |
|---|---|---|
| **Web app + API** | Next.js `standalone` build (`node server.js`) | Single deployable unit; serves UI + `/api/*` |
| **PostgreSQL** | Managed DB service (15+) | All profiles, posts, social graph, tips ledger |
| **Media storage** | Pinata (IPFS Files API v3) | `STORAGE_DRIVER=pinata`; gateway URL for retrieval |
| **Indexer** | Long-running Node process (`npm run indexer`) | Tails Horizon payments → `blockchain_events` |
| **Soroban contract** | Deployed to Stellar network | `content-notary`; ID goes in `NOTARY_CONTRACT_ID` |
| **Reverse proxy / TLS** | e.g. Caddy, nginx, or the platform's proxy | Terminates HTTPS in front of the Node server |

The app is **Testnet-first**: `STELLAR_NETWORK=mainnet` is locked behind a completed security
review (Rule 5). Deploy on Testnet until that gate is passed.

---

## 2. Provision PostgreSQL

Serller needs **PostgreSQL 15+**. Any provider works — managed (RDS, Cloud SQL, Supabase,
Neon, etc.) or self-hosted. You only need a database URL.

```sql
-- Example: create a dedicated role + database (self-hosted or via your provider's SQL runner)
CREATE ROLE serller WITH LOGIN PASSWORD '<strong-password>';
CREATE DATABASE serller OWNER serller;
```

Serller uses **two Prisma schema files** (Prisma 6 removed `env()` in the provider):

- `prisma/schema.prisma` — SQLite, for local dev + CI
- `prisma/schema.postgres.prisma` — **PostgreSQL, production** (generated & committed)

After any model change, regenerate + validate the Postgres schema:

```bash
npm run db:sync:prod     # regenerates prisma/schema.postgres.prisma + validates it
```

Apply the schema to production:

```bash
# Pre-1.0 iteration (no migration history yet):
npx prisma db push --schema prisma/schema.postgres.prisma

# Once migrations exist (prisma/migrations committed), use:
npm run db:deploy        # prisma migrate deploy --schema prisma/schema.postgres.prisma
```

> ⚠️ `db push` is a stopgap. Before release, create a real migration and commit it so
> `npm run db:deploy` becomes the only deployment step.

---

## 3. Provision Pinata (media storage)

1. Create a [Pinata](https://pinata.cloud) account.
2. Create an **API key** (Files API v3) with upload + pinning scope → gives you a **JWT**.
3. Note your **dedicated gateway URL** (e.g. `https://<your-subdomain>.mypinata.cloud`).

Serller's Pinata driver (`lib/storage.ts`) uploads via `https://uploads.pinata.cloud/v3/files`
using `PINATA_JWT`, then builds the public URL from `PINATA_GATEWAY_URL` (falls back to
`IPFS_PUBLIC_GATEWAY`, then `https://ipfs.io`).

> 🔒 The JWT is read server-side only — it is **never** exposed to browsers. Media is validated
> before upload (MIME allowlist, ≤ 5 MB, magic-byte sniffing).

---

## 4. Environment variables (production)

```bash
# ── Stellar network ──────────────────────────────────────
STELLAR_NETWORK=testnet            # mainnet only after security review
STELLAR_PASSPHRASE=Test SDF Network ; September 2015
STELLAR_HORIZON_URL=https://horizon-testnet.stellar.org
STELLAR_RPC_URL=https://soroban-testnet.stellar.org
STELLAR_FRIENDBOT_URL=https://friendbot.stellar.org

# ── Auth / sessions ──────────────────────────────────────
AUTH_SECRET=<openssl rand -hex 48>   # REQUIRED — never commit it
SESSION_TTL_DAYS=7

# ── Database (PostgreSQL) ────────────────────────────────
DATABASE_URL=postgres://serller:<password>@<host>:5432/serller

# ── Media storage (Pinata) ───────────────────────────────
STORAGE_DRIVER=pinata
PINATA_JWT=<pinata api key jwt>
PINATA_GATEWAY_URL=https://<your-subdomain>.mypinata.cloud
IPFS_PUBLIC_GATEWAY=https://ipfs.io

# ── Soroban notary contract ──────────────────────────────
NOTARY_CONTRACT_ID=<deployed contract id, see §7>

# ── App (inlined at BUILD time — set during the build!) ──
NEXT_PUBLIC_APP_URL=https://serller.example.com
NEXT_PUBLIC_NETWORK=testnet
```

Key notes:

- **`AUTH_SECRET`** signs session JWTs. Generate with `openssl rand -hex 48`. If unset, the app
  falls back to an insecure dev secret — **never** run production without it.
- **`NEXT_PUBLIC_*`** variables are baked into the client bundle at build time. Changing them
  requires a rebuild.
- **Cookie security is automatic**: `NODE_ENV=production` enables `Secure` on the session
  cookie (see `lib/auth.ts`). Serve over HTTPS only.
- **`SESSION_TTL_DAYS`** defaults to 7.
- The **indexer** (see §6) uses the same `STELLAR_HORIZON_URL` plus its own knobs.

---

## 5. Build & run the web app

`next.config.mjs` uses `output: "standalone"`, so the production build emits a self-contained
`node_modules`-minimal server — ideal for containers.

```bash
npm ci
npm run build           # outputs .next/standalone
node .next/standalone/server.js   # listens on $PORT (default 3000)
```

Static assets must be copied next to the standalone server in a Docker setup
(see the Dockerfile below). Reference `Dockerfile` (create one from this example):

```dockerfile
FROM node:22-alpine AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

FROM node:22-alpine AS build
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
# NEXT_PUBLIC_* must be passed as build args (they are inlined at build time)
RUN npm run build

FROM node:22-alpine AS run
ENV NODE_ENV=production PORT=3000 HOSTNAME=0.0.0.0
WORKDIR /app
COPY --from=build /app/.next/standalone ./
COPY --from=build /app/.next/static ./.next/static
COPY --from=build /app/public ./public
EXPOSE 3000
USER node
CMD ["node", "server.js"]
```

> ⚠️ **Horizontal scaling caveat:** rate limiting (`lib/rate-limit.ts`) is **in-memory**.
> With multiple instances, each has its own budget. Either run a single instance, accept the
> per-instance limits, or swap in a shared store (e.g. Redis) before scaling out.

### TLS / reverse proxy

Terminate HTTPS in front of the Node server. Example with Caddy:

```
serller.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

Serller already sends security headers (`X-Content-Type-Options`, `X-Frame-Options`,
`Referrer-Policy`) from `next.config.mjs`. The `Secure` session cookie requires HTTPS.

---

## 6. Run the indexer

The indexer is a **separate long-running process** that tails Stellar Horizon payments and
writes `blockchain_events` rows (checkpointed, idempotent by `(txHash, opIndex)`).

```bash
npm run indexer
```

Indexer environment (defaults are Testnet):

| Var | Default | Purpose |
|---|---|---|
| `STELLAR_HORIZON_URL` | testnet horizon | Which network to tail |
| `INDEXER_POLL_MS` | `5000` | Poll interval |
| `INDEXER_WATCH_ADDRESSES` | (all) | Comma-separated filter |

Run it under a process manager (systemd, supervisor) or your platform's worker/cron runner, and
restart it on boot. It resumes from its DB checkpoint — no data loss on restart.

See [indexer/README.md](indexer/README.md) for the full architecture.

---

## 7. Deploy the Soroban notary contract

The `content-notary` contract must be deployed once per network (Testnet resets wipe it —
Testnet resets 2–4×/year, so redeploy after each reset).

```bash
# Build the WASM (requires Rust ≥ 1.84 + wasm32v1-none target)
npm run contract:build

# Deploy to Testnet and print the contract ID
node contracts/scripts/deploy-testnet.mjs
```

Paste the printed `NOTARY_CONTRACT_ID` into `NOTARY_CONTRACT_ID` in production env.
See [contracts/README.md](contracts/README.md) and
[docs/architecture/contracts.md](docs/architecture/contracts.md) for details.

---

## 8. Operations checklist

- [ ] `DATABASE_URL` points at PostgreSQL 15+, schema applied (`db:deploy` / `db push`)
- [ ] `STORAGE_DRIVER=pinata`, `PINATA_JWT` + gateway set, uploads verified end-to-end
- [ ] `AUTH_SECRET` set to a long random value, never committed
- [ ] `NEXT_PUBLIC_*` set **at build time** and match the public URL / network
- [ ] HTTPS enforced; `Secure` session cookie active (`NODE_ENV=production`)
- [ ] Indexer running and writing `blockchain_events` (check `GET /api/health`)
- [ ] Notary contract deployed, `NOTARY_CONTRACT_ID` set, `verify` endpoint works
- [ ] Database backups + restore drill configured
- [ ] Logs and error reporting wired up
- [ ] After any **Testnet reset**: redeploy contract, clear `blockchain_events` +
      `indexer_checkpoints`, re-run the indexer (see [docs/architecture/blockchain.md](docs/architecture/blockchain.md))

## 9. Security review gate (mainnet)

`STELLAR_NETWORK=mainnet` is locked behind a completed security review (Rule 5). Before
flipping it: run a full security pass on auth, tipping (server-built + re-verified
transactions), uploads, and the contract, and update the `.env.example` passphrase/endpoints
to the mainnet values listed in `lib/constants.ts`.
