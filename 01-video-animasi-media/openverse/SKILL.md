---
name: openverse
description: Search openly-licensed images and audio (Creative Commons) via the Openverse API or website — no API key needed. Use when someone needs free-to-use photos, illustrations, or music/sound effects for a video or design, with the license checked per item.
---

# Openverse

Openverse adalah mesin pencari media berlisensi terbuka (Creative Commons)
dari WordPress: gambar, audio, dan lainnya. Dipakai lewat website atau API —
**tanpa API key** untuk pemakaian dasar.

- **Sumber resmi:** https://github.com/WordPress/openverse (proyek WordPress)
- **Website:** https://openverse.org
- **Status:** Bukan untuk diinstal — ini layanan web/API. Disimpan sebagai arsip, pakai pas butuh.

## Pakai lewat website

Buka https://openverse.org, ketik kata kunci, lalu saring berdasarkan:

- **License** — CC BY, CC BY-SA, CC BY-NC, CC0, dan lainnya.
- **License type** — "Use commercially" (boleh komersial) dan/atau
  "Modify or adapt" (boleh diubah).
- **Size / Aspect ratio / Extension** — untuk gambar.
- **Duration / Length** — untuk audio.

## Pakai lewat API (tanpa key)

```bash
# cari gambar (20 hasil pertama)
curl "https://api.openverse.org/v1/images/?q=sunset%20beach&page_size=20"

# cari audio
curl "https://api.openverse.org/v1/audio/?q=lofi&page_size=20"
```

Respons JSON berisi `results[]` dengan `url` (file asli), `foreign_landing_url`
(halaman sumber), `license`, `license_version`, `creator`, dan `title`.
Tanpa API key ada batas rate — daftar gratis di
https://api.openverse.org/v1/auth_tokens/register/ untuk limit yang lebih besar.

## Catatan penting — lisensi

- **Periksa lisensi tiap materi satu per satu.** Ada yang CC0 (bebas total),
  ada yang CC BY (wajib atribusi/credit), ada yang NC (dilarang komersial)
  atau ND (dilarang diubah). Filter "Use commercially" + "Modify or adapt"
  bila materi dipakai untuk video affiliate/komersial.
- Cantumkan atribusi (nama kreator + lisensi) bila lisensinya mensyaratkan.
- Jangan asumsikan semua hasil "gratis" — gratis pakai belum tentu bebas
  syarat.
