# Situs BantolDAO

Situs statis (HTML + CSS + sedikit JavaScript), tanpa build step.

## File
- `index.html` — seluruh halaman.
- `config.js` — link Discord, link X, dan daftar riset. Hampir semua perubahan cukup di file ini.
- `logo.jpg`, `favicon.png`, `banner.jpg` — logo, ikon tab, dan gambar pratinjau saat link dibagikan.
- `research/` — (opsional) taruh halaman tulisan riset di sini, lalu tautkan dari `config.js`.

## Yang perlu diisi
1. `discord` di `config.js`: link invite Discord. Selama kosong, tombol tampil "Link Discord segera dibagikan".
2. `x` di `config.js`: ganti kalau akun X resmi pindah.
3. Riset: tambah objek ke `window.RESEARCH` (field: category, title, summary, date, link, author), contoh ada di komentar `config.js`.

## Pasang di bantol.it.com (Vercel)
1. Upload folder ini ke repo GitHub (atau `npx vercel` dari folder ini).
2. Di Vercel: Add New Project, pilih repo, Framework Preset "Other", tanpa build command.
3. Project > Settings > Domains > tambah `bantol.it.com` (dan `www.bantol.it.com` kalau mau).
4. Ikuti record DNS yang ditampilkan Vercel di pengelola domain (biasanya A record `@` ke IP Vercel, dan CNAME `www` ke `cname.vercel-dns.com`). Tunggu propagasi.

Alternatif: Cloudflare Pages atau Netlify, langkahnya mirip (upload folder, tambah custom domain, atur DNS).
