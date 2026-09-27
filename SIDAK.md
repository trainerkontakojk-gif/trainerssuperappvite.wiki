# 📊 SIDAK

**SIDAK** = Sistem Informasi Data Analisis Kualitas.

Platform analytics untuk memantau performa agent melalui data temuan QA.

## Routes

| Route                        | Fungsi                                              |
| ---------------------------- | --------------------------------------------------- |
| `/sidak`                     | Landing: 5 card links ke sub-modul                  |
| `/sidak/dashboard`           | KPI ringkasan, tren, Pareto chart, forecast toggle  |
| `/sidak/forecast`            | Workbench proyeksi layanan dan agent                |
| `/sidak/input`               | Entry temuan manual multi-step + Excel upload       |
| `/sidak/ranking`             | Ranking agent dengan rank change indicator          |
| `/sidak/settings`            | Service weights configuration dengan versioned rules|
| `/sidak/periods`             | Manajemen periode audit                             |
| `/sidak/agents`              | Direktori agent                                     |
| `/sidak/agents/$id`          | Agent Audit Dossier lengkap dengan quickview        |
| `/sidak/reports`             | Data vs AI report selection                         |
| `/sidak/reports-data`        | Filter Temuan + Rekomendasi, ekspor Excel            |
| `/sidak/reports-ai`          | AI-powered report generation                        |

## Laporan Data — kontrak tampilan dan ekspor

