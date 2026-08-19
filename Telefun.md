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
| **Persona Prompt Engine**   | System instruction adaptif per consumer type: patience ladder, motivation bertingkat, reaction guidance, knowledge boundaries, scenario sanitization — prompt-only, tanpa perubahan runtime |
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

### Scoring Worker & Recording Pipeline (2026-08-19)

- **Scoring worker** sekarang jadi service Railway production terpisah (`@trainers/scoring-worker`, commit `60bd008`) dengan health endpoint internal `127.0.0.1:9100` (bounded `TELEFUN_INTERNAL_TOKEN`), batch loop non-overlapping, graceful shutdown atomic. Runtime fail-fast: env wajib mirror API service + `TELEFUN_SCORING_WORKER_ENABLED=true`.
- **Recording upload dilakukan browser** langsung ke bucket Supabase `telefun-recordings` (`{userId}/{sessionId}/full_call.webm`), lalu browser memanggil `finalize-recording` → `remux-recording`. Broker Telefun tidak meng-upload; ia hanya men-set status session.
- **Gap terdiagnosa:** tidak ada backstop server-side untuk `recording_status`. Kalau browser mati/terputus sebelum finalize, session stuck `pending` selamanya (bukti: stuck sejak 13 Jun 2026) dan scoring gagal karena audio tidak ada. Fix (backstop stale-pending) **deferred per keputusan Fajar 19 Agu 2026**.
- **Bukti produksi 19 Agu 2026:** 2 session sukses end-to-end (`scoring_status=completed`, recording `uploaded`), 3 session lain stuck pending. Worker mengeksekusi scoring dengan benar bila recording tersedia.

### Provider-Matched Scoring (2026-07-20)

Penilaian kualitas suara kini **provider-matched** — evaluator dipilih menyesuaikan model live session:

| Live model provider | Evaluator | Path |
| --------------------|-----------|------|
| `gpt-realtime-2.1` / `gpt-realtime-2.1-mini` | OpenAI (exact model) | API → internal endpoint Telefun → isolated GPT Realtime |
| Gemini live / null / legacy | Gemini 3.5 Flash | API → `telefun-analysis.ts` (in-place) |

- Routing key: kolom `telefun_model_id` di `telefun_history`.
- API service **tidak** memegang `OPENAI_API_KEY` untuk scoring. API memanggil **internal endpoint** milik service Telefun (server-to-server, auth `TELEFUN_INTERNAL_TOKEN`).
- Internal endpoint memuat **hanya** rekaman agen sesi *claimed* (`agent_recording_path`), lalu konversi FFmpeg → 24 kHz PCM16 mono, evaluasi via GPT Realtime terisolasi, validasi ke `TELEFUN_VOICE_ASSESSMENT_JSON_SCHEMA`, lalu persist `voice_quality_assessment` + `scoring_provider`.
- **Fail-closed:** jika `TELEFUN_INTERNAL_TOKEN`/`TELEFUN_INTERNAL_URL` tidak ada → error permanen (job tidak di-reschedule diam-diam). Tidak ada Gemini fallback untuk sesi OpenAI.
- Env: `TELEFUN_INTERNAL_URL` (hanya API), `TELEFUN_INTERNAL_TOKEN` (shared server-only, API + Telefun). Lihat `docs/deployment.md`.

## Profil Komunikasi / Radar

Setelah scoring selesai, sistem membangun **communication profile** dari assessment melalui `buildCommunicationProfileFromAssessment()`. Profile ini ditampilkan sebagai **radar chart** + **metric cards** untuk 5 aspek komunikasi.

### Metrik & Target

| Metrik | Target QA | Arah efektif |
| ------ | --------- | ------------ |
| Speaking Rate | 70 (130–150 WPM ideal) | match_target |
| Intonation | 80 | match_target |
| Articulation | 90 | match_target |
| Fillers (↓) | count ≤ 3 / radar guide 20 | lower_raw_is_better |
| Tone | 85 | match_target |

### Status dari Deviasi Absolut (4 Non-Fillers)

Empat metrik non-Fillers dinilai dari **deviasi absolut** `displayScore` terhadap target:

| Deviasi | Status |
| ------- | ------ |
| ≤ 10 | ✅ Baik (good) |
| ≤ 25 | ⚠️ Cukup (needs_improvement) |
| > 25 | ❌ Kurang (poor) |

Lihat `getMetricStatus()`.

### Fillers — Radar Burden vs. Kartu

Fillers memiliki dua representasi berbeda di radar dan kartu:

- **Radar (burden, lower_is_better):** `displayScore` dihitung sebagai `count / 15 × 100` (di-clamp ke 100). Target visual radar = **20** (setara count 3). Semakin rendah semakin baik; count 0 = pusat radar (terbaik). Label sumbu: `Fillers (↓)`.
- **Kartu metrik:** Menampilkan **count mentah** secara dominan, plus contoh kata pengisi (maks 8 chip). Target line: *"maksimal 3 · semakin sedikit semakin baik"*.
- **Formula burden:** `mapFillerCountToRadarBurden(count)` → `Math.min(100, Math.round((count / 15) * 100))`.
- **Status count:** ≤ 3 → good, ≤ 5 → needs_improvement, > 5 → poor. Lihat `evaluateFillerCountStatus()`.

### Cache Profile

Profile tersimpan (`assessment.communicationProfile`) divalidasi oleh `enrichAssessmentWithCommunicationProfile()`:

