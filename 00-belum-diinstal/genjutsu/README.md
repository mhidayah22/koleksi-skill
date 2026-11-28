# Genjutsu

Paket skill animasi & desain antarmuka premium (nama yang benar: **Genjutsu**, bukan "Getjutsu") — arsip, belum diinstal.

- **Sumber:** [AThevon/genjutsu](https://github.com/AThevon/genjutsu) (MIT, ~890 stars)
- **Isi:** 3 skill utama — `cast` (menganimasikan satu interface + audit), `paint` (mendesain keseluruhan tampilan produk + menulis file `MASTER.md` design system), `bunshin` (membangun satu website penuh dengan tim agent) — plus 15 modul internal di `_jutsu/` (GSAP, Motion, Three.js/R3F, CSS, Framer Motion, Jetpack Compose, SwiftUI, dan lain-lain).
- **Fungsi:** Tiap skill mengajukan "thesis" (arah desain) yang harus disetujui dulu sebelum menulis kode — anti-AI-slop. Modul `_jutsu/` dimuat sesuai stack yang dipakai.
- **Yang ikut disimpan:** seluruh folder `skills/` (3 skill + 15 modul `_jutsu/`), termasuk script kecil di dalam modul (misalnya `design-audit/scripts/audit.py` dan `orchestration/scripts/` + `workflows/`) karena itu bagian dari definisi skill-nya, serta salinan `ui-ux-pro-max` yang di-vendor di dalam `_jutsu/`.
- **Yang tidak ikut disimpan:** script perawatan repo (`scripts/`, `evals/`, `packaging/`, `docs/`, `assets/`) — itu alat QA author-nya, bukan bagian skill.
- **Catatan penting:**
  - Genjutsu dikembangkan dan dites hanya di Claude Code; agent lain belum teruji.
  - Install yang benar menurut author adalah lewat URL https://genjutsu.athevon.dev, bukan lewat repo — install dari repo kehilangan sebagian modul.
  - Biaya token-nya besar: satu run `bunshin` sekitar 4x run biasa (satu run `paint` yang tercatat habis ~$5,93).
  - Hasilnya diuji setara dengan `frontend-design` Anthropic yang **sudah terinstall** di VM Finch — jadi gain-nya belum tentu sepadan.

## Cara install nanti

Beri tahu Finch "install genjutsu". Karena catatan di atas, Finch akan mengingatkan lagi soal cara install lewat URL resmi dan biaya token-nya sebelum menginstal.
