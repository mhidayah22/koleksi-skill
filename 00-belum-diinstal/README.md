# Belum Diinstal (Arsip)

Folder ini berisi skill-skill yang **sudah dicek dan dinilai bagus, tapi belum diinstal** di VM Finch. Disimpan di sini sebagai arsip supaya pas butuh, tinggal install — tidak perlu cari-cari lagi.

Daftar di bawah dikelompokkan **berdasarkan fungsi**, bukan nama paket — supaya gampang cari skill yang dibutuhkan. Klik nama paket untuk membuka foldernya. File-filenya sendiri tetap di sini; yang dirombak hanya daftar ini (29 Nov 2026).

## 3D Web

### [threejs-skills](threejs-skills/) — 13 skill Three.js (r186)

[CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) (MIT, 4.337 stars). Scene, geometri, material, lighting, tekstur, animasi, loader glTF, shader, postprocessing, interaksi, performa, React Three Fiber, dan asset pipeline.

Skill: `threejs-fundamentals`, `threejs-geometry`, `threejs-materials`, `threejs-lighting`, `threejs-textures`, `threejs-animation`, `threejs-loaders`, `threejs-shaders`, `threejs-postprocessing`, `threejs-interaction`, `threejs-performance`, `threejs-react-three-fiber`, `threejs-asset-pipeline`.

✅ **Terinstal 29 Nov 2026** — sudah dipasang di VM Finch (`~/workspace/custom-skills/` + `~/.agents/skills/`). Folder tetap di sini sebagai arsip.

## Coding & Engineering

### [agent-skills](agent-skills/) — 26 skill engineering (6 fase) + 10 command + 5 persona

[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT, 120 ribu+ stars). Bikin agent coding bekerja kayak senior engineer: dari ide → spec → plan → build → verify → review → ship, dengan quality gate di tiap fase.

Skill: `accessibility-engineering`, `api-and-interface-design`, `browser-testing-with-devtools`, `ci-cd-and-automation`, `code-review-and-quality`, `code-simplification`, `constraint-driven-development`, `context-engineering`, `debugging-and-error-recovery`, `deprecation-and-migration`, `documentation-and-adrs`, `doubt-driven-development`, `frontend-ui-engineering`, `git-workflow-and-versioning`, `idea-refine`, `incremental-implementation`, `interview-me`, `observability-and-instrumentation`, `performance-optimization`, `planning-and-task-breakdown`, `security-and-hardening`, `shipping-and-launch`, `source-driven-development`, `spec-driven-development`, `test-driven-development`, `using-agent-skills`.

### [modern-web-guidance](modern-web-guidance/) — 2 paket skill, 211 panduan web modern

[GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) (Apache-2.0, ~19.968 stars). Bikin agent menulis HTML/CSS/JS pakai cara modern bawaan browser (Popover API, anchor positioning, View Transitions, container queries) + data kompatibilitas browser, bukan pola jadul.

Paket: `modern-web-guidance`, `chrome-extensions`.

### [genjutsu](genjutsu/) — 3 skill + 17 modul `_jutsu`

