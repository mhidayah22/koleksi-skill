# video-shotcraft (arsip — belum diinstal)

- **Sumber:** https://github.com/Vincentwei1021/video-shotcraft
- **Lisensi:** Apache-2.0
- **Diarsipkan:** 5 Desember 2026
- **Status:** Arsip saja, belum diinstal.

## Isi

- `SKILL.md` — 124 kartu resep shot, template Ink Press, workflow 6 tahap, beat sync, sound design.
- `references/` — 137 file: 135 kartu shot + pipeline, sound-design, sfx-sourcing, music-beat-sync, final-review, dan panduan lainnya.
- `package.json` (test-only, private, tanpa postinstall hook).

## Yang TIDAK diarsipkan (sengaja)

Repo sumber 207 MB: `demos/` (484 file), `gallery/` (201), `shot-polish/`, `workbench/`, `template/`, `assets/`, `videos/`, `jianying-export/`, `publish/`. SKILL.md merujuk ke file-file itu; kalau butuh, ambil dari repo sumber.

Catatan: fitur publish (`publish/upload_post.py`) butuh `UPLOAD_POST_API_KEY` + `UPLOAD_POST_USER` milik sendiri — script-nya tidak ada di arsip ini.

## Audit keamanan (5 Des 2026)

- `SKILL.md` dibaca penuh (286 baris), `package.json` dibaca penuh, seluruh `references/` di-grep.
- Bersih: tidak ada eksfiltrasi, tidak ada akses kredensial, tidak ada perintah shell berbahaya. Satu-satunya URL adalah dokumentasi/galeri milik penulis sendiri.
- Repo besar dan aktif (24.970 stars, update terakhir 4 Des 2026).

## Pakai saat dibutuhkan

```
npx skills add Vincentwei1021/video-shotcraft
```

(Perintah dari README repo sumber.)
