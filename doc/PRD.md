# PRD: GangnamSell - E-commerce Cross-border Trading Platform

## 1. Vision & Scope
Platform e-commerce cross-border yang memungkinkan pengguna memilih produk dari China/Japan/Korea dengan sistem transaksi jastip hingga lunas, termasuk pembayaran invois, verifikasi, pengiriman, dan pembayaran pajak.

## 2. Target Users
- **Super Admin**: Pengelola sistem utama, manajemen user & modul
- **Lead Admin**: Koordinator, bisa membuat buyer, approval pengguna
- **Admin**: Operator sistem, input harga/resi, laporan (menu/modul bisa di-set per user)
- **Buyer**: Purchaser aktif, melakukan transaksi dan pembayaran
- **Umum**: Pengunjung publik (bisa melihat katalog namun tidak transaksi)

## 3. Core Features & Requirements

### 3.1 Auth & Role Management
- Multi-role system: Super Admin > Lead Admin > Admin > Buyer > Umum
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
11. **(Admin) Laporan: input harga (+ resi)** - Admin memasukkan harga dan nomor resi
12. **Invoice — bayar maks 24 jam ⏰ telat = denda** - Pembuatan invoice dengan batas waktu 24 jam, terlambat dikenakan denda
13. **(Lead Admin) Verifikasi pembayaran manual ✓** - Lead Admin menyetujui pembayaran setelah cek bukti transfer (manual, tidak otomatis)
14. **(Admin) Input resi &rarr; waiting/packing &rarr; kirim ke Indo** - Input resi pengiriman, status waiting, packing, dikirim ke Indonesia
15. **(Admin) Input tax &rarr; tagihan maks 3 hari (denda 2rb/hari, semua jenis)** - Input pajak, tagihan maks 3 hari, denda Rp2.000 per hari
16. **Pilih: langsung CO (checkout) / nimbun — boleh gabung WH lain** - Pilihan pembayaran CO atau collects, bisa menggabungkan dengan WH lain
17. **(Admin) Fee packing + kurir / penyesuaian CO Shopee &rarr; resi lokal** - Hitung fee packing, biaya kurir (bisa via RajaOngkir), penyesuaian jika CO Shopee
18. **Bayar tagihan &rarr; barang dikirim &amp; sampai 📦** - Pembayaran tagihan akhir, barang dikirim dan sampai tujuan

### 3.3 Technical Requirements
- Framework: Laravel 10.x (LTS)
- Database: MySQL 8.x
- PHP: 8.1+
- Frontend: Blade templates dengan Tailwind CSS (atau Livewire)
- Authentication: Laravel Sanctum atau Laravel Breeze
- Authorization: Spatie Laravel Permission
- Shipping: RajaOngkir API untuk kalkulasi ongkir kurir (opsional, bisa diaktifkan di settings)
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

### 3.6 Database Schema (Option 3: Single Role + Permission-Based)

**Desain Database menggunakan Spatie Laravel Permission + Tabel Log Komplit:**

#### 1. Tabel `users`
| Field | Type | Description |
|-------|------|-------------|
| id | unsignedBigInteger | Primary Key |
| name | string (255) | Nama lengkap user |
| email | string (255) | Email (unique) |
| password | string (255) | Hash password |
| role_id | unsignedBigInteger | FK ke roles (default: null untuk guest) |
| display_name | string (255) | Nama tampilan (untuk buyer: kode 4 digit) |
| kode_unik_4digit | string (10) | Unik untuk buyer setelah diapproval |
| status | enum ('active','pending','suspended') | Default: pending |
| email_verified_at | timestamp | Untuk email verification |
| remember_token | string | Untuk remember me |
| created_at | timestamp |
| updated_at | timestamp |

#### 2. Tabel `roles` (Spatie Laravel Permission)
| Field | Type | Description |
|-------|------|-------------|
| id | unsignedBigInteger | Primary Key |
| name | string (255) | Name: 'super_admin', 'lead_admin', 'admin' |
| guard_name | string (255) | Default: 'web' |
| created_at | timestamp |
| updated_at | timestamp |

#### 3. Tabel `permissions` (Spatie Laravel Permission)
| Field | Type | Description |
|-------|------|-------------|
| id | unsignedBigInteger | Primary Key |
| name | string (255) | Contoh: 'input-harga-resi', 'input-tax', 'view-admin-logs' |
| guard_name | string (255) | Default: 'web' |
| group_name | string (optional) | Grup modul: 'transaksi', 'pajak', 'setting' |
| created_at | timestamp |
| updated_at | timestamp |

