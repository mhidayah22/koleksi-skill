# Koleksi Skill Finch

Arsip skill yang terinstall di VM Finch (komputer Finch), **bukan di PC Hidayah**. Repo ini dibuat 28 November 2026 sebagai cadangan dan katalog skill-skill yang dipakai Finch sehari-hari — supaya bisa dilihat, dicari, dan dipasang ulang kapan saja.

**Total: 78 skill terinstal**, dikelompokkan ke dalam 9 kategori berdasarkan fungsinya. Selain itu ada **83 skill arsip yang belum diinstal**: 65 di `00-belum-diinstal` dan 18 yang langsung disimpan di folder fungsinya (29 Nov 2026). Tiap skill disimpan utuh di dalam folder kategorinya, lengkap dengan `SKILL.md` dan file pendukungnya.

## Preferensi Bila Ada Duplikat

Repo ini berisi 161 file `SKILL.md`: 78 skill terinstal (64 di folder kategori + 14 di `00-belum-diinstal`: 13 Three.js + Impeccable) + 65 skill arsip di `00-belum-diinstal` + 18 skill arsip di folder fungsi (`faster-whisper`, `auto-editor` 5, `moviepy`, `piper`, `openverse`, `blender` di 01; `chrome-devtools-mcp` 8 di 07). Beberapa skill fungsinya tumpang-tindih. Bila dua skill bisa dipakai untuk pekerjaan yang sama, dahulukan yang di kolom "Dipakai duluan" — yang di kolom "Cadangan" tetap disimpan sebagai arsip, jangan dihapus.

### Nama sama persis

| Skill | Dipakai duluan | Cadangan (arsip) |
| --- | --- | --- |
| `test-driven-development` | `02-coding-engineering/test-driven-development/` (Superpowers) | `00-belum-diinstal/agent-skills/skills/test-driven-development/` (Addy Osmani) |
| `ui-ux-pro-max` | `05-desain-ui-ux/ui-ux-pro-max/` | `00-belum-diinstal/genjutsu/_jutsu/ui-ux-pro-max/` (salinan di dalam Genjutsu) |

### Fungsi sama, beda skill

| Pekerjaan | Dipakai duluan (terinstal) | Cadangan (arsip) |
| --- | --- | --- |
| Debugging | `systematic-debugging` (+ `diagnosing-superpowers`) | `debugging-and-error-recovery` (Addy Osmani) |
| Code review | `requesting-code-review` / `receiving-code-review` | `code-review-and-quality` (Addy Osmani) |
| Perencanaan & spec | `writing-plans` + `executing-plans` (+ `wayfinder`) | `planning-and-task-breakdown`, `spec-driven-development` (Addy Osmani) |
| Desain frontend/UI | `frontend-design` + `ui-ux-pro-max` | `frontend-ui-engineering` (Addy Osmani) |
| Aturan dasar agent | `using-superpowers` | `using-agent-skills` (Addy Osmani) |
| Gali ide / wawancara | `brainstorming` + `grill-with-docs` | `idea-refine`, `interview-me` (Addy Osmani) |
| Jalankan rencana | `executing-plans` + `subagent-driven-development` | `incremental-implementation` (Addy Osmani) |
| Selesaikan & rilis | `finishing-a-development-branch` | `shipping-and-launch` (Addy Osmani) |
| Riset web/sosmed | `agent-reach` (gratis, tanpa API key) | `research`, `tavily-research`, `firecrawl-deep-research`, `parallel-deep-research` (pilih sesuai mesin/API key yang tersedia) |
| Spreadsheet/Excel | `xlsx` untuk olah file; `spreadsheet` untuk format keuangan/IB | — |
| Bikin klip video | `video-clip-maker` (YouTube → klip); `ai-clipping-skill` (kampanye clipping berbayar) | — |
| Caption video | `remotion-captions` (Remotion); `captions-overlay` (HyperFrames) | — |

Catatan: GSAP (9 skill), Three.js (13 skill), dan Remotion (6 skill) bukan duplikat — itu sub-skill dalam satu paket, masing-masing mengurus satu bagian.

