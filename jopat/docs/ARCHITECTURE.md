# ARCHITECTURE - JPT Garage

## Ringkasan

Sistem ini terdiri dari tiga lapis. Tidak ada server sendiri dan tidak ada database berbayar.

```
Pemakai (HP atau laptop)
  |
  v
GitHub Pages: jopat/index.html (satu file HTML, CSS, JavaScript)
  |  HTTPS, fetch ke URL Web App
  v
Google Apps Script: Web App, Execute as Me, akses Anyone
  |  SpreadsheetApp
  v
Google Sheets: "JPT Garage - Sistem Inventaris" (1 file, 8 tab)
```

GitHub Pages hanya menampilkan web. Apps Script adalah perantara yang membaca dan menulis Sheets. Sheets adalah gudang data. Pemakai tidak perlu membuka Sheets secara langsung.

## Komponen

### 1. Web: `jopat/index.html`

- Satu file HTML yang berisi semua halaman, gaya, dan logika.
- Live di https://christianelka.github.io/jopat/
- Halaman dirender oleh JavaScript di browser. Navigasi: sidebar kiri di desktop, drawer dari kiri lewat tombol burger di mobile.
- Login memakai PIN yang disimpan di state aplikasi. PIN default 1234 dan bisa diganti di Pengaturan.
- Data asli tersimpan di perangkat lewat localStorage dengan kunci `jpt_garage_data_v1`. Isinya: data transaksi dan barang, daftar Jasa Baku, daftar mekanik, nama bengkel, PIN, dan URL Apps Script.
- Sistem mulai kosong secara default. Mode demo sudah dihapus. Yang tetap ada sejak awal hanya daftar Jasa Baku dan daftar mekanik.
- Tombol Isi Data Dummy di Pengaturan mengisi data review (14 barang, 6 servis, 3 stok masuk, 6 stok keluar, 8 pemasukan, 8 pengeluaran, tanggal 2 sampai 8 Desember 2026). Tombol Hapus Semua Data mengosongkan kembali transaksi dan barang, tanpa menghapus Jasa Baku dan Pengaturan.

### 2. Google Apps Script

- Kode ada di halaman Pengaturan prototipe dan bisa disalin dari sana. Kode ini ditempel di Extensions, Apps Script, di dalam file Sheets.
- Fungsi yang ada di kode versi awal:
  - `setupSheets()`: membuat 8 tab dan judul kolom otomatis. Dijalankan sekali.
  - `doGet(e)`: membaca satu tab dan mengembalikan baris sebagai JSON.
  - `doPost(e)`: menambah satu baris ke satu tab.
- Versi 2 kode Apps Script sedang dibangun bersama tombol Sync. Versi 2 menambah endpoint cek Sync (mengembalikan semua baris per tab beserta `last_sync`) dan endpoint push Sync (upsert berdasarkan kolom `id`, lalu memperbarui `last_sync` dan `sync_perangkat` di tab pengaturan). Kode lama hanya bisa tambah baris, tidak bisa memperbarui baris lama berdasarkan ID. Karena itu kode baru harus ditempel ulang dan di-deploy ulang sebelum Sync dipakai.
- Deploy: Deploy, New deployment, Web App, Execute as Me, Who has access Anyone. URL hasil deploy berakhiran `/exec` dan ditempel di kolom URL Web App di Pengaturan, lalu diuji dengan Tes Koneksi.

### 3. Google Sheets

- Nama file: JPT Garage - Sistem Inventaris
- ID: `1BoEPMaSzq38sw5_tqToyANxQSPHQZGxUU7IA-mLD9bQ`
- URL: https://docs.google.com/spreadsheets/d/1BoEPMaSzq38sw5_tqToyANxQSPHQZGxUU7IA-mLD9bQ/edit
- 8 tab. Baris pertama tiap tab adalah judul kolom. Setiap baris data wajib punya ID unik di kolom pertama.

| Tab | Kolom |
| --- | --- |
| barang | id, kode, nama, kategori, merek, satuan, stok, stok_minimum, harga_beli, harga_jual, lokasi_rak, aktif |
| stok_masuk | id, tanggal, barang_id, jumlah, harga_beli, supplier, no_nota, keterangan, status |
| stok_keluar | id, tanggal, barang_id, jumlah, alasan, servis_id, keterangan, status |
| servis | id, tanggal, pelanggan, no_hp, kendaraan, no_polisi, keluhan, mekanik, status, total_jasa, total_part, total_tagihan, status_bayar, metode_bayar, tanggal_lunas |
| servis_rincian | id, servis_id, jenis, nama_item, barang_id, jumlah, harga, subtotal |
| pemasukan | id, tanggal, sumber, keterangan, metode_bayar, jumlah, servis_id, status |
| pengeluaran | id, tanggal, kategori, keterangan, metode_bayar, jumlah, penerima, stok_masuk_id, status |
| pengaturan | kunci, nilai |

Catatan: brief final menulis kolom kendaraan di tab servis sebagai motor. Prototipe dan Sheets memakai nama kolom `kendaraan`. Nama kolom yang dipakai adalah `kendaraan`.

