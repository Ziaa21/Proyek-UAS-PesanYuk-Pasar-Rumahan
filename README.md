# Sistem Pemesanan Online untuk UMKM ("Pasar Rumahan")

Aplikasi web katalog dan pemesanan produk UMKM. Pengunjung dapat melihat katalog, mencari produk, memasukkan ke keranjang, lalu memesan setelah login. Admin mengelola kategori, produk (termasuk foto), dan pesanan masuk.

Dibuat untuk tugas mata kuliah **Pemrograman Web Dasar** dengan **HTML5, CSS3 native, PHP native (PDO), dan MySQL**, tanpa framework.

## Fitur

- **Autentikasi**: register, login, logout (`$_SESSION`, `password_hash()` / `password_verify()`), dua peran: `admin` dan `pelanggan`.
- **CRUD lengkap** pada dua tabel berelasi: `kategori` dan `produk` (relasi `produk.id_kategori` ke `kategori.id`).
- **Pesanan**: keranjang (session), checkout dengan transaksi database, stok berkurang otomatis, admin mengubah status (Pending, Diproses, Selesai, Dibatalkan). Pembatalan mengembalikan stok.
- **Pencarian & filter**: `LIKE` pada nama/deskripsi dan filter kategori (katalog publik dan halaman admin), filter status pesanan.
- **Upload gambar**: foto produk dengan validasi ekstensi (jpg/jpeg/png/webp), tipe MIME asli, dan ukuran maksimal 2 MB.
- **Keamanan dasar**: Prepared Statements (PDO), `htmlspecialchars()` lewat helper `e()`, token CSRF pada semua form POST, `session_regenerate_id()` saat login, proteksi halaman berdasarkan session dan peran.
- **UI**: HTML5 semantik, CSS Grid/Flexbox, responsif dengan Media Queries, tanpa Bootstrap/Tailwind.

## Cara instalasi (localhost)

1. Pasang **XAMPP** atau **Laragon** (PHP 7.4+ / 8.x dan MySQL/MariaDB). Pastikan ekstensi `pdo_mysql` dan `fileinfo` aktif (default aktif).
2. Salin folder proyek ini ke `htdocs` (XAMPP) atau `www` (Laragon), misalnya `htdocs/project-web`.
3. Jalankan Apache dan MySQL.
4. Buka **phpMyAdmin** (`http://localhost/phpmyadmin`), pilih tab **Import**, lalu impor file `database.sql`. Database `db_umkm` akan dibuat otomatis beserta data contoh.
5. Jika user/password MySQL Anda bukan `root` dan kosong, ubah di `config/koneksi.php`.
6. Pastikan folder `assets/uploads/` bisa ditulis (di Windows biasanya sudah bisa).
7. Buka `http://localhost/project-web/`.

## Akun demo

| Peran     | Username | Password   |
|-----------|----------|------------|
| Admin     | `admin`  | `admin123` |
| Pelanggan | `budi`   | `user123`  |

Pelanggan baru bisa mendaftar lewat halaman **Daftar**.

## Struktur folder

```
project-web/
├── assets/
│   ├── css/style.css
│   └── uploads/             # foto produk yang diunggah
├── config/
│   ├── koneksi.php          # koneksi PDO + session + BASE_URL
│   └── helper.php           # e(), csrf, upload, keranjang, validasi
├── includes/                # header, footer, form produk (dipakai ulang)
├── auth/                    # login.php, register.php, logout.php
├── pages/                   # area admin
│   ├── dashboard.php
│   ├── produk.php  tambah.php  edit.php  hapus.php
│   ├── kategori.php
│   └── pesanan.php
├── index.php                # katalog publik
├── keranjang.php  checkout.php  pesanan_saya.php
├── database.sql
└── README.md
```

## Skema database

- `users` (id, nama, username, password, role)
- `kategori` (id, nama_kategori, deskripsi)
- `produk` (id, id_kategori FK, nama_produk, deskripsi, harga, stok, gambar, status)
- `pesanan` (id, kode, id_user FK, nama_penerima, no_hp, alamat, catatan, total, status)
- `detail_pesanan` (id, id_pesanan FK, id_produk FK, jumlah, harga)

Harga disimpan ulang di `detail_pesanan` agar riwayat pesanan tidak berubah saat harga produk diubah.