- Hanya baris temuan riil dengan **Temuan dan Rekomendasi terisi** yang masuk hitungan, pagination, tabel/daftar, serta Excel; phantom tidak ikut. Tabel desktop dan daftar mobile menampilkan isi QA tanpa truncation atau ringkasan AI.
- Filter Per Layanan dan Per Individu mendukung Parameter dari indikator aktif; Per Individu wajib memilih agen. Bulan berlabel Januari–Desember, default setahun penuh. Saat katalog Parameter belum siap atau gagal, pencarian ditahan dan tersedia retry.
- File Excel memakai baris yang sama; kolom Rekomendasi diberi header `Seharusnya`. **Format sel belum identik:** tiket dan teks di layar dipangkas spasi, tiket kosong menjadi `-`; Excel masih menyimpan nilai mentah dan tiket kosong menjadi sel kosong.
- Regresi halaman/unduhan Excel ada di `apps/web/e2e/sidak-reports-data.spec.ts` dengan mock dan guard jaringan fail-closed. Satu unit helper-only untuk Temuan hanya-spasi tetap dipertahankan karena baris tersebut tak mencapai halaman. Lihat [kontrak Workspace Data](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/SIDAK_LOGIC_AND_SCORING.md#logika-workspace-data-data-report) untuk rincian kanonik.

## Scoring Engine

SIDAK memiliki 3 mode skor:

| Mode          | Rumus                                                              |
| ------------- | ------------------------------------------------------------------ |
| `flat`        | `score = (sum((nilai / 3) * bobot) / sum(bobot)) * 100`            |
| `no_category` | Sama seperti `flat`                                                |
| `weighted`    | Skor per kategori dulu, lalu gabung dengan bobot service           |

### Skor Agent

1. Hitung skor per sesi
2. Urutkan dari terendah ke tertinggi
3. Ambil maksimal **5 skor terburuk**
4. Jika < 5 sesi, isi sisa dengan `100`
5. Rata-ratakan

```text
finalAgentScore = (s1 + s2 + s3 + s4 + s5) / 5
```

### Ranking Approach E — Tie Contract

Ranking agent menggunakan **Approach E** dengan aturan:

- **Rank = 1 + count of agents with strictly fewer defects**
- **Temuan sama → rank sama** — tidak ada tie-breaking buatan
- Contoh: defects `[5, 5, 10]` → rank `1, 1, 3`
- Ranking dihitung per **Tim Gabungan** dan **Tim Leader** per tahun+layanan
- Denominator = jumlah agent audited dalam folder scope

### Tied Peers Contract (`tiedAgents`)

Rank view menyertakan daftar agen lain yang berbagi peringkat sama:

| Kondisi          | Perilaku                                                     |
| ---------------- | ------------------------------------------------------------ |
| `null`           | Agent tidak ditemukan di `topAgents` (rank juga null)        |
| `[]`             | Agent ditemukan tapi tidak ada tie                           |
| `[1+ peers]`     | Ada 1+ agen dengan jumlah temuan identik                     |

**Aturan**:
- **Exclude viewed agent**: Agent yang sedang dilihat tidak muncul sebagai peer sendiri
- **Deterministic order**: `defects` descending, `nama` ascending sebagai tie-break
- **Tidak ada perubahan ranking/dashboard/forecast**: Quickview bersifat display-only

### UI Tampilan Tie

| Peer Count | Tampilan                                                             |
| ---------- | -------------------------------------------------------------------- |
| 1 peer     | `Berbagi peringkat X dengan {nama}` (inline)                         |
| 2 peers    | `Berbagi peringkat X dengan {nama1} dan {nama2}` (inline)            |
| 3+ peers   | `Berbagi peringkat X dengan {nama1} dan N agen lain` + tombol "Lihat" |

Untuk 3+ peer, komponen `TieDisclosure` menggunakan native button dengan atribut `aria-expanded`, `aria-controls`, dan dynamic `aria-label` untuk mengontrol visibilitas daftar bullet.

## Agent Quickview

Halaman `/sidak/agents/:id` menampilkan rail quickview dengan 3 segmen:

### 1. Tim Gabungan
- Folder induk dari batch/folder agent
- Ranking YTD dari tahun+layanan terpilih

### 2. Tim Leader
- Folder/batch agent yang langsung cocok
- Jika scopeId sama dengan Tim Gabungan, label "Cohort yang sama"

### 3. Forecast Tiga Bulan

| Status              | Label            | supportingText                   |
| ------------------- | ---------------- | -------------------------------- |
| `improving`         | Membaik          | Temuan diproyeksikan turun       |
| `declining`         | Memburuk         | Temuan diproyeksikan naik        |
| `stable`            | Stabil/Stagnan   | Perubahan belum signifikan       |
| `insufficient_data` | Data belum cukup | Butuh minimal 2 periode audit    |

**Regresi linear**: `slope = (n·Σxy − Σx·Σy) / (n·Σxx − Σx·Σx)`, dengan klasifikasi:
- `findingsSlope > +0.5` → `declining`
- `findingsSlope < −0.5` → `improving`
- Sisanya → `stable`
- `historicalCount < 2` → `insufficient_data`

## Dashboard Forecast

| State     | Makna                                   | Visual                                |
| --------- | --------------------------------------- | ------------------------------------- |
| `missing` | Belum ada snapshot                      | Button "Update Prediksi"              |
| `fresh`   | Snapshot ada, data masih sama           | Insight panel tampil                  |
| `stale`   | Snapshot ada, data historis berubah     | Button pulse animasi, insight hidden  |

- SHA-256 fingerprint untuk deteksi stale
- Cache-only lookup di mount page
- Narasi AI via Gemini 3.1 Flash Lite (temperature 0.3)
- Toggle visibility tanpa hapus snapshot

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [📦 Modules](/trainerkontakojk-gif/trainerssuperappvite/wiki/Modules) • [💬 KETIK](/trainerkontakojk-gif/trainerssuperappvite/wiki/KETIK) • [📞 Telefun](/trainerkontakojk-gif/trainerssuperappvite/wiki/Telefun) • [📈 Operations & Monitoring](/trainerkontakojk-gif/trainerssuperappvite/wiki/Operations-and-Monitoring)

## Referensi

- Source: [`docs/SIDAK_LOGIC_AND_SCORING.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/SIDAK_LOGIC_AND_SCORING.md) — dokumentasi scoring lengkap
- [`docs/forecasting-sidak.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/forecasting-sidak.md) — evaluasi metode forecasting
- [`docs/SIDAK_SCORING_GUARDRAILS.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/SIDAK_SCORING_GUARDRAILS.md) — guardrail perubahan scoring
