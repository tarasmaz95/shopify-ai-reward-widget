# Production deploy — ai-reward-ladder

> **Canonical deploy doc.** When any deploy step, port, domain, env var, or config changes, update this file in the same PR/commit.
>
> **Domain:** `https://tickets.tm1.website` (recommended — DNS + SSL already on this VPS; no extra subdomain needed).

| Item | Value |
|------|-------|
| App name | ai-reward-ladder |
| Client ID / API Key | `03a589854a52a37e1e2cf41a2767989e` |
| Server path | `/opt/shopify-ai-reward-widget` |
| App port (Docker) | `127.0.0.1:3000` |
| Postgres port (Docker) | `127.0.0.1:5434` |
| Dev store | `tarastm95.myshopify.com` |
| Theme extension | `extensions/reward-upsell-widget` |

---

## 1. Server prerequisites

Verify on the VPS:

```bash
node -v          # >= 20
docker -v
docker compose version
nginx -v
ss -tlnp | grep -E ':80|:443'
curl -4 ifconfig.me   # should match DNS A-record for tickets.tm1.website
dig +short tickets.tm1.website A
```

**Current server check (2026-07-01):**

- Node.js 20.20.2, Docker 29.x, nginx 1.24 — OK
- Ports 80/443 open — OK
- `tickets.tm1.website` → `188.40.152.222` — OK
- Port 3000 free; Postgres uses 5434 (5433 taken by contentgraph)

---

## 2. Clone / update code

```bash
cd /opt/shopify-ai-reward-widget
git pull origin main
```

---

## 3. Environment variables

```bash
cp .env.example .env
nano .env   # set SHOPIFY_API_SECRET and POSTGRES_PASSWORD
chmod 600 .env
```

Required `.env` keys:

```env
NODE_ENV=production
PORT=3000
SHOPIFY_API_KEY=03a589854a52a37e1e2cf41a2767989e
SHOPIFY_API_SECRET=<from Partner Dashboard>
SHOPIFY_APP_URL=https://tickets.tm1.website
SCOPES=write_products,write_metaobjects,write_metaobject_definitions
POSTGRES_PASSWORD=<strong random password>
```

`DATABASE_URL` is injected by `docker-compose.yml` — do not duplicate unless running app outside Docker.

---

## 4. Database (PostgreSQL)

Prisma uses PostgreSQL in production (`prisma/schema.prisma` → `provider = "postgresql"`).

Start Postgres + run migrations via the app container:

```bash
cd /opt/shopify-ai-reward-widget
docker compose up -d postgres
# migrations run automatically on app start: npm run docker-start → prisma migrate deploy
```

Manual migration (if needed):

```bash
docker compose run --rm app npx prisma migrate deploy
```

---

## 5. Docker deploy

```bash
cd /opt/shopify-ai-reward-widget
docker compose build --no-cache
docker compose up -d
docker compose ps
docker compose logs -f app
```

Rebuild after code changes:

```bash
git pull
docker compose build
docker compose up -d
```

---

## 6. Nginx reverse proxy + SSL

Config lives in repo: `deploy/nginx/tickets.tm1.website.conf`

Install / update on server:

```bash
sudo cp /opt/shopify-ai-reward-widget/deploy/nginx/tickets.tm1.website.conf \
  /etc/nginx/sites-available/tickets.tm1.website
sudo ln -sf /etc/nginx/sites-available/tickets.tm1.website /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

SSL (already issued; renew via certbot):

```bash
sudo certbot renew --dry-run
```

Shopify OAuth **requires HTTPS**. HTTP only redirects to HTTPS.

---

## 7. Shopify configuration

### 7.1 `shopify.app.toml` (in repo)

```toml
application_url = "https://tickets.tm1.website"

[auth]
redirect_urls = [
  "https://tickets.tm1.website/auth/callback",
  "https://tickets.tm1.website/auth/shopify/callback",
]
```

> Auth prefix in code is `/auth` (`app/shopify.server.ts`), **not** `/api/auth`.

### 7.2 Partner Dashboard

1. [Partners](https://partners.shopify.com) → Apps → **ai-reward-ladder**
2. **Versions** → Create version (or edit active)
3. Set:
   - **App URL:** `https://tickets.tm1.website`
   - **Allowed redirection URL(s):**
     - `https://tickets.tm1.website/auth/callback`
     - `https://tickets.tm1.website/auth/shopify/callback`
4. Scopes: `write_products`, `write_metaobjects`, `write_metaobject_definitions`
5. Release the version

### 7.3 Deploy theme extension (from local machine)

```bash
# on your laptop, in project root
npm install
npm run deploy   # shopify app deploy — publishes reward-upsell-widget
```

CLI syncs `shopify.app.toml` URLs if `include_config_on_deploy = true`.

---

## 8. Post-deploy checklist

- [ ] `curl -I https://tickets.tm1.website` → `200` or `302`
- [ ] `docker compose ps` → `app` and `postgres` healthy/running
- [ ] `docker compose logs app` → no Prisma / migration errors
- [ ] Partner Dashboard URLs match `shopify.app.toml`
- [ ] Install app on `tarastm95.myshopify.com`
- [ ] Admin → Apps → ai-reward-ladder opens embedded UI
- [ ] Online Store → Themes → Customize → **Cart** → App embeds → **AI Reward Ladder** ON
- [ ] `/cart` shows progress-bar widget

---

## 9. OAuth / redirect troubleshooting

| Symptom | Fix |
|---------|-----|
| `redirect_uri mismatch` | Partner Dashboard redirect URLs must exactly match `/auth/callback` and `/auth/shopify/callback` (HTTPS, no trailing slash mismatch) |
| OAuth loop / blank iframe | Confirm `SHOPIFY_APP_URL=https://tickets.tm1.website` and nginx sends `X-Forwarded-Proto https` |
| `Invalid HMAC` | `SHOPIFY_API_SECRET` wrong — copy from Partner Dashboard Client credentials |
| `nbf claim failed` | Server clock skew — `timedatectl` → enable NTP |
| App won't load after install | Check `docker compose logs app`; run `prisma migrate deploy` |
| 502 Bad Gateway | App not running on `127.0.0.1:3000` — `docker compose up -d` |
| Extension missing on storefront | Run `npm run deploy` locally; enable app embed in theme editor |

Debug OAuth manually:

```bash
# should NOT 404
curl -I "https://tickets.tm1.website/auth/login"
docker compose logs -f app
```

After URL changes: uninstall + reinstall app on dev store.

---

## 10. Quick reference commands

```bash
# status
docker compose -f /opt/shopify-ai-reward-widget/docker-compose.yml ps
docker compose -f /opt/shopify-ai-reward-widget/docker-compose.yml logs -f app

# restart
docker compose -f /opt/shopify-ai-reward-widget/docker-compose.yml restart app

# nginx
sudo nginx -t && sudo systemctl reload nginx

# db shell
docker compose exec postgres psql -U reward_ladder -d reward_ladder
```

---

## Changelog

| Date | Change |
|------|--------|
| 2026-07-01 | Initial production setup: Docker + Postgres 5434 + nginx proxy on tickets.tm1.website |
