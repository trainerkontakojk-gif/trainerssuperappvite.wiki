# 🗄️ Database

Trainers SuperApp menggunakan **Supabase (PostgreSQL)** sebagai database utama dengan **Row Level Security (RLS)** dan **Explicit Data API Grants**.

## Prinsip Keamanan

- **Deny-by-Default**: Tidak ada akses tabel tanpa izin eksplisit
- **Dua Lapisan**: Explicit Grants (table-level) + RLS (row-level)
- **Peran `anon` dan `public`**: Tidak punya akses ke tabel aplikasi mana pun

## Tabel Utama

### Core Tables

| Tabel                          | Fungsi                                                |
| ------------------------------ | ----------------------------------------------------- |
| `profiles`                     | Profil user (auth.users terintegrasi)                 |
| `results`                      | Hasil simulasi legacy/kompatibilitas                  |
| `user_settings`                | Settings modul per user (KETIK, PDKT, TELEFUN)        |

### Modul Simulasi

| Tabel                          | Fungsi                                                |
| ------------------------------ | ----------------------------------------------------- |
| `ketik_history`                | Riwayat sesi KETIK                                    |
| `ketik_session_reviews`        | Hasil review AI per sesi KETIK                        |
| `pdkt_history`                 | Riwayat sesi PDKT                                     |
| `pdkt_mailbox_items`           | Kotak masuk simulasi PDKT persisten                   |
| `telefun_history`              | Riwayat sesi TELEFUN                                  |
| `telefun_replay_annotations`   | Anotasi AI dan manual untuk Replay Telefun            |

### Profiler (KTP)

| Tabel                          | Fungsi                                                |
| ------------------------------ | ----------------------------------------------------- |
| `profiler_years`               | Tahun database                                        |
| `profiler_folders`             | Batch atau grup peserta (folder bertingkat)           |
| `profiler_peserta`             | Data detail peserta (NIK, Alamat, Foto)               |
| `profiler_tim_list`            | Daftar tim operasional                                |

### SIDAK (QA)

| Tabel                          | Fungsi                                                |
| ------------------------------ | ----------------------------------------------------- |
| `qa_periods`                   | Definisi periode audit                                |
| `qa_temuan`                    | Data utama audit (Agent, Tim, Temuan, Skor)           |
| `qa_indicators`                | Parameter penilaian audit                             |
| `qa_service_weights`           | Bobot default per service type                        |
| `qa_service_rule_versions`     | Versioned rules per service+periode                   |
| `qa_service_rule_indicators`   | Snapshot indikator per rule version                   |
| `qa_dashboard_period_summary`  | Summary KPI per periode per service per folder        |
| `qa_dashboard_agent_period_summary` | Skor per agent per periode per service          |

### Admin & Access Control

| Tabel                          | Fungsi                                                |
| ------------------------------ | ----------------------------------------------------- |
| `access_groups`                | Definisi access group                                 |
| `access_group_items`           | Item scope individual                                |
| `leader_access_requests`       | Request approval per leader per module                |

### AI Usage & Billing

| Tabel                          | Fungsi                                                |
| ------------------------------ | ----------------------------------------------------- |
| `ai_usage_logs`                | Log per AI call (sukses/gagal/timeout)                |
| `ai_pricing_settings`          | Harga token input/output per model                    |
| `ai_billing_settings`          | Singleton: kurs USD/IDR global                        |

## Row Level Security (RLS) Matrix

| Tabel                       | Agent                 | Leader                    | Trainer/Admin            |
| --------------------------- | --------------------- | ------------------------- | ------------------------ |
| `profiles`                  | Read Own, Insert Own  | Read All                  | Mutasi via service role  |
| `profiler_peserta`          | No Access             | Read (scoped)             | Full CRUD                |
| `qa_temuan`                 | Read (Own by email)   | Read (scoped)             | Full CRUD                |
| `ketik_history`             | Read/Write/Delete Own | No Access                 | No Access                |
| `telefun_history`           | Read/Write/Delete Own | No Access                 | Read/Delete              |

> **Catatan**: Tabel monitoring (`ai_usage_logs`, `ai_pricing_settings`, `ai_billing_settings`) dan materialized view `mv_qa_period_summary` memiliki **zero client-side grants** — hanya bisa diakses via service role di backend.

## Storage Buckets

| Bucket               | Read                    | Write                          |
| -------------------- | ----------------------- | ------------------------------ |
| `profiler-foto`      | Public                  | Trainer, Admin                 |
| `reports`            | Role-gated              | Backend (service role)          |
| `telefun-recordings` | Private (signed URL)    | Backend (service role)          |

## Migrations

Semua schema dikelola di `supabase/migrations/` (44 file, fully idempotent):

- `000_profiles_core.sql` — Profiles & auth
- `001_sidak_core.sql` — SIDAK tables
- `002_ketik_pdkt_core.sql` — KETIK, PDKT, AI usage
- `003_telefun_core.sql` — Telefun
- `004_admin_core.sql` — Admin management
- `005–017` — Carbon copy, user settings, RLS hardening, storage
- `20260520–20260630` — Timestamp migrations (parity, indexes, fixes)

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [🔐 Security & Access](/trainerkontakojk-gif/trainerssuperappvite/wiki/Security-and-Access) • [🚢 Deployment](/trainerkontakojk-gif/trainerssuperappvite/wiki/Deployment)

## Referensi

- Source: [`docs/database.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/database.md) — dokumentasi database lengkap
- [`docs/auth-rbac.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/auth-rbac.md) — auth & RBAC
- `supabase/migrations/` di source repo
