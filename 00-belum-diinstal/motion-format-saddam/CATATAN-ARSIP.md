# motion-format-saddam (arsip — belum diinstal)

- **Sumber:** https://github.com/indham2119/motion-format-saddam (Saddam Ramadhan)
- **Lisensi:** MIT
- **Commit sumber:** `39f8a0fec59416a790a2f480813261171c6a5646` (29 Nov 2026, v2.4.1)
- **Diarsipkan:** 13 Desember 2026
- **Status:** Arsip saja, **belum diinstal**. Tidak ada script dari repo ini yang dijalankan saat audit/arsip.

Skill Claude untuk membuat video motion graphics MP4 dari chat (9:16 Shorts/Reels/TikTok atau 16:9 YouTube): ide → naskah → voiceover Edge-TTS gratis → animasi HTML/SVG → render per frame (Playwright/Chromium + FFmpeg) → MP4. Ada 10 preset gaya, subtitle multi-bahasa, peta asli dari data Natural Earth, musik/SFX otomatis, dan mode fakta dengan slide "Sumber" wajib (menolak Wikipedia/portal berita/blog/sosmed).

## Isi arsip

- `.claude-plugin/` (marketplace.json + plugin.json), `LICENSE`, `README.md` asli repo, `docs/index.html` (Prompt Builder).
- `skills/motion-format-saddam/`: `SKILL.md`, `references/` (8 file), `scripts/` (build_audio.py, build_scene.py, check_sources.py, render.py, setup.sh, map.mjs, motion-kit.js, presets.js, mk3d.js), `examples/` (8 HTML + 2 JSON).
- **Tidak diarsipkan:** `assets/` (5 MP4 + 1 PNG, total ±8,5 MB — biner contoh) dan `scripts/__pycache__/check_sources.cpython-313.pyc` (4.289 byte, bytecode ter-commit).

## Audit keamanan (13 Des 2026, baca-saja)

Catatan proses: repo ini **gagal pemeriksaan risiko eksekusi sistem** saat pertama di-clone. Hidayah diberi tahu risikonya lalu menyetujui secara eksplisit ("Tetap lanjutkan audit dan arsip", 13 Des 2026 15:48 WIB) sebelum file dibuka. Isi dikeluarkan lewat `git archive` (tanpa hook/filter), tidak ada yang dieksekusi.

- Semua script dibaca: 4 Python, 1 Shell, 3 JS/MJS, plus `SKILL.md`, references, dan manifest plugin. Grep pola berbahaya di seluruh repo.
- **Bersih dari malware/eksfiltrasi:** tidak ada eval/exec atas input jaringan, tidak ada unduh-lalu-jalankan kode remote, tidak ada akses `~/.ssh`/`.aws`/kredensial/env (grep token/password/secret/environ kosong), tidak ada `rm -rf`, tidak ada base64/obfuscation, tidak ada domain tak dikenal. Baris sangat panjang di `examples/*.html` adalah data path SVG peta, bukan kode tersembunyi.
- `subprocess` hanya menjalankan tool lokal dengan argumen daftar (tanpa `shell=True`): `edge_tts` dan `ffmpeg` di `build_audio.py`, `ffmpeg` di `render.py`.
- Akses jaringan yang wajar untuk fungsinya:
  - Edge-TTS (`build_audio.py:33`, `setup.sh:49`): teks voiceover dikirim ke layanan TTS Microsoft.
  - Google Fonts di contoh HTML; tautan github.com, naturalearthdata.com, brew.sh hanya di dokumentasi.
  - Dependency dari registry resmi, tanpa pin versi kecuali three: pip `edge-tts playwright numpy`, npm `world-atlas@2 topojson-client d3-geo`, `three@0.158.0`; Playwright mengunduh Chromium.
- Risiko wajar yang perlu diingat sebelum menjalankan:
  - `setup.sh` memasang paket sistem dengan `sudo apt-get`/`brew install` dan pip `--user` (fallback `--break-system-packages`), tanpa pin versi. `SKILL.md` menyuruh tanya user dulu sebelum sudo/Homebrew — bagus, tapi tetap baca ulang sebelum jalan.
  - `render.py:12` membuka Chromium dengan `--no-sandbox` dan `--allow-file-access-from-files` — wajar untuk render lokal, tapi jangan pakai untuk HTML tak dikenal.
  - `SKILL.md` menginstruksikan clone repo ini sendiri bila folder `scripts/` tidak ada, dan `pip install` di sandbox cloud. Tidak ada instruksi tersembunyi untuk mengabaikan aturan pengguna; `references/integrations.md` justru mewajibkan persetujuan user sebelum upload/posting keluar.
  - Repo sangat kecil/baru: 0 star, 0 fork saat diaudit (13 Des 2026) — kepercayaan paling lemah, perlakukan sebagai kode orang tak dikenal.

## Pakai saat dibutuhkan

Jangan install langsung dari arsip ini tanpa keputusan Hidayah. Cara resmi dari repo sumber: di Claude Code jalankan `/plugin marketplace add indham2119/motion-format-saddam`, atau salin folder `skills/motion-format-saddam/` ke folder skill agent. Kebutuhan: Python 3, ffmpeg, `edge-tts`, `playwright` + Chromium, `numpy`; Node.js hanya untuk peta/3D.