Isi tab pengaturan yang sudah ada: `nama_bengkel` (JPT Garage), `pin` (1234), `mekanik` (Rian, Dedi, Bima), `kategori_pengeluaran`, 12 baris `jasa_baku`, `last_sync`, `sync_perangkat`, dan `sync_keterangan`. Jasa Baku di prototipe berisi 14 item, sedangkan di Sheets berisi 12 item. Selisih ini belum diselaraskan dan dicatat sebagai temuan di `TASK_INSTRUCTIONS.md`.

## Data Induk

- Mekanik: Rian, Dedi, Bima.
- Kategori barang: Oli, Rem, Pengapian, Kelistrikan, Ban, Penggerak, Mesin, Lain-lain.
- Kategori pengeluaran: Pembelian Stok, Gaji, Listrik dan Air, Sewa, Peralatan, Transportasi, Konsumsi, Lain-lain.
- Jasa Baku: tarif tetap bengkel motor, contoh Servis Ringan / Tune Up Rp75.000, Servis Besar Rp175.000, Servis CVT (Matic) Rp60.000, Servis Injeksi Rp85.000, Ganti Oli Mesin (Jasa) Rp15.000, Ganti Kampas Rem Depan (Jasa) Rp25.000, Ganti Kampas Rem Belakang (Jasa) Rp25.000, Ganti Rantai dan Gir Set (Jasa) Rp50.000, Ganti Aki (Jasa) Rp15.000, Ganti Ban Luar (Jasa) Rp30.000, Tambal Ban / Ganti Ban Dalam (Jasa) Rp20.000, Ganti Busi (Jasa) Rp10.000. Daftar lengkap ada di `index.html` dan tab pengaturan Sheets.
- Status pengerjaan servis: Masuk, Dikerjakan, Menunggu Part, Selesai.
- Status bayar servis: Belum Lunas, Lunas.
- Metode bayar: Tunai, Transfer, QRIS, Lainnya.
- Alasan Stok Keluar: Terjual, Rusak, Hilang, Koreksi, Servis.
- Status baris: Aktif, Batal. Baris Batal tidak dihapus, hanya tidak dihitung.

## ID dan Status

- Setiap baris di semua tab punya ID unik di kolom pertama, contoh `BRG-001`, `SRV-2601`, `SM-101`, `SK-101`, `PM-101`, `PG-101`.
- ID dipakai web untuk mengubah atau membatalkan satu baris tanpa mengacak baris lain, dan dipakai Sync untuk upsert.
- Stok di tab barang adalah hasil hitungan dari stok masuk, stok keluar, dan servis. Jangan ketik angka stok langsung di Sheets dan jangan ketik langsung di web.

## Alur Data

### Input Harian (Sebelum Sync)

1. Pemakai input di web.
2. Web menyimpan ke localStorage di perangkat itu.
3. Dashboard dan semua halaman membaca dari localStorage.
4. Sheets belum berubah sampai Sync ditekan.

### Sync Satu Arah Web ke Sheets (Sedang Dibangun)

Aturan terkunci: perubahan data tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web. Sheets hanya gudang dan laporan.

1. Pemakai menekan Sync ke Sheets di Dashboard atau Pengaturan.
2. Sistem memeriksa batas harian. Batas disimpan di dua tempat: perangkat dan tab pengaturan Sheets dengan kunci `last_sync`. Hanya Sync yang berhasil yang dihitung, maksimal 1 kali per hari kalender.
3. Sistem menarik dulu semua data Sheets lewat Apps Script dan membandingkannya dengan data web berdasarkan ID di 8 tab.
4. Sistem menampilkan ringkasan sebelum ada yang dikirim: baris baru di web, baris yang berubah di web, dan baris yang ada di Sheets tapi tidak ada di web.
5. Bila ada conflict antar perangkat (data di Sheets berasal dari perangkat lain dan belum ada di perangkat ini, atau ID sama tapi isinya berbeda), Sync berhenti. Daftar conflict ditampilkan dan pemakai memilih per baris: Lanjutkan, Pakai Data Web, atau Batalkan Sync. Tidak ada penimpaan diam-diam.
6. Bila pemakai menyetujui, data web dikirim ke Apps Script. Apps Script melakukan upsert berdasarkan kolom `id`: baris baru ditambah, baris yang berubah diperbarui, baris Batal tetap dipertahankan sebagai riwayat.
7. Setelah berhasil, tanggal dan jam Sync disimpan ke localStorage dan ke tab pengaturan Sheets (`last_sync` dan `sync_perangkat`). Badge berubah menjadi Terhubung ke Sheets, Terakhir Sync tanggal dan jam.

### Membaca Data

- Saat ini Tes Koneksi hanya memeriksa apakah Apps Script merespons. Web tidak otomatis memuat isi Sheets saat dibuka.
- Karena itu data dummy review diisi di dua tempat yang sama isinya: di Sheets lewat API dan di web lewat tombol Isi Data Dummy di Pengaturan.

## Batasan Arsitektur

- Membuka halaman bisa butuh 1 sampai 3 detik karena lewat Apps Script.
- Aman untuk 2 pemakai. Dua perangkat bisa punya data lokal yang berbeda sampai Sync dilakukan.
- Nyaman sampai ribuan baris. Data bertahun-tahun perlu diarsip ke file Sheets terpisah.
- Internet wajib ada. Tidak ada mode luring.
- Akun Google gratis punya batas pemakaian harian Apps Script. Untuk skala bengkel kecil, batas ini umumnya tidak tercapai.
