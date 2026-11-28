---
name: moviepy
description: Edit video with Python — cuts, concatenations, title insertions, compositing, custom effects, and GIFs. Use when someone wants to assemble or process video, image, and audio clips programmatically in Python instead of a timeline editor.
---

# MoviePy

MoviePy adalah library Python untuk video editing: potong, gabung, tambah
judul, compositing (non-linear editing), olah video, dan membuat efek custom.
Baca dan tulis format audio/video umum, termasuk GIF. Jalan di
Windows/Mac/Linux, Python 3.9+.

- **Sumber resmi:** https://github.com/Zulko/moviepy (MIT, ~15 ribu stars)
- **Status:** Belum diinstal di VM Finch — disimpan sebagai arsip, install pas butuh.

## Install

```bash
pip install moviepy
```

Butuh **FFmpeg** terinstal (sudah ada di VM Finch, dipakai `video-clip-maker`).

## Pemakaian dasar

```python
from moviepy import VideoFileClip, TextClip, CompositeVideoClip

clip = (
    VideoFileClip("video.mp4")
    .subclipped(10, 20)          # ambil detik 10-20
    .with_volume_scaled(0.8)     # volume 80%
)

txt = TextClip(
    font="Arial.ttf", text="Halo!",
    font_size=70, color="white",
).with_position("center").with_duration(10)

final = CompositeVideoClip([clip, txt])
final.write_videofile("hasil.mp4", codec="libx264", audio_codec="aac")
```

Pola yang sering dipakai:

- **Gabung klip:** `concatenate_videoclips([clip1, clip2])` (dari `moviepy`).
- **Audio saja:** `AudioFileClip("musik.mp3").subclipped(0, 30)`.
- **Gambar jadi video:** `ImageClip("foto.jpg").with_duration(5)`.
- **Efek:** `.with_effects([vfx.FadeIn(1), vfx.FadeOut(1)])`.
- **Resize/crop:** `.resized(0.5)`, `.cropped(x1=0, y1=0, x2=720, y2=1280)` untuk vertikal 9:16.

## Catatan

- **Versi 2.0 punya breaking changes** dari v1 (misalnya `subclip` jadi
  `subclipped`, `set_duration` jadi `with_duration`). Jangan pakai contoh
  v1 mentah-mentah — cek [panduan migrasi v2](https://zulko.github.io/moviepy/getting_started/updating_to_v2.html).
- Render video panjang itu lambat di CPU — untuk klip pendek/otomatisasi
  cocok; untuk video panjang pakai FFmpeg langsung atau Remotion.
- `TextClip` di v2 memakai Pillow sebagai default; font harus tersedia di sistem.
