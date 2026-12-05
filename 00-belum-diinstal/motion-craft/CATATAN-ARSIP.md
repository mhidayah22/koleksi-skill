# motion-craft (arsip — belum diinstal)

- **Sumber:** https://github.com/RajaskaJanuardani/motion-craft
- **Lisensi:** MIT
- **Diarsipkan:** 5 Desember 2026
- **Status:** Arsip saja, belum diinstal.

## Isi

- `SKILL.md` + `references/` (44 panduan gaya, 103 template storyboard, dll.) + `templates/` + `scripts/` (25 script) + `install.sh` + `evals/evals.json` + manifest plugin (`.claude-plugin/`, `.codex-plugin/`).
- `README.md` di folder ini adalah README asli dari repo sumber.
- `assets/` (76 file .wav + 1 .gif) **TIDAK** diarsipkan karena biner.

## Audit keamanan (5 Des 2026)

- Semua 25 script dibaca sebagai teks (2.867 baris total), plus grep seluruh folder.
- Bersih: tidak ada eksfiltrasi, tidak ada akses kredensial, tidak ada postinstall hook.
- Satu-satunya akses jaringan (sudah ada di dokumentasi skill-nya sendiri):
  - `fetch-brand-logo.mjs` — mengunduh SVG dari api.svgl.app dan cdn.simpleicons.org.
  - `fetch-music.mjs` — mengunduh MP3 dari assets.mixkit.co, lalu konversi lokal via ffmpeg.
  - `tts-boundaries.py` — memakai Microsoft Edge TTS (edge-tts): teks narasi dikirim ke layanan TTS Microsoft.
- `child_process` hanya menjalankan tool lokal: node, ffmpeg/ffprobe, `npx remotion`, python3 — semuanya di proyek milik sendiri atau folder tmp.
- `install.sh` hanya menyalin/symlink folder skill ke `~/.claude/skills`, `~/.agents/skills`, atau `~/.codex/skills`.
- Catatan: repo masih kecil/baru (19 stars, dibuat 3 Nov 2026) — paling lemah kepercayaannya di batch ini. Baca ulang script sebelum menjalankan `.mjs` apa pun.

## Pakai saat dibutuhkan

Salin folder ini ke `~/.claude/skills/motion-craft`, atau jalankan `./install.sh --claude` dari salinan repo.
