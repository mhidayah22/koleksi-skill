---
name: blender
description: Create and render 3D content with Blender — modeling, rigging, animation, and video rendering, including headless background renders and Python (bpy) scripting. Use when someone wants 3D models, 3D animation, or a rendered 3D scene for a video.
---

# Blender

Blender adalah aplikasi 3D gratis open-source: modeling, rigging, animasi,
simulasi, rendering, sampai video editing (Video Sequencer). Dipakai untuk
membuat karakter 3D, adegan 3D, dan animasi untuk video.

- **Sumber resmi:** https://github.com/blender/blender (cermin resmi, GPL)
- **Website:** https://www.blender.org
- **Status:** Aplikasi desktop, bukan skill — belum diinstal di VM Finch
  (VM tidak punya GPU). Disimpan sebagai arsip, pakai pas butuh.

## Cara pakai yang sudah berjalan (Hidayah)

Render 3D dijalankan lewat **Google Colab** (bukan di VM Finch):

- Notebook: `render_blender_3d_colab.ipynb` — install Blender 4.2 headless +
  FFmpeg, output ke folder Drive `Blender3D/output_ep01`, audio master -16 LUFS.
- Jalankan dari Colab dengan runtime GPU bila tersedia (render jauh lebih cepat).

## Render headless (tanpa membuka aplikasi)

```bash
# render satu frame (frame 1) dari file .blend, output ke folder out/
blender -b adegan.blend -o //out_ -f 1

# render rentang frame 1-120
blender -b adegan.blend -o //out_ -s 1 -e 120 -a

# render dengan engine tertentu
blender -b adegan.blend --engine CYCLES -f 1
```

## Scripting Python (bpy)

Blender bisa dikendalikan penuh dari script Python — membuat objek, mengatur
kamera/lampu, menganimasikan, lalu render:

```python
import bpy

# hapus objek default, tambah kamera + cahaya, render frame 1
bpy.ops.object.select_all(action='SELECT')
bpy.ops.object.delete()
bpy.ops.mesh.primitive_cube_add(location=(0, 0, 1))
bpy.ops.object.camera_add(location=(7, -7, 5))
bpy.context.scene.camera = bpy.context.object
bpy.context.scene.render.filepath = "//render.png"
bpy.ops.render.render(write_still=True)
```

Jalankan: `blender -b --python script.py`.

## Catatan

- Render berat (Cycles, resolusi tinggi) butuh GPU — di VM Finch tidak ada,
  jadi tetap lewat Colab atau PC Hidayah (Ryzen 5 5600, 16 GB RAM).
- Untuk video pendek/animasi sederhana, Render engine **EEVEE** jauh lebih
  cepat dari Cycles dan cukup untuk gaya kartun/flat (cocok untuk serial
  "Rahasia Bisnis" bila suatu saat mau coba 3D).
- File `.blend` bisa dibuka di Blender versi desktop yang sama atau lebih baru.
