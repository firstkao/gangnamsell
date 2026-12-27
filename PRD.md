# PRD: GangnamSell - E-commerce Cross-border Trading Platform

## 1. Vision & Scope
Platform e-commerce cross-border yang memungkinkan pengguna memilih produk dari China/Japan/Korea dengan sistem transaksi jastip hingga lunas, termasuk pembayaran invois, verifikasi, pengiriman, dan pembayaran pajak.

## 2. Target Users
- **Super Admin**: Pengelola sistem utama, manajemen user & modul
- **Lead Admin**: Koordinator, bisa membuat buyer, approval pengguna
- **Admin WH (Warehouse)**: Operator gudang, input harga/resi, laporan
- **Buyer**: Purchaser aktif, melakukan transaksi dan pembayaran
- **Umum**: Pengunjung publik (bisa melihat katalog namun tidak transaksi)

## 3. Core Features & Requirements

### 3.1 Auth & Role Management
- Multi-role system: Super Admin > Lead Admin > Admin WH > Buyer > Umum
- Authentication: Register, Login, Reset Password
- Authorization per role (spatie/laravel-permission)
- Email verification untuk pendaftaran

### 3.2 Alur Utama (18 Langkah dari HTML)
#### Setup & Role Creation (Hulu)
1. **Create Lead Admin & Admin + assign modul** - Super Admin membuat akun Lead Admin dan Admin, serta assigning modul akses
2. **Set kalkulator: negara CN/JP/KR, kategori, rate — terkunci** - Setup parameter kalkulasi yang tidak bisa diubah oleh user biasa

#### Buyer Management
3. **Create katalog di modulnya &rarr; jadi pemilik** - Admin membuat katalog produk di modul tertentu, user menjadi pemilik
4. **Create / approval buyer (minimal Lead Admin)** - Permintaan akun buyer harus diapproval Lead Admin
5. **Buyer aktif — display name: kode unik 4 digit** - Setelah approved, buyer mendapat nama unik 4 digit

#### Login & Access
6. **Login — lama: reset password; baru: register + approval Lead Admin** - Flow login dengan dua jalan tergantung status akun

#### Transaction Flow (Hilir)
7. **Pilih WH negara (CN/JP/KR) & kategori &rarr; hitung (terkunci)** - Buyer memilih negara tujuan dan kategori, kalkulasi otomatis
8. **Chat umum & chat admin** - Fitur komunikasi dalam platform
9. **Pilih kategori &rarr; input link produk** - Masukkan link produk yang akan dibeli

#### Transaksi & Pembayaran
10. **Input link produk** - Validasi dan simpan link produk
11. **(Admin WH) Laporan: input harga (+ resi)** - Admin gudang memasukkan harga dan nomor resi
12. **Invoice — bayar maks 24 jam ⏰ telat = denda** - Pembuatan invoice dengan batas waktu 24 jam, terlambat dikenakan denda
13. **Verifikasi pembayaran ✓** - Konfirmasi pembayaran sukses
14. **(Admin WH) Input resi &rarr; waiting/packing &rarr; kirim ke Indo** - Input resi pengiriman, status waiting, packing, dikirim ke Indonesia
15. **(Admin INA) Input tax &rarr; tagihan maks 3 hari (denda 2rb/hari, semua jenis)** - Input pajak, tagihan maks 3 hari, denda Rp2.000 per hari
16. **Pilih: langsung CO (checkout) / nimbun — boleh gabung WH lain** - Pilihan pembayaran CO atau collects, bisa menggabungkan dengan WH lain
17. **(Admin INA) Fee packing + kurir / penyesuaian CO Shopee &rarr; resi lokal** - Hitung fee packing, biaya kurir, penyesuaian jika CO Shopee
18. **Bayar tagihan &rarr; barang dikirim &amp; sampai 📦** - Pembayaran tagihan akhir, barang dikirim dan sampai tujuan

### 3.3 Technical Requirements
- Framework: Laravel 10.x (LTS)
- Database: MySQL 8.x
- PHP: 8.1+
- Frontend: Blade templates dengan Tailwind CSS (atau Livewire)
- Authentication: Laravel Sanctum atau Laravel Breeze
- Authorization: Spatie Laravel Permission
- Responsive: Mobile-first design
- Export/Report: PDF laporan transaksi, tagihan, pajak

### 3.4 Non-Functional Requirements
- Performance: Halaman load < 2 detik
- Security: Input validation, CSRF protection, SQL injection prevention
- Scalability: Siap untuk menambah negara/kategori baru tanpa code major
- Backup: Otomatis database daily
- Error Handling: Custom error pages, logging

### 3.5 API Endpoints (Spesifik)
- `POST /auth/register` - Register pengguna baru
- `POST /auth/login` - Login
- `GET /kalkulator` - Hitung harga berdasarkan negara/kategori
- `POST /transaksi/mulai` - Mulai transaksi baru
- `POST /transaksi/invoice` - Generate invoice
- `POST /transaksi/pembayaran` - Proses pembayaran
- `GET /transaksi/{id}` - Detail transaksi
- `POST /verifikasi/pembayaran` - Verifikasi pembayaran
- `POST /pajak/input` - Input tagihan pajak

### 3.6 Data Schema Highlights
- **users**: role_id, display_name, kode_unik_4digit, status (active/pending/suspended)
- **transactions**: user_id, admin_wh_id, admin_ina_id, negara, kategori, harga, resi, status, tanggal_buat, masa_bayar (24jam), denda
- **products**: user_id, link_produk, kategori, negara_asal
- **taxes**: admin_id, nominal, masa_berlaku, status_bayar
- **settings**: kalkulator_negara, kalkulator_kategori, rate_per_kategori

### 3.7 Acceptance Criteria
1. Seluruh 18 langkah alur tercover dari mulai hingga selesai
2. Role-based access control bekerja dengan benar (Setiap role hanya bisa melakukan aksi sesuai wewenang)
3. Kalkulasi harga terkunci berdasarkan negara/kategori yang sudah diset Super Admin
4. Invoice memiliki batas waktu 24 jam dengan sistem denda otomatis
5. Tagihan pajak memiliki batas 3 hari dengan denda Rp2.000/hari
6. Sistem chatting tersedia untuk semua role
7. Export laporan transaksi dalam format PDF/Excel

### 3.8 Out of Scope (Phase 1)
- Integrasi dengan marketplace eksternal (Shopee, Tokopedia) - bisa dikembangkan di fase selanjutnya
- Aplikasi mobile native - responsive web saja
- Multi-bahasa (sekarang hanya Indonesia)
- Wallet/payment internal - gunakan payment gateway eksternal (Midtrans, Dana)

### 3.9 Priority Matrix
- **P0 (Wajib)**: Alur transaksi 1-8, Auth & Role, Kalkulasi harga, Invoice 24jam
- **P1 (Penting)**: Verifikasi pembayaran, Input resi/tax, Chat fitting, Export laporan
- **P2 (Nice to have)**: Integrasi shipping otomatis, Auto-notifikasi, Analytics dashboard

---
*Document ini dibuat berdasarkan PRD awal dan swimlane HTML yang sudah ada. Setiap fitur bisa di-iteration berdasarkan feedback stakeholder.*