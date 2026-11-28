# chrome-devtools-mcp

Server MCP resmi dari Google yang memungkinkan coding agent mengendalikan
dan memeriksa browser Chrome yang sedang berjalan — debugging, screenshot,
analisis performa, sampai otomatisasi.

- **Sumber resmi:** https://github.com/ChromeDevTools/chrome-devtools-mcp
- **Lisensi:** lihat `LICENSE`
- **Paket npm:** `chrome-devtools-mcp`
- **Status:** Belum diinstal di VM Finch — disimpan 29 Nov 2026, install pas butuh.

## Isi

| Skill | Fungsi |
| --- | --- |
| `chrome-devtools` | Skill utama — kendalikan dan periksa Chrome lewat MCP. |
| `chrome-devtools-cli` | Memakai Chrome DevTools lewat CLI. |
| `a11y-debugging` | Debugging aksesibilitas. |
| `cookie-debugging` | Debugging cookie. |
| `debug-optimize-lcp` | Debug dan optimasi Largest Contentful Paint. |
| `inspect-in-devtools` | Memeriksa halaman di DevTools. |
| `memory-leak-debugging` | Mencari kebocoran memori. |
| `troubleshooting` | Pemecahan masalah umum. |

## Fungsi

```sh
# install global (sekali saja), lalu cek
npm i chrome-devtools-mcp@latest -g
chrome-devtools status
```

Jalankan sebagai MCP server (`chrome-devtools-mcp`) atau CLI. Detail ada di
tiap `SKILL.md` di dalam folder skill.

## Catatan

- **Butuh Google Chrome terinstal** — tidak bisa jalan di VM Finch (tidak ada
  Chrome di server). Dipakai di PC Hidayah.
- **Statistik penggunaan dikumpulkan secara default** oleh Google — matikan
  dengan flag `--no-usage-statistics` saat menjalankan server.
- Fitur performa bisa mengirim URL trace ke API CrUX Google — matikan dengan
  `--no-performance-crux` bila tidak mau.
- Server ini mengekspos isi browser ke MCP client — jangan dipakai sambil
  membuka data sensitif.
