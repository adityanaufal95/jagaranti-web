# jagaranti.id

Situs statis Jagaranti (HTML + CSS, tanpa build). Disajikan lewat Cloudflare Workers (static assets).

## Struktur
- `public/` : semua file situs (index.html, style.css, font, logo, favicon)
- `wrangler.jsonc` : konfigurasi Cloudflare, menunjuk ke folder `public/`

## Cara update situs
1. Edit file di `public/` (misal teks di `public/index.html`).
2. Commit dan push ke branch `main`.
3. Cloudflare otomatis build dan deploy, jagaranti.id ter-update dalam hitungan menit.

## Catatan
- Tidak ada build step, tidak ada secret di repo ini.
- Nomor WA dan email ada di `public/index.html`.
