# 📦 Modules

Berikut adalah modul-modul utama dalam Trainers SuperApp.

## 1. KETIK (Kelas Etika & Trik Komunikasi)

Simulasi chat untuk melatih komunikasi tertulis.

| Atribut    | Detail                                                                                                     |
| ---------- | ---------------------------------------------------------------------------------------------------------- |
| **Route**  | `/ketik`, `/ketik/simulation`, `/ketik/history`                                                            |
| **Fungsi** | Interaksi chat dengan AI roleplay konsumen                                                                 |
| **Skala**  | Skor review AI 0–100                                                                                       |
| **Akses**  | Semua role dapat simulasi; review: admin, trainer, qa                                                      |
| **Teknis** | History di `ketik_history`, review 5 dimensi, structured prompt data, total prompt budget 100.000 karakter |

KETIK menerima maksimum **20.000 karakter per pesan** tanpa silent truncation. Jika total assembled prompt melebihi budget, hanya konteks provider yang dikompaksi dengan membuang pesan lama secara utuh; full history tetap dipertahankan untuk persistensi dan proses runtime lain.

💬 Lihat halaman [💬 KETIK](/trainerkontakojk-gif/trainerssuperappvite/wiki/KETIK) untuk prompt contract, input bounds, review lifecycle, dan verification snapshot.

## 2. PDKT (Paham Dulu Kasih Tanggapan)

Workshop simulasi korespondensi email.

| Atribut    | Detail                                                                                                                                                                                                 |
| ---------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Route**  | `/pdkt`, `/pdkt/simulation`, `/pdkt/history`                                                                                                                                                           |
| **Fungsi** | Balas email keluhan pelanggan                                                                                                                                                                          |
| **Akses**  | Trainer, QA, Admin, Leader, Agent                                                                                                                                                                      |
| **Teknis** | Mailbox persisten di `pdkt_mailbox_items`, evaluasi async, prompt trust boundary (data-only escaped), strict Zod output, deterministic scoring (5-dimensi avg + conflict cap), hard ceiling 200K chars |

## 3. TELEFUN (Telephone Fun)

Simulasi panggilan suara dengan dual provider AI (Gemini Live + OpenAI Realtime).

| Atribut    | Detail                                                                                                |
| ---------- | ----------------------------------------------------------------------------------------------------- |
| **Route**  | `/telefun`                                                                                            |
| **Fungsi** | Latihan telepon dengan AI voice                                                                       |
| **Akses**  | Admin dan Trainer saja                                                                                |
| **Teknis** | WebSocket proxy → Gemini Live / OpenAI Realtime, provider adapter pattern, deterministic finalization |

📞 Lihat halaman [📞 Telefun](/trainerkontakojk-gif/trainerssuperappvite/wiki/Telefun) untuk detail lebih lanjut.

## 4. KTP / Profiler

Database peserta training dan agen aktif.

| Atribut    | Detail                                         |
| ---------- | ---------------------------------------------- |
| **Route**  | `/profiler`, dan 7 sub-routes                  |
| **Fungsi** | Manajemen data peserta, teams, upload          |
| **Fitur**  | Table, slides, analytics, export/import, teams |
| **Teknis** | 18+ endpoints, storage bucket `profiler-foto`  |

## 5. SIDAK (Sistem Informasi Data Analisis Kualitas)

Platform analytics kualitas QA.

| Atribut    | Detail                                                                  |
| ---------- | ----------------------------------------------------------------------- |
| **Route**  | 10+ sub-routes dari `/sidak`                                            |
| **Fungsi** | Scoring, ranking, forecasting temuan                                    |
| **Fitur**  | Dashboard, Input Audit, Ranking, Forecast, Reports, Agent Detail        |
| **Teknis** | Scoring engine di `apps/api/src/lib/scoring.ts`, 14 service sub-modules |

📊 Lihat halaman [📊 SIDAK](/trainerkontakojk-gif/trainerssuperappvite/wiki/SIDAK) untuk detail scoring, ranking, dan quickview.

## 6. Unified Dashboard

Pusat informasi untuk semua role.

| Atribut       | Detail                                            |
| ------------- | ------------------------------------------------- |
| **Route**     | `/dashboard` dan sub-routes                       |
| **Fungsi**    | KPI, monitoring, user management                  |
| **Sub-pages** | access-approval, access-groups, activities, users |

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [💬 KETIK](/trainerkontakojk-gif/trainerssuperappvite/wiki/KETIK) • [📞 Telefun](/trainerkontakojk-gif/trainerssuperappvite/wiki/Telefun) • [📊 SIDAK](/trainerkontakojk-gif/trainerssuperappvite/wiki/SIDAK) • [📈 Operations & Monitoring](/trainerkontakojk-gif/trainerssuperappvite/wiki/Operations-and-Monitoring)

## Referensi

- Source: [`docs/modules.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/modules.md) — dokumentasi modul lengkap
- [`docs/auth-rbac.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/auth-rbac.md) — matrix akses per role
