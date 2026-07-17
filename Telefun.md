# 📞 Telefun

**TELEFUN** = **Tele**phone **Fun** — Modul simulasi panggilan suara menggunakan **Gemini Live API**.

## Arsitektur

Modul Telefun terdiri dari 3 layer:

```
Frontend (React)         Backend API (Hono)          Proxy Server (WebSocket)
─────────────────        ──────────────────          ──────────────────────────
Settings Modal    ◀──▶   REST: sessions,       ◀──▶  Bridge ke Gemini Live API
Phone Interface   ◀──▶   settings, recordings         Reconnect logic
Review/Assessment ◀──▶   Scoring Worker               Drain coordinator
History Modal     ◀──▶   Analysis
```

## Fitur Utama

| Fitur                       | Deskripsi                                                  |
| --------------------------- | ---------------------------------------------------------- |
| **Live Voice Interface**    | Panggilan dengan ringtone, mic permission, WebSocket       |
| **Hold & Mute**             | Hold batas 1 menit (pertama), 3 menit (berikutnya)        |
| **Recording & History**     | Rekaman ke storage, riwayat di `telefun_history`           |
| **Voice Assessment**        | Analisis otomatis kualitas suara agen                     |
| **Realistic Mode**          | Hold consent, rude hold penalty, WPM analysis              |
| **Simulation Challenges**   | Maks 3 tantangan dinamis dalam system prompt               |
| **Expanded Voices**         | Opsi suara Gemini Live dengan gender consistency guards    |
| **Auto Hangup**             | Batas durasi dengan reminder audio/text bertahap           |

## Akses

| Role      | Akses Telefun |
| --------- | ------------- |
| **Admin** | ✅ Full       |
| **Trainer**| ✅ Full      |
| **Leader** | ❌ Diblokir   |
| **Agent**  | ❌ Diblokir   |

User non-admin/trainer melihat modal "Akses Terbatas" dan redirect ke dashboard.

## Gemini Live JSON Protocol

- Format JSON terstruktur untuk setup dan chunk audio base64
- Audio: MIME `audio/pcm;rate=16000`
- Output suara didecode dari JSON inline base64 PCM (default 24 kHz)
- First-message WebSocket authentication
- Setup Complete Gating: audio dikirim hanya setelah `setupComplete`

## Scoring Lifecycle

Deterministic finalization sequence:
1. Upload Recording
2. Patch Metadata
3. Finalize Path
4. Request Scoring
5. Patch Score & Feedback

Status scoring: `succeeded`, `failed`, `skipped`.

## WebSocket Close-Code Mapping

| Code | Makna                                       |
| ---- | ------------------------------------------- |
| 1000 | Normal close (user) — tidak ditampilkan     |
| 1005 | Diagnostik jaringan, bukan error pengguna   |
| 1006 | Connection drop                             |
| 1011 | Gemini API error                            |
| 4001 | Token login kadaluarsa                      |
| 4003 | Origin ditolak                              |

## Referensi

- Source: [`docs/telefun.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/telefun.md) — dokumentasi Telefun lengkap
- [`docs/TELEFUN_ASSESSMENT_CONTRACT.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/TELEFUN_ASSESSMENT_CONTRACT.md) — kontrak penilaian suara
