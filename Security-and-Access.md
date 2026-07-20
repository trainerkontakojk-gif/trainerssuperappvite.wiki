# 🔐 Security & Access Control

## Role Hierarchy

| Role        | Deskripsi               | Hak Akses Utama                                                                           |
| ----------- | ----------------------- | ----------------------------------------------------------------------------------------- |
| **Admin**   | Pengelola Sistem        | Full akses, manajemen user, audit logs, konfigurasi sistem                                |
| **Trainer** | Operasional Utama       | Profiler CRUD, SIDAK input & setting, monitoring, editor pricing, audit logs terbatas     |
| **Leader**  | Pengawas Tim            | Dashboard tim, monitoring tim, usage billing lintas akun, data Profiler (scoped)          |
| **Agent**   | Pengguna Simulasi       | KETIK, PDKT, TELEFUN (terbatas), dashboard pribadi                                        |

## Authentication Flow

1. **Registrasi**: Email/Password atau Google SSO
2. **Auto-Provisioning (Google SSO)**: Profile dibuat otomatis dengan status `pending`
3. **Pending → Approval**: Admin/Trainer approve di `/dashboard/users`
4. **Approved Access**: User dapat akses dashboard dan modul sesuai role

## Route & Middleware Protection

### Backend (Hono)

- `authMiddleware` — JWT validation (global di `/v1/*`)
- `requireRole()` — per-route di 48+ endpoints

### Frontend (Vite)

- TanStack Router route guards di `Layout.tsx`
- Lazy loading semua 37 route

| Module            | Endpoints | Read Roles                                         | Write Roles                    |
| ----------------- | --------- | -------------------------------------------------- | ------------------------------ |
| **SIDAK**         | 15        | admin, trainer, qa, tl, spv, om                    | admin, trainer, qa             |
| **Profiler**      | 23        | admin, trainer, qa, tl, spv, om                    | admin, trainer, qa             |
| **PDKT**          | 16        | admin, trainer, qa                                 | admin, trainer, qa             |
| **AI Monitoring** | 5         | admin, trainer, leader (aggregated)                | admin, trainer (pricing)       |
| **KETIK**         | 4         | admin, trainer, leader, qa, tl, spv, om, agent     | admin, trainer, leader, qa, tl, spv, om, agent |
| **Admin**         | 8         | admin only                                         | admin only                     |

## Profile Read Contract

| Kondisi                        | Hasil                               |
| ------------------------------ | ----------------------------------- |
| Tidak ada sesi                 | Redirect ke login                   |
| `pending`                      | Redirect ke `/waiting-approval`     |
| `rejected`                     | Sign-out + redirect ke login        |
| `is_deleted = true`            | Sign-out + redirect ke login        |
| Role tidak diizinkan           | Redirect ke `/dashboard`            |
| Profil gagal dibaca sementara  | Toleran, sesi dipertahankan         |
| Ghost profile                  | Redirect ke `/waiting-approval`     |

## Client-Side Session Lifetime

| Parameter              | Value           |
| ---------------------- | --------------- |
| **Max lifetime**       | 8 jam           |
| **Idle timeout**       | 30 menit        |
| **Grace period**       | 5 menit (modal) |
| **Cross-tab sync**     | localStorage    |

## Logout Guest Lock

Saat user logout, marker `trainers_logout_guest_lock` ditulis ke localStorage untuk mencegah auto-login otomatis. Lock dilepas saat login eksplisit berikutnya.

## Database Security

Lihat [🗄️ Database](/trainerkontakojk-gif/trainerssuperappvite/wiki/Database) untuk detail RLS matrix dan explicit grants.

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [🗄️ Database](/trainerkontakojk-gif/trainerssuperappvite/wiki/Database) • [🚢 Deployment](/trainerkontakojk-gif/trainerssuperappvite/wiki/Deployment) • [📈 Operations & Monitoring](/trainerkontakojk-gif/trainerssuperappvite/wiki/Operations-and-Monitoring)

## Referensi

- Source: [`docs/auth-rbac.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/auth-rbac.md) — dokumentasi RBAC lengkap
- [`docs/database.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/database.md) — RLS dan explicit grants
