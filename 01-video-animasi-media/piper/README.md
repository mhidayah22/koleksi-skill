# Piper

Mesin text-to-speech (TTS) neural yang cepat dan lokal — teks jadi suara
(file WAV) langsung di CPU, tanpa API key, tanpa cloud, tanpa GPU.

- **Sumber resmi:** https://github.com/OHF-Voice/piper1-gpl
- **Lisensi:** GPL-3.0
- **Stars:** ~6.400
- **Status:** Belum diinstal di VM Finch — disimpan 29 Nov 2026, install pas butuh.

## Fungsi

Membuat voiceover/narasi dari teks. Suara diunduh terpisah (file `.onnx`),
tersedia banyak bahasa termasuk **Jepang** dan Indonesia.

## Perhatian soal link

Repo lama `rhasspy/piper` sudah pindah ke `OHF-Voice/piper1-gpl`.
Link `OHF-Voice/piper` (tanpa `1-gpl`) tidak ada — jangan pakai link itu.

## Install

```bash
pip install piper-tts
```

Suara diunduh dari https://huggingface.co/rhasspy/piper-voices. Detail
pemakaian ada di `SKILL.md`.
