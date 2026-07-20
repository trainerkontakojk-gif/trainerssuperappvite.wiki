# 🏗️ Architecture

## Tech Stack

| Layer        | Teknologi                                                  |
| ------------ | ---------------------------------------------------------- |
| **Monorepo** | Turborepo + pnpm                                           |
| **Frontend** | Vite + React 19 + TanStack Router v1                       |
| **Backend**  | Hono (Node.js HTTP)                                        |
| **Database** | Supabase (PostgreSQL, Auth, RLS, Storage)                  |
| **AI**       | Google Gemini, OpenRouter, DeepSeek                        |
| **Styling**  | Tailwind CSS 4 + Framer Motion                             |
| **Icons**    | Lucide React                                               |
| **Charts**   | Recharts                                                   |

## High-Level Architecture

```mermaid
graph TD
    User((User)) -->|Browser| ViteApp[Vite React SPA]
    ViteApp -->|Hono RPC (fetch)| HonoAPI[Hono API Server]
    HonoAPI -->|SQL / Auth| Supabase[(Supabase / PostgreSQL)]
    ViteApp -->|Client SDK / Realtime| Supabase
    ViteApp -->|WebSocket Voice| TelefunProxy[Telefun Node Proxy]
    TelefunProxy -->|Gemini Live WebSocket| GeminiLive[Gemini Live API]
    HonoAPI -->|AI Analysis| AIProviders[Gemini / OpenRouter]
```

### Alur Data

1. **Frontend** (`apps/web`): Vite + React SPA, semua route lazy-loaded
2. **Backend** (`apps/api`): Hono dengan route handlers + centralized service layer
3. **Hono RPC**: Full type-safety via `hc<AppType>` — frontend langsung consume API tanpa definisi terpisah
4. **Supabase**: Auth, PostgreSQL, RLS, Storage — akses via User JWT (frontend) dan Service Role (backend)
5. **Telefun Proxy**: WebSocket bridge → Gemini Live API
6. **Shared Types**: Zod schemas di `packages/types`

## Directory Structure

```
apps/
├── web/                    # Frontend
│   └── src/
│       ├── routes/         # 37 page components (React.lazy())
│       ├── components/     # Shared UI components
│       ├── hooks/          # Custom hooks
│       └── lib/            # Utilities, API client, config
├── api/                    # Backend Hono
│   └── src/
│       ├── routes/         # Per-module route handlers
│       │   ├── sidak/      # 5 sub-modules
│       │   ├── telefun/    # 4 sub-modules
│       │   └── pdkt/       # 6 sub-modules
│       ├── services/       # Business logic
│       ├── lib/            # AI models, scoring, utils
│       └── middleware/     # Auth, role, rate-limit
└── telefun/                # WebSocket proxy server
packages/
└── types/                  # Zod schemas & TypeScript interfaces
supabase/
└── migrations/             # 44 DB migration files
docs/                       # Dokumentasi teknis
```

## Key Design Patterns

- **Centralized Service Layer**: Logic di `apps/api/src/services/`, bukan di route handlers
- **Hybrid Supabase Client**: User JWT untuk RLS, Service Role untuk admin/background jobs
- **Soft-delete Exclusion**: Semua query SIDAK mengecualikan profile soft-deleted
- **AI Logging**: Semua AI calls dicatat wajib ke `ai_usage_logs`

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [🚀 Getting Started](/trainerkontakojk-gif/trainerssuperappvite/wiki/Getting-Started) • [🗄️ Database](/trainerkontakojk-gif/trainerssuperappvite/wiki/Database) • [🚢 Deployment](/trainerkontakojk-gif/trainerssuperappvite/wiki/Deployment) • [🔐 Security & Access](/trainerkontakojk-gif/trainerssuperappvite/wiki/Security-and-Access)

## Referensi

- Source: [`docs/architecture.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/architecture.md) — dokumentasi arsitektur lengkap
