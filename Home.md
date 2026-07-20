# 🏠 Trainers SuperApp — Wiki

Selamat datang di **GitHub Wiki** proyek **Trainers SuperApp** — platform pelatihan dan monitoring kualitas untuk OJK 157.

## 🎯 Tujuan Aplikasi

Trainers SuperApp adalah platform monorepo modern yang digunakan untuk:

- **Simulasi Pelatihan**: KETIK (chat), PDKT (email), dan TELEFUN (voice call) dengan AI
- **Manajemen Peserta**: Database peserta training (KTP/Profiler)
- **Analisis Kualitas**: SIDAK — scoring, ranking, forecasting temuan audit
- **Monitoring & Billing**: Pelacakan usage AI dan estimasi biaya bulanan

## 🧱 Tech Stack

| Layer            | Teknologi                                                                 |
| ---------------- | ------------------------------------------------------------------------- |
| **Monorepo**     | [Turborepo](https://turbo.build/) + [pnpm](https://pnpm.io/)              |
| **Frontend**     | [Vite](https://vitejs.dev/) + [React 19](https://react.dev/) + [TanStack Router v1](https://tanstack.com/router) |
| **Backend**      | [Hono](https://hono.dev/) (Node.js HTTP)                                  |
| **Database**     | [Supabase](https://supabase.com/) (PostgreSQL, Auth, RLS, Storage)        |
| **AI Providers** | OpenAI, Google Gemini, OpenRouter, DeepSeek                               |
| **Styling**      | [Tailwind CSS 4](https://tailwindcss.com/) + [Framer Motion](https://www.framer.com/motion/) |
| **Deploy**       | Railway (primary), Vercel (backup frontend)                               |

## 🧭 Navigasi Cepat

- [[Getting-Started|🚀 Getting Started]] — Setup lokal & env
- [[Architecture|🏗️ Architecture]] — Struktur monorepo & data flow
- [[Modules|📦 Modules]] — Fungsi setiap modul
- [[KETIK|💬 KETIK]] — Simulasi chat AI, prompt contract, input bounds, dan review
- [[SIDAK|📊 SIDAK]] — Logika scoring, ranking, forecasting
- [[Telefun|📞 Telefun]] — Simulasi voice call
- [[Database|🗄️ Database]] — Schema, RLS, security
- [[Deployment|🚢 Deployment]] — Panduan deploy Railway & Vercel
- [[Security-and-Access|🔐 Security & Access]] — Auth, RBAC, profile contract
- [[Operations-and-Monitoring|📈 Operations & Monitoring]] — AI usage billing, monitoring
- [[Contributing|🤝 Contributing]] — Panduan kontribusi

## 📋 Modul Inti Saat Ini

| Modul                                    | Deskripsi                                    | Status               |
| ---------------------------------------- | -------------------------------------------- | -------------------- |
| **KETIK** (Kelas Etika & Trik Komunikasi) | Simulasi chat dengan AI roleplay konsumen    | ✅ Active            |
| **PDKT** (Paham Dulu Kasih Tanggapan)     | Simulasi korespondensi email                 | ✅ Active            |
| **TELEFUN** (Telephone Fun)               | Simulasi panggilan suara realtime (Gemini Live + OpenAI Realtime) | ✅ Active            |
| **KTP/Profiler**                          | Database peserta training & agen             | ✅ Active            |
| **SIDAK** (Sistem Informasi Data Analisis Kualitas) | Scoring, ranking, forecasting QA | ✅ Active            |
| **Dashboard**                             | KPI ringkasan, monitoring, user management   | ✅ Active            |

## 📜 Kebijakan Source of Truth

> **Dokumentasi kanonik** berada di repositori source: [`trainerkontakojk-gif/trainerssuperappvite`](https://github.com/trainerkontakojk-gif/trainerssuperappvite).

Wiki ini adalah **ringkasan navigasional** yang mengarahkan ke dokumentasi lengkap di source repo. Selalu rujuk ke file berikut untuk detail akurat:

| Topik                       | File Kanonik                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------- |
| Arsitektur & Stack          | [`docs/architecture.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/architecture.md) |
| Modul Aplikasi              | [`docs/modules.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/modules.md) |
| Database & RLS              | [`docs/database.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/database.md) |
| Auth & RBAC                 | [`docs/auth-rbac.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/auth-rbac.md) |
| SIDAK Logic & Scoring       | [`docs/SIDAK_LOGIC_AND_SCORING.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/SIDAK_LOGIC_AND_SCORING.md) |
| Deployment                  | [`docs/deployment.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/deployment.md) |
| KETIK Prompt & Review       | [`docs/ketik-system-prompt-audit.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/ketik-system-prompt-audit.md) |
| Telefun                     | [`docs/telefun.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/telefun.md) |
| Monitoring & Billing        | [`docs/MONITORING_TOKEN_USAGE_BILLING.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/MONITORING_TOKEN_USAGE_BILLING.md) |
| Forecasting SIDAK           | [`docs/forecasting-sidak.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/forecasting-sidak.md) |

> **Catatan**: Wiki ini dikelola sebagai *supplement*, bukan pengganti dokumentasi kanonik. Jika ada perbedaan, file di branch `main` source repo adalah otoritatif.
