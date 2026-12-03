# Fenxdz Store

Website toko digital sederhana dengan tampilan **Liquid Glass**. Proyek ini menggunakan HTML, CSS, dan JavaScript dalam satu file agar mudah dibuka dan diedit melalui SPCK Editor.

## Isi folder

```text
Fenxdz-Store-LiquidGlass-FIXED/
├── index.html          # Halaman toko, gaya, konfigurasi, dan logika aplikasi
├── README.md           # Panduan penggunaan dan pengeditan
└── assets/
    └── favicon.png     # Ikon website
```

## Menjalankan di SPCK Editor

1. Ekstrak ZIP ke folder proyek.
2. Buka folder proyek tersebut di SPCK Editor.
3. Pastikan `index.html` dan folder `assets` tetap berada pada susunan yang sama.
4. Jalankan `index.html` melalui fitur Preview SPCK atau unggah seluruh isi folder ke hosting statis.

Jangan memindahkan `favicon.png` keluar dari folder `assets`, karena `index.html` memanggilnya melalui `assets/favicon.png`.

## Pengaturan toko

Pengaturan utama berada di bagian awal JavaScript dalam `index.html`, pada objek `window.STORE`. Di sana kamu dapat mengubah:

- `name`: nama toko.
- `owner`: nama pemilik yang ditampilkan.
- `tagline`: deskripsi singkat toko.
- `wa`: nomor WhatsApp admin dengan format internasional, misalnya `62xxxxxxxxxxx` tanpa tanda `+`.
- `logo`: URL atau path gambar logo toko.
- `qris`: gambar/data QRIS pembayaran. Ganti contoh bawaan dengan QRIS milik toko sebelum menerima pembayaran.
- `products`: daftar produk dan paket yang dijual.
- `links`: kartu tautan yang ditampilkan di halaman toko.
- `footerNote`: teks informasi di bagian bawah.

Simpan perubahan `index.html` setelah selesai mengedit.

## Panel admin

Panel admin dibuka dengan menambahkan `#/admin` pada alamat website. Contoh:

```text
https://domain-kamu.com/#/admin
```

PIN panel admin dikonfigurasi pada properti `adminPin` di objek `window.STORE`. **Ganti PIN bawaan sebelum website dipublikasikan.**

Panel admin dapat digunakan untuk mengubah konfigurasi toko dan produk. Perubahan yang disimpan melalui panel disimpan di penyimpanan browser perangkat tersebut.

## Navigasi

Navigasi bawah memiliki tiga tautan utama:

- `#/` — Toko
- `#/pesanan` — Pesanan
- `#/cara-order` — Cara order

Halaman lain yang tersedia melalui hash route antara lain `#/ulasan`, `#/ketentuan`, dan `#/admin`.

## Liquid Glass

Efek Liquid Glass tetap diaktifkan pada konfigurasi `window.STORE.lens`. Efek WebGL dimuat dari CDN jsDelivr. Jika pustaka tidak dapat dimuat atau browser tidak mendukungnya, website menyediakan tampilan glass CSS sebagai fallback.

Untuk menonaktifkan atau mengubah efek, sesuaikan konfigurasi `lens` pada `window.STORE`. Jangan mengubah lapisan navigasi sembarangan karena dapat mengganggu area sentuh tombol.

## Penyimpanan data dan publikasi

Website ini bersifat statis dan menggunakan `localStorage` browser untuk menyimpan konfigurasi lokal serta data pesanan. Artinya:

- Data pesanan pada satu perangkat/browser tidak otomatis muncul di perangkat admin lain.
- Perubahan dari panel admin tidak otomatis tersinkron ke semua pengunjung.
- Menghapus data situs/browser dapat menghapus data lokal tersebut.

Di panel admin tersedia fitur **Buat kode / Salin / Impor** untuk mengekspor konfigurasi. Agar perubahan konfigurasi menjadi versi publik, ikuti petunjuk yang ditampilkan pada panel admin: masukkan hasil ekspor ke variabel `window.STORE_SAVED` di `index.html`, lalu unggah ulang file website.

Untuk sistem pesanan bersama lintas perangkat, konfirmasi pembayaran otomatis, atau ulasan yang tersinkron secara online, proyek ini memerlukan backend/database tambahan. Fitur tersebut tidak disediakan oleh penyimpanan lokal saja.

## Catatan sebelum dipublikasikan

- Ganti PIN admin bawaan.
- Periksa nomor WhatsApp admin dan tautan WhatsApp pada bagian `links`.
- Ganti gambar QRIS contoh dengan QRIS yang benar dan uji alur pembayaran.
- Periksa kembali nama, logo, produk, harga, dan tautan.
- Unggah seluruh folder proyek, bukan hanya `index.html`, agar favicon tetap tersedia.
- Uji navigasi Toko, Pesanan, dan Cara order pada browser HP setelah hosting.

## Teknologi

- HTML
- CSS
- JavaScript
- Google Fonts (Sora)
- liquidGL melalui CDN jsDelivr, dengan fallback CSS
- 
