# TokoDewa — Landing Page Katalog Produk

Landing page katalog produk dengan panel admin. Tanpa framework dan tanpa build.

- Halaman toko: https://tokokita-a0v.pages.dev/
- Panel admin: https://tokokita-a0v.pages.dev/admin

## Isi
- `index.html`: halaman toko. Ada katalog, filter, pencarian, keranjang, dan pemesanan via WhatsApp.
- `admin.html`: panel admin untuk mengatur produk, foto, harga, stok, link, dan info toko.
- `data/store.json`: data toko dan produk. Ditulis oleh panel admin.
- `img/`: foto produk yang diunggah dari panel admin.

## Cara kerja
Situs di-hosting di Cloudflare Pages. Halaman toko membaca `data/store.json` dan foto langsung dari repo GitHub ini (raw.githubusercontent.com). Jadi perubahan dari panel admin tampil dalam sekitar 5 menit tanpa upload ulang ke Cloudflare.

Perubahan pada `index.html` atau `admin.html` harus di-upload ulang ke Cloudflare:

```
npx wrangler pages deploy <folder-berisi-index.html-admin.html-data> --project-name tokokita --branch main
```

## Memakai panel admin
1. Buka panel admin.
2. Buat token GitHub. Langkahnya ada di panel admin, bagian "Cara membuat token".
3. Tempel token, lalu klik **Hubungkan & muat data**.
4. Ubah data, lalu klik **SIMPAN**.

Token hanya disimpan di browser yang dipakai. Klik **Hapus token dari browser ini** bila memakai komputer bersama.
