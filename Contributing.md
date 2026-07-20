# 🤝 Contributing

## Development Workflow

1. **Clone** repository
2. **Branch** dari `main` — gunakan nama deskriptif: `fix/sidak-ranking-tie`, `feat/agent-forecast`
3. **Ubah** kode dengan mengikuti panduan arsitektur
4. **Test** — jalankan test tier yang sesuai
5. **Lint** — `pnpm lint`
6. **Commit** — gunakan conventional commit messages
7. **Push** dan buka Pull Request

## Test Tiering

| Tier         | Command                    | Durasi   | Coverage                                   |
| ------------ | -------------------------- | -------- | ------------------------------------------ |
| **Targeted** | `pnpm test:targeted`       | 10-30s   | Changed files only                         |
| **Core**     | `pnpm test:core`           | 30-60s   | Kontrak kritis lintas modul                |
| **Fast**     | `pnpm test:fast`           | 1-2min   | Unit test ringan (no .tsx)                 |
| **Full**     | `pnpm test`                | ~5min    | Semua test (unit + component)              |

**Core tests mencakup**: Auth, RLS, API contracts, SIDAK scoring, Telefun finalizer, KETIK/PDKT lifecycle, migration contracts.

## Coding Standards

- **TypeScript** — strict mode
- **Zod** — validasi di shared `packages/types`
- **ESLint 9** — flat config di `eslint.config.mjs`
- **Tailwind CSS 4** — styling
- **Hono RPC** — full type-safety frontend-backend
- **Conventional commits**: `feat:`, `fix:`, `chore:`, `docs:`, `refactor:`, `test:`

## Pull Request Guidelines

1. PR harus melewati **Core tests** (`pnpm test:core`)
2. Lint harus bersih (`pnpm lint`)
3. Jika ada perubahan UI, jalankan `pnpm --filter @trainers/web test`
4. Dokumentasi kanonik di `docs/` harus diupdate jika ada perubahan signifikan
5. Jangan commit file `.env`, `dist/`, atau `node_modules/`

## SIDAK Scoring Changes

Untuk perubahan yang menyentuh scoring atau agregasi SIDAK, **wajib** membaca:

- [`docs/SIDAK_SCORING_GUARDRAILS.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/SIDAK_SCORING_GUARDRAILS.md)

## Deployment

Lihat [🚢 Deployment](/trainerkontakojk-gif/trainerssuperappvite/wiki/Deployment) untuk panduan deploy ke Railway dan Vercel.

## Agent Workflow

Setiap AI agent WAJIB mengikuti workflow kanonik di [`AGENT_WORKFLOW.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/AGENT_WORKFLOW.md) sebelum implementasi.

**Urutan wajib:** instruction hierarchy → task/plan → Wiki (discovery only) → canonical docs → code/schema/tests/git → bandingkan/conflict stop → implement/test → update docs dulu, lalu Wiki jika perlu.

**Wiki hanya untuk discovery/navigation** — bukan source of truth. Update Wiki hanya jika summary, navigasi, atau kontrak publik Wiki berubah; tidak perlu jika Wiki hanya me-link ke docs kanonik.

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [🚢 Deployment](/trainerkontakojk-gif/trainerssuperappvite/wiki/Deployment) • [🚀 Getting Started](/trainerkontakojk-gif/trainerssuperappvite/wiki/Getting-Started) • [🏗️ Architecture](/trainerkontakojk-gif/trainerssuperappvite/wiki/Architecture)

## Referensi

- [Source repo](https://github.com/trainerkontakojk-gif/trainerssuperappvite)
- [`AGENTS.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/AGENTS.md) — panduan untuk AI agents
- [`docs/README.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/README.md) — indeks dokumentasi
