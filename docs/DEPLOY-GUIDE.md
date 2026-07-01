# Production Deploy Guide — ai-reward-ladder

> Цей документ описує **реальний процес** деплою Shopify app на VPS, включаючи всі помилки та їх вирішення. Написано на основі фактичного сесії деплою 2026-07-01.

---

## Загальна архітектура

```
GitHub repo
    ↓ git pull
VPS /opt/shopify-ai-reward-widget
    ↓ docker compose build
Docker: app (port 3000) + postgres (port 5434)
    ↓ nginx reverse proxy
https://tickets.tm1.website
    ↓ OAuth install
Shopify Admin (tarastm95.myshopify.com)
    ↓ Theme extension
reward-upsell-widget у /cart
```

**Стек:**
- React Router 7 (Shopify app template)
- PostgreSQL 16 (Prisma ORM)
- Docker Compose
- nginx 1.24 + Let's Encrypt SSL
- Shopify CLI 3.94.x

---

## Вимоги до сервера

| Компонент | Мінімум | Як перевірити |
|-----------|---------|---------------|
| Node.js | 20+ | `node -v` |
| Docker | будь-який | `docker -v` |
| Docker Compose | v2+ | `docker compose version` |
| nginx | будь-який | `nginx -v` |
| Порти | 80, 443 відкриті | `ss -tlnp \| grep -E ':80\|:443'` |
| DNS A-record | вказує на IP сервера | `dig +short tickets.tm1.website A` |
| SSL сертифікат | Let's Encrypt | `certbot certificates` |

---

## Крок 1 — Вибір домену

**Рекомендація:** використовуй піддомен, для якого вже є DNS-запис і SSL.

```bash
# Перевірити наявні домени на nginx
ls /etc/nginx/sites-enabled/

# Перевірити DNS
dig +short tickets.tm1.website A
curl -4 ifconfig.me  # IP сервера має збігатися
```

У нашому випадку `tickets.tm1.website` → `188.40.152.222` — вже налаштовано.

> **Не треба**: окремий піддомен `app.tickets.tm1.website`, якщо основний вже готовий.

---

## Крок 2 — Налаштування файлів проєкту

### 2.1 Prisma: SQLite → PostgreSQL

За замовчуванням шаблон використовує SQLite. Для production змінити в `prisma/schema.prisma`:

```diff
- datasource db {
-   provider = "sqlite"
-   url      = "file:dev.sqlite"
- }

+ datasource db {
+   provider = "postgresql"
+   url      = env("DATABASE_URL")
+ }
```

Також виправити `prisma/migrations/.../migration.sql` — тип `DATETIME` не підтримується в PostgreSQL:

```diff
- "expires" DATETIME,
+ "expires" TIMESTAMP(3),
- "refreshTokenExpires" DATETIME
+ "refreshTokenExpires" TIMESTAMP(3)
```

### 2.2 shopify.app.toml

```toml
application_url = "https://tickets.tm1.website"

[auth]
redirect_urls = [
  "https://tickets.tm1.website/auth/callback",
  "https://tickets.tm1.website/auth/shopify/callback",
]

[build]
automatically_update_urls_on_dev = false  # важливо на production!
```

> ⚠️ **Критична помилка яку ми допустили спочатку:** вказали `/api/auth` у redirect_urls. Неправильно.
> Код у `app/shopify.server.ts` має `authPathPrefix: "/auth"`, тому правильні URLs:
> - `/auth/callback`
> - `/auth/shopify/callback`
> — **НЕ** `/api/auth`

### 2.3 Dockerfile (multi-stage build)

```dockerfile
FROM node:20-alpine AS build
RUN apk add --no-cache openssl
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS production
RUN apk add --no-cache openssl
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json* ./
RUN npm ci --omit=dev && npm cache clean --force
COPY --from=build /app/build ./build
COPY --from=build /app/prisma ./prisma
COPY --from=build /app/node_modules/.prisma ./node_modules/.prisma
COPY --from=build /app/node_modules/@prisma ./node_modules/@prisma
EXPOSE 3000
CMD ["npm", "run", "docker-start"]
```

