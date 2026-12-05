# remocn (arsip — belum diinstal)

- **Sumber:** https://github.com/Remocn/remocn (folder `plugins/remocn/skills/`)
- **Lisensi:** MIT
- **Diarsipkan:** 5 Desember 2026
- **Status:** Arsip saja, belum diinstal.

## Isi

5 skill dari plugin remocn:

- `skills/remocn/` — skill utama: pilih, pasang, dan rangkai komponen remocn (SKILL.md + references/anatomy.md + 10 resep archetype).
- `skills/video/` — alur lengkap bikin satu video utuh dari brief.
- `skills/setup/` — siapkan proyek Remotion agar `shadcn add` bisa dipakai.
- `skills/add/` — pasang satu komponen.
- `skills/changelog/` — video changelog dari git tags/commits/PR.
- `README.md` di folder ini adalah README asli plugin remocn, beserta `plugin.json`, `.claude-plugin/`, dan `mcp.json`.
- Yang **TIDAK** diarsipkan: seluruh component library (`registry/`, `components/`, `app/`, dll. — repo 52 MB, 8.620 file). Komponen diambil dari registry saat dipakai.

## Audit keamanan (5 Des 2026)

- Kelima SKILL.md dibaca penuh dan seluruh file .md di-grep — bersih.
- Cara kerja skill ini: saat dipakai, agent mengambil dokumentasi komponen dari situs resmi proyek (remocn.dev) dan memasang komponen via `npx shadcn add @remocn/<nama>`. Itu mekanisme resminya (seperti registry shadcn), bukan eksfiltrasi.
- Tidak ada akses kredensial, tidak ada token, tidak ada script berbahaya di arsip ini.

## Pakai saat dibutuhkan

Salin folder skill yang dibutuhkan (mis. `skills/remocn/`) ke `~/.claude/skills/remocn/`, lalu di proyek Remotion:

```
npx shadcn add @remocn/<nama-komponen>
```
