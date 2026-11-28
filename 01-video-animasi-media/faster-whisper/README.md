# faster-whisper

Transkripsi audio/video jadi teks atau subtitle (SRT/VTT) yang cepat dan
jalan di CPU, memakai model Whisper (OpenAI) lewat CTranslate2.

- **Sumber resmi:** https://github.com/SYSTRAN/faster-whisper
- **Lisensi:** MIT
- **Stars:** ~27.000
- **Status:** Belum diinstal di VM Finch — disimpan 29 Nov 2026, install pas butuh.

## Fungsi

Sampai 4x lebih cepat dari `openai/whisper` dengan akurasi yang sama dan
memori lebih kecil. Dipakai untuk membuat subtitle otomatis dari narasi,
transkrip rekaman, dan timestamp per kata — tanpa GPU.

## Install

```bash
pip install faster-whisper
```

Model diunduh otomatis dari HuggingFace saat pertama dipakai
(`tiny` ~75 MB sampai `large-v3` ~3 GB). Detail pemakaian ada di `SKILL.md`.
