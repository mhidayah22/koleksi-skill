# Modern Web Guidance

Paket skill resmi dari tim Google Chrome (diurus bareng Microsoft Edge, Mozilla Firefox, dan MDN) supaya agent menulis kode web pakai cara modern bawaan browser, bukan pola jadul — arsip, belum diinstal.

- **Sumber:** [GoogleChrome/modern-web-guidance](https://github.com/GoogleChrome/modern-web-guidance) (Apache-2.0, ~19.968 stars)
- **Versi yang diarsipkan:** 1.0.x (rilis 1.0.0 tanggal 10 Nov 2026), diambil 28 Nov 2026.
- **Isi:** 2 paket skill — `modern-web-guidance` (SKILL.md + 211 panduan di 17 folder: accessibility, built-in-ai, css, forms, html, js, performance, privacy, pwa, security, ui-atoms, ui-behaviors, ui-components, user-experience, visual-design, wasm, webmcp) dan `chrome-extensions` (SKILL.md + referensi) — plus `README-asli.md` (README asli Bahasa Inggris) dan `LICENSE`.
- **Fungsi:** Sebelum agent menulis HTML/CSS/JavaScript, skill ini menyuruhnya mencari dulu cara modern yang disarankan browser lewat CLI (`npx modern-web-guidance@latest search "<yang mau dibuat>"`, lalu `retrieve "<id>"`), lengkap dengan data kompatibilitas browser (Baseline). Hasilnya: pakai elemen/API bawaan browser (misalnya Popover API, anchor positioning, `backdrop-filter` untuk glassmorphism, View Transitions, container queries) daripada menumpuk JavaScript sendiri. Ada juga `legacy-scan` untuk mendeteksi pola jadul di codebase lama.
- **Catatan penting:**
  - Skill ini bekerja lewat CLI npm — saat dipakai, agent menjalankan `npx modern-web-guidance@latest` (butuh Node.js 22+; di VM Finch sudah ada Node v24.22.1). Panduan di folder `guides/` ini salinan yang ikut di repo, jadi arsip ini tetap berguna walau tanpa CLI.
  - Hasil evaluasi Google sendiri (baca dengan hati-hati, karena mereka menilai skill-nya sendiri): Claude Code Opus 5.5 naik dari 56% jadi 93% tugas lolos — dengan biaya tugas ~17% lebih lama dan ~sepertiga lebih banyak token.
  - Tumpang tindih sebagian dengan `ui-ux-pro-max` dan `frontend-design` (soal desain), tapi skill ini fokus ke *cara menulis kode web yang benar*, bukan estetika.
- **Yang tidak ikut disimpan:** logo (`assets/logo.png`, file biner), dan file manifest plugin per-agent (`.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `.grok-plugin/`, `.agents/`, `plugin.json`, `gemini-extension.json`, `kimi.plugin.json`, `policies/`) — itu file instalasi khusus tiap agent, bukan isi skill.

## Cara install nanti

Beri tahu Finch "install modern-web-guidance". Finch akan menyalin 2 folder skill ini ke `~/workspace/custom-skills/` dan `~/.agents/skills/`, memastikan CLI `npx modern-web-guidance@latest` bisa jalan (Node 22+), lalu memindahkannya dari `00-belum-diinstal/` ke kategori yang sesuai.
