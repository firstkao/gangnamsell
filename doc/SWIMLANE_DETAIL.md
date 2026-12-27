# SWIMLANE RINCI: GangnamSell - Alur Hulu ke Hilir

## Gambaran Umum
File ini merinci setiap langkah dalam alur transaksi cross-border dari setup role hingga selesai, berdasarkan visual "Alur Hulu ke Hilir — Start to End". Setiap langkah ditempatkan di area yang tepat antar role (Super Admin, Lead Admin, Admin, Admin, Buyer).

## Tabel Rincian Langkah per Area

### AREA: SUPER ADMIN (Kiri - Hulu)
| No | Langkah | Detail | Timing |
|----|---------|--------|---------|
| 1 | **Create Lead Admin & Admin + assign modul** | Super Admin membuat akun akun baru, assign modul akses yang sesuai. Setiap modul memiliki izin tersendiri (CRUD produk, users, transaksi). | 1x saat inisialisasi |
| 2 | **Set kalkulator: negara CN/JP/KR, kategori, rate — terkunci** | Men-set parameter kalkulasi harga yang akan digunakan seluruh sistem. Parameter ini "terkunci" sehingga hanya Super Admin yang bisa mengubahnya. | 1x/setup awal |

### AREA: LEAD ADMIN (Area kedua dari kiri)
| No | Langkah | Detail | Timing |
|----|---------|--------|---------|
| 3 | **Create katalog di modulnya &rarr; jadi pemilik** | Lead Admin (atau Admin) membuat katalog produk di modul tertentu. Setiap katalog memiliki pemilik (owner) yang terkait dengan user yang membuatnya. | Saat buyer daftar |
| 4 | **Create / approval buyer (minimal Lead Admin)** | Permintaan pendaftaran buyer harus diawasi dan diapprove oleh Lead Admin. Setiap akun buyer memiliki status "pending" sampai diapprove. | Selama pendaftaran berjalan |
| 5 | **Buyer aktif — display name: kode unik 4 digit** | Setelah di-approval, buyer mendapat display name berupa kode unik 4 digit (misal: "A1B2"). Kode ini identifikasi di seluruh sistem. | Setelah approval |

### AREA: ADMIN & BUYER (Center - Transaksi)
| No | Langkah | Detail | Role yang Terlibat |
|----|---------|--------|-------------------|
| 6 | **Login — lama: reset password; baru: register + approval Lead Admin** | Flow login: - User lama: lupa password → reset via email - User baru: register → wait approval Lead Admin → bisa login | Semua user |
| 7 | **Pilih WH negara (CN/JP/KR) & kategori &rarr; hitung (terkunci)** | Buyer memilih negara tujuan (China/Japan/Korea) dan kategori produk. Sistem menghitung harga otomatis berdasarkan rate yang sudah dikunci oleh Super Admin. | Buyer |
| 8 | **Chat umum & chat admin** | Fitur komunikasi dua-way antara buyer dan admin. Chat umum untuk semua user, chat admin untuk komunikasi transaksi khusus. | Buyer + Admin |
| 9 | **Forum paralel (3 jalur)** | - Chat umum - chat biasa<br>- Baca & balas (OFFICIAL)<br>- Ikut chat umum | Buyer |
| 10 | **Pilih kategori &rarr; input link produk** | Buyer memilih kategori dan memasukkan link produk dari marketplace Cina/Japan/Korea. Link divalidasi sistem. | Buyer |

### AREA: ADMIN (Tengah kanan)
| No | Langkah | Detail | Catatan |
|----|---------|--------|---------|
| 11 | **(Admin) Laporan: input harga (+ resi)** | Admin memasukkan harga jual produk dan nomor resi pengiriman. Data ini menjadi basis untuk invoice selanjutnya. | Harga harus sesuai dengan kalkulasi |
| 12 | **Invoice — bayar maks 24 jam ⏰ telat = denda** | Sistem generate invoice dengan batas waktu 24 jam dari waktu input. Terlambat bayar → dikenakan denda (aturan diatur di settings). | Critical path - waktu batas ketat |
| 13 | **(Lead Admin) Verifikasi pembayaran manual ✓** | Lead Admin menyetujui pembayaran setelah cek bukti transfer. Status transaksi berganti dari "pending payment" ke "paid". | Manual, tidak otomatis |

