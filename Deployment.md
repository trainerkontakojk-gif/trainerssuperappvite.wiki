# 🚢 Deployment

## Service Architecture

```
                    ┌──────────────────┐
                    │   Supabase        │
                    │  (DB + Auth)      │
                    └────────┬─────────┘
                             │
           ┌──────────────────┼──────────────────┐
           │                  │                  │
    ┌──────▼──────┐   ┌──────▼──────┐   ┌──────▼──────┐
    │  apps/web   │   │  apps/api   │   │ apps/telefun │
    │  Vite SPA   │──▶│  Hono HTTP  │   │ WS Server    │
    │  (Railway/  │   │  (Railway)  │   │ (Railway)    │
    │   Vercel)   │   │             │   │              │
    └─────────────┘   └─────────────┘   └─────────────┘
```

## Service Overview

| Service        | Deploy Target (Primary) | Deploy Target (Alt) | Build Command              | Start Command              |
| -------------- | ----------------------- | ------------------- | -------------------------- | -------------------------- |
| `apps/web`     | Railway                 | **Vercel**          | `pnpm run build:web`       | `pnpm run start:web`       |
| `apps/api`     | Railway                 | Railway             | `pnpm run build:api`       | `pnpm run start:api`       |
| `apps/telefun` | Railway                 | Railway             | `pnpm run build:telefun`   | `pnpm run start:telefun`   |
| `@trainers/scoring-worker` | Railway         | Railway             | `pnpm run build:api`       | `pnpm --filter @trainers/api start:telefun-scoring-worker` |

## Railway Deployment

### Service Settings

| Setting          | Web                  | API                  | Telefun                  |
| ---------------- | -------------------- | -------------------- | ------------------------ |
| Root Directory   | repo root            | repo root            | repo root                |
| Build Command    | `pnpm run build:web` | `pnpm run build:api` | `pnpm run build:telefun` |
| Start Command    | `pnpm run start:web` | `pnpm run start:api` | `pnpm run start:telefun` |
| Healthcheck Path | `/`                  | `/api/health`        | `/health`                |

#### Scoring Worker (production, sejak 2026-08-19)

| Setting          | Scoring Worker                                             |
| ---------------- | ---------------------------------------------------------- |
| Root Directory   | repo root                                                  |
| Build Command    | `pnpm run build:api`                                       |
| Start Command    | `pnpm --filter @trainers/api start:telefun-scoring-worker` |
| Healthcheck      | internal `http://127.0.0.1:9100`, bounded `TELEFUN_INTERNAL_TOKEN` (bukan endpoint publik) |

### Environment Variables

#### Web Service (wajib sebelum build)

| Variable                 | Contoh                                   |
| ------------------------ | ---------------------------------------- |
| `VITE_SUPABASE_URL`      | `https://project.supabase.co`            |
| `VITE_SUPABASE_ANON_KEY` | `eyJ...`                                 |
| `VITE_API_URL`           | `https://api-url.up.railway.app/api/v1`  |
| `VITE_TELEFUN_WS_URL`    | `wss://telefun-url.up.railway.app`       |

> **⚠️ VITE_API_URL harus suffix `/api/v1`** — tanpanya request akan 404.

#### API Service

| Variable                    | Catatan                                       |
| --------------------------- | --------------------------------------------- |
| `SUPABASE_URL`              |                                               |
| `SUPABASE_SERVICE_ROLE_KEY` |                                               |
| `GEMINI_API_KEY`            |                                               |
| `OPENROUTER_API_KEY`        |                                               |
| `DEEPSEEK_API_KEY`          | Opsional                                      |
| `ALLOWED_ORIGINS`           | Wajib — CORS origin list                      |
| `NODE_ENV=production`       | **Wajib** — tanpa ini CORS fallback ke localhost |
| `TELEFUN_INTERNAL_URL`      | **Wajib untuk provider-matched scoring** — private URL Railway service Telefun (`https://telefun-url.up.railway.app`) |

#### Telefun Service

| Variable                    | Catatan                                |
| --------------------------- | -------------------------------------- |
| `SUPABASE_URL`              | Supabase project URL                   |
| `SUPABASE_ANON_KEY`         | Anon key                               |
| `SUPABASE_SERVICE_ROLE_KEY` | Service role key                       |
| `GEMINI_API_KEY`            |                                        |
| `ALLOWED_ORIGINS`           | Web URL                                |
| `OPENAI_API_KEY`            | Wajib bila `TELEFUN_OPENAI_ENABLED=true` (hanya di Telefun, tidak ke API/browser) |
| `TELEFUN_OPENAI_ENABLED`    | `true`/`false` — kill switch OpenAI live + scoring |
| `TELEFUN_INTERNAL_TOKEN`    | **Wajib untuk provider-matched scoring** — shared server-only secret, nilai SAMA dengan API service, bukan `VITE_` |

#### Scoring Worker Service

Runtime memakai skema env fail-fast yang sama dengan API (`apps/api/src/lib/env.ts`) — kalau ada yang hilang, worker `exit(1)` dan crash-loop.

| Variable | Catatan |
| -------- | ------- |
| `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY` | Sama dengan API service |
| `SUPABASE_SERVICE_ROLE_KEY`, `SUPABASE_ANON_KEY` | Sama dengan API service |
| `GEMINI_API_KEY`, `OPENAI_API_KEY` | Sama dengan API service |
| `TELEFUN_INTERNAL_URL` | Sama dengan API service (untuk OpenAI assessment internal) |
| `TELEFUN_INTERNAL_TOKEN` | Sama dengan API + Telefun (health endpoint bounded) |
| `TELEFUN_SCORING_WORKER_ENABLED` | **Wajib `true`** — tanpa ini runtime berhenti dengan `config_rejected DISABLED` |
| `TELEFUN_SCORING_WORKER_INTERVAL_MS` / `_BATCH_SIZE` / `_CLAIM_TIMEOUT_SECONDS` / `_HEALTH_PORT` | Tuning opsional (default 30000 / 5 / 120 / 9100) |

## Vercel Deployment (Backup Frontend)

Web (`apps/web`) dapat dideploy ke Vercel sebagai backup frontend. API dan Telefun tetap di Railway.

### Konfigurasi

| Setting           | Value                                                  |
| ----------------- | ------------------------------------------------------ |
| Framework Preset  | Other                                                  |
| Build Command     | `pnpm -w run build:web`                                |
| Output Directory  | `apps/web/dist`                                        |
| Node.js Version   | **22.x**                                               |
| Production Branch | `main`                                                 |

**Environment Variables** di Vercel: hanya `VITE_*` vars (API keys jangan disertakan).

## Smoke Tests

```bash
# Railway Web healthcheck
node scripts/deployment/railway-web-healthcheck-smoke.mjs

# Telefun smoke test
WEB_URL=https://<web-domain>.up.railway.app \
API_URL=https://<api-domain>.up.railway.app/api/v1 \
TELEFUN_WS_URL=wss://<telefun-domain>.up.railway.app \
node scripts/deployment/telefun-railway-smoke.mjs
```

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [🚀 Getting Started](/trainerkontakojk-gif/trainerssuperappvite/wiki/Getting-Started) • [📈 Operations & Monitoring](/trainerkontakojk-gif/trainerssuperappvite/wiki/Operations-and-Monitoring) • [🔐 Security & Access](/trainerkontakojk-gif/trainerssuperappvite/wiki/Security-and-Access)

## Referensi

- Source: [`docs/deployment.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/deployment.md) — panduan deploy lengkap
- `scripts/deployment/` di source repo — utility scripts
