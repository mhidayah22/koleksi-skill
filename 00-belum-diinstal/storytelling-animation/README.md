# Storytelling Animation — 7 skill animasi vektor (pipeline lengkap)

Sumber: [Paldom/storytelling-animation](https://github.com/Paldom/storytelling-animation) (MIT, Copyright (c) 2026 Paldom; repo dibuat 8 Sep 2026). Skill agent untuk membuat video animasi storytelling vektor yang halus — dari brief tertulis sampai video jadi — dengan gate verifikasi di tiap tahap. Mesin videonya Remotion; target utamanya LinkedIn dan PowerPoint, tapi bisa ukuran apa saja.

**Status: Belum diinstal** (diarsip 29 Nov 2026). Cara install resmi: `npx skills add Paldom/storytelling-animation`. Di Muse, instal dengan menyalin folder `skills/<nama-skill>` ke `~/workspace/custom-skills/` dan `~/.agents/skills/`.

## Cara kerja (pipeline)

Satu orchestrator menjalankan 6 skill sesuai urutan, dan berhenti di gate pertama yang tidak lolos. Tiap tahap menyerahkan artefak ke tahap berikutnya:

1. **Storyboard** — brief jadi `storyboard.json` (kontrak timing: hook, beat, teks di layar, durasi frame, transisi, CTA).
2. **Aset** — cari ikon, ilustrasi, dan file Lottie yang lisensinya aman dan gayanya konsisten; manifest aset dicek.
3. **Layout** — bangun proyek Remotion: token desain (warna, font, safe area), scene statis yang tetap terbaca di HP.
4. **Motion** — animasikan tiap scene sesuai storyboard (gerakan halus, transisi, loop).
5. **Export** — render ke preset pengiriman (LinkedIn 4:5/1:1/9:16/16:9, PowerPoint, GIF loop).
6. **QA** — periksa hasil render frame per frame (contact sheet, safe area, luma) sebelum dinyatakan lolos.

## Skill (7)

| Skill | Fungsi |
| --- | --- |
| `storytelling-animation` | Orchestrator: menjalankan seluruh pipeline berurutan, tiap tahap dicek dulu sebelum lanjut. |
| `animation-storyboard` | Brief jadi `storyboard.json` yang tervalidasi (hook, beat, teks ≤8 kata per kartu, timing baca, transisi, CTA, budget durasi). Script `validate_storyboard.py` ikut disimpan. |
| `vector-asset-sourcing` | Cari ikon/ilustrasi/Lottie berlisensi (SPDX + lisensi LottieFiles/unDraw/dll), tolak aset yang mengandung script, event handler, referensi eksternal, atau raster. Script `check_assets.py` ikut disimpan. |
| `vector-scene-layout` | Token desain per target (ukuran frame, safe inset, skala huruf, stroke) + template proyek Remotion + render still per beat. Script `frame_tokens.py` dan `render_stills.py` ikut disimpan. |
| `smooth-motion-choreography` | Koreografi gerakan: animasi per beat, loop, dan transisi; linter `lint_motion.py` menolak pola yang tidak deterministik (Math.random, wall-clock, CSS transition, GSAP). |
| `animation-export-presets` | Render master Remotion lalu encode per preset (CRF/GOP, BT.709, faststart, GIF dua-pass); hasil dicek dulu sebelum dipublikasikan. Script `render.py` dan `check_output.py` ikut disimpan. |
| `animation-frame-qa` | Artefak review: contact sheet, still per beat di lebar HP, safe-area, strip seam loop, laporan luma; keputusan manual dicatat. Script `qa_frames.py` ikut disimpan. |

## Syarat jalan

Node 18+, `ffmpeg` + `ffprobe` di PATH, Python 3.10+. Render memakai Remotion — gratis untuk individu, perusahaan sampai 3 orang, dan non-profit; organisasi lain butuh Company License, dan langkah export menolak render sebelum `remotion_license_basis` dicatat di `animation.config.json`.

## Yang TIDAK ikut disimpan

Hanya folder `skills/` + README asli + LICENSE yang diarsip. Tidak ikut: script perawatan repo (`scripts/validate_skills.py`, `run_evals.py`, test), hooks `.claude/hooks/`, skill meta `.claude/skills/` (`add-skill`, `publish-repo`), CI `.github/`, `docs/`, `icon-design/`, dan aset demo di `assets/` (contoh GIF/PNG). Semua yang tidak ikut adalah alat pengembangan repo, bukan bagian dari 7 skill-nya.

## Catatan keamanan (dicek 29 Nov 2026)

Kesembilan script Python di dalam 7 skill ini sudah dibaca baris per baris sebelum diarsip: semuanya standar library Python saja, hanya membaca file proyek sendiri dan menjalankan `ffmpeg`/`ffprobe`/`npx remotion` — tidak ada akses jaringan sendiri, tidak ada baca kredensial, tidak ada perintah git. Satu script (`check_assets.py`) justru menolak file SVG yang mengandung script. Bukan virus/malware.
