# auto-editor

Aplikasi command-line untuk mengedit video dan audio otomatis — terutama
memotong bagian hening ("dead space") sebelum edit beneran, plus efek,
transisi, transkrip, dan export.

- **Sumber resmi:** https://github.com/WyattBlue/auto-editor
- **Lisensi:** Unlicense (lihat `LICENSE`)
- **Stars:** ~6.200
- **Status:** Belum diinstal di VM Finch — disimpan 29 Nov 2026, install pas butuh.

## Isi

| Skill | Fungsi |
| --- | --- |
| `auto-editor` | Skill utama — potong hening, atur pace, potong manual, render hasil. |
| `auto-editor-effects` | Efek video/audio. |
| `auto-editor-export` | Export dan format hasil. |
| `auto-editor-transcribe` | Transkrip audio/video. |
| `auto-editor-transitions` | Transisi antar klip. |

## Fungsi

```bash
auto-editor video.mp4              # potong hening, hasil: video_ALTERED.mp4
auto-editor video.mp4 --margin 0.2sec   # tambah padding 0,2 detik di tiap potongan
```

Install resmi: `npx skills add WyattBlue/auto-editor` atau pip. Detail
pemakaian ada di tiap `SKILL.md` di dalam folder skill.
