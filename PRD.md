# Product Requirements Document (PRD)
# Aplikasi Jastip/WH Marketplace

*Versi: 1.0 — Dibuat dari dokumentasi swimlane lengkap (Start→Selesai, 19 step)*
*Catatan: PRD ini dirancang modular. Setiap section bisa diedit atau diperluas tanpa merusak struktur lainnya.*

---
## 1. Overview
Aplikasi marketplace antarnegara (Jastip/WH) yang memungkinkan buyer memilih kategori produk (Jastip/Web/Mercari/Lainnya), memilih negara tujuan (CN/JP/KR), dan melakukan transaksi melalui warehouse (WH) yang terpilih. Sistem mencakup:
- Manajemen role & izin (4 level: Super Admin > Lead Admin > Admin > Buyer)
- Kalkulator harga dengan kurs terkunci (Yuan/Yen/Won)
- Forum/chat umum dengan badge Official untuk admin
- Proses transaksi lengkap dari input link sampai barang diterima
- Notifikasi aktif di setiap tahap penting

---
## 2. User Roles & Permissions
Tabel hak akses utama (dari matriks swimlane):

| Aksi | Super Admin | Lead Admin | Admin | Buyer | Guest/Umum |
|------|-------------|------------|-------|-------|-----------|
| Buka modul | Semua | Semua (lihat) | Modul sendiri | — | — |
| Create/admin | ✓ | ✗ | ✗ | ✗ | — |
| Create/approval buyer | ✓ | ✓ (hanya approval) | ✗ | ✗ | — |
| Register/login buyer | — | — | — | ✓ (2 jalur) | — |
| Lihat data user | ✓ (semua) | Sekilas (hanya saat approval/create) | Modulnya | ✗ | — |
| Create katalog | ✓ | ✗ (hanya lihat) | ✓ (milik sendiri) | ✗ | — |
| Edit/hapus katalog milik sendiri | ✓ | ✗ | ✓ | ✗ | — |
| Edit/hapus katalog admin lain | ✓ | ✗ | ✗ | ✗ | — |
| Set kalkulator (kurs/kategori/rate) | ✓ | ✓ | ✗ | ✗ | — |
| Verifikasi pembayaran | ✓ | ✓ | ✗ | ✗ | — |
| Buat/sesuaikan T&C | ✓ | ✗ | ✗ | ✗ | — |
| Post chat umum | ✓ (+badge Official) | ✓ (+badge Official) | ✓ (+badge Official) | ✓ (tanpa badge) | ✓ (bisa baca) |

**Catatan khusus:**
- *Super Admin*: bisa semua, termasuk buat/sesuaikan T&C, override setting kalkulator.
- *Lead Admin*: hanya boleh melihat/approval; data user hanya terlihat sekilas saat create/approval.
- *Admin*: bekerja di modulnya sendiri (Admin WH per negara: CN/JP/KR, Admin INA).
- *Buyer*: login 2 jalur — lama (reset password) atau baru (register + approval Lead Admin).
- *Guest/Umum*: bebas akses kalkulator, katalog, T&C, chat umum (tanpa badge).

---
## 3. Functional Requirements (FR)

### 3.1 Setup & Role Management
- **FR-01**: Sistem mendukung 4 level role: Super Admin > Lead Admin > Admin > Buyer.
- **FR-02**: Super Admin dapat membuat/mengassign Lead Admin dan Admin, beserta assign modul.
- **FR-03**: Lead Admin hanya boleh melihat dan melakukan approval (buyer, dll). Tidak boleh edit data user secara rutin.
- **FR-04**: Admin hanya bekerja di modul yang di-assign (per negara: CN/JP/KR, atau Admin INA).
- **FR-05**: Super Admin boleh melakukannya semua, termasuk override setting.

### 3.2 Buyer Management
- **FR-06**: Setiap buyer memiliki display name berupa kode unik 4 digit (otomatis saat dibuat).
- **FR-07**: Dua jalur login:
  - **Jalur Lama**: buyer sudah ada data di sistem → cukup reset password → login langsung.
  - **Jalur Baru**: buyer belum ada → register mandiri → menunggu approval Lead Admin → aktif.
- **FR-08**: Setiap pembuatan buyer baru (jalur baru) harus mendapatkan approval dari Lead Admin.

### 3.3 Katalog
- **FR-09**: Setiap admin boleh membuat katalog di modulnya sendiri.
- **FR-10**: Pembuat katalog otomatis menjadi pemiliknya.
- **FR-11**: Hanya pemilik katalog yang boleh edit/hapus katalognya.
- **FR-12**: Lead Admin hanya boleh melihat katalog; Super Admin boleh semua.

### 3.4 Kalkulator Publik
- **FR-13**: Pengunjung/guest boleh membuka kalkulator tanpa login.
- **FR-14**: Pilot memilih negara WH: CN, JP, KR → kurs: Yuan, Yen, Won masing-masing.
- **FR-15**: Pilot memilih kategori: Jastip, Web, Mercari, **Lainnya**.
- **FR-16**: Kategori **Lainnya** selalu dikenai **fee tambahan** dan **wajib ada keterangan** di form pembelian.
- **FR-17**: Setiap perhitungan dikunci (terkunci) berdasarkan setting Lead Admin (Super Admin juga bisa mengubah).
- **FR-18**: Set negara, kurs, kategori, dan rate disimpan di setting Lead Admin (bisa diubah sewaktu-waktu).

