# Design DNA

Satu skill untuk mengubah website referensi menjadi profil desain ("Design DNA") lalu membuat UI baru dari profil itu — arsip, belum diinstal.

- **Sumber:** [zanwei/design-dna](https://github.com/zanwei/design-dna) (MIT, ~2.200 stars)
- **Isi:** `SKILL.md`, folder `references/` (skema JSON + panduan generate), folder `scripts/` (termasuk script pengukuran warna — lihat catatan di bawah), `README-asli.md` (README asli Bahasa Inggris), dan `LICENSE`.
- **Fungsi:** Kamu kasih screenshot atau URL website referensi, skill ini mengubahnya menjadi profil JSON yang berisi: token desain terukur (warna, tipografi, spacing, layout), gaya kualitatif (mood, bahasa visual), dan visual effect (Canvas, WebGL, partikel, glassmorphism). Lalu profil itu dipakai untuk generate UI baru dari kontenmu. Alurnya 3 fase: Structure → Analyze → Generate.
- **Script yang ikut disimpan:** `scripts/measure-colors.mjs` (mengukur palet warna dari screenshot secara pasti pakai k-means + rumus ΔE, bukan tebakan), `scripts/verify.mjs` (menilai hasil generate vs referensi dengan skor PASS/FAIL), `scripts/color-math.mjs` (rumus warna), `scripts/package.json` (butuh library `sharp`, install dengan `npm install` di folder `scripts/` saat mau dipakai), dan `scripts/test/` (tes unit). Script ini sudah dibaca dan dicek Finch tanggal 28 Nov 2026: isinya matematika warna murni, tidak ada kirim data ke internet, tidak menulis file sembarangan, dan tidak menyentuh password. Sifatnya opsional — skill tetap jalan tanpa script, hanya pengukuran warnanya jadi tebakan agent.
- **Yang tidak ikut disimpan:** 2 gambar contoh di `docs/` (`example-deterministic-measurement.png`, `example-style-transfer.png`) karena file biner — bisa dilihat di repo aslinya; dan README terjemahan (Spanyol, Jepang, Korea, Mandarin).

## Cara install nanti

Beri tahu Finch "install design-dna", Finch akan menyalin folder ini ke `~/workspace/custom-skills/` dan `~/.agents/skills/`, lalu memindahkannya dari `00-belum-diinstal/` ke kategori yang sesuai.
