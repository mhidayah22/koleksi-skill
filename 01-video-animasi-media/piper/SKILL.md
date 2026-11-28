---
name: piper
description: Fast local neural text-to-speech — turn text into spoken WAV audio on CPU with downloadable voices, including Japanese. Use when someone wants narration/voiceover from text without an API key, cloud service, or GPU.
---

# Piper

Piper adalah mesin text-to-speech (TTS) neural yang cepat dan **lokal**:
teks diubah jadi suara langsung di CPU, tanpa API key, tanpa cloud, tanpa GPU.
Suara (voice) diunduh terpisah sebagai file model `.onnx` + `.onnx.json`.

- **Sumber resmi (saat ini):** https://github.com/OHF-Voice/piper1-gpl (GPL-3.0, ~6.400 stars)
- **Perhatian:** repo lama `rhasspy/piper` sudah pindah ke alamat di atas;
  link `OHF-Voice/piper` (tanpa `1-gpl`) **tidak ada**. Jangan pakai link itu.
- **Status:** Belum diinstal di VM Finch — disimpan sebagai arsip, install pas butuh.

## Install

```bash
pip install piper-tts
```

## Suara (voice)

Suara diunduh terpisah dari
[huggingface.co/rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices).
Tersedia banyak bahasa, termasuk **Jepang** (`ja_JP-...`) dan Indonesia
(`id_ID-...`). Tiap suara punya lisensi sendiri — cek lisensi suara sebelum
dipakai komersial.

```bash
# contoh: unduh suara (sesuaikan nama file dengan yang ada di piper-voices)
# lalu pakai:
echo "Halo, ini Finch." | piper --model id_ID-gema-medium.onnx --output_file halo.wav
```

## Pemakaian dasar

```bash
# teks dari stdin -> file WAV
echo "Teks narasi di sini." | piper --model <voice>.onnx --output_file narasi.wav

# teks dari file
piper --model <voice>.onnx --output_file narasi.wav < naskah.txt

# atur kecepatan (1.0 = normal) dan format output
echo "Halo." | piper --model <voice>.onnx --length-scale 0.9 --output_file halo.wav
```

Opsi yang sering dipakai: `--model` (file `.onnx`), `--output_file`,
`--length-scale` (kecepatan), `--noise-scale` dan `--noise-w` (variasi suara).

## Catatan

- Kualitas suara tergantung model suara yang dipilih — suara `medium`/`high`
  lebih natural tapi filenya lebih besar.
- Bandingkan dengan yang sudah ada: HyperFrames memakai suara lokal Kokoro
  (gratis, tanpa API key) dan Gemini API punya TTS (butuh API key, kuota
  gratis 10 request/hari). Piper menang di pilihan bahasa (termasuk Jepang)
  dan jalan sepenuhnya offline.
- Piper juga punya web server (`piper --http`) dan Python API — lihat README
  resmi bila perlu dipakai dari kode.
