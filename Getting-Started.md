# 🚀 Getting Started

Panduan untuk memulai pengembangan Trainers SuperApp secara lokal.

## Prerequisites

| Tool        | Versi Minimal | Catatan                                |
| ----------- | ------------- | -------------------------------------- |
| **Node.js** | >= 22         |                                       |
| **pnpm**    | >= 9          | Gunakan `npm install -g pnpm`          |
| **Git**     | -             | Sudah terinstall di macOS              |

## Setup Lokal

### 1. Clone Repository

```bash
git clone git@github.com:trainerkontakojk-gif/trainerssuperappvite.git
cd trainerssuperappvite
```

### 2. Install Dependencies

```bash
pnpm install
```

> **Catatan**: Di pnpm 11, gunakan `CI=true pnpm install` jika ada TTY prompts.

### 3. Setup Environment Variable

Buat file `.env.local` di root repo:

```env
# Supabase
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your_anon_key
SUPABASE_SERVICE_ROLE_KEY=your_service_role_key

# AI
GEMINI_API_KEY=your_gemini_key
OPENROUTER_API_KEY=your_openrouter_key
DEEPSEEK_API_KEY=your_deepseek_key  # Optional

# Telefun
VITE_TELEFUN_WS_URL=ws://localhost:3002

# API
VITE_API_URL=http://localhost:3001/api/v1
PORT=3001

# MCP
CONTEXT7_API_KEY=your_context7_key
```

### 4. Database Migrations

Terapkan migration Supabase:

```bash
supabase migration up
```

### 5. Jalankan Development

```bash
pnpm dev
```

Ini menjalankan 3 service secara paralel:
- **Frontend** (`apps/web`) di port 5173
- **API** (`apps/api`) di port 3001
- **Telefun** (`apps/telefun`) di port 3002

## Commands Penting

| Command                 | Fungsi                                        |
| ----------------------- | --------------------------------------------- |
| `pnpm dev`              | Jalankan semua service (development)          |
| `pnpm build`            | Build production semua service                |
| `pnpm test`             | Jalankan semua test (~5 menit)                |
| `pnpm test:core`        | Test kontrak kritis (30-60s)                  |
| `pnpm test:fast`        | Test cepat tanpa .tsx (1-2 menit)             |
| `pnpm lint`             | ESLint seluruh workspace                      |
| `pnpm format`           | Format kode                                   |
| `pnpm --filter @trainers/api test` | Test API saja                    |

## Struktur Monorepo

```
trainerssuperappvite/
├── apps/
│   ├── web/          # Frontend Vite + React
│   ├── api/          # Backend Hono
│   └── telefun/      # WebSocket proxy server
├── packages/
│   └── types/        # Shared Zod schemas & TypeScript types
├── supabase/
│   └── migrations/   # Database migrations
├── docs/             # Dokumentasi teknis
└── scripts/          # Utility scripts
```

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [🏗️ Architecture](/trainerkontakojk-gif/trainerssuperappvite/wiki/Architecture) • [📦 Modules](/trainerkontakojk-gif/trainerssuperappvite/wiki/Modules) • [🚢 Deployment](/trainerkontakojk-gif/trainerssuperappvite/wiki/Deployment)

## Referensi

- [Dokumentasi Lengkap](https://github.com/trainerkontakojk-gif/trainerssuperappvite/tree/main/docs) di source repo
- [`docs/architecture.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/architecture.md)
- [`docs/modules.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/modules.md)
- [README.md](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/README.md) — pengenalan produk