> `docker-start` = `prisma generate && prisma migrate deploy && react-router-serve` — міграції запускаються автоматично.

### 2.4 docker-compose.yml

```yaml
services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: reward_ladder
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Set POSTGRES_PASSWORD in .env}
      POSTGRES_DB: reward_ladder
    volumes:
      - reward_ladder_pgdata:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5434:5432"   # 5434 бо 5433 зайнятий іншим проєктом
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U reward_ladder -d reward_ladder"]
      interval: 5s
      retries: 10

  app:
    build: .
    image: ai-reward-ladder:latest
    restart: unless-stopped
    env_file: .env
    environment:
      DATABASE_URL: postgresql://reward_ladder:${POSTGRES_PASSWORD}@postgres:5432/reward_ladder
    ports:
      - "127.0.0.1:3000:3000"
    depends_on:
      postgres:
        condition: service_healthy

volumes:
  reward_ladder_pgdata:
```

> `DATABASE_URL` задається через `environment` в compose — не в `.env`, щоб пароль не дублювався.

---

## Крок 3 — Environment variables

```bash
cp .env.example .env
nano .env
chmod 600 .env
```

```env
NODE_ENV=production
PORT=3000
SHOPIFY_API_KEY=03a589854a52a37e1e2cf41a2767989e
SHOPIFY_API_SECRET=<Partner Dashboard → Client credentials → Client secret>
SHOPIFY_APP_URL=https://tickets.tm1.website
SCOPES=write_products,write_metaobjects,write_metaobject_definitions
POSTGRES_PASSWORD=<strong_random_password>
```

---

## Крок 4 — Nginx reverse proxy

Файл `deploy/nginx/tickets.tm1.website.conf`:

```nginx
upstream ai_reward_ladder {
    server 127.0.0.1:3000;
    keepalive 16;
}

server {
    server_name tickets.tm1.website;

    location /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        proxy_pass http://ai_reward_ladder;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;    # ← важливо для OAuth HTTPS
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 300s;
    }

    listen [::]:443 ssl;
    listen 443 ssl;
    ssl_certificate /etc/letsencrypt/live/tickets.tm1.website/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/tickets.tm1.website/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;
}

server {
    if ($host = tickets.tm1.website) {
        return 301 https://$host$request_uri;
    }
    listen 80;
    listen [::]:80;
    server_name tickets.tm1.website;
    return 404;
}
```

Встановити:

```bash
sudo cp deploy/nginx/tickets.tm1.website.conf /etc/nginx/sites-available/tickets.tm1.website
sudo ln -sf /etc/nginx/sites-available/tickets.tm1.website /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

---

## Крок 5 — Docker build і запуск

```bash
cd /opt/shopify-ai-reward-widget

# Збираємо образ (перший раз ~4 хв)
docker compose build --no-cache

# Запускаємо
docker compose up -d

# Перевіряємо статус
docker compose ps

# Дивимось логи — має бути "All migrations applied" та "react-router-serve"
docker compose logs app --tail 30
```

**Очікуваний вивід у логах:**

```
app-1  | All migrations have been successfully applied.
app-1  | [shopify-api/INFO] version 13.1.0, environment React Router
app-1  | [react-router-serve] http://localhost:3000 (http://172.x.x.x:3000)
```

---

## Крок 6 — Shopify CLI deploy

Цей крок публікує app config і theme extension у Shopify Partner Dashboard.

### 6.1 Авторизація CLI

```bash
npx shopify auth login
# Відкрити посилання у браузері → залогінитись у Partner account
```

Перевірити:

```bash
npx shopify app info
# Має показати: User: твій@email.com, App: ai-reward-ladder
```

### 6.2 Deploy

```bash
cd /opt/shopify-ai-reward-widget
npx shopify app deploy --client-id=03a589854a52a37e1e2cf41a2767989e --allow-updates
```

**Очікуваний результат:**

```
╭─ success ──────────────────────────────────────────────╮
│  New version released to users.                        │
│  ai-reward-ladder-3                                    │
╰────────────────────────────────────────────────────────╯
```

Перевірити список версій:

```bash
npx shopify app versions list
# Остання версія має бути ★ active
```

---

## Крок 7 — Встановлення app на dev store

### Якщо app вже була встановлена з dev (ngrok) URL:

```bash
# Очистити dev preview — прибирає ngrok URL зі store
npx shopify app dev clean -s tarastm95.myshopify.com --client-id=03a589854a52a37e1e2cf41a2767989e
```

### Reinstall:

1. `tarastm95` → Settings → Apps → **ai-reward-ladder** → **Uninstall**
2. Відкрити: `https://tickets.tm1.website/auth/login`
3. Ввести `tarastm95.myshopify.com` → Install
4. Підтвердити дозволи → **Install app**

