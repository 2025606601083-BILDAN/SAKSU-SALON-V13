# Changelog — SAKSU

Semua perubahan penting di repo ini dicatat di sini.

## [13.2.0] — 9 Desember 2026

- Minimalis Layanan & Booking atas permintaan user (beranda v13.1 sudah oke).
- Layanan: jumlah "N layanan" di kanan judul kelompok dihapus (nomor 01–05 tetap); deskripsi tiap layanan dipersingkat jadi satu baris pendek (maks. 57 karakter) di js/data.js; intro page-header jadi satu baris; intro bagian hairstylist jadi satu baris; badge "Hemat 25rb" dipertahankan sebagai teks kecil polos (sudah tanpa latar/border); baris harga dirapikan (padding lebih kecil, garis pemisah lebih tipis dan halus); baris hairstylist dirapikan jaraknya.
- Booking: stepper jadi angka kecil sebaris dengan label langkah (tetap 3 langkah); banner promo jadi satu baris teks polos + tombol kecil, tanpa latar/border tebal (tombol tetap memilih Paket Komplit); kartu pilihan layanan dan hairstylist dibuat lebih flat — padding lebih kecil, tanpa shadow, gambar lebih kecil; panel ringkasan gelap dan kotak chat WA dipertahankan, padding dirapikan.
- Tombol oranye "Booking" di kanan header dihapus di Layanan dan Booking saja (tautan "Booking" sudah ada di navigasi); header halaman lain tidak disentuh.
- Harga, durasi, nama, data, foto, warna, font, dan semua logika booking tidak berubah; js/main.js dan js/booking.js tidak diubah.

## [13.1.0] — 9 Desember 2026

- Penyederhanaan v13 ("Sederhana") atas permintaan user: beranda jadi lebih lega — statistik, CTA band gelap, dan label oranye kecil di atas section-header dihapus (statistik dan testimoni tetap ada di halaman Tentang saja; beranda memang tidak pernah punya testimoni). Label kategori yang mengulang judul di 4 kartu layanan beranda juga dihapus.
- Kartu hairstylist di Layanan dikembalikan jadi baris sederhana seperti v12 (foto kecil, nama, peran, spesialis, rating, tombol booking), bukan kartu besar berfoto.
- Hover kartu layanan disederhanakan: tanpa zoom foto dan tanpa naik, hanya border oranye. Hal yang sama untuk kartu lokasi di Tentang.
- CSS dibersihkan dari aturan yang sudah tidak terpakai (`.service-card`, `.service-grid`, `.cta-banner`, `.ajakan`, `.btn-gelap`, `.btn-hero`, `.judul-hero`, `.isi-hero`, `.remah`, `.bagian`, `.statistik`, `.foto-biasa`, `.tautan`, `.copyright`, dan lain-lain); kini satu gaya kartu dan satu gaya tombol saja.
- Isi, data, dan fitur tidak berubah: brand SAKSU, 9 layanan, 4 Kak, jam buka, alamat, cerita garasi 2021, hero, papan "Jadwal hari ini", booking 3 langkah, riwayat + tiket konfirmasi, kotak chat WA, band slogan, footer. js/data.js, js/main.js, js/booking.js tidak diubah.

## [13.0.0] — 9 Desember 2026