[AThevon/genjutsu](https://github.com/AThevon/genjutsu) (MIT, ~890 stars). Animasikan satu interface, desain keseluruhan tampilan produk, atau bangun satu website penuh. Catatan: dites hanya di Claude Code, install resmi lewat genjutsu.athevon.dev, biaya token ~4x run biasa.

Skill utama: `cast`, `paint`, `bunshin`. Modul: `canvas-generative`, `compose-graphics`, `compose-motion`, `compose-multiplatform`, `css-native`, `design-audit`, `desktop-principles`, `framer-motion`, `gsap`, `mobile-principles`, `motion-principles`, `orchestration`, `swiftui-graphics`, `swiftui-motion`, `tells`, `threejs-r3f`, `ui-ux-pro-max` (salinan — lihat catatan duplikat di README utama).

### [gsap-skills](gsap-skills/) — 8 skill GSAP

[greensock/gsap-skills](https://github.com/greensock/gsap-skills) (MIT, 19.052 stars). Animasi web dengan GSAP: core, timeline, ScrollTrigger, plugins, utils, React, performa 60fps, dan frameworks.

Skill: `gsap-core`, `gsap-timeline`, `gsap-scrolltrigger`, `gsap-plugins`, `gsap-utils`, `gsap-react`, `gsap-performance`, `gsap-frameworks`.

## Desain UI/UX

### [design-dna](design-dna/) — 1 skill Design DNA + script pengukuran warna

[zanwei/design-dna](https://github.com/zanwei/design-dna) (MIT, ~2.200 stars). Mengubah screenshot/URL website referensi jadi profil "Design DNA" JSON, lalu generate UI baru dari profil itu. Script `measure-colors.mjs`/`verify.mjs` ikut disimpan (sudah dicek, matematika warna murni).

### [impeccable](impeccable/) — 1 skill desain (24 command + detector 62 aturan anti-pattern AI slop)

[pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0, ~91 ribu stars). Mengkritik dan menyempurnakan desain — "design vocabulary" untuk coding agent: arahkan dengan polish dan keberanian, tinjau dengan kritik dan audit.

✅ **Terinstal 29 Nov 2026** — sudah dipasang di VM Finch (`~/workspace/custom-skills/` + `~/.agents/skills/`). Cara install resmi untuk Muse adalah salin folder skill (tanpa design hook — Muse tidak punya lifecycle hook); telemetri dimatikan lewat `DO_NOT_TRACK=1`. Engine detector diunduh (terverifikasi checksum) saat pertama kali dipakai. Folder tetap di sini sebagai arsip.

## Video, Animasi & Media

### [motion-design-skill](motion-design-skill/) — 1 skill Motion Design

[LottieFiles/motion-design-skill](https://github.com/LottieFiles/motion-design-skill) (MIT). Prinsip motion design universal: WHY/WHAT/HOW, checklist 8 langkah, 4 archetype (Playful, Premium, Corporate, Energetic), tabel durasi & easing.

### [storytelling-animation](storytelling-animation/) — 7 skill animasi storytelling vektor (pipeline lengkap)

[Paldom/storytelling-animation](https://github.com/Paldom/storytelling-animation) (MIT, Copyright (c) 2026 Paldom). Brief tertulis jadi video animasi vektor yang halus (mesin Remotion, target LinkedIn/PowerPoint) dengan gate verifikasi di tiap tahap: storyboard → aset → layout → motion → export → QA.

Skill: `storytelling-animation` (orchestrator), `animation-storyboard`, `vector-asset-sourcing`, `vector-scene-layout`, `smooth-motion-choreography`, `animation-export-presets`, `animation-frame-qa`. Butuh Node 18+, ffmpeg/ffprobe, Python 3.10+; 9 script Python di dalamnya sudah dibaca dan bersih (cek 29 Nov 2026).

### [motion-format-saddam](motion-format-saddam/) — 1 skill motion graphic dari chat (gratis, Edge-TTS)

[indham2119/motion-format-saddam](https://github.com/indham2119/motion-format-saddam) (MIT, v2.4.1, 0 stars saat diaudit). Ide → naskah → VO Edge-TTS → animasi HTML/SVG → render Playwright+FFmpeg → MP4 9:16/16:9, 10 preset gaya, peta Natural Earth, slide Sumber wajib. Audit baca-saja 13 Des 2026: bersih dari malware/eksfiltrasi; risiko wajar di `setup.sh` (sudo/pip tanpa pin) dan Chromium `--no-sandbox` — detail di `motion-format-saddam/CATATAN-ARSIP.md`. Aset MP4/PNG contoh tidak ikut diarsipkan.

## Catatan duplikat

Bila dua skill fungsinya tumpang-tindih, dahulukan yang terinstal — lihat tabel "Preferensi Bila Ada Duplikat" di [README utama](../README.md#preferensi-bila-ada-duplikat). Yang di kolom "Cadangan" tetap disimpan sebagai arsip, jangan dihapus.

## Cara install nanti

Beri tahu Finch skill mana yang mau diinstal (misalnya "install gsap-skills"), Finch akan menyalin foldernya ke `~/workspace/custom-skills/` dan `~/.agents/skills/`, lalu menandainya ✅ Terinstal di README ini dan README utama. Folder skill tetap di sini sebagai arsip (tidak dipindah, supaya tidak perlu hapus-upload ulang).
