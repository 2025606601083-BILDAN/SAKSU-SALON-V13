# SAKSU Salon — Tugas Akhir Desain Web

Repositori ini berisi source code website booking salon **SAKSU** untuk tugas proyek akhir mata kuliah Desain Web (Studi Kasus 6: Platform Booking Barbershop / Salon).

## Anggota Kelompok 1
1. Bildan Ferly Nugraha
2. Muhammad Adnan Rizki Abdillah
3. Silmi Uzma
4. Indah Zahrotul Aini
5. Affan Cahya Sadio

## Desain — reskin v13 mengikuti sistem desain referensi
Web ini mengikuti bahasa desain referensi (varian Next Premium Barbershop yang dipilih karena kelihatan lebih rapi): latar hangat `#FFF9F7`, permukaan `#F5EFED`, teks `#1D1310`, oranye primer `#F73F03` (tombol, harga, tautan aktif), coklat gelap `#271F1F` (latar bagian gelap, judul), coklat pekat `#221212` (hero dan footer). Skala tipografi display Jost, tombol tinggi 56px, kartu layanan berborder dengan hover naik + border oranye, hero foto full-bleed rata kiri, page-header gelap dengan breadcrumb di halaman dalam, footer grid 4 kolom. Sudut tajam (radius 0), tanpa dark mode, tanpa gradien warna, tanpa hiasan tematik. Semua aset lokal: 14 foto di `img/`, Bootstrap + font Jost di-host sendiri — tanpa aset eksternal.

## Teknologi
- HTML5 + **Bootstrap 5.3.3 lokal** (`css/bootstrap.min.css`, `js/bootstrap.bundle.min.js`) untuk grid, tabel, dan komponen form.
- CSS custom di `css/style.css` — warna sesuai palet di atas; radius sudut dimatikan di semua komponen Bootstrap lewat variabel `--bs-border-radius`.
- Font Jost (judul dan isi) dari file woff2 lokal di `fonts/`, mengikuti situs referensi.
- JavaScript + `localStorage` untuk data dummy dan riwayat booking.

## Isi Halaman
- `index.html` : Beranda — headline, foto salon, papan "Jadwal hari ini" (slot kosong + tombol Ambil), 4 kartu layanan berfoto, cerita singkat, statistik, dan tombol booking.
- `layanan.html` : Daftar harga lengkap per 5 kelompok kategori (bernilai 01–05) dan kartu hairstylist berfoto (nama, peran, spesialisasi, rating).
- `booking.html` : Booking 3 langkah (pilih layanan, pilih hairstylist dan jam, lalu isi data diri) dengan ringkasan di samping.
- `konfirmasi.html` : Bukti reservasi (kode booking, detail, cetak/simpan PDF, pembatalan) dan riwayat booking dari localStorage.
- `tentang.html` : Cerita salon, sekilas angka, tabel jam buka dan kontak, dan form kirim pesan.

## Cara Menjalankan
Buka file `index.html` langsung di browser (Chrome, Edge, atau Firefox), atau jalankan lewat ekstensi Live Server di VS Code. Semua data disimpan sementara di browser menggunakan `localStorage`.
