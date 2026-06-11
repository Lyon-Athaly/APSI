## 📋 Dokumentasi Diagram Sistem

### 1. Entity Relationship Diagram (ERD) - Struktur Database

![ERD Diagram](docs/ERD.png)

#### Penjelasan:
ERD menunjukkan struktur database, tipe data atribut, serta hubungan relasional antar tabel dalam mendukung operasional platform e-commerce.

**Tabel dan Atribut:**
**1. Tabel `Categories`** (Penyimpanan Kategori Produk)
* `id` (INT) - Primary key, identitas unik kategori
* `name` (STRING) - Nama kategori produk
* `slug` (STRING) - URL ramah (slug) untuk optimasi tautan kategori
* `icon` (STRING) - Path lokasi atau nama komponen ikon kategori

**2. Tabel `Brands`** (Penyimpanan Merk/Brand Produk)
* `id` (INT) - Primary key, identitas unik merk
* `name` (STRING) - Nama resmi brand/merk
* `slug` (STRING) - URL ramah (slug) halaman brand
* `logo` (STRING) - Path lokasi gambar berkas logo brand

**3. Tabel `Products`** (Daftar Komoditas Produk)
* `id` (INT) - Primary key, identitas unik produk
* `name` (STRING) - Nama produk yang dipasarkan
* `slug` (STRING) - URL ramah (slug) detail produk
* `thumbnail` (STRING) - Path lokasi gambar utama produk
* `about` (TEXT) - Deskripsi spesifikasi dan penjelasan detail produk
* `price` (INT) - Nilai harga satuan produk
* `category_id` (INT) - Foreign key yang merujuk ke tabel `Categories`
* `brand_id` (INT) - Foreign key yang merujuk ke tabel `Brands`
* `is_popular` (BOOLEAN) - Status penanda produk populer/rekomendasi utama
* `stock` (INT) - Jumlah kuantitas stok fisik produk yang tersedia

**4. Tabel `Transactions`** (Catatan Invoice dan Data Pengiriman)
* `id` (INT) - Primary key, identitas unik data transaksi
* `name` (STRING) - Nama lengkap pembeli/penerima paket
* `phone` (STRING) - Nomor telepon aktif penerima
* `email` (STRING) - Alamat email pembeli untuk pengiriman notifikasi invoice
* `quantity` (INT) - Jumlah kuantitas barang yang dibeli dalam satu transaksi
* `sub_total_amount` (INT) - Total nominal harga sebelum kalkulasi akhir
* `product_id` (INT) - Foreign key yang merujuk ke produk yang dibeli pada tabel `Products`
* `grand_total_amount` (INT) - Total nominal akhir keseluruhan yang wajib dibayar
* `address` (TEXT) - Alamat lengkap tujuan pengiriman domestik/internasional
* `post_code` (STRING) - Kode pos wilayah pengiriman
* `city` (STRING) - Kota/Kabupaten tujuan pengiriman
* `is_paid` (BOOLEAN) - Status pelunasan transaksi (True = Lunas, False = Belum Lunas)
* `booking_trx_id` (STRING) - Kode unik transaksi pemesanan (*booking reference*)
* `proof` (STRING) - Path berkas unggahan bukti transfer pembayaran manual

**5. Tabel `Users`** (Penyimpanan Data Akun Pengguna)
* `id` (INT) - Primary key, identitas unik pengguna
* `name` (STRING) - Nama lengkap pemilik akun
* `email` (STRING) - Alamat email pengguna untuk hak akses masuk (*login*)
* `password` (STRING) - Kata sandi terenkripsi untuk keamanan autentikasi

**Relasi Tabel:**
* `Categories` → `Products`: Satu kategori dapat mengelompokkan banyak produk berbeda (relasi 1:N via `category_id`)
* `Brands` → `Products`: Satu merk dapat memproduksi/memiliki banyak lini produk (relasi 1:N via `brand_id`)
* `Products` → `Transactions`: Satu produk dapat dibeli di dalam banyak transaksi record terpisah (relasi 1:N via `product_id`)
* `Users` → `Transactions`: Satu akun pengguna dapat melakukan pemesanan transaksi berkali-kali (relasi 1:N)

---

### 2. Class Diagram - Struktur Kelas Sistem

![Class Diagram](docs/Class.png)

#### Penjelasan:
Class diagram menggambarkan blueprint arsitektur sistem berbasis konsep Pemrograman Berorientasi Objek (OOP), menampilkan visibilitas atribut, tipe data, metode fungsional, beserta tingkat multiplisitas hubungan antarkelas.

**Komponen Kelas:**

**1. Kelas `Category`**
* **Atribut**: `id` (+), `name` (+), `slug` (+), `icon` (+)
* **Metode**: `getProducts()` untuk memanggil daftar seluruh entitas produk yang masuk dalam kategori ini

**2. Kelas `Brand`**
* **Atribut**: `id` (+), `name` (+), `slug` (+), `logo` (+)
* **Metode**: `getProducts()` untuk memanggil kumpulan produk yang terasosiasi dengan merk ini

**3. Kelas `Product`**
* **Atribut**: `id` (-), `name` (+), `slug` (+), `thumbnail` (+), `about` (+), `price` (+), `category_id` (-), `brand_id` (-), `is_popular` (+), `stock` (+)
* **Metode**: 
  * `displayDetails()` untuk merender informasi lengkap produk ke layar pengguna
  * `updateStock(quantity)` untuk mengubah sisa stok akibat pembelian atau restock barang
  * `addToCart(quantity)` untuk mendaftarkan produk sementara ke keranjang belanja

