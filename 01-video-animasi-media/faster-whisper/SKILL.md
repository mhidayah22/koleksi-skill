---
name: faster-whisper
description: Transcribe audio and video to text or subtitles (SRT/VTT) fast on CPU with OpenAI Whisper models via CTranslate2. Use when someone wants automatic subtitles/captions from a narration or recording, a transcript of audio/video, or word-level timestamps — without a GPU.
---

# faster-whisper

`faster-whisper` adalah implementasi ulang model Whisper (OpenAI) memakai
[CTranslate2](https://github.com/OpenNMT/CTranslate2/), mesin inferensi yang
cepat. Sampai 4x lebih cepat dari `openai/whisper` dengan akurasi yang sama,
memori lebih kecil, dan jalan di CPU (kuantisasi int8).

- **Sumber resmi:** https://github.com/SYSTRAN/faster-whisper (MIT, ~27 ribu stars)
- **Status:** Belum diinstal di VM Finch — disimpan sebagai arsip, install pas butuh.

## Install

```bash
pip install faster-whisper
```

Model Whisper diunduh otomatis dari HuggingFace saat pertama dipakai
(`tiny` ~75 MB, `base` ~145 MB, `small` ~485 MB, `medium` ~1,5 GB,
`large-v3` ~3 GB). Pilih model kecil (`tiny`/`base`) untuk subtitle cepat,
`small`/`medium` untuk akurasi yang lebih baik.

## Pemakaian dasar (Python)

```python
from faster_whisper import WhisperModel

model = WhisperModel("base", device="cpu", compute_type="int8")
segments, info = model.transcribe("narasi.mp3", language="id")

for s in segments:
    print(f"[{s.start:.2f} --> {s.end:.2f}] {s.text}")
```

Opsi yang sering dipakai:

- `language="id"` — paksa bahasa (kosongkan untuk deteksi otomatis).
- `word_timestamps=True` — timestamp per kata (berguna untuk karaoke/kata-per-kata).
- `vad_filter=True` — saring bagian hening supaya transkrip lebih bersih.
- `beam_size=5` — akurasi vs kecepatan (default 5).

## Membuat file subtitle SRT

```python
from faster_whisper import WhisperModel

model = WhisperModel("small", device="cpu", compute_type="int8")
segments, _ = model.transcribe("video.mp4", language="id")

def fmt(t):
    h, m, s = int(t // 3600), int((t % 3600) // 60), t % 60
    return f"{h:02d}:{m:02d}:{s:06.3f}".replace(".", ",")

with open("subtitle.srt", "w") as f:
    for i, s in enumerate(segments, 1):
        f.write(f"{i}\n{fmt(s.start)} --> {fmt(s.end)}\n{s.text.strip()}\n\n")
```

## Catatan

- Ini library Python, bukan CLI — tidak ada perintah `faster-whisper` di terminal.
- `compute_type="int8"` paling hemat memori di CPU; `"float16"` hanya bila ada GPU.
- Untuk video, file audio diekstrak otomatis (butuh `ffmpeg` terinstal).
- Beda dengan `openai/whisper`: lebih cepat dan ringan, tapi tidak ada fitur
  translate otomatis ke Inggris di semua model — cek `task="translate"` bila perlu.