### Перевірка:

```bash
# Сесія має з'явитися в БД
docker compose exec postgres psql -U reward_ladder -d reward_ladder \
  -c 'SELECT shop, id FROM "Session";'

# Очікуваний результат:
#           shop           |               id
# -------------------------+---------------------------------
#  tarastm95.myshopify.com | offline_tarastm95.myshopify.com
```

---

## Крок 8 — Увімкнення theme extension

Після успішного install:

1. Shopify Admin → **Online Store** → **Themes**
2. **Customize** на активній темі
3. **Cart** → **App embeds**
4. **AI Reward Ladder** → увімкнути → **Save**

Перевірка: `https://tarastm95.myshopify.com/cart` — має відображати прогрес-бар.

---

## Проблеми які ми зустріли і як їх вирішили

### ❌ Проблема 1: `ERR_NGROK_3200 — endpoint is offline`

**Симптом:** Shopify Admin відкриває app → показує ngrok URL `c2b6-194-44-109-246.ngrok-free.app is offline`.

**Причина:** Раніше запускався `shopify app dev` на цьому store. CLI створив dev preview, який прописав тимчасовий ngrok URL як app URL для конкретного магазину. Навіть після `shopify app deploy` з новим URL — dev store продовжував використовувати старий ngrok.

**Рішення:**
```bash
npx shopify app dev clean -s tarastm95.myshopify.com --client-id=03a589854a52a37e1e2cf41a2767989e
```
Ця команда прибирає dev preview і відновлює активну задеплоєну версію.

---

### ❌ Проблема 2: `401 Unauthorized` після dev clean

**Симптом:** Ngrok зник, але app показує `401 Unauthorized` в iframe Admin.

**Причина:** App завантажилась з правильного URL (`tickets.tm1.website`), але OAuth-сесія в нашій базі PostgreSQL відсутня — адже OAuth install ніколи не завершився після переходу з ngrok на production URL.

**Перевірка:**
```bash
docker compose exec postgres psql -U reward_ladder -d reward_ladder \
  -c 'SELECT shop, id FROM "Session";'
# (0 rows) ← порожня БД підтвердила проблему
```

**Рішення:** Uninstall → Install через `https://tickets.tm1.website/auth/login`.

---

### ❌ Проблема 3: Неправильні redirect URLs

**Симптом:** OAuth redirect не спрацьовував / `redirect_uri mismatch`.

**Причина:** Спочатку в `shopify.app.toml` були вказані URLи:
```toml
redirect_urls = [ "https://example.com/api/auth" ]  # ← шаблонне значення
```

Але код в `app/shopify.server.ts` використовує `authPathPrefix: "/auth"`, тому реальні callbacks:
- `https://tickets.tm1.website/auth/callback`
- `https://tickets.tm1.website/auth/shopify/callback`

**Рішення:** Виправити у `shopify.app.toml` та задеплоїти.

---

### ❌ Проблема 4: `automatically_update_urls_on_dev = true` на production

**Симптом:** При локальній розробці (`shopify app dev`) URL могли перезаписувати production конфіг.

**Рішення:**
```toml
[build]
automatically_update_urls_on_dev = false  # production: завжди false
```