#### 4. Tabel `admin_logs` (Tracking Semua Aktivitas Admin)
| Field | Type | Description |
|-------|------|-------------|
| id | unsignedBigInteger | Primary Key |
| user_id | unsignedBigInteger | FK ke users (siapa yang melakukan) |
| action | enum ('login','logout','input_harga','verifikasi_pembayaran','input_tax','etc') | Aksi yang dilakukan |
| module | enum ('transaksi','pajak','setting','auth','laporan') | Modul sistem |
| details | text | Keterangan detail (parameter, sebelum Sesudah) |
| ip_address | string (45) | IP address penggunanya |
| user_agent | text | Browser/Device info |
| created_at | timestamp |

#### 5. Tabel `transactions` (Alur 18 Langkah)
| Field | Type | Description |
|-------|------|-------------|
| id | unsignedBigInteger | Primary Key |
| user_id | unsignedBigInteger | FK ke buyer |
| admin_id | unsignedBigInteger | FK ke admin (null jika belum) |
| negara | enum ('CN','JP','KR') | Negara tujuan |
| kategori | enum ('...') | Kategori produk |
| harga | decimal | Harga jual |
| resi | string (100) | Nomor resi pengiriman |
| status | enum ('pending','paid','shipped','completed','cancelled') |
| invoice_time | timestamp | Waktu invoice dibuat |
| masa_bayar_habis | timestamp | Batas 24 jam pembayaran |
| denda_pajak | decimal | Denda tagihan pajak |
| created_at | timestamp |
| updated_at | timestamp |

#### 6. Tabel `settings` (Konfigurasi Sistem)
| Field | Type | Description |
|-------|------|-------------|
| key | string (255) | Nama setting (unique) |
| value | text | Nilai setting |
| deskripsi | text | Keterangan |
| updated_by | unsignedBigInteger | Siapa yang update |
| updated_at | timestamp |

Contoh isi `settings`:
- `kalkulator_negara` → "CN,JP,KR"
- `kalkulator_kategori` → "pakaian,aksesoris,hiburan"
- `rate_cn` → "10000" (rate per kategori)
- `denda_pajak_per_hari` → "2000"
- `masa_bayar_invoice_jam` → "24"
- `rajaongkir_enabled` → "true/false"
- `rajaongkir_api_key` → "<api key>"

#### 7. Tabel `products` (Katalog Produk)
| Field | Type | Description |
|-------|------|-------------|
| id | unsignedBigInteger | Primary Key |
| user_id | unsignedBigInteger | FK ke pemilik (buyer) |
| link_produk | string (255) | Link produk asli marketplace |
| kategori | enum | Kategori produk |
| negara_asal | enum | CN/JP/KR |
| status | enum | 'active','inactive' |
| created_at | timestamp |

---

### 3.6 Lanjutan: Spatie Permission Groups

Setelah desain di atas, permission bisa digrupkan menjadi:

| Grup | Permission Contoh |
|------|------------------|
| `transaksi` | `input-harga-resi`, `verifikasi-pembayaran`, `input-resi`, `cek-stock` |
| `pajak` | `input-tax`, `fee-packing-kurir`, `setting-denda` |
| `setting` | `manage-users`, `set-rate-kalkulator`, `view-logs`, `export-data` |
| `laporan` | `export-pdf`, `export-excel`, `view-analytics` |

**Cara Assign di Seeder:**
```php
$user->assignRole('admin');
$user->givePermissionTo([
    'transaksi.input-harga-resi',
    'pajak.input-tax', 
    'setting.view-logs'
]);
```

**Filter Menu berdasarkan Permission di Blade:**
```blade
@can('transaksi.input-harga-resi')
    <li>Input Harga & Resi</li>
@endcan

@can('pajak.input-tax')
    <li>Input Pajak</li>
@endcan

@can('setting.view-logs')
    <li>Lihat Log Aktivitas</li>
@endcan
```

**Hanya Super Admin Bisa Lihat Semua Log:**
```php
// Middleware atau cek di controller
if (auth()->user()->hasRole('super_admin')) {
    $logs = AdminLog::all();
} else {
    $logs = AdminLog::where('user_id', auth()->id())->get();
}
```

---
*Database desain di atas mengikuti Option 3 PRD: satu role admin + permission-based, dengan tracking log lengkap untuk kebutuhan audit dan monitoring 18 langkah transaksi.*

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
- **P1 (Penting)**: Verifikasi pembayaran (manual approve Lead Admin), Input resi/tax, Chat fitting, Export laporan
- **P2 (Nice to have)**: Integrasi shipping otomatis, Auto-notifikasi, Analytics dashboard

---
*Document ini dibuat berdasarkan PRD awal dan swimlane HTML yang sudah ada. Setiap fitur bisa di-iteration berdasarkan feedback stakeholder.*