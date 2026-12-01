# BAZFF POS

Aplikasi **Point of Sales (kasir) desktop** untuk toko pakaian BAZFF, dibangun dengan **Java Swing** dan **MySQL** sebagai tugas mata kuliah Pemrograman Berorientasi Objek (PBO). Aplikasi ini mencakup pengelolaan produk dan ukuran, keranjang belanja, pembayaran, struk, dan riwayat transaksi.

## Fitur

- **Login pegawai** dengan username dan password, dan sesi pengguna yang tersimpan selama aplikasi berjalan.
- **Dashboard (Home)** yang menampilkan jumlah *Barang Ready* dan *Barang Keluar*.
- **Katalog produk** berisi produk yang stoknya tersedia, lengkap dengan gambar.
- **Keranjang belanja** untuk memilih produk dan ukuran sebelum membayar.
- **Pembayaran dan struk**: input nominal bayar, perhitungan kembalian, lalu tampilan struk.
- **Manajemen produk** (tambah, lihat detail, ubah, hapus) dengan kode produk, nama, gambar, dan SKU per ukuran, termasuk stok, harga, dan status.
- **Manajemen ukuran** (tambah dan hapus ukuran).
- **Riwayat transaksi** yang menampilkan kasir, tanggal, jumlah barang, dan subtotal.

## Teknologi

| Komponen | Keterangan |
|---|---|
| Bahasa | Java (source/target 1.8) |
| Antarmuka | Java Swing (NetBeans GUI Builder, AbsoluteLayout) |
| Database | MySQL (`point_of_sales`, port 3306) |
| Driver | MySQL JDBC Driver |
| Build | Apache Ant (proyek NetBeans) |

## Arsitektur

Kode disusun dengan pola **MVC** ditambah lapisan **DAO** untuk akses database.

```
POS-BAZFF/
└── bazff/
    ├── build.xml
    ├── img/                      # gambar aset
    ├── nbproject/                # konfigurasi proyek NetBeans
    └── src/
        ├── bazff/
        │   ├── Main1.java        # entry point (membuka LoginPage)
        │   ├── config/           # Database (koneksi JDBC), Session (data user login)
        │   ├── model/            # Product, ProductDetail, Size, Transaction, DetailTrans
        │   ├── dao/              # ProductDAO, ProductDetailDAO, SizeDAO, TransactionDAO
        │   ├── controller/       # Cart, HomePage, MainWindow, Product, Size, Table, Transaction
        │   └── view/             # form Swing (LoginPage, MainWindow, HomePage, dll.)
        └── resources/            # gambar produk dan ikon
```

### Penerapan konsep PBO

| Konsep | Penerapan di proyek |
|---|---|
| Class dan Object | Setiap tabel dipetakan ke class model (`ProductModel`, `SizeModel`, `TransactionModel`, dst.) |
| Encapsulation | Atribut model bersifat `private` dengan getter/setter; `Session` menyimpan data user lewat method statis |
| Inheritance | Seluruh tampilan mewarisi `javax.swing.JFrame`, `JDialog`, atau `JPanel` |
| Separation of concerns | Pemisahan *view*, *controller*, *DAO*, dan *model* |

## Prasyarat

- JDK 8 atau lebih baru
- Apache NetBeans (disarankan, karena proyek memakai file `.form` dan library bawaan NetBeans)
- MySQL Server (misalnya lewat XAMPP)
- Library **AbsoluteLayout** (bawaan NetBeans) dan **MySQL JDBC Driver**

## Instalasi

1. **Clone repositori**

   ```bash
   git clone https://github.com/Gyndara/pbo.git
   cd pbo
   ```

2. **Siapkan database**

   Buat database bernama `point_of_sales`, lalu buat tabel-tabel yang dipakai aplikasi. Tabel yang diakses kode:

   | Tabel | Kolom yang dipakai |
   |---|---|
   | `user` | `id`, `username`, `password`, `nama_pegawai` |
   | `product` | `id`, `product_code`, `product_name`, `product_image` |
   | `size` | `id`, `size_name` |
   | `product_size` | `id`, `product_id`, `size_id`, `sku_code`, `quantity`, `product_price`, `product_status` |
   | `transaction` | `id`, `user_id`, `total_harga`, `bayar`, `created_at` |
   | `detail_transaction` | `id`, `transaksi_id`, `product_size_id`, `quantity`, `harga_satuan` |

   Nilai `product_status` yang dipakai untuk produk yang dijual adalah `ready`. Tambahkan minimal satu data pada tabel `user` agar bisa login.

3. **Sesuaikan koneksi database**

   Edit `bazff/src/bazff/config/Database.java` bila konfigurasi MySQL Anda berbeda:

   ```java
   private static final String DB_URL = "jdbc:mysql://localhost:3306/point_of_sales";
   private static final String DB_USERNAME = "root";
   private static final String DB_PASSWORD = "";
   ```

4. **Buka dan jalankan di NetBeans**

   - Pilih **File > Open Project**, lalu arahkan ke folder `bazff`.
   - Pastikan library **AbsoluteLayout** dan **MySQL JDBC Driver** sudah terpasang di *Libraries* proyek.
   - Jalankan dengan **Run Project** (F6). Main class: `bazff.Main1`.

## Cara Penggunaan

1. Jalankan aplikasi, lalu login dengan akun pegawai.
2. Di menu samping tersedia: **Home**, **Product Data**, **Size Data**, **Transaction Data**, **Add Product**, dan **Logout**.
3. Tambahkan ukuran di **Size Data**, lalu produk di **Add Product**.
4. Untuk transaksi, pilih produk dari **Home**, masukkan ke keranjang, lalu klik **Pay** dan isi nominal pembayaran.
5. Struk berisi nominal bayar dan kembalian, dan transaksi tercatat di **Transaction Data**.

## Pengembang

Repositori: [Gyndara/pbo](https://github.com/Gyndara/pbo)

Anggota: `<tambahkan nama anggota kelompok>`

## Lisensi

`<tentukan lisensi, atau hapus bagian ini>`