### AREA: ADMIN (Indonesia - Kanan)
| No | Langkah | Detail | Denda/Penalty |
|----|---------|--------|---------------|
| 14 | **(Admin) Input resi &rarr; waiting/packing &rarr; kirim ke Indo** | Setelah pembayaran diverifikasi, admin Indonesia memasukkan resi pengiriman. Status: waiting → packing → dikirim ke Indonesia. | - |
| 15 | **(Admin) Input tax &rarr; tagihan maks 3 hari (denda 2rb/hari, semua jenis)** | Input tagihan pajak. Wajib dibayar maksimal 3 hari. Denda Rp2.000 per hari jika terlambat. Berlaku untuk semua jenis pajak. | **Rp2.000/hari** |
| 16 | **Pilih: langsung CO (checkout) / nimbun — boleh gabung WH lain** | Pilihan pembayaran: - CO (Collect on Delivery): Bayar saat barang tiba - Nimbun: Menumpuk pembayaran - Boleh gabung dengan WH lain untuk total yang lebih besar | - |
| 17 | **(Admin) Fee packing + kurir / penyesuaian CO Shopee &rarr; resi lokal** | Hitung fee packing, biaya kurir, dan penyesuaian harga jika menggunakan CO Shopee. Terakhir menghasilkan resi lokal untuk pengiriman domestik. | - |
| 18 | **Bayar tagihan &rarr; barang dikirim &amp; sampai 📦** | Pembayaran tagihan akhir (termasuk pajak dan fee). Barang dikirim ke alamat buyer dan sampai tujuan. | - |

## Visual Flow Summary

```
SUPER ADMIN              LEAD ADMIN              BUYER
│                        │                       │
│  1. Create Lead Admin  │  3. Create katalog     │  7. Pilih WH & kategori
│    + assign modul      │    &rarr; jadi pemilik │    &rarr; hitung (terkunci)
│                        │                       │
│                        │  4. Create/approval   │  8. Chat umum & admin
│                        │    buyer               │
│                        │                       │
│                        │  5. Buyer aktif       │  9. Forum paralel
│                        │    kode 4 digit       │
│                        │                       │
CENTER                    CENTER                 CENTER
│                        │                       │
│  10. Input link produk │  11. Admin: input   │  12. Invoice 24jam
│                       │    harga + resi        │    + denda
│                        │                       │
│                       │  13. Verifikasi bayar │  14. Admin: input
│                       │                       │    resi &rarr; waiting
│                        │                       │
                       │  15. Admin: Input  │
                       │    tax &rarr; 3 hari   │
                       │    denda 2rb/hari     │
                       │                       │
                       │  16. Pilih CO/nimbun   │
                       │  17. Fee packing +     │
                       │    kurir &rarr; resi   │
                       │                       │
                       │  18. Bayar tagihan     │
                       │    &rarr; barang sampai│
```

## Key Rules & Constraints

1. **Waktu Batas**:
   - Invoice: **24 jam** dari dibuatnya
   - Tagihan Pajak: **3 hari** dari input resi
   - Denda: Rp2.000/hari untuk tagihan pajak terlambat

2. **Kunci (Locked)**:
   - Rate kalkulator hanya bisa diubah Super Admin
   - Setiap langkah memiliki dependency (harus berurutan)

3. **Role Hierarchy**:
   - Super Admin > Lead Admin > Admin > Buyer > Umum
   - Setiap role hanya bisa melakukan aksi sesuai wewenangnya

4. **Status Flow**:
   - User → Pending approval → Active → Transacting → Completed

5. **Pembayaran**: Verifikasi pembayaran dilakukan manual oleh Lead Admin (cek bukti transfer), bukan otomatis.
6. **Kurir**: Kalkulasi ongkir kurir bisa menggunakan RajaOngkir API (opsional, diaktifkan via settings).

## API Endpoints Detail per Langkah

| Langkah | Endpoint | Method | Role |
|---------|----------|--------|------|
| 1 | `/admin/super/create` | POST | Super Admin |
| 2 | `/settings/kalkulator` | PUT | Super Admin |
| 3 | `/katalog/create` | POST | Lead Admin / Admin |
| 4 | `/buyer/approval` | POST | Lead Admin |
| 7 | `/transaksi/start` | POST | Buyer |
| 8 | `/chat/kirim` | POST | Semua |
| 10 | `/produk/link` | POST | Buyer |
| 11 | `/wh/harga-resi` | POST | Admin |
| 12 | `/invoice/generate` | POST | System / Admin |
| 13 | `/pembayaran/verifikasi` | POST | Admin |
| 14 | `/resi/input` | POST | Admin |
| 15 | `/pajak/input` | POST | Admin |
| 16 | `/pembayaran/pilih` | POST | Buyer |
| 17 | `/fee/packing-kurir` | POST | Admin |
| 18 | `/tagihan/bayar` | POST | Buyer |

## Acceptance Test Cases

1. **TC-001**: Super Admin bisa membuat Lead Admin dan assign modul ✓
2. **TC-002**: Rate kalkulator tidak bisa diubah oleh Lead Admin/Admin ✓
3. **TC-003**: Buyer tidak bisa melanjutkan sebelum approval Lead Admin ✓
4. **TC-004**: Invoice dibuat dan pembayaran wajib dalam 24 jam ✓
5. **TC-005**: Denda Rp2.000/hari aktif jika tagihan pajak terlambat ✓
6. **TC-006**: Setiap role hanya bisa akses fitur sesuai wewenang ✓
7. **TC-007**: Sistem menghitung fee packing + kurir otomatis ✓
8. **TC-008**: Export laporan berupa PDF lengkap semua langkah ✓

---
*Document ini adalah detail teknis dari swimlane HTML yang sudah ada. Setiap langkah dapat di-track melalui database dan API Laravel.*