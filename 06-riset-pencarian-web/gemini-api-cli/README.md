# Gemini API CLI

Skill resmi dari Google untuk memanggil Gemini API dari terminal lewat perintah `gemini-api`. Skill ini digunakan untuk memanggil CLI Gemini — sangat berguna.

- **Sumber resmi:** https://github.com/google-gemini/gemini-api-cli
- **Lisensi:** Apache 2.0
- **Versi yang diinstal:** v0.5.0 (28 Nov 2026)
- **Isi arsip:** `SKILL.md`, `README-asli.md` (README asli repo), `LICENSE`

## Fungsi

Satu binary untuk memanggil model Gemini dan managed agent dari shell:

| Perintah | Fungsi |
| --- | --- |
| `gemini-api generate` | Membuat teks dan menganalisis file (PDF, gambar, audio, video, YouTube) |
| `gemini-api image` | Membuat atau mengedit gambar (model Nano Banana) |
| `gemini-api tts` | Membuat suara / voiceover (termasuk multi-speaker) |
| `gemini-api music` | Membuat musik (model Lyria) |
| `gemini-api video` | Membuat atau mengedit video (model Veo) |
| `gemini-api analyze` | Menanyakan isi file (PDF, gambar, audio, video, CSV, YouTube) |
| `gemini-api transcribe` | Transkripsi audio/video ke Markdown, teks, JSON, atau SRT |
| `gemini-api agent` | Menjalankan managed agent di background untuk tugas multi-langkah |
| `gemini-api files` | Upload, lihat, dan hapus file via Files API |
| `gemini-api models` | Melihat katalog model Gemini |
| `gemini-api voices` | Membuat dan mengelola custom voice |
| `gemini-api configure` / `whoami` | Mengatur dan memeriksa API key yang aktif |

Jadi perintahnya bukan hanya membuat kita mendapatkan Gemini AI — kita juga bisa membuat gambar (Nano Banana), membuat video (Veo), membuat suara (TTS), membuat musik (Lyria), menganalisis file, dan mengatur perencanaan lewat managed agent.

## Tutorial (dari Hidayah)

### Langkah 1 — Pasang repo ini

https://github.com/google-gemini/gemini-api-cli

Skill ini digunakan untuk memanggil CLI Gemini. Ini sangat berguna.

### Langkah 2 — Ambil API key, cuma 4 langkah

1. Buka https://aistudio.google.com/apikey
2. Klik **Buat API key**
3. Kalau tidak ada Default project, bikin baru aja
4. Salin API key-nya (jangan dibagikan ke siapa pun)

### Langkah 3 — Install CLI

Salin tulisan di bawah ini lalu kirim ke Muse (Finch) supaya dipasangkan:

> Mac / Linux jalanin yang di README repo `install.sh`, Windows jalanin `install.ps1`. Abis pasang ketik `gemini-api version` — kalau keluar `v0.5.0` berarti sukses.

Perintah aslinya:

```bash
# Mac / Linux
curl -fsSL https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.sh | bash

# Windows (PowerShell)
iwr -useb https://raw.githubusercontent.com/google-gemini/gemini-api-cli/main/scripts/install.ps1 | iex
```

### Langkah 4 — Hubungkan API key

Isi key kamu, terus ketik `gemini-api whoami` buat konfirmasi udah ke-set:

```bash
gemini-api configure --api-key "KEY_KAMU"
gemini-api whoami
```

Atau pakai form interaktif: `gemini-api configure --interactive`.

## Catatan instalasi di VM Finch

- Binary terpasang di `~/.local/bin/gemini-api` (PATH sudah ditambahkan ke `~/.bashrc`), smoke test dry-run lolos.
- **Catatan versi:** binary v0.5.0 belum punya perintah `install-skill` (README mendeskripsikan main branch), jadi file `SKILL.md` disalin manual dari repo yang sama.
- **API key harus dibuat Hidayah sendiri** di Google AI Studio — Finch tidak menjalankan `configure` untuknya. Key disimpan di OS keychain atau `~/.config/gemini-api/config.yaml`, bukan di repo ini.
