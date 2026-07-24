# 💬 KETIK

**KETIK** (Kelas Etika & Trik Komunikasi) adalah modul simulasi chat untuk melatih agen menghadapi konsumen AI dalam skenario layanan OJK 157.

## Fitur Utama

| Fitur                    | Deskripsi                                                                                                |
| ------------------------ | -------------------------------------------------------------------------------------------------------- |
| **AI Consumer Roleplay** | Gemini, OpenRouter, atau DeepSeek memainkan konsumen berdasarkan skenario, persona, identitas, dan skrip |
| **Custom Scenario**      | Trainer dapat mengatur deskripsi skenario, skrip percakapan, persona, identitas, durasi, dan gambar      |
| **Async Review**         | Setelah sesi selesai, review AI menilai lima dimensi 0–100                                               |
| **History**              | Percakapan, timing, provider, token usage, dan hasil review disimpan di `ketik_history`                  |
| **Prompt Hardening**     | Data skenario dan history diserialisasi terstruktur untuk mengurangi prompt injection dan role confusion |

## Route dan Akses

| Area             | Route               | Akses                           |
| ---------------- | ------------------- | ------------------------------- |
| Landing/settings | `/ketik`            | User KETIK terautentikasi       |
| Simulasi         | `/ketik/simulation` | User KETIK terautentikasi       |
| History          | `/ketik/history`    | Sesuai scope role dan ownership |
| Review           | Background API job  | Review lifecycle server-side    |

Backend tetap menjadi validator otoritatif untuk seluruh payload KETIK.

## Runtime Prompt Contract

Prompt konsumen dibangun di `apps/api/src/services/ketik/consumer-response.ts` dan policy serialization/compaction berada di `apps/api/src/services/ketik/prompt-policy.ts`.

### Structured Scenario Data

- `scenario.description`, `scenario.script`, persona, dan identitas diserialisasi sebagai data JSON di blok `<scenario_data>`.
- Karakter delimiter sensitif di-escape oleh serializer aktual.
- Deskripsi menetapkan fakta dan inti masalah; skrip mengatur alur. Jika fakta bertentangan, deskripsi menjadi acuan.
- Pola mencurigakan menghasilkan telemetry nama field tanpa mencatat isi input pengguna dan tidak diblokir hanya karena pattern match.

### Structured Conversation History

- Riwayat diserialisasi sebagai array objek `{ sender, text }` di blok `<conversation_data>`.
- Marker seperti `[AGEN]` atau `[KONSUMEN]` di dalam teks tidak dapat membentuk giliran baru.
- Full history tetap dipakai untuk persistensi, timing, dan deteksi injection; compaction hanya memengaruhi konteks yang dikirim ke provider AI.

### Provider-Aware Policy

| Provider              | Temperatur | Kebijakan skrip                               |
| --------------------- | ---------: | --------------------------------------------- |
| Gemini                |     `0.82` | Respons percakapan lebih natural/kreatif      |
| OpenRouter / DeepSeek |     `0.55` | Strict script reinforcement untuk konsistensi |

Asimetri ini disengaja dan didokumentasikan; jangan diseragamkan tanpa evidence evaluasi.

## Input Bounds dan Prompt Budget

| Input                  |                      Maksimum |
| ---------------------- | ----------------------------: |
| Chat message           | **20.000 karakter per pesan** |
| Scenario description   |           **12.000 karakter** |
| Scenario script        |           **20.000 karakter** |
| Consumer description   |            **4.000 karakter** |
| Total assembled prompt |          **100.000 karakter** |

Kebijakan budget bersifat **application-level dan character-based**, bukan klaim tentang token/context window provider tertentu.

Jika assembled prompt melampaui budget:

1. pesan lama dibuang secara utuh, dimulai dari yang paling lama;
2. pesan terbaru dipertahankan penuh selama masih muat dalam residual budget;
3. teks tidak pernah dipotong di tengah pesan dan tidak diringkas;
4. metadata `omittedEarlierMessages` mencatat jumlah pesan lama yang tidak disertakan.

UI mempertahankan teks over-limit di editor, menampilkan counter dan error, lalu memblokir Send/Enter sampai valid. Tidak ada silent truncation atau `maxLength`.

## Review Contract

Review KETIK memakai lima dimensi:

1. `empathy`
2. `probing`
3. `resolution`
4. `typo`
5. `compliance`

Final score dinormalisasi dari rata-rata lima kategori. `resolution_score` nullable agar review lama tetap kompatibel dan tidak menampilkan skor nol palsu.

## Status Implementasi

| Area                                   | Status                                                                                                |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| Structured prompt / input bounds       | Active on source [`main`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/tree/main)     |
| Send-while-loading permanent guardrail | Committed as [`8e0bc93`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/commit/8e0bc93) |
| Canonical docs update                  | Committed as [`c02671d`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/commit/c02671d) |

Implementasi sudah di-push ke `origin/main`.

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [📦 Modules](/trainerkontakojk-gif/trainerssuperappvite/wiki/Modules) • [📈 Operations & Monitoring](/trainerkontakojk-gif/trainerssuperappvite/wiki/Operations-and-Monitoring) • [📊 SIDAK](/trainerkontakojk-gif/trainerssuperappvite/wiki/SIDAK)

## Referensi Kanonik

- [`docs/ketik-system-prompt-audit.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/ketik-system-prompt-audit.md) — audit, remediation, limit, dan prompt budget
- [`packages/types/src/ketik.ts`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/packages/types/src/ketik.ts) — shared schemas dan input limits
- [`apps/api/src/services/ketik/prompt-policy.ts`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/apps/api/src/services/ketik/prompt-policy.ts) — serializer dan compaction policy
- [`apps/api/src/services/ketik/consumer-response.ts`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/apps/api/src/services/ketik/consumer-response.ts) — runtime consumer response

> Wiki adalah ringkasan navigasional. Jika berbeda, source code dan dokumentasi kanonik pada branch source yang sama menjadi acuan.
