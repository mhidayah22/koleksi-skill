# remotion-bits (arsip — belum diinstal)

- **Sumber:** https://github.com/av/remotion-bits (folder `skills/remotion-bits/`)
- **Lisensi:** MIT (menurut `package.json` v0.2.1; tidak ada file LICENSE di repo, dan kolom lisensi di metadata GitHub kosong)
- **Diarsipkan:** 5 Desember 2026
- **Status:** Arsip saja, belum diinstal.

## Isi

- `SKILL.md` + `references/` (components, patterns, utilities) — panduan memakai komponen Remotion Bits.
- `README.md` di folder ini adalah README asli dari repo sumber, beserta `package.json`-nya.
- Yang **TIDAK** diarsipkan: `src/`, `docs/` (178 file), `demo/`, `scripts/`, registry — komponen diambil dari package npm saat dipakai.

## Audit keamanan (5 Des 2026)

- Folder skill dibaca sebagai teks — bersih, hanya panduan pemakaian.
- Skill ini bekerja lewat package npm yang sudah diterbitkan (`npx remotion-bits`, `npm i -g remotion-bits`, atau MCP `npx remotion-bits mcp`). Kode komponen diambil dari registry npm/jsrepo saat dipakai, bukan dari repo ini.

## Pakai saat dibutuhkan

```
npx remotion-bits find "hero intro" --tag scene-3d --json
npx remotion-bits fetch bit-fade-in --json
```

Atau pasang skill-nya secara manual: salin folder ini ke `~/.claude/skills/remotion-bits/`.
