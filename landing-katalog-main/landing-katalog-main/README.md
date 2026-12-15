# TokoKita — Landing Page Katalog Produk

Landing page katalog produk dengan panel admin. Tanpa framework, tanpa build, dan bisa di-hosting gratis di GitHub Pages.

## Isi
- `index.html`: halaman toko. Ada katalog, filter, pencarian, keranjang, dan pemesanan via WhatsApp.
- `admin.html`: panel admin untuk mengatur produk, foto, harga, stok, dan info toko.
- `data/store.json`: data toko dan produk. Ditulis oleh panel admin.
- `img/`: foto produk yang diunggah dari panel admin.

## Memakai panel admin
1. Buka `https://<username>.github.io/<repo>/admin.html`.
2. Buat token GitHub (langkahnya ada di panel admin, bagian "Cara membuat token"). Token hanya perlu izin **Contents: Read and write** untuk repo ini.
3. Isi username, nama repo, dan token, lalu klik **Hubungkan & muat data**.
4. Ubah data, lalu klik **Simpan & terbitkan**. Halaman toko ter-update dalam 1–2 menit.

Token disimpan di browser yang dipakai saja. Klik **Hapus token dari browser ini** bila memakai komputer bersama.