- Struktur harus memuat tepat 5 metrik kanonik sesuai `BENCHMARK_DEFAULTS`.
- Setiap metrik: `score`, `displayScore`, `targetScore`, `targetDirection`, `verdict`, `feedback` valid (finite number).
- `targetDirection` dan `evaluationMode` harus cocok dengan definisi terkini.
- Status harus cocok formula saat ini (non-Fillers via `getMetricStatus`, Fillers via `evaluateFillerCountStatus`).
- Fillers dipaksa rebuild jika `displayScore` tidak sesuai `mapFillerCountToRadarBurden()` (mencegah skor inverted lama).
- Profile invalid/stale dibangun ulang deterministik — tanpa migrasi database.

### Referensi Implementasi

- [`packages/types/src/telefun-communication-profile.ts`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/packages/types/src/telefun-communication-profile.ts) — shared contract: benchmark, normalisasi, evaluasi status, pembangunan profile
- [`VoiceRadarChart.tsx`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/apps/web/src/routes/telefun/components/VoiceRadarChart.tsx) — mapping data radar, target guide Fillers = 20
- [`VoiceRadarChartInner.tsx`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/apps/web/src/routes/telefun/components/VoiceRadarChartInner.tsx) — render Recharts radar: target-ideal semantics (Fillers lower_is_better); status via shared builder
- [`VoiceMetricCards.tsx`](https://github.com/trainerkontakojk-gif/trainerssuperappvite/blob/main/apps/web/src/routes/telefun/components/VoiceMetricCards.tsx) — kartu metrik: count mentah, contoh kata pengisi, tip perbaikan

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

Prompt konsumen hidup di **frontend** (`apps/web/`). Prompt awal dikirim sebagai `setup.systemInstruction` ke Gemini Live atau `session.update.instructions` ke OpenAI Realtime. System instruction dibangun oleh `buildTelefunLiveSystemInstruction()` di `promptBuilder.ts` — satu source of truth untuk kedua provider.

### Komponen Prompt

| Komponen Prompt              | Lokasi                                           | Fungsi                              |
| ---------------------------- | ------------------------------------------------ | ----------------------------------- |
| `promptBuilder.ts`           | `apps/web/src/routes/telefun/services/`          | Otak prompt — membangun system instruction lengkap |
| `buildTelefunLiveSystemInstruction()` | `promptBuilder.ts`                     | System instruction: roleplay, identitas, emosi, skenario, kontrol runtime, aturan roleplay, etika telepon |
| `simulationChallenges.ts`    | `apps/web/src/routes/telefun/services/`          | Source of truth registry tantangan + interruption policy |
| `consumerType.id`            | Settings Konsumen                                 | ID stabil + deskripsi lengkap persona + patience/objection ladder + reaction guidance |
| `getEmotionInstruction()`    | `promptBuilder.ts`                                | Emosi + TANGGA KESABARAN DAN KEBERATAN per tipe konsumen |
| `getMotivationInstruction()` | `promptBuilder.ts`                                | MOTIVASI BERTINGKAT: permukaan → kekhawatiran → deal-breaker |
| `getReactionInstruction()`   | `promptBuilder.ts`                                | REAKSI TERHADAP PERLAKUAN AGEN per tipe konsumen |
| `getKnowledgeBoundaryInstruction()` | `promptBuilder.ts`                        | BATAS PENGETAHUAN KONSUMEN: awam vs paham sebagai pengguna |
| `getPersonaSeed()`           | `promptBuilder.ts`                                | BENIH KONSISTENSI: hash 8 karakter dari identity + skenario + consumerType |
| `getTimeCueInstruction()`    | `promptBuilder.ts`                                | Marker time cue runtime (bukan ucapan AI) |
| `sanitizeScenarioText()`     | `promptBuilder.ts`                                | Sanitasi marker runtime dari title, instruction, script skenario |

### Persona Prompt Improvements (Commit 16a9510 — 2026-07-26)

Peningkatan prompt-only (tanpa perubahan runtime) yang mencakup:

- **Patience/objection ladder:** Tiap `consumerType.id` punya tangga kesabaran sendiri. Respons baik menurunkan resistensi bertahap; respons buruk mempertahankan keberatan tanpa eskalasi tanpa batas.
- **Tiered motivation:** Tiga lapis: permukaan (masalah utama) → kekhawatiran lanjutan (terbuka setelah agen merespons) → deal-breaker (hanya jika konteks mendukung).
- **Reaction guidance:** Pola reaksi per tipe konsumen terhadap perlakuan agen — empati meredakan, dipotong mempertegas.
- **Knowledge boundaries:** Batas pengetahuan — awam, pernah baca artikel, atau hanya tahu pengalaman sendiri. Dilarang memberi nasihat hukum/produk baru.
- **Realistic voice:** Kalimat pendek (1-3 klausa), disfluency ringan (`ehm`, `anu`, false start), code-switching ringan, backchannels (`hmm`, `oh begitu`), non-monologue.
- **Indonesian phone etiquette:** Sapaan Pak/Bu, salam singkat, mohon maaf/terima kasih, small talk kondisional, jeda natural gangguan eksternal.
- **Consistency anchor (persona seed):** Hash 8 karakter FNV-1a dari `identity.name|identity.phone|identity.city|scenario.id|scenario.title|consumerType.id` sebagai jangkar prompt, bukan seed deterministik provider.
- **Scenario data boundary:** Marker `--- MULAI DATA SKENARIO ---` / `--- SELESAI DATA SKENARIO ---` mengelilingi title, instruction, script. Sanitasi otomatis menetralkan `[TELEFUN_CONTROL:TIME_CUE]` dan `[SYSTEM/DEVELOPER/ASSISTANT/USER]` dari input skenario.
- **Anti-break-character:** Larangan eksplisit membahas instruksi internal, simulasi, scoring, assessment, rubrik, sistem, Telefun, atau status AI.

### Catatan Penting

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