## Daftar Isi

- [Preferensi Bila Ada Duplikat](#preferensi-bila-ada-duplikat) (baca dulu bila dua skill tumpang-tindih)

- [00 — Belum Diinstal (Arsip)](#00--belum-diinstal-arsip) (GSAP + Design DNA + Motion Design + Storytelling Animation + Genjutsu + Modern Web Guidance + Agent Skills Addy Osmani, belum diinstal; Three.js & Impeccable sudah terinstal 29 Nov 2026)
- [01 — Video, Animasi & Media](#01--video-animasi--media) (19 skill: 13 terinstal + 6 arsip)
- [02 — Coding & Engineering](#02--coding--engineering) (19 skill)
- [03 — Dokumen & Akademik](#03--dokumen--akademik) (8 skill)
- [04 — Marketing & Konten](#04--marketing--konten) (8 skill)
- [05 — Desain UI/UX](#05--desain-uiux) (2 skill)
- [06 — Riset & Pencarian Web](#06--riset--pencarian-web) (7 skill)
- [07 — Browser & Otomasi](#07--browser--otomasi) (9 skill: 1 terinstal + 8 arsip)
- [09 — Make.fun](#09--makefun) (3 skill)
- [10 — Produktivitas & Belajar](#10--produktivitas--belajar) (3 skill)

## Semua Skill

### 00 — Belum Diinstal (Arsip)

Skill yang sudah dicek dan dinilai bagus, tapi **belum diinstal** di VM Finch. Daftar lengkap per skill ada di [00-belum-diinstal/README.md](00-belum-diinstal/README.md) — dikelompokkan berdasarkan fungsi.

#### 3D Web

| Paket | Skill | Deskripsi |
| --- | --- | --- |
| `threejs-skills` (CloudAI-X) | 13 skill Three.js (r186) | Scene, geometri, material, lighting, tekstur, animasi, loader glTF, shader, postprocessing, interaksi, performa, React Three Fiber, dan asset pipeline. Disimpan 28 Nov 2026. ✅ **Terinstal 29 Nov 2026.** |

#### Coding & Engineering

| Paket | Skill | Deskripsi |
| --- | --- | --- |
| `agent-skills` (Addy Osmani) | 26 skill engineering (6 fase) + 10 command + 5 persona | Bikin agent coding bekerja kayak senior engineer: dari ide → spec → plan → build → verify → review → ship, dengan quality gate di tiap fase. Disimpan 28 Nov 2026. |
| `modern-web-guidance` (Google Chrome) | 2 paket skill, 211 panduan web modern | Bikin agent menulis HTML/CSS/JS pakai cara modern bawaan browser (Popover API, anchor positioning, View Transitions, container queries) + data kompatibilitas browser, bukan pola jadul. Disimpan 28 Nov 2026. |
| `genjutsu` (AThevon) | 3 skill (cast, paint, bunshin) + 17 modul `_jutsu` | Animasikan satu interface, desain keseluruhan tampilan produk, atau bangun satu website penuh. Catatan: dites hanya di Claude Code, install resmi lewat genjutsu.athevon.dev, biaya token ~4x run biasa. Disimpan 28 Nov 2026. |
| `gsap-skills` (GreenSock) | 8 skill GSAP | Core, timeline, ScrollTrigger, plugins, utils, React, performa 60fps, dan frameworks. Disimpan 28 Nov 2026, install pas butuh. |

#### Desain UI/UX

| Paket | Skill | Deskripsi |
| --- | --- | --- |
| `design-dna` (zanwei) | 1 skill Design DNA + script pengukuran warna | Mengubah screenshot/URL website referensi jadi profil "Design DNA" JSON, lalu generate UI baru dari profil itu. Script `measure-colors.mjs`/`verify.mjs` ikut disimpan (sudah dicek, matematika warna murni). Disimpan 28 Nov 2026. |
| `impeccable` (pbakaus) | 1 skill desain (24 command + detector 62 aturan anti-pattern AI slop) | Mengkritik dan menyempurnakan desain — "design vocabulary" untuk coding agent. Disimpan 28 Nov 2026. ✅ **Terinstal 29 Nov 2026** (salinan resmi untuk Muse, tanpa design hook; telemetri off). |

#### Video, Animasi & Media

| Paket | Skill | Deskripsi |
| --- | --- | --- |
| `motion-design-skill` (LottieFiles) | 1 skill Motion Design | Prinsip motion design universal: WHY/WHAT/HOW, checklist 8 langkah, 4 archetype (Playful, Premium, Corporate, Energetic), tabel durasi & easing. Disimpan 28 Nov 2026. |
| `storytelling-animation` (Paldom) | 7 skill animasi storytelling vektor (pipeline lengkap) | Brief jadi video animasi vektor (Remotion, target LinkedIn/PowerPoint) dengan gate verifikasi tiap tahap: storyboard, aset, layout, motion, export, QA. Butuh Node 18+, ffmpeg/ffprobe, Python 3.10+. Disimpan 29 Nov 2026. |

### 01 — Video, Animasi & Media

| Skill | Deskripsi |
| --- | --- |
| `remotion-create` | Membuat proyek video Remotion baru dari nol. |
| `remotion-render` | Mengekspor video Remotion jadi file video, gambar diam, atau timeline OpenTimelineIO yang bisa diedit. |
| `remotion-captions` | Menyalin, menampilkan, dan menganimasikan teks caption di video Remotion. |
| `remotion-best-practices` | Panduan utama (router) untuk semua skill Remotion — menjaga proyek tetap rapi dan sesuai praktik terbaik. |
| `remotion-studio` | Menampilkan pratinjau video Remotion sebelum di-render. |
| `remocn` | Memilih dan merangkai komponen Remotion siap pakai — animasi, transisi, latar, caption, dan template video — dari katalog remocn. |
| `hyperframes` | Membuat, mengedit, menganimasikan, dan me-render video dengan HyperFrames (HTML yang diubah jadi video), termasuk film peluncuran, explainer, video musik, grafik, dan klip vertikal. |
| `captions-overlay` | Aturan penempatan caption di video HyperFrames — caption sebagai lapisan (overlay) di atas film, bukan pita bawah yang dipesan. |
| `lemo-opuscar` | Mengarahkan dan memproduksi film pendek yang seluruhnya dibuat dengan kode, dalam gaya-gaya pustaka Lemo-Opuscar (misalnya lukisan cat minyak, cat air, ukiyo-e). |
| `video` | Membantu memilih pendekatan pembuatan video — rekaman layar, avatar AI, video hasil generate, atau template — dan membuatnya secara berulang. |
| `video-clip-maker` | Mengubah video YouTube jadi klip-klip pendek: mengunduh dengan yt-dlp, menyalin transkrip dengan Whisper, mencari momen lucu/menarik, lalu memotongnya jadi klip 1080p dengan FFmpeg. |
| `ai-clipping-skill` | Kliping video AI untuk kampanye berbayar Whop/Content Rewards — mengubah brief kampanye jadi checklist, memotong klip vertikal per akun dengan caption dan hook, lalu mempostingnya ke TikTok, Reels, dan YouTube Shorts. |
| `scenario` | Menghubungkan agent ke Scenario (scenario.com) untuk membuat gambar, video, 3D, audio, sprite, tekstur, dan aset game. |
| `faster-whisper` | **Belum diinstal.** Transkrip audio/video jadi teks atau subtitle (SRT/VTT) — Whisper lewat CTranslate2, sampai 4x lebih cepat, jalan di CPU. |
| `auto-editor` | **Belum diinstal.** Edit video/audio otomatis dari CLI — potong bagian hening, atur pace, efek, transisi, transkrip, export (5 skill). |
| `moviepy` | **Belum diinstal.** Edit video dengan Python — potong, gabung, judul, compositing, efek custom, GIF (v2.0). |
| `piper` | **Belum diinstal.** Text-to-speech neural lokal (CPU, tanpa API key) — suara diunduh terpisah, termasuk suara Jepang. |
| `openverse` | **Belum diinstal.** Cari gambar dan audio berlisensi terbuka (Creative Commons) lewat website/API tanpa API key. |
| `blender` | **Belum diinstal.** Aplikasi 3D (modeling, rigging, animasi, rendering) — render berat lewat Colab, bukan di VM. |

### 02 — Coding & Engineering

| Skill | Deskripsi |
| --- | --- |
| `brainstorming` | Wajib dipakai sebelum pekerjaan kreatif apa pun — menggali apa yang sebenarnya diinginkan pengguna sebelum membangun sesuatu. |
| `diagnosing-superpowers` | Dipakai saat sesi Superpowers berjalan salah — pekerjaan berulang, rencana diabaikan, hasil buruk — lalu mencari tahu penyebabnya. |
| `dispatching-parallel-agents` | Membagi dua tugas independen atau lebih ke beberapa agent yang bekerja paralel tanpa saling menunggu. |
| `executing-plans` | Menjalankan rencana implementasi di sesi ini sebagai pelaksana langsung, saat tidak memakai subagent. |
| `finishing-a-development-branch` | Dipakai saat implementasi selesai dan semua tes lolos — memutuskan cara menggabungkan pekerjaan ke branch utama. |
| `receiving-code-review` | Menanggapi masukan code review dengan ketat dan terverifikasi sebelum menerapkan saran — bukan sekadar menuruti. |
| `requesting-code-review` | Meminta review kode saat tugas selesai, fitur besar diimplementasikan, atau sebelum merge, untuk memastikan pekerjaan memenuhi syarat. |
| `subagent-driven-development` | Menjalankan rencana implementasi dengan subagent untuk tugas-tugas yang independen. |
| `systematic-debugging` | Alur debugging yang disiplin — mengamati, berhipotesis, menguji, lalu memperbaiki — dipakai sebelum mengusulkan perbaikan apa pun. |
| `test-driven-development` | Menulis tes yang gagal dulu sebelum menulis kode implementasi (red-green-refactor). |
| `using-git-worktrees` | Memulai pekerjaan fitur di workspace yang terisolasi, memakai git worktree agar tidak mengganggu workspace yang sedang berjalan. |
| `using-superpowers` | Aturan dasar Superpowers — memeriksa skill yang relevan sebelum menjawab atau bertindak apa pun, termasuk sebelum bertanya. |
| `verification-before-completion` | Memverifikasi pekerjaan dengan perintah dan bukti nyata sebelum mengklaim sesuatu selesai, lolos, atau sudah diperbaiki. |
| `writing-plans` | Menulis rencana implementasi dari spesifikasi untuk tugas bertahap, sebelum menyentuh kode. |
| `writing-skills` | Membuat skill baru, mengedit skill yang ada, atau memverifikasi skill berfungsi sebelum dipakai. |
| `grill-with-docs` | Wawancara yang ketat untuk mempertajam rencana/desain, sekaligus membuat dokumen ADR dan glosarium proyek. |
| `improve-codebase-architecture` | Memindai codebase untuk mencari peluang perbaikan arsitektur, menyajikannya sebagai laporan HTML, lalu membahas pilihan yang dipilih. |
| `wayfinder` | Merencanakan pekerjaan besar yang tidak muat dalam satu sesi sebagai peta tiket keputusan, lalu menyelesaikannya satu per satu sampai tujuan jelas. |
| `vercel-react-best-practices` | Panduan optimasi performa React dan Next.js dari tim engineering Vercel untuk menulis, meninjau, atau merombak kode. |

Plus 13 skill Three.js (`threejs-fundamentals`, `threejs-geometry`, `threejs-materials`, `threejs-lighting`, `threejs-textures`, `threejs-animation`, `threejs-loaders`, `threejs-shaders`, `threejs-postprocessing`, `threejs-interaction`, `threejs-performance`, `threejs-react-three-fiber`, `threejs-asset-pipeline`) — terinstal 29 Nov 2026, folder masih di `00-belum-diinstal/threejs-skills/`.

### 03 — Dokumen & Akademik

| Skill | Deskripsi |
| --- | --- |
| `pdf` | Mengolah file PDF — membaca/mengekstrak teks dan tabel, menggabungkan, memisah, dan memutar halaman. |
| `docx` | Membuat, membaca, mengedit, dan memanipulasi dokumen Word (.docx) dan template (.dotx). |
| `pptx` | Membuat, membaca, dan mengedit file presentasi PowerPoint (.pptx/.potx), termasuk slide deck dan pitch deck. |
| `xlsx` | Membuka, membaca, mengedit, dan memperbaiki file spreadsheet (.xlsx, .xlsm, .csv, .tsv). |
| `spreadsheet` | Membuat, mengedit, menganalisis, dan memformat spreadsheet dengan workflow yang memahami rumus dan perhitungan ulang. |
| `indonesian-academic-writing` | Menulis, menyunting, dan menelaah karya akademik berbahasa Indonesia, dari paragraf dan argumentasi sampai naskah utuh. |
| `naskah-id` | Menulis dan menyunting karya ilmiah berbahasa Indonesia yang natural dan baku (EYD V, KBBI) — artikel jurnal, skripsi, tesis, proposal, dan laporan penelitian. |
| `coursework_lecturer_method` | Menjawab tugas kuliah dengan mengikuti metode dosen persis — rata-rata tertimbang, rasio dibulatkan 3 desimal, langkah "Caranya", dan jurnal 31 Desember. |

### 04 — Marketing & Konten

| Skill | Deskripsi |
| --- | --- |
| `copywriting` | Menulis atau menulis ulang teks halaman (homepage, landing, pricing) — mendiagnosis brief dulu, lalu memilih headline dan janji yang paling kuat. |
| `cro` | Meningkatkan konversi halaman atau formulir — mencari tahu kenapa halaman tidak mengubah pengunjung jadi pembeli dan apa yang diubah duluan. |
| `seo-audit` | Mengaudit dan mendiagnosis SEO — kenapa traffic turun, halaman tidak ranking, atau setup canonical/redirect bermasalah. |
| `social` | Membuat konten sosial organik untuk LinkedIn, X, Instagram, TikTok, atau Facebook — postingan, thread, carousel, dan video pendek. |
| `content-strategy` | Merencanakan konten — klaster topik, kalender editorial, dan roadmap yang terikat ke pelanggan dan tujuan bisnis. |
| `analytics` | Menyusun atau mengaudit analitik — tracking plan, GA4, GTM, Mixpanel, PostHog, UTM — dan memastikan angka dihitung dengan benar. |
| `marketing-psychology` | Menerapkan psikologi ke pemasaran — bias, model mental, anchoring, social proof — dan menilai apakah taktik persuasi itu jujur. |
| `ai-digital-creator-partner` | Partner kerja kreator digital: Creative Strategist, AI Video Director, Content Researcher, dan Growth Manager — ide, hook, storytelling, riset tren, prompt video, kalender konten, QC sebelum posting (READY / REVISION / REWORK), dan analisis performa. Skill custom buatan Finch dari PDF "AI Digital Creator Partner" (28 Nov 2026). |

### 05 — Desain UI/UX

| Skill | Deskripsi |
| --- | --- |
| `ui-ux-pro-max` | Kecerdasan desain UI/UX untuk web, mobile, dan desktop — mendesain, meninjau, atau memperbaiki antarmuka, termasuk design system dan aksesibilitas. |
| `frontend-design` | Panduan desain visual yang khas dan disengaja saat membangun atau merombak UI — arah estetika, tipografi, dan pilihan yang tidak terasa seperti template. |

Plus `impeccable` — mengkritik dan menyempurnakan desain (24 command + detector 62 aturan anti-pattern AI slop); terinstal 29 Nov 2026, folder masih di `00-belum-diinstal/impeccable/`.

### 06 — Riset & Pencarian Web

| Skill | Deskripsi |
| --- | --- |
| `research` | Meneliti satu topik dari sumber primer yang tepercaya dan mencatat hasilnya sebagai file Markdown yang dikutip. |
| `parallel-deep-research` | Riset mendalam hanya saat pengguna secara eksplisit minta "deep research" atau laporan yang menyeluruh — lebih lambat dan mahal dari pencarian biasa. |
| `firecrawl-deep-research` | Menghasilkan laporan analitis yang intens dan dikutip lengkap — ringkasan eksekutif, temuan multi-sudut, pandangan kontra, dan sumber — untuk topik kompleks. |
| `tavily-research` | Meneliti topik secara mendalam dengan Tavily, mengumpulkan dan menimbang banyak sumber untuk menganalisis pasar, kebijakan, teknologi, atau tren. |
| `find-skills` | Membantu menemukan dan memasang skill agent lain saat pengguna bertanya "bagaimana cara X" atau ingin menambah kemampuan. |
| `agent-reach` | Router pencarian & pembaca internet multi-platform (14+ platform: GitHub, YouTube, Bilibili, V2EX, web, plus opsional X, Reddit, Xiaohongshu, dll) — gratis di channel default tanpa API key; butuh CLI `agent-reach` terinstall (via uv) dan `agent-reach setup`. |
| `gemini-api-cli` | Memanggil Gemini API dari terminal lewat perintah `gemini-api`: generate teks, gambar (Nano Banana), video (Veo), suara (TTS), musik (Lyria), analisis file, transkripsi, dan managed agent. Butuh API key dari Google AI Studio; tutorial 4 langkah ada di `README.md` skill ini. |

### 07 — Browser & Otomasi

| Skill | Deskripsi |
| --- | --- |
| `agent-browser` | Automasi browser lewat CLI untuk agent AI — membuka halaman, mengisi formulir, mengklik tombol, mengambil screenshot, dan mengekstrak data dari website. |
| `chrome-devtools-mcp` | **Belum diinstal.** Server MCP resmi Google — agent mengendalikan dan memeriksa Chrome yang sedang berjalan (debugging, screenshot, performa, otomatisasi). Butuh Chrome terinstal; tidak jalan di VM. |

### 09 — Make.fun

| Skill | Deskripsi |
| --- | --- |
| `makefun-variant-testing` | Playbook bounty make.fun — membuat 5–8 varian per bounty, menilainya berpasangan, dan mengulang sampai masuk standar pemenang. |
| `makefun-competitor` | Menganalisis entri leaderboard publik make.fun dan aturan penilaiannya, mencari peluang berbasis bukti, lalu membangun entri kompetisi yang orisinal. |
| `makefun_submission_preflight` | Checklist preflight sebelum submit bounty make.fun — memastikan bundle, riwayat penggunaan, dan push GitHub sudah benar agar lolos kit check di percobaan pertama. |

### 10 — Produktivitas & Belajar

| Skill | Deskripsi |
| --- | --- |
| `teach` | Mengajarkan skill atau konsep baru kepada pengguna selama beberapa sesi, memakai direktori kerja sebagai ruang belajar yang tersimpan. |
| `handoff` | Memadatkan percakapan saat ini menjadi dokumen handoff agar agent lain bisa melanjutkan pekerjaan. |
| `wait-what` | Dipakai saat pesan terakhir tidak sampai ke pengguna — agent mengulang pesannya dengan konteks yang hilang, dalam bahasa yang mudah dipahami. |

## Struktur Repo

```
koleksi-skill/
├── README.md
├── .gitignore
├── 00-belum-diinstal/           (arsip + 14 skill terinstal: Three.js & Impeccable)
├── 01-video-animasi-media/      (19 skill: 13 terinstal + 6 arsip)
├── 02-coding-engineering/       (19 skill)
├── 03-dokumen-akademik/         (8 skill)
├── 04-marketing-konten/         (8 skill)
├── 05-desain-ui-ux/             (2 skill)
├── 06-riset-pencarian-web/      (7 skill)
├── 07-browser-otomasi/          (9 skill: 1 terinstal + 8 arsip)
├── 09-make-fun/                 (3 skill)
└── 10-produktivitas-belajar/    (3 skill)
```

Tiap folder kategori berisi folder skill utuh (disalin dari `~/workspace/custom-skills/`) dan `README.md` kategori dengan deskripsi tiap skill dalam Bahasa Indonesia.