---

### ❌ Проблема 5: CLI потребує інтерактивного логіну

**Симптом:** `shopify app deploy` виводить device code і чекає браузер.

**Причина:** На сервері не було Shopify CLI auth сесії.

**Рішення:** Залогінитись вручну один раз:
```bash
npx shopify auth login
# відкрити посилання → підтвердити у браузері
```

**Для CI/CD (майбутнє):** Використовувати `SHOPIFY_APP_AUTOMATION_TOKEN` з Dev Dashboard:
```bash
# Dev Dashboard → app → Settings → App Automation Tokens → Create token
export SHOPIFY_APP_AUTOMATION_TOKEN=<token>
npx shopify app deploy --allow-updates
```

---

### ❌ Проблема 6: Postgres port конфлікт

**Симптом:** Порт `5432` зайнятий іншим проєктом (contentgraph-postgres на `5433`).

**Рішення:** Використати `5434` для цього проєкту:
```yaml
ports:
  - "127.0.0.1:5434:5432"
```

---

## Посилання на app

| Для чого | URL |
|----------|-----|
| Shopify Admin (встановлений store) | `https://admin.shopify.com/store/tarastm95/apps/ai-reward-ladder` |
| Install на новий store | `https://tickets.tm1.website/auth/login` |
| Direct install link | `https://admin.shopify.com/store/STORENAME/oauth/install?client_id=03a589854a52a37e1e2cf41a2767989e` |
| Partner / Dev Dashboard | `https://dev.shopify.com/dashboard/166358468/apps/391621443585` |
| Storefront widget | `https://tarastm95.myshopify.com/cart` (після увімкнення app embed) |

---

## Quick reference — команди на сервері

```bash
# Статус
docker compose -f /opt/shopify-ai-reward-widget/docker-compose.yml ps
docker compose -f /opt/shopify-ai-reward-widget/docker-compose.yml logs -f app

# Рестарт app
docker compose -f /opt/shopify-ai-reward-widget/docker-compose.yml restart app

# Rebuild після git pull
cd /opt/shopify-ai-reward-widget
git pull && docker compose build && docker compose up -d

# nginx
sudo nginx -t && sudo systemctl reload nginx

# БД — перевірити сесії
docker compose exec postgres psql -U reward_ladder -d reward_ladder \
  -c 'SELECT shop, id FROM "Session";'

# Shopify CLI deploy (якщо залогінений)
cd /opt/shopify-ai-reward-widget
npx shopify app deploy --client-id=03a589854a52a37e1e2cf41a2767989e --allow-updates

# Очистити dev preview на store
npx shopify app dev clean -s tarastm95.myshopify.com \
  --client-id=03a589854a52a37e1e2cf41a2767989e
```

---

## Чеклист деплою

- [ ] `prisma/schema.prisma` → `provider = "postgresql"`
- [ ] `shopify.app.toml` → правильний `application_url` і `redirect_urls` (не `/api/auth`!)
- [ ] `.env` заповнено: `SHOPIFY_API_SECRET` і `POSTGRES_PASSWORD`
- [ ] `docker compose build && docker compose up -d`
- [ ] `docker compose logs app` → міграції OK, сервер стартував
- [ ] `curl -I https://tickets.tm1.website` → `200 OK`
- [ ] nginx conf встановлено і перезавантажено
- [ ] `npx shopify app deploy --allow-updates` → нова версія active
- [ ] Якщо store мав dev preview → `npx shopify app dev clean -s <store>`
- [ ] Uninstall → Install app на dev store
- [ ] Сесія в БД: `SELECT shop FROM "Session"` → рядок є
- [ ] Admin → Apps → ai-reward-ladder відкривається без помилок
- [ ] Theme → Customize → App embeds → AI Reward Ladder → ON
- [ ] `/cart` → відображається віджет

---

## Changelog

| Дата | Зміна |
|------|-------|
| 2026-07-01 | Початковий production deploy: VPS + Docker + PostgreSQL + nginx + Shopify deploy |