**4. Kelas `Transaction`**
* **Atribut**: `id` (-), `name` (+), `phone` (+), `email` (+), `quantity` (+), `subTotalAmount` (+), `product_id` (-), `grandTotalAmount` (+), `address` (+), `postCode` (+), `city` (+), `isPaid` (+), `bookingTrxId` (+), `proof` (+)
* **Metode**:
  * `createTransaction()` untuk menginisiasi record data pembelian baru
  * `applyPaymentMethod()` untuk memetakan jenis kanal pembayaran yang dipilih
  * `updateTransactionStatus(status)` untuk mengubah flag pelunasan transaksi
  * `calculateTotals()` untuk memproses hitungan matematika subtotal dan biaya akhir
  * `uploadPaymentProof(proof)` untuk menyimpan file lampiran bukti transfer ke server

**5. Kelas `User`**
* **Atribut**: `id` (-), `name` (+), `email` (+), `password` (-)
* **Metode**: `accessWebsite()`, `browseProducts()`, `fillShippingData()`, dan `confirmPayment()` yang memetakan kapabilitas fungsional tindakan dari aktor pengguna di platform

**Hubungan Multiplisitas:**
* `Category [1]` -- `[*] Product`: Satu objek kategori mengikat banyak objek produk
* `Brand [1]` -- `[*] Product`: Satu objek merk memayungi banyak objek produk
* `Product [1]` -- `[*] Transaction`: Satu produk dapat dibeli berulang kali di banyak transaksi (*Purchases*)
* `User [1]` -- `[*] Transaction`: Satu pengguna dapat menginisiasi banyak dokumen transaksi belanja (*Makes*)

---

### 3. Activity Diagram - Alur Proses Transaksi

![Activity Diagram](docs/Activity.png)

#### Penjelasan:
Activity diagram menggambarkan visualisasi alur kerja dinamis end-to-end, menjabarkan urutan tindakan dari sisi pengguna yang dipetakan secara sinkron terhadap respon di dalam sistem. Diagram ini dibagi menjadi dua swimlane peran:

**Swimlane Pengguna:**
1. **Akses Website**: Langkah awal di mana pengguna membuka platform e-commerce melalui browser.
2. **Pilih Kategori atau Pilih Brand**: Pengguna menentukan preferensi pencarian barang lewat filter pengelompokan.
3. **Pilih Produk**: Pengguna mengklik produk spesifik untuk meninjau ketersediaannya.
4. **Tambahkan ke Keranjang?**: Kondisi percabangan; jika pengguna memilih *Tidak*, alur akan berputar kembali ke pemilihan produk. Jika memilih *Ya*, instruksi diteruskan ke sistem untuk kalkulasi.
5. **Masuk ke Checkout**: Pengguna membuka halaman konfirmasi akhir keranjang belanja.
6. **Isi Data Pengiriman**: Pengguna mengisi form biodata penerima, kontak, dan alamat logistik paket.
7. **Pilih Jumlah & Konfirmasi**: Pengguna mengunci kuantitas akhir pembelian dan memicu order.
8. **Pilih Metode Pembayaran**: Pengguna memilih cara pelunasan tagihan tagihan belanja.

**Swimlane Sistem:**
1. **Tampilkan Halaman Utama**: Sistem memuat landing page utama sesaat setelah web diakses.
2. **Tampilkan Produk Terfilter**: Sistem melakukan query database untuk menampilkan produk berdasarkan kategori/brand terpilih.
3. **Tampilkan Detail Produk**: Sistem menyajikan seluruh berkas teks deskripsi, harga, dan visual produk ke pengguna.
4. **Hitung Subtotal & Total**: Sistem mengagregasikan biaya belanjaan secara otomatis di background keranjang.
5. **Lakukan booking_trx_id**: Sistem mengunci record data dan menerbitkan token ID unik pesanan.
6. **Verifikasi Pembayaran Manual?**: Kondisi pengecekan jenis transaksi:
   * **Ya (Manual)**: Menginstruksikan pengguna untuk **Unggah Bukti Pembayaran**, kemudian sistem menjalankan fungsi **Validasi Bukti**.
   * **Tidak (Otomatis)**: Sistem melakukan koordinasi API terintegrasi dan langsung **Terima Konfirmasi Gateway** pembayaran otomatis.
7. **Update Status Transaksi**: Sistem memperbarui flag record database `is_paid` menjadi lunas pasca-validasi sukses.
8. **Pembaruan Stok Produk**: Sistem mengeksekusi pengurangan kuantitas stok barang di database secara *real-time* sesuai jumlah yang dibeli.
9. **Tampilkan Konfirmasi Pesanan**: Sistem menampilkan invoice sukses ke layar pengguna sebagai tanda selesainya siklus aktivitas.

---

## 💾 Struktur Database

Sistem e-commerce ini menggunakan 5 tabel utama yang saling berelasi:
1. **Categories** - Data kategori klasifikasi produk.
2. **Brands** - Data merk/pabrikan produk.
3. **Products** - Informasi komoditas barang, harga, dan ketersediaan stok.
4. **Transactions** - Catatan entitas pesanan, detail logistik pengiriman, dan status billing.
5. **Users** - Kredensial akun pelanggan platform.

```

