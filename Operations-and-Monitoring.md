# 📈 Operations & Monitoring

## AI Usage Monitoring

Fitur monitoring token bulanan dan billing Rupiah dengan dua permukaan utama:

### 1. Dashboard Monitoring (`/dashboard`)

Tiga tab:

| Tab              | Isi                                                       | Akses                  |
| ---------------- | --------------------------------------------------------- | ---------------------- |
| Riwayat Simulasi | Data table dengan pagination, 4 KPI cards, date-range     | Trainer, Leader, Admin |
| Penggunaan Token | Agregasi per akun: calls, tokens, billing IDR             | Trainer, Leader, Admin |
| Harga & Kurs     | Editor pricing input/output per model, kurs USD/IDR       | Trainer, Admin         |

> **Catatan**: Tab `Harga & Kurs` hanya untuk `trainer` dan `admin`. `leader` read-only untuk history + usage.

### 2. Quick-View Modul

Setiap modul simulasi menampilkan tombol `Usage Bulan Ini`:

| Modul    | Scope Query           |
| -------- | --------------------- |
| KETIK    | `module = 'ketik'`    |
| PDKT     | `module = 'pdkt'`    |
| TELEFUN  | `module = 'telefun'` |

Isi modal:
- Estimasi Biaya Bulan Ini
- Kenaikan Biaya Sesi Terakhir
- Call AI, Total Tokens, Input & Output Tokens

### Access Matrix

| Permukaan                             | Admin | Trainer | Leader | Agent |
| ------------------------------------- | ----- | ------- | ------ | ----- |
| Histori simulasi lintas akun          | ✅    | ✅      | ✅     | ❌    |
| Penggunaan Token lintas akun          | ✅    | ✅      | ✅     | ❌    |
| Harga & Kurs                          | ✅    | ✅      | ❌     | ❌    |
| Quick-view Usage Bulan Ini di modul   | ✅    | ✅      | ✅     | ✅    |

## AI Provider Configuration

| Provider      | Key Env              | Client File                              |
| ------------- | -------------------- | ---------------------------------------- |
| Gemini        | `GEMINI_API_KEY`     | `apps/api/src/lib/gemini.ts`             |
| OpenRouter    | `OPENROUTER_API_KEY` | `apps/api/src/lib/openrouter.ts`         |
| DeepSeek      | `DEEPSEEK_API_KEY`   | `apps/api/src/lib/deepseek.ts`           |

- Semua AI calls dicatat ke `ai_usage_logs` via `logAiUsage()`
- Provider dipilih via `resolveModelProvider()` dengan `MODEL_REGISTRY`
- OpenRouter: 4-attempt retry untuk 429
- Status logging: `success`, `failed`, `timeout`

## Billing

- **Pricing**: Disimpan per model di `ai_pricing_settings`
- **Kurs**: Global di `ai_billing_settings` (singleton, 1 baris)
- **Snapshot**: Harga dan kurs disimpan saat request terjadi — histori tidak berubah walau setting di-update
- **Time Zone**: Default `Asia/Jakarta` (WIB) untuk semua periode

## Telefun Scoring Worker

Service Railway production terpisah sejak 19 Agu 2026 (commit `60bd008`):

- **Start:** `pnpm --filter @trainers/api start:telefun-scoring-worker` → `tsx src/workers/telefun-scoring-worker-runtime.ts`
- **Health:** internal `http://127.0.0.1:9100` (bounded `TELEFUN_INTERNAL_TOKEN`; bukan endpoint publik)
- **Loop:** batch 30s default (`TELEFUN_SCORING_WORKER_INTERVAL_MS`), non-overlapping, graceful shutdown dengan atomic claim release
- **Incident 19 Agu 2026:** crash-loop karena env wajib tidak terpasang di service (validasi fail-fast `apps/api/src/lib/env.ts`) + `TELEFUN_SCORING_WORKER_ENABLED=false`. Fix: mirror env dari API service + set ENABLED=true. Deployment `cae2ac75` RUNNING.
- **Pantauan:** log batch `[TelefunWorker] Batch: N processed, C completed, R rescheduled, F failed`; sesi stuck `recording_status=pending` (finalize client-side tidak pernah terjadi) akan terus gagal sampai backstop server-side diimplementasikan (deferred 19 Agu 2026).

## Activity Logs

Modul audit log di `/dashboard/activities`:
- Search, filter, pagination
- CSV export
- Delete (admin/trainer)
- Mencakup SIDAK, Profiler, User Management

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [💬 KETIK](/trainerkontakojk-gif/trainerssuperappvite/wiki/KETIK) • [📊 SIDAK](/trainerkontakojk-gif/trainerssuperappvite/wiki/SIDAK) • [📞 Telefun](/trainerkontakojk-gif/trainerssuperappvite/wiki/Telefun) • [🚢 Deployment](/trainerkontakojk-gif/trainerssuperappvite/wiki/Deployment) • [🗄️ Database](/trainerkontakojk-gif/trainerssuperappvite/wiki/Database)

## Referensi

- Source: [`docs/MONITORING_TOKEN_USAGE_BILLING.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/MONITORING_TOKEN_USAGE_BILLING.md) — dokumentasi monitoring & billing
- [`docs/auth-rbac.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/auth-rbac.md) — access matrix
- `apps/api/src/lib/ai-models.ts` — canonical model mapping
