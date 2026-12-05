# mg-styles-15 — 15 gaya motion graphics (prompts saja)

Sumber: [Vincentwei1021/mg-styles-15](https://github.com/Vincentwei1021/mg-styles-15) (MIT; repo dibuat 2 Okt 2026, 4.517 stars per 5 Des 2026). Kumpulan 15 gaya motion design, masing-masing 1 film 10 detik + prompt + source code (HTML/Canvas/WebGL, di-render via headless Chrome + ffmpeg).

**Status: Belum diinstal** (diarsip 5 Des 2026).

**Prompts only.** Yang diarsip di sini hanya folder `prompts/` (15 file markdown). Repo aslinya sekitar 570 MB, sebagian besar video — jangan clone utuh, ambil prompts-nya saja.

**Bukan Remotion-native.** Gaya-gayanya ditulis sebagai HTML/Canvas/WebGL, bukan komponen Remotion. Yang dipakai adalah prompt-nya, bukan kode mentahnya. Paling cocok untuk Fakta Tersembunyi: #19 Paperclip (sticker explainer) dan #01 Flat Vector; #18 Hanazi satu-satunya yang 9:16.

## Isi

| File | Gaya |
| --- | --- |
| 01-flat-vector.md | Flat / Vector 2D Motion Graphics |
| 02-line-art.md | Line Art / Line Animation |
| 03-isometric.md | 2.5D Isometric |
| 04-3d-render.md | 3D Render / CGI Motion Design |
| 05-cel-boil.md | Cel Animation / Frame-by-Frame & Line Boil |
| 06-collage.md | Collage / Cutout Animation |
| 07-liquid.md | Liquid Motion |
| 08-morph.md | Morphing / Shape Morph |
| 09-bauhaus.md | Geometric / Bauhaus Motion |
| 10-synthwave.md | Retro: 80s Synthwave / VHS / Y2K |
| 12-aurora-glass.md | Gradient Blur (Aurora) & Glassmorphism |
| 18-hanazi.md | Variety Show Kinetic Captions (Hanazi) |
| 19-paperclip.md | Bold-outline Sticker Explainer MG (PaperClip / Lin Chao style) |
| 20-pixel.md | Pixel Art / 8-bit |
| 22-hud.md | Cyberpunk HUD / FUI (Fictional UI) |

Catatan keamanan (dicek 5 Des 2026): tidak ada install.sh/.bat di repo sumber; package.json hanya punya script render dengan dependensi umum (d3, three.js, puppeteer-core); render harness hanya melayani file lokal di 127.0.0.1 dan memanggil ffmpeg; tidak ada pengiriman data ke pihak ketiga pada file yang dicek. Audit ini tidak membaca semua 468 file repo sumber — baca penuh hanya package.json, requirements.txt, harness/render.mjs, dan script unduh sampel audio.