- Reskin total mengikuti sistem desain referensi (varian Next Salon yang dipilih user karena kelihatan lebih rapi dari v12): skala tipografi display Jost (display-xl/lg/md), tombol tinggi 56px, kartu layanan berborder dengan hover naik + border oranye dan zoom foto, section-header berlabel oranye kecil, hero full-bleed rata kiri (label, judul besar, 2 tombol), page-header gelap dengan breadcrumb di semua halaman dalam, footer grid 4 kolom, form dengan input 14px 16px + ring fokus oranye, testimoni kartu berborder dengan avatar inisial, statistik angka oranye rata tengah, CTA gelap rata tengah. Header kini fixed dan berubah gelap saat di-scroll (tanpa mengubah js/main.js — toggle lewat script inline kecil di tiap halaman).
- Konten dan logika SAKSU tidak berubah: brand SAKSU, 9 layanan + harga + durasi, 4 hairstylist Kak Reza/Dava/Sari/Nadia, jam buka, alamat Jl. Veteran No. 60, cerita garasi 2021, statistik, dan semua teks tetap dari v12. Tetap 5 halaman (tidak ada halaman detail/kontak baru). Semua hook JS dipertahankan (js/data.js, js/main.js, js/booking.js tidak diubah); papan "Jadwal hari ini", baris harga hover oranye, kartu tiket gelap, footer "Booking dulu, datang tinggal potong.", kotak chat WA, dan band slogan dipertahankan. Sapaan tetap "kamu" di semua teks.
- Yang sengaja tidak diambil dari referensi tersebut: toggle dark mode (tanpa tombol ganti tema), brand referensi, nama layanan Inggris, data contoh (harga contoh, kapster Rizky/Dimas, alamat Jl. Sultan Agung/Teuku Umar/Jl. Jawa), foto dari luar, dan font/Bootstrap dari luar — semua aset tetap lokal (14 foto di img/, Bootstrap + Jost woff2 lokal). Baris hairstylist di Layanan diubah dari baris sederhana jadi kartu berfoto ala referensi; strip barber pole di banner promo dan kartu lokasi dihapus demi tampilan yang lebih bersih (strip di papan jadwal dipertahankan).

## [12.0.0] — 9 Desember 2026

- Samakan halaman dalam dengan beranda (pola editorial v11): semua halaman dalam kini pakai header 2 kolom (judul kiri, intro kanan, garis bawah) — Layanan, Booking, Tentang. Layanan: tiap kelompok harga diberi nomor (01–05) + jumlah layanan, baris hairstylist dapat garis oranye saat di-hover. Booking: stepper jadi angka besar di atas label langkah, banner promo diberi strip barber pole, panel ringkasan jadi gelap seperti papan jadwal & kartu konfirmasi. Konfirmasi: riwayat diberi nomor (01, 02...) dan hover jadi blok oranye seperti baris harga. Tentang: testimoni diberi tanda kutip oranye besar + nama oranye, kartu lokasi diberi strip barber pole, band statistik diberi garis oranye di atas, semua judul bagian bergaris bawah. JS/data/tarif/jam/foto tidak berubah; semua hook dipertahankan.

## [11.0.0] — 9 Desember 2026

