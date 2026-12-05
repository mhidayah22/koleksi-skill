# video-craft (arsip — belum diinstal)

- **Sumber:** https://github.com/Orkas-AI/Orkas-VideoStudio (folder `packages/skills/video-craft/`)
- **Lisensi:** MIT
- **Diarsipkan:** 5 Desember 2026
- **Status:** Arsip saja, belum diinstal.

## Isi

- `SKILL.md` — standar kualitas video: hook, pacing, hierarki visual, tipografi & safe zone, motion/easing, caption, audio, platform, pre-publish review.
- `references/` — 9 panduan per jenis video: explainer, presenter, marketing, ecommerce, music-cut, commentary, product-source, reference-recreation, short-film.

## Audit keamanan (5 Des 2026)

- Folder skill ini saja yang diaudit: `SKILL.md` + 9 file referensi (987 baris) dibaca sebagai teks, lalu diverifikasi ulang dengan md5 saat pengarsipan.
- Bersih: tidak ada script, tidak ada URL, tidak ada perintah shell, tidak ada token/kredensial.
- **Sisa repo Orkas-VideoStudio (CLI, core, eval) TIDAK diaudit.** Jangan clone seluruh repo atau menjalankan CLI-nya tanpa audit terpisah.

## Pakai saat dibutuhkan

```
npx skills add Orkas-AI/Orkas-VideoStudio --skill video-craft -a claude-code
```

Catatan: halaman direktori affpapa sempat menulis nama "nevibecode" — itu penulis halaman direktorinya, bukan pemilik repo. Pemilik aslinya Orkas-AI.
