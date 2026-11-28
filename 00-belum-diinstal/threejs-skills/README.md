# threejs-skills (CloudAI-X) — Belum Diinstal

**Sumber:** [CloudAI-X/threejs-skills](https://github.com/CloudAI-X/threejs-skills) — MIT, 4.337 stars (per 28 Nov 2026)
**Disimpan:** 28 November 2026
**Status:** Belum diinstal di VM Finch. Arsip saja — pas butuh baru diinstal.

## Tentang paket ini

13 skill yang memberi pengetahuan Three.js yang current dan terverifikasi, supaya kode yang ditulis berjalan di rilis yang benar-benar diinstal. Targetnya **three.js r186** (`three@0.186`), React Three Fiber 9.8 dengan drei 10.7, dan gltf-transform 4.5. Dicek terhadap paket resmi `three@0.186.1` dan Migration Guide resmi.

Tiap skill berisi Quick Start yang bisa langsung jalan, contoh kerja, bagian WebGPU/TSL, daftar Common Mistakes (misalnya `Clock` → `Timer`, `requestAnimationFrame` → `renderer.setAnimationLoop`), dan See Also.

**Keamanan:** hanya file teks (SKILL.md saja, tanpa script). Satu-satunya pengecualian: skill `threejs-asset-pipeline` menjalankan `gltf-transform`/`gltfjsx` lewat npx untuk mengecilkan model glTF — butuh Node.js.

## Daftar skill (13)

| Skill | Deskripsi |
| --- | --- |
| `threejs-fundamentals` | Scene, kamera, renderer, animation loop, hierarki objek, transformasi. |
| `threejs-geometry` | Bentuk bawaan, BufferGeometry, merging, instancing, BatchedMesh, points, lines. |
| `threejs-materials` | Jenis material, PBR, blending, stencil, node materials. |
| `threejs-lighting` | Jenis lampu dan satuan fisik, bayangan, environment HDR, light probes. |
| `threejs-textures` | Loading tekstur, color space, UV channel, render target, memori. |
| `threejs-animation` | Keyframe, animation mixer, animasi skeletal dan morph, blending. |
| `threejs-loaders` | glTF dengan Draco, meshopt dan KTX2, format lain, HDR, progress, disposal. |
| `threejs-shaders` | ShaderMaterial dan RawShaderMaterial, shader chunks, TSL dan node materials. |
| `threejs-postprocessing` | EffectComposer, efek bawaan renderer, WebGPU RenderPipeline. |
| `threejs-interaction` | Raycasting, kontrol kamera, transform gizmo, drag dan box selection. |
| `threejs-performance` | Mengukur biaya frame, draw call, memori GPU, fill rate, compile stall. |
| `threejs-react-three-fiber` | React Three Fiber 9 dan helper drei yang terverifikasi, di WebGL atau WebGPU. |
| `threejs-asset-pipeline` | gltf-transform: Draco, meshopt, KTX2, WebP, plus setup loader yang cocok. |

## Cara install nanti

Beri tahu Finch "install threejs-skills", Finch akan menyalin ke-13 folder di atas ke `~/workspace/custom-skills/` dan `~/.agents/skills/`.
