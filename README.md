# Sistem Akuntansi Annisa Beno Cafe

**Demo Website:** [https://annisabeno06-a11y.github.io/sistem-arus-kas-tea-house-annisa-feb-undip/](https://annisabeno06-a11y.github.io/sistem-arus-kas-tea-house-annisa-feb-undip/)

Aplikasi SPA pembukuan dan akuntansi berbasis double-entry dengan HTML/CSS/JavaScript, server Node.js tanpa dependensi eksternal, dan Supabase PostgreSQL sebagai penyimpanan. Modul arus kas lama tetap tersedia; modul Akuntansi SAK menangani transaksi operasional dan laporan berdasarkan jurnal.

## Struktur

```text
index.html
Dokumentasi-Sistem.docx
frontend/
  html/index.html
  css/style.css
  css/jurnal-kas.css
  assets/images/
  js/config.js
  js/apps.js
backend/
  config.js
  apps.js
  sql/database.sql
  sql/update_product_photo_urls.sql
README.md
```

## Persiapan Supabase

1. Buat proyek di [supabase.com](https://supabase.com) dan simpan URL proyek serta API keys dari **Project Settings > API**.
2. Buka **SQL Editor**, tempel seluruh isi `backend/sql/database.sql`, lalu jalankan. Skrip membuat/memperbarui skema akuntansi dan Inventory beserta relasi, indeks, RLS, bucket foto produk, fungsi posting jurnal, COA dan data contoh. Tabel kas lama (`kas`, `transaksi`, `detail_transaksi`) tetap dipertahankan untuk kompatibilitas; `kategori` digunakan bersama oleh modul lama dan akuntansi. Skrip menghapus tabel `penggajian` dan `pajak_bangunan` beserta fungsi terkait; data sumber pada kedua tabel tersebut akan terhapus permanen. Jurnal historis dan akun COA tetap dipertahankan.
   Untuk database yang sudah berjalan, jalankan `backend/sql/resep_produk.sql` sekali di SQL Editor untuk menambahkan resep dan pemotongan inventory otomatis saat penjualan. Setelah itu jalankan `backend/sql/update_cash_inventory.sql` untuk menambahkan kolom referensi Inventory dan fungsi edit/hapus penjualan beserta jurnal serta pengembalian stoknya. Jalankan juga `backend/sql/restock_inventory.sql` agar pembelian bahan dapat menambah stok dan membuat pengeluaran kas beserta jurnal secara atomik.
  `Kas Utama` menjadi akun induk konsolidasi; `Kasir`, `Kas Operasional`, dan `Kas Cadangan` menjadi akun rincian di bawahnya. Untuk database yang sudah pernah dibuat, jalankan kembali skrip ini agar kolom `induk_kas_id` ditambahkan dan akun awal ditautkan.
  Skrip juga mengaktifkan `pg_cron` dan menjadwalkan setoran bersih Kasir ke Kas Utama setiap hari pukul **23.59 WIB**. Saldo nol atau negatif dilewati; jadwal database tetap berjalan walau aplikasi/browser ditutup.
3. Aktifkan **Anonymous Sign-ins** pada pengaturan Authentication Supabase (Authentication > Sign In / Providers > Anonymous). Aplikasi membuat sesi anonymous otomatis saat dibuka; batasi akses aplikasi ke staf karena sesi ini mengizinkan operasi CRUD.

## Membuka index.html langsung

Untuk memakai aplikasi tanpa menjalankan Node.js, isi `frontend/js/config.js` dengan Project URL dan publishable/anon key dari **Project Settings > API**:

```js
window.SUPABASE_CONFIG = {
  SUPABASE_URL: 'https://PROJECT-REF.supabase.co',
  SUPABASE_ANON_KEY: 'SUPABASE_PUBLISHABLE_OR_ANON_KEY'
};
```

Ganti kedua nilai contoh dengan nilai proyek Anda. Berkas konfigurasi pada workspace telah disiapkan untuk proyek Supabase yang digunakan aplikasi ini; sesuaikan bila memakai proyek baru.

Simpan berkas tersebut, lalu buka `frontend/html/index.html` di browser. Mode ini menggunakan Supabase JS langsung dari browser, membuat sesi anonymous otomatis, lalu membuka dashboard. Data operasional tetap berada di PostgreSQL; sesi hanya disimpan di memori halaman.

`anonKey`/publishable key memang digunakan di browser. Jangan pernah mengisi `service_role` atau secret key di berkas frontend. Jalankan SQL terlebih dahulu. Koneksi internet diperlukan untuk Supabase dan pustaka SDK dari CDN. Jika browser memblokir request dari halaman `file://` karena CORS, jalankan melalui server lokal seperti di bawah.

## Menjalankan dengan backend Node.js

Gunakan Node.js 18 atau lebih baru. Dari terminal PowerShell, atur variabel lingkungan untuk sesi terminal yang sama, lalu jalankan server:

```powershell
$env:SUPABASE_URL = "https://PROJECT-REF.supabase.co"
$env:SUPABASE_ANON_KEY = "SUPABASE_PUBLISHABLE_OR_ANON_KEY"
$env:SUPABASE_SERVICE_ROLE_KEY = "SUPABASE_SECRET_OR_SERVICE_ROLE_KEY"
$env:PORT = "3000"
node backend/apps.js
```

Buka **http://localhost:3000**; aplikasi membuat sesi anonymous dan langsung membuka dashboard. Variabel tersebut bisa diatur melalui konfigurasi environment/deployment host; tidak perlu membuat `.env` atau `.env.example`. Untuk menjalankan tanpa menyimpan nilai di shell, gunakan secret manager pada hosting.

### Deploy ke GitHub Pages

GitHub Pages menerbitkan aplikasi dari `index.html` di root. Halaman root menggunakan aset di `frontend/`; pertahankan struktur folder tersebut saat mengunggah. Jika halaman di `frontend/html/index.html` diperbarui, salin perubahan tampilannya ke `index.html` root dan sesuaikan jalur asetnya.

1. Unggah `index.html` di root beserta seluruh folder `frontend/` dan isinya. Pastikan `frontend/js/config.js` berisi Project URL dan publishable/anon key Supabase yang benar. Jangan gunakan `service_role` atau secret key di frontend.
2. Pada repository GitHub, buka **Settings > Pages**.
3. Di **Build and deployment**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/(root)`, lalu simpan.
4. Setelah Pages aktif, buka URL yang ditampilkan pada **Settings > Pages**. Aplikasi akan dimuat langsung dari `index.html` root.

Mode GitHub Pages memakai Supabase langsung; backend Node.js tidak perlu dijalankan untuk deployment statis ini.

### Kunci Supabase dan keamanan

- `SUPABASE_URL` adalah URL proyek, bukan URL SQL Editor.
- `SUPABASE_ANON_KEY` dipakai server untuk login dan memeriksa access token pengguna. Pada mode `file://`, isi publishable/anon key yang sama pada `window.SUPABASE_CONFIG` di `frontend/js/config.js`.
- `SUPABASE_SERVICE_ROLE_KEY` hanya berada di environment server. Jangan menaruhnya di HTML, JavaScript frontend, repositori publik, atau membagikannya kepada pengguna.
- Setiap endpoint data memvalidasi access token Supabase terlebih dahulu. Sesi anonymous dibuat otomatis dan token hanya disimpan di memori halaman, bukan `localStorage`.
- Tanpa layar login, siapa pun yang dapat membuka aplikasi bisa membuat sesi anonymous. Kebijakan RLS saat ini mengizinkan CRUD bagi role `authenticated`; batasi penggunaan ke lingkungan privat/lokal dan jangan publikasikan sebelum RLS diubah untuk membatasi akses.
- Server dan REST API Supabase harus diakses lewat HTTPS saat deployment. Batasi akun Auth hanya untuk staf yang berwenang dan rotasi key jika pernah terekspos.

## Fitur

- Kasir produk teh dan pastry dengan harga, foto, keranjang, PPN produk, dan posting penjualan melalui RPC atomik.
- Bagan Akun dengan tipe dan saldo normal; CRUD produk, kategori, COA, kas masuk/keluar, Inventory bahan, dan resep per produk. Stok resep dipotong otomatis dalam transaksi penjualan; jika stok bahan tidak cukup, transaksi dibatalkan.
- Jurnal umum double-entry otomatis untuk penjualan, kas masuk/keluar, serta transaksi arus kas lama; total debit dan kredit diuji pada laporan.
- Laporan Jurnal Umum, Buku Besar, Neraca Saldo, Laba Rugi, Perubahan Ekuitas, Posisi Keuangan, dan Arus Kas dengan filter tanggal dan cetak browser.
- Foto produk seed menggunakan URL Unsplash. Jalankan `backend/sql/update_product_photo_urls.sql` untuk memperbarui foto produk pada database yang sudah ada; foto pengganti dari form produk tetap diunggah ke Supabase Storage bucket `produk` (maksimal 3 MB; JPG, PNG, WebP).
- Skrip SQL menyediakan data contoh penjualan, modal awal, dan biaya operasional dengan jurnal. Modul Penggajian dan Pajak Bangunan tidak digunakan.

- Sesi Supabase anonymous otomatis tanpa layar login.
- Dashboard berisi saldo kas akuntansi, pendapatan dan beban bulan ini, laba bersih, tren penjualan 7 hari, transaksi terbaru, saldo per kas, dan kategori.
- `Kas Utama` menampilkan konsolidasi saldo akun rinciannya; transaksi baru dicatat pada akun rincian dan total cafe tidak menjumlahkan saldo induk/anak dua kali.
- Buku Besar menampilkan transaksi yang dicatat langsung pada Kas Utama. Buka **Akun kas > Lihat transaksi** untuk melihat, menambah, mengubah, atau menghapus rincian transaksi masing-masing akun.
- CRUD akun kas dan kategori.
- Kartu akun kas membuka halaman rincian mutasi, saldo saat ini, arus masuk/keluar, dan transaksi terkait; Kas Utama mencakup transaksi seluruh akun turunannya.
- CRUD transaksi berisi kas masuk/keluar, transfer internal, tanggal, catatan, akun kas, kategori, dan nominal. Penghapusan transaksi menghapus seluruh detail terkait.
- Transfer antar kas mencatat debit sumber dan kredit tujuan secara atomik dalam satu transaksi; mutasi internal mengubah saldo per kas tanpa dihitung sebagai pendapatan/pengeluaran cafe.
- Saldo positif Kasir otomatis disetor ke Kas Utama setiap hari pukul 23.59 WIB melalui Supabase Cron.
- Dua jenis laporan: **Laporan Gabungan Seluruh Kas** dan **Laporan Per Akun Kas**. Laporan per akun menyediakan pilihan Semua Kas atau satu akun tertentu dan hanya menghitung detail dengan `kas_id` akun terpilih.
- Jurnal Kas menampilkan buku besar per akun dengan saldo berjalan; saldo awal periode dihitung dari mutasi sebelum tanggal mulai. Cetak tersedia per akun atau rekap semua akun tanpa menambah entitas database.
- Jurnal Kas membuka Semua Kas dan laporan membuka seluruh riwayat yang ada secara default; rentang tanggal manual tetap dihormati.
- Jurnal Kas tersedia pada `/jurnal-kas`; cetak akun pada `/cetak/kas/{id}` dan rekap pada `/cetak/kas-semua`. Saldo awal dihitung dari histori tanpa menambah tabel.
- Laporan per rentang tanggal menyediakan arus bersih, rekap kategori/akun, rincian transaksi, ekspor CSV, dan cetak. Penjualan menyimpan rincian nama minuman/produk pada setiap transaksi, misalnya Latte atau Americano.
- Pada kategori Penjualan, isi kolom nama minuman/produk pada setiap transaksi, misalnya Caffe, Latte, atau Americano. Rincian tersebut terlihat pada buku kas dan laporan tanpa menambah tabel produk.
- Pencarian dan filter jenis/bulan pada buku arus kas.
- ERD utama mencakup 12 entitas akuntansi SAK. Tabel kas lama `kas`, `transaksi`, dan `detail_transaksi` tetap tersedia untuk kompatibilitas; `kategori` dipakai bersama oleh modul lama dan akuntansi.

Saldo berjalan dihitung dari total transaksi masuk dikurangi transaksi keluar; tidak ada angka saldo terpisah yang dapat tidak sinkron. `Kas Utama` menjumlahkan dirinya dan semua akun turunannya. Saldo keseluruhan hanya menjumlahkan akun tanpa induk agar rincian anak tidak dihitung dua kali. Transfer menyimpan dua detail berarah (keluar dari sumber, masuk ke tujuan) secara atomik dan tidak mengubah total pemasukan/pengeluaran usaha. Masukkan transaksi masuk untuk mencatat saldo awal bila dibutuhkan.

## ERD

```mermaid
erDiagram
  KARYAWAN o|--o{ TRANSAKSI_PENJUALAN : melayani
  TRANSAKSI_PENJUALAN ||--|{ DETAIL_PENJUALAN : memiliki
  PRODUK o|--o{ DETAIL_PENJUALAN : dijual
  KARYAWAN ||--o{ PENGGAJIAN : menerima
  AKUN ||--o{ KAS_MASUK : lawan_akun
  KATEGORI o|--o{ KAS_MASUK : mengelompokkan
  AKUN ||--o{ KAS_KELUAR : lawan_akun
  KATEGORI o|--o{ KAS_KELUAR : mengelompokkan
  JURNAL_UMUM ||--|{ JURNAL_DETAIL : memiliki
  AKUN ||--o{ JURNAL_DETAIL : dicatat
  AKUN {
    uuid id PK
    varchar kode_akun
    text nama_akun
    enum tipe
    enum saldo_normal
    numeric saldo
  }
  KATEGORI {
    uuid id PK
    text nama_kategori
    enum jenis
    text deskripsi
  }
  PRODUK {
    uuid id PK
    text nama_produk
    enum tipe
    numeric harga_jual
    numeric ppn_rate
    text foto_url
  }
  KARYAWAN {
    uuid id PK
    text nama
    text jabatan
    numeric gaji_pokok
    varchar ptkp_status
  }
  PAJAK_BANGUNAN {
    uuid id PK
    text nama_objek
    numeric pbb_terutang
    integer tahun
    enum status
  }
  TRANSAKSI_PENJUALAN {
    uuid id PK
    text no_transaksi
    date tanggal
    numeric subtotal
    numeric ppn
    numeric total
    uuid kasir_id FK
  }
  DETAIL_PENJUALAN {
    uuid id PK
    uuid penjualan_id FK
    uuid produk_id FK
    integer qty
    numeric harga_satuan
    numeric ppn_item
  }
  KAS_MASUK {
    uuid id PK
    date tanggal
    uuid akun_id FK
    uuid kategori_id FK
    numeric jumlah
  }
  KAS_KELUAR {
    uuid id PK
    date tanggal
    uuid akun_id FK
    uuid kategori_id FK
    numeric jumlah
  }
  JURNAL_UMUM {
    uuid id PK
    text no_jurnal
    date tanggal
    text keterangan
    text ref_transaksi
  }
  JURNAL_DETAIL {
    uuid id PK
    uuid jurnal_id FK
    uuid akun_id FK
    numeric debit
    numeric kredit
  }
```

`PAJAK_BANGUNAN` dan jurnal terkait ditautkan menggunakan referensi transaksi pada saat pembayaran; skema tidak mengarang foreign key langsung yang tidak tersedia di database.

## Catatan operasional

- Jika konfigurasi server atau berkas frontend belum lengkap, halaman menampilkan petunjuk cara melengkapinya dan menonaktifkan login sampai siap.
- Tabel menggunakan RLS dan hanya memberi akses kepada role `authenticated`. Server mengautentikasi pengguna sebelum memakai service-role key untuk permintaan database.
- Jangan membuka port server ini ke internet tanpa HTTPS, proteksi akses staf, dan secret management yang sesuai.
- Periksa jadwal otomatis di SQL Editor dengan `select jobname, schedule, active from cron.job where jobname = 'annisa-transfer-kasir-ke-utama-2359-wib';`. Riwayat eksekusi tersedia di `cron.job_run_details`.
- Aplikasi ini mencatat satu detail akun/kategori per transaksi dari formulir. Skema database mendukung beberapa detail pada satu transaksi untuk pengembangan berikutnya.