- Gabungan v10 + versi Claude (saksu.zip, satu halaman): Bootstrap 5.3.3 dan font Jost kini di-host lokal (css/bootstrap.min.css, js/bootstrap.bundle.min.js, fonts/*.woff2) — tidak ada lagi aset eksternal. Papan "Jadwal hari ini" di beranda (strip barber pole, tanggal, 5 slot berikutnya + tombol "Ambil" yang mengisi tanggal & jam di form booking lewat ?tanggal=&?jam=; booking.js dipertahankan jamnya kalau masih kosong buat hairstylist yang dipilih). Baris harga di-hover jadi blok oranye penuh. Radius 0 di semua elemen (form, slot, variabel Bootstrap). Kartu konfirmasi jadi gelap dengan kode oranye. Footer ditambah baris besar "Booking dulu, datang tinggal potong." Header section Layanan jadi pola 2 kolom (judul kiri, intro kanan, garis bawah). Yang sengaja tidak diambil: struktur satu halaman (tugas butuh 4–5 halaman) dan opsi kapster "Siapa saja" (butuh ubah logika slot per hairstylist). JS/data/tarif/jam tidak berubah.

## [10.0.0] — 9 Desember 2026

- Buat ulang total mengikuti pola semua halaman nextsalon.co.id (10 halaman dipelajari): header transparan di atas hero beranda; breadcrumb "Beranda • Halaman" di halaman dalam; band slogan sebelum footer ("Kami percaya, harga yang lebih mahal tidak selalu berarti kamu lebih puas."); footer gelap dengan nomor WhatsApp besar. Beranda: daftar harga diganti 4 kartu layanan berfoto (Potong Rambut, Cukur & Jenggot, Perawatan, Paket Hemat) + tanda tangan tim. Layanan: filter/pencarian dihapus, diganti 5 kelompok kategori (Paket Hemat, Potong Rambut, Coloring & Smoothing, Cukur & Jenggot, Perawatan) + hairstylist tetap. Booking: form 3 langkah dipertahankan, ditambah kotak chat WhatsApp sebagai alternatif. Tentang: cerita → band statistik (5 Tahun, 12.000+, 4 Hairstylist, 4.8/5) → testimoni "Apa kata mereka?" → kartu lokasi berfoto. Halaman Franchise, Career, Academy, dan Milestone referensi tidak ditiru (tidak relevan untuk salon kecil/tugas). JS dan data tidak berubah.

## [9.2.0] — 9 Desember 2026

- Penyesuaian presisi mengikuti dokumen design system referensi (nextsalon.co.id-DESIGN.md): judul hero 45px di HP → 80px di desktop (sebelumnya maks. 67px); judul halaman 48.83px; tinggi bar navigasi 80px; tombol utama padding 20px 40px dan radius 0 di semua tombol (sebelumnya 4px); jarak antar bagian 72px di HP → 160px di desktop (token section referensi); line-height isi 1.8; teks tombol capitalize. Palet dan font tidak berubah (sudah sama dengan referensi). Hanya css/style.css yang berubah.

## [9.1.0] — 9 Desember 2026

- Hero beranda diubah mengikuti komposisi referensi Next Salon: foto jadi latar full-bleed dengan overlay gelap, teks di tengah (judul, subjudul, tombol oranye). Sebelumnya hero berupa blok gelap polos dengan teks rata kiri dan foto terpisah di samping/bawah — komposisinya masih terasa seperti template AI. Baris jam buka hari ini dipindah ke bawah hero sebagai satu baris teks di tengah. Hook #papanTanggal, #chipJamHariIni, dan #populerList tetap.

## [9.0.0] — 9 Desember 2026

- Desain ulang mengikuti referensi https://nextsalon.co.id/ (Next Premium Barbershop), dibuat di Claude dari design.md: palet oranye primer `#F73F03` + coklat gelap `#271F1F`/`#221212` + krem hangat `#F7F4F0` + putih + abu `#A1A1A1`; font Jost (menggantikan Sora + Inter); header/hero/footer latar gelap, bagian statistik angka besar, CTA oranye. Dibanding v8, judul lebih kecil, jarak antar bagian lebih rapat, filter tidak lagi berbentuk pil, ajakan booking rata kiri.
- Perbaikan teks (konsistensi sapaan): dua judul yang memakai sapaan formal diubah ke gaya "kamu" — "Dengan pengalaman dan harga yang jelas, kamu berada di tangan yang tepat" dan "Dapatkan Potongan Rambut Premiummu". Penomoran subjudul booking dirapikan: 3 langkah, subjudul bernomor 1–3 (bagian "Pilih Tanggal & Jam" tidak bernomor karena masih bagian dari langkah 2).
- HTML dan JS tidak berubah (`js/data.js`, `js/main.js`, `js/booking.js` sama dengan v7). Semua hook JS tetap; komentar dan `aria-label` Adnan (layanan.html) dan Affan (konfirmasi.html) dipertahankan.

## [7.0.0] — 9 Desember 2026

- Ganti konsep total: web salon biasa, hapus konsep Koran. Alasan: konsep Koran sudah direvisi 6 kali dan tetap terbaca seperti buatan AI; user minta dibuat ulang total menjadi web sederhana seperti buatan developer manusia biasa.
- Dihapus: masthead + garis tanggal/edisi, daftar isi koran, byline kolumnis, iklan baris, kupon, "GUNTING DI SINI", cap/stempel, struk, kliping, drop cap, garis titik-titik pada daftar harga, foto miring, ticker, strip, pull-quote, dan semua aturan CSS terkait. Hook #tanggalKoran ikut dihapus (garis tanggal tidak ada lagi).
- Yang baru: latar putih `#ffffff`, teks `#1a1a1a`, abu `#6b6b6b`, merah `#b3392e` hanya untuk harga dan tautan aktif; header polos (logo teks SAKSU + nav + tombol Booking hitam); semua halaman satu kolom di HP dengan baris-baris sederhana dipisah garis bawah tipis; tombol utama hitam solid; radius 0 tetap; Bootstrap 5.3.3 tetap dipakai (grid, tabel, form); font Sora + Inter tetap; tanpa dark mode.
- Konten dan logika JS tidak berubah (9 layanan, 4 hairstylist, harga, jam, alamat, semua teks; `js/data.js`, `js/main.js`, `js/booking.js` tetap sama). Semua hook JS tetap kecuali #tanggalKoran; komentar dan `aria-label` Adnan (layanan.html) dan Affan (konfirmasi.html) dipertahankan.

## [6.4.0] — 8 Desember 2026

- Penyederhanaan (masalah: user mengirim screenshot halaman booking dan bilang hiasan tematik itu tidak berguna — developer manusia asli tidak akan membuat tampilan seperti itu). Dihapus: kotak form kupon bergaris putus-putus di booking (`.kupon`) beserta tulisan "✂ — GUNTING DI SINI — ✂" (`.gunting`); form kini polos di atas latar kertas. Kicker "Kupon Booking" jadi "Reservasi".
- Audit halaman lain, hiasan sejenis ikut dihapus: cap/stempel bundar merah (`.ceklis`) di modal sukses booking dan di halaman konfirmasi — kode booking tetap tampil besar polos; footer struk "- - - SAKSU SALON - - -" dan "- - - TERIMA KASIH - - -" (`.struk-kaki`) dihapus; huruf awal merah raksasa (drop cap `.tajuk-pertama::first-letter`) di tentang dihapus — paragraf pertama jadi paragraf biasa; semua border `dashed` di CSS diganti `solid` (ringkasan, detail konfirmasi, tabel jam, kotak empty-state, kode booking modal); aturan `.struk` dihapus. Kicker konfirmasi "Kliping Koran" jadi "Bukti Reservasi".
- Tetap dipertahankan (bukan hiasan, tapi fungsi/tipografi): masthead + garis tanggal/edisi, byline kolumnis, daftar harga garis titik-titik, stepper booking, panel ringkasan (kini border solid biasa). Konten dan logika JS tidak berubah; semua hook tetap.
- Perbaikan overflow (temuan saat verifikasi, sudah ada sejak v6.3): dua baris `.row g-5` di tentang memakai gutter 48px sementara padding container cuma 12px, sehingga halaman meluber 12px ke kanan di HP — diganti `g-4`.

## [6.3.0] — 8 Desember 2026

- Perombakan beranda lagi (masalah: v6.2 masih menumpuk blok — ticker, strip hitam, pull-quote, strip geser, sticky bar; selang-seling penempatan itu sendiri juga pola AI). Konsep blok/section dihapus total dari beranda: halaman kini SATU komposisi mengalir, bukan tumpukan blok — variasi datang dari jenis konten dan kontras kepadatan, bukan dari variasi penempatan.
- Beranda kini hanya: headline besar saja (tanpa kicker/lead/tombol), foto full-bleed + satu baris caption, jadwal sebagai satu kalimat mengalir (tanggal + chip jam inline), layanan populer sebagai daftar harga ringkas (garis titik-titik, harga merah), tiga alasan sebagai satu paragraf prosa, dan satu tombol hitam besar full-width "Booking Sekarang". Cara booking 3 langkah dihapus dari beranda (sudah ada di halaman booking).
- Dihapus: ticker/marquee, sticky bottom bar, strip jadwal hitam, pull-quote, strip geser horizontal, hero asimetris, dan semua aturan CSS v6.2 terkait. Logika JS tidak disentuh; hook #tanggalKoran, #papanTanggal, #chipJamHariIni, #populerList tetap.

## [6.2.0] — 8 Desember 2026

- Perombakan tumpukan beranda (masalah: deretan section `kicker + h2 + paragraf` dengan latar `.section-alt` bergantian masih terbaca seperti template AI). Beranda tidak lagi berupa deretan section yang sama: pola `section-head` dan latar `.section-alt` dihapus dari beranda.
- Berita utama dibuat asimetris: foto miring/offset di kanan, blok teks menimpa foto dengan latar kertas (bukan lagi teks-kiri foto-kanan yang simetris).
- Layanan populer bukan lagi daftar vertikal, melainkan strip geser horizontal (scroll-snap, kartu mengintip dari tepi layar, khas aplikasi HP).
- Jadwal hari ini bukan lagi "section": jadi strip hitam full-bleed (pengumuman) dengan teks kertas dan chip jam terang.
- Alasan 01–03 bukan lagi daftar bernomor vertikal: jadi satu kutipan besar (pull-quote) + tiga catatan pinggir yang menjorok beda-beda.
- Cara booking 3 langkah bukan lagi section: diganti ticker berjalan "Pilih · Atur · Datang" (animasi CSS) + sticky bottom bar "Booking Sekarang" di HP.
- Lebar tidak seragam: ada bagian full-bleed, ada yang menjorok, ada yang offset — tidak semua dibungkus `.container` yang sama.
- Isi/konten tidak berubah; semua hook JS beranda (`#tanggalKoran`, `#papanTanggal`, `#chipJamHariIni`, `#populerList`) tetap. Palet koran, sudut tajam, tanpa dark mode tetap dipertahankan.

## [6.1.0] — 8 Desember 2026

- Dark mode dihapus total atas permintaan user: tombol mode gelap dihapus dari semua halaman, kode dark mode di `js/main.js` dihapus, dan seluruh aturan `body.dark` di CSS dihapus. Web kini hanya punya satu tampilan (koran siang).

## [6.0.0] — 8 Desember 2026

- Konsep baru **"Koran Salon"**: web didesain seperti koran/majalah salon — masthead besar ala nameplate koran (nama SAKSU + garis tanggal/edisi), layanan sebagai iklan baris, hairstylist sebagai kolumnis dengan byline, booking sebagai kupon yang digunting dari koran (border putus-putus), dan konfirmasi sebagai kliping koran. Struktur pola v5 (papan & struk, pita jalan, tiang barber, polaroid) dihapus seluruhnya.
- Palet baru: kertas `#f4f1ea`, tinta `#1a1a1a`, merah barber `#b3392e` sebagai satu-satunya aksen (menggantikan hijau tua/krem/emas v5). Maksimal 3 warna + netral; tanpa gradien ungu/biru, teal, hijau emerald, atau emas.
- Border-radius: koran itu sudutnya tajam — hampir semua elemen radius 0, termasuk semua komponen Bootstrap (dimatikan lewat variabel `--bs-border-radius`). Variabel `--radius` dihapus. Yang boleh bulat hanya cap/stempel bundar (`.ceklis`). Tidak ada lagi `999px` di CSS.
- Navigasi bukan navbar standar: "daftar isi koran" berupa bar indeks tipis di bawah masthead; di HP jadi drawer samping "DAFTAR ISI".
- Beranda: berita utama + foto berita, kotak jadwal hari ini, catatan redaksi bernomor, iklan baris populer, petunjuk cara booking (bukan kartu langkah).
- Layanan: iklan baris dengan filter dan pencarian, kolumnis tampil sebagai artikel byline dua kolom (bukan grid kartu).
- Booking: strip langkah bernomor di atas, formulir jadi kupon, ringkasan tetap struk di kanan.
- Konfirmasi: bukti booking jadi kliping koran, riwayat jadi arsip (baris dengan garis pemisah).
- Tentang: cerita jadi tajuk rencana dengan huruf awal besar dan kolom koran, statistik jadi kotak fakta, jam buka dan kontak jadi tabel koran, form pesan jadi "surat pembaca".
- Logika booking tidak berubah (`js/data.js`, `js/main.js`, `js/booking.js` tetap sama). Komentar penjelas dan `aria-label` Adnan (`layanan.html`) dan Affan (`konfirmasi.html`) dipertahankan.

## [5.0.0] — 8 Desember 2026

- Konsep baru **"Papan & Struk"**: web didesain seperti interior salon sungguhan — papan harga di dinding, papan jadwal hari ini, foto polaroid, linimasa, dan struk kasir. Struktur pola template AI (hero + 3 kartu fitur + grid 3 kartu + 3 langkah + footer 3 kolom) dihapus seluruhnya.
- Beranda: pita teks berjalan, papan nama toko (tanpa hero foto), papan jadwal hari ini yang dihitung dari `js/data.js`, daftar harga populer, linimasa alur booking, footer berbentuk struk.
- Layanan: kartu diganti daftar harga (nama … harga, garis titik-titik), hairstylist jadi foto polaroid miring.
- Booking: langkah jadi kolom vertikal di kiri, ringkasan jadi struk di kanan.
- Konfirmasi: bukti booking berbentuk struk dengan kode monospace.
- Tentang: cerita jadi linimasa 2021–sekarang, statistik jadi strip tanpa kartu.
- Logika booking tidak berubah (`js/data.js`, `js/main.js`, `js/booking.js` tetap sama).

## [4.0.0] — 8 Desember 2026

- Redesain UI penuh dengan **Bootstrap 5.3** — grid, layout, dan komponen.
- Palet baru: hijau tua `#1e3d2b`, krem `#f7f2e7`, emas `#c9a227` (menggantikan kuning `#f5b942`).
- Struktur halaman dirombak: hero hijau gelap dengan bingkai emas, fitur jadi baris horizontal, booking jadi 2 kolom dengan ringkasan menempel.
- Logika booking tidak berubah (`js/data.js`, `js/main.js`, `js/booking.js` tetap sama).

## [3.2.0] — 7 Desember 2026

- `layanan.html` diperbarui oleh Adnan (komentar penjelas dan `aria-label` di kolom pencarian).
- `konfirmasi.html` diperbarui oleh Affan (komentar penjelas dan `aria-label` di tombol aksi).

## [3.1.0] — 6 Desember 2026

- Empat foto hairstylist diganti nama menjadi `kang-cukur-reza.jpg`, `kang-cukur-dava.jpg`, `kang-cukur-sari.jpg`, dan `kang-cukur-nadia.jpg`.
- `js/data.js` diperbarui mengikuti nama foto yang baru.

## [3.0.0] — 6 Desember 2026

- Rebrand menjadi **SAKSU (Salon Kelompok Satu)**.
- Semua penyebutan "Barber" diganti menjadi "Hairstylist".
- 14 foto diunggah ke folder `img/` (foto lokal, bukan dari internet).
- Perbaikan alur booking.

## [2.0.0] — 25–26 November 2026

- Halaman layanan diperbarui oleh Silmi.
- Halaman booking diperbarui oleh Indah.

## [1.0.0] — 24 November 2026

- Versi awal: 5 halaman (beranda, layanan, booking, konfirmasi, tentang).
- Data dummy layanan, hairstylist, dan jadwal tersimpan di `localStorage`.
