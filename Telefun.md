# 📞 Telefun

**TELEFUN** = **Tele**phone **Fun** — Modul simulasi panggilan suara realtime menggunakan **dual provider**: **Gemini Live API** (default) dan **OpenAI Realtime API** (`gpt-realtime-2.1`, `gpt-realtime-2.1-mini`).

## Arsitektur

Modul Telefun terdiri dari **3 layer** yang bekerja bersama:

```
Frontend (React)         Backend API (Hono)          Proxy Server (WebSocket)
─────────────────        ──────────────────          ──────────────────────────
Settings Modal    ◀──▶   REST: sessions,       ◀──▶  Bridge ke provider API
Phone Interface   ◀──▶   settings, recordings         Reconnect logic
Review/Assessment ◀──▶   Scoring Worker               Drain coordinator
History Modal     ◀──▶   Analysis                     Transcript collector
                                                      Usage tracking
                                                      Provider adapter *
                                                      ├─ GeminiLiveAdapter
                                                      └─ OpenAIRealtimeAdapter
```

Provider adapter dipilih saat sesi sesuai model yang dipilih di settings (default: Gemini Live).

## Fitur Utama

| Fitur                       | Deskripsi                                                  |
| --------------------------- | ---------------------------------------------------------- |
| **Live Voice Interface**    | Panggilan dengan ringtone, mic permission, WebSocket — mendukung Gemini Live + OpenAI Realtime |
| **Hold & Mute**             | Hold batas 1 menit (pertama), 3 menit (berikutnya)        |
| **Recording & History**     | Rekaman ke storage, riwayat di `telefun_history`           |
| **Voice Assessment**        | Analisis otomatis kualitas suara agen                     |
| **Realistic Mode**          | Hold consent, rude hold penalty, WPM analysis              |
| **Simulation Challenges**   | Maks 3 tantangan dari registry source of truth, prompt-first, tanpa orchestrator browser |
| **Expanded Voices**         | Opsi suara Gemini Live + GPT Realtime dengan gender consistency guards |
| **Auto Hangup**             | Batas durasi dengan timer aplikasi + time cue bertahap     |

## Akses

| Role      | Akses Telefun |
| --------- | ------------- |
| **Admin** | ✅ Full       |
| **Trainer**| ✅ Full      |
| **Leader** | ❌ Diblokir   |
| **Agent**  | ❌ Diblokir   |

User non-admin/trainer melihat modal "Akses Terbatas" dan redirect ke dashboard.

## Live Protocol (Dual Provider)

### Gemini Live (default)
- Setup: `setup` message dengan `systemInstruction` + `voiceConfig`
- Audio: `realtimeInput.mediaChunks` base64 PCM (`audio/pcm;rate=16000`)
- Output: JSON inline base64 PCM (default 24 kHz)
- Gating: audio dikirim hanya setelah `setupComplete`

### OpenAI Realtime
- Setup: `session.update` dengan `instructions` + `voice` + `modalities`
- Audio: `input_audio_buffer.append` base64 PCM
- Input transcription: `conversation.item.create` + `response.create`
- Gating: audio dikirim hanya setelah `session.created`

### Umum
- First-message WebSocket authentication (JWT)
- Format JSON terstruktur untuk setup dan chunk audio
- Time cue runtime disisipkan via `[TELEFUN_CONTROL:TIME_CUE]` — marker kontrak, bukan ucapan agen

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
| 1011 | Provider API error (Gemini/OpenAI)          |
| 4001 | Token login kadaluarsa                      |
| 4003 | Origin ditolak                              |
| 4004 | Model/transport tidak valid                 |

## Prompt Perilaku Konsumen

Prompt konsumen hidup di **frontend** (`apps/web/`). Prompt awal dikirim sebagai `setup.systemInstruction` ke Gemini Live atau `session.update.instructions` ke OpenAI Realtime.

| Komponen Prompt              | Lokasi                                           | Fungsi                              |
| ---------------------------- | ------------------------------------------------ | ----------------------------------- |
| `promptBuilder.ts`           | `apps/web/src/routes/telefun/services/`          | Otak prompt — membangun system instruction |
| `simulationChallenges.ts`    | `apps/web/src/routes/telefun/services/`          | Source of truth registry tantangan + interruption policy |
| `consumerType.id`            | Settings Konsumen                                 | ID stabil + deskripsi lengkap persona (`getEmotionInstruction()`) |
| `[TELEFUN_CONTROL:TIME_CUE]` | `promptBuilder.ts` → `getTimeCueInstruction()`    | Marker time cue runtime (bukan ucapan AI) |

- `settings.systemInstruction` **sudah dibuang** — source of truth adalah scenario + promptBuilder.
- Challenge registry di `simulationChallenges.ts` adalah source of truth untuk tantangan dan kebijakan interruption.
- `maxCallDuration` hanya timer aplikasi; AI tidak menerima durasi total.
- Voice dipilih runtime berdasarkan gender persona, bukan hardcode settings.

## Navigasi Wiki

[🏠 Home](/trainerkontakojk-gif/trainerssuperappvite/wiki/Home) • [📖 Wiki Navigasi](/trainerkontakojk-gif/trainerssuperappvite/wiki/Wiki-Navigasi) • [📦 Modules](/trainerkontakojk-gif/trainerssuperappvite/wiki/Modules) • [📈 Operations & Monitoring](/trainerkontakojk-gif/trainerssuperappvite/wiki/Operations-and-Monitoring) • [🔐 Security & Access](/trainerkontakojk-gif/trainerssuperappvite/wiki/Security-and-Access)

## Referensi

- **Dokumentasi kanonik:** [`docs/telefun.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/telefun.md) — dokumentasi Telefun lengkap (arsitektur, struktur file, behavior, prompt, API, env)
- **Kontrak penilaian suara:** [`docs/TELEFUN_ASSESSMENT_CONTRACT.md`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/docs/TELEFUN_ASSESSMENT_CONTRACT.md) — scoring dan hold assessment
- **Source code proxy:** [`apps/telefun/`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/tree/main/apps/telefun) — server WebSocket, provider adapter, transcript, usage tracking