### 3.5 Forum/Chat Umum
- **FR-19**: Forum diganti nama menjadi **Chat Umum**.
- **FR-20**: Chat umum terbuka untuk semua orang (guest/buyer/admin).
- **FR-21**: Setiap pesan admin (super/lead/admin) menampilkan badge **OFFICIAL**.
- **FR-22**: Pesan buyer/tampak sebagai pesan biasa tanpa badge.
- **FR-23**: T&C dibuat dan disesuaikan oleh Super Admin saja.

### 3.6 Alur Transaksi (Start→Selesai, 19 langkah)
- **FR-24**: Buyer memilih kategori & input link produk yang mau dibeli.
- **FR-25**: Order dikirim ke Admin WH negara yang dipilih buyer (CN/JP/KR).
- **FR-26**: Admin WH input laporan harga (+ resi jika ada, sesuai kategori).
- **FR-27**: Invoice muncul — pembayar maks **24 jam** ⏰; telat dikenai **denda Rp2.000/hari/tagihan** (semua jenis tagihan).
- **FR-28**: Setelah pembayar, Lead Admin verifikasi pembayaran.
- **FR-29**: Admin WH input resi → status **waiting** → masukkan barang ke box/packing → status **dikirim ke Indonesia**.
- **FR-30**: Admin INA input **tax** (rumus masih kemungkinan) → tagihan terbit.
- **FR-31**: Buyer melunasi tagihan maksimal **3 hari**; denda Rp2.000/hari/tagihan.
- **FR-32**: Pilihan buyer: **langsung CO (checkout)** atau **nimbun** (boleh gabung barang dari WH lain).
- **FR-33**: Admin INA input **fee packing + kurir** (manual).
- **FR-34**: Kasus Shopee: catat nilai checkout & potongan platform; uang diterima dikurangi fee packing.
- **FR-35**: Sisa uang bersih bisa digunakan untuk **mengurangi tagihan buyer lain**.
- **FR-36**: Admin INA **wajib input resi lokal** (baik kirim manual maupun Shopee).
- **FR-37**: Setelah bayar tagihan, barang dikirim lokal & sampai ke buyer → **Selesai**.

### 3.7 Notifikasi
- **FR-38**: Notifikasi aktif berjalan dari awal (masuk form harga/ACC) sampai barang tiba.
- **FR-39**: Setiap tahap kritis (invoice terbit, pembayaran verifikasi, tagihan keluar, barang dikirim) memicu notifikasi ke pemangku kepentingan yang relevan.

---
## 4. Non-Functional Requirements (NFR)
- **NFR-01**: Sistem responsif bisa diakses via browser (desktop & mobile).
- **NFR-02**: Performance: enough untuk lalu lintas transaksi menengah (bukan high-frequency trading).
- **NFR-03**: Keamanan: role-based access control (RBAC) yang ketat sesuai matriks di atas.
- **NFR-04**: Setting kalkulator, kategori, rate harus bisa diubah kapan saja oleh Super Admin tanpa perlu release code baru ( konfigurasi melalui admin panel).
- **NFR-05**: Data user harus terlog (log activity) especially saat create/approval buyer dan verifikasi pembayaran.

---
## 5. User Flows (Ringkas)
1. **Guest mulai**: buka web → kalkulator (tanpa login) → lihat katalog → chat umum → mau order? → **ya** → register/login buyer.
2. **Buyer lama**: reset password → login → pilih WH/kategori → input link → invoice 24h → verifikasi Lead → resi WH → tax INA → tagihan 3h → CO/nimbun → fee packing/kurir + resi lokal → selesai.
3. **Buyer baru**: register → approval Lead Admin → login → (sama seperti jalur lama dari step 2).
4. **Admin**: Super Admin buat role, set kalkulator, T&C. Lead Admin approve buyer. Admin WH & INA eksekusi transaksi sesuai langkah di atas.

---
## 6. Data Model Notes (High-Level)
- **users**: id, name, email, role (super/lead/admin/buyer), password, buyer_since, last_login.
- **buyers**: id, user_id (FK), display_name (kode 4 digit), status (active/pending_approval), created_at.
- **katalog**: id, admin_id (FK), title, description, fee_extra (boolean), catatan (untuk Lainnya).
- **kalkulator_settings**: id, negara (CN/JP/KR), kurs (Yuan/Yen/Won), kategori_list (JSON), fee_extra_Lainnya, rate.
- **orders**: id, buyer_id (FK), wh_terpilih (CN/JP/KR/INA), link_produk, status (draft/verified/payment_pending/on_hold/delivered), created_at.
- **invoices**: id, order_id (FK), amount, due_date (24h dari create), status (unpaid/paid/expired), late_fee_applied.
- **tagihan**: id, invoice_id (FK), amount, due_date (3h), denda_per_hari (2000), status (active/paid/expired).
- **resi**: id, order_id (FK), nomor_resi, type (manual/Shopee), dibuat_oleh (admin_INA), created_at.

---
## 7. Admin Settings (Configurable)
- Setting kalkulator: negara, kurs, kategori daftar, fee_extra untuk Lainnya.
- T&C text: edit oleh Super Admin kapan saja.
- Denda: nominal Rp2.000/hari/terapkan ke semua jenis tagihan.
- Waktu maksimal: invoice 24h, tagihan 3 hari.

---
## 8. Change Log
| Versi | Tanggal | Perubahan |
|-------|---------|-----------|
| 1.0 | — | Versi awal dari dokumentasi swimlane (Start→Selesai, 19 step). |

---
*PRD ini dibuat berdasarkan dokumentasi swimlane lengkap yang berisi 19 langkah alur, matriks izin 5×5, dan aturan detail per fitur. Setiap section dapat diedit sesuai evolusi produk.*