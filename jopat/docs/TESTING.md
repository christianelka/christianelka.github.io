# TESTING - JPT Garage

Pengujian dilakukan manual, karena aplikasi ini satu file HTML tanpa test otomatis. Uji di HP (lebar 360px) dan di laptop. Catat hasil tiap uji: lolos atau gagal, dan langkah yang gagal.

## Dataset Test: Data Dummy untuk Review

- Jangan uji dengan data asli sebelum sistem siap dipakai. Pakai tombol Isi Data Dummy di Pengaturan.
- Isi dataset: 14 barang, 6 servis SRV-2601 sampai SRV-2606 tanggal 2 sampai 8 Desember 2026, 3 stok masuk, 6 stok keluar, 8 pemasukan, 8 pengeluaran.
- Dataset ini ada di dua tempat dengan isi yang sama: di Google Sheets dan di tombol Isi Data Dummy prototipe. Perhatian: ID baris di kedua tempat memakai format yang berbeda (prototipe memakai ID berawalan d, contoh BRG-d01; Sheets memakai BRG-001). Isi dan jumlahnya sama, ID-nya tidak sama persis.
- Setelah selesai menguji, tekan Hapus Semua Data di Pengaturan untuk kembali kosong. Periksa bahwa Jasa Baku dan Pengaturan (nama bengkel, PIN, URL Apps Script) tidak ikut terhapus.

## Cara Reset

1. Buka Pengaturan.
2. Tekan Hapus Semua Data.
3. Konfirmasi sekali.
4. Periksa Dashboard, Inventaris, Servis, Pemasukan, dan Pengeluaran: semuanya kosong dan menampilkan kalimat penjelas beserta tombol tindakan.
5. Jangan tekan Hapus Semua Data setelah data asli mulai diinput, kecuali memang ingin mengosongkan semuanya.

## Checklist Per Halaman

### Login

- [ ] Buka https://christianelka.github.io/jopat/ dan halaman Login tampil.
- [ ] Masukkan PIN salah: sistem menolak dan tetap di halaman Login.
- [ ] Masukkan PIN 1234 (atau PIN baru bila sudah diganti): masuk ke Dashboard.
- [ ] Tidak ada tulisan yang menyebut siapa pemakainya secara eksplisit di layar Login atau sidebar.

### Dashboard

- [ ] Empat kartu angka tampil: Pemasukan Hari Ini, Pengeluaran Hari Ini, Servis Berjalan, Stok Kritis.
- [ ] Daftar stok kritis tampil dan urut dari stok paling sedikit.
- [ ] Daftar servis berjalan tampil dengan nama pelanggan dan statusnya.
- [ ] Daftar piutang tampil: servis Selesai yang Belum Lunas, lengkap dengan total tagihan dan total semua piutang.
- [ ] Grafik pemasukan 7 hari tampil.
- [ ] Tombol cepat Servis Baru, Stok Masuk, dan Catat Pengeluaran berfungsi.

### Servis / Order Kerja

- [ ] Buat servis baru: isi pelanggan, nomor HP, kendaraan, nomor polisi, keluhan, mekanik.
- [ ] Pilih jasa dari daftar tarif baku. Ubah harganya untuk servis itu. Periksa tarif baku di Pengaturan tidak ikut berubah.
- [ ] Tambah part dari Inventaris. Periksa total tagihan sama dengan total jasa tambah total part.
- [ ] Simpan sebagai Selesai. Periksa stok part berkurang dan nota atau kwitansi keluar dengan status Belum Lunas.
- [ ] Servis Selesai yang Belum Lunas muncul di daftar piutang Dashboard.
- [ ] Tekan Tandai Lunas dan pilih metode bayar Transfer, QRIS, atau Tunai. Periksa satu baris Pemasukan tercipta otomatis dengan jumlah dan metode yang sama, dan piutang berkurang.
- [ ] Cari servis berdasarkan nomor polisi atau nama pelanggan.
- [ ] Status pengerjaan berurutan: Masuk, Dikerjakan, Menunggu Part, Selesai.

### Inventaris

- [ ] Daftar 14 barang tampil lengkap dengan kode, nama, kategori, merek, satuan, stok, stok minimum, harga beli, harga jual, lokasi rak.
- [ ] Cari berdasarkan nama atau kode.
- [ ] Saring per kategori.
- [ ] Tampilkan hanya stok kritis. Periksa Kampas Rem Depan (stok 4) dan Ban Dalam IRC (stok 2) muncul sebagai kritis, dan Lampu Depan LED Osram (stok 0) muncul sebagai habis.
- [ ] Tambah barang baru dan ubah data barang.
- [ ] Angka stok tidak bisa diketik langsung. Stok hanya berubah lewat Stok Masuk, Stok Keluar, dan Servis.
- [ ] Nonaktifkan barang yang tidak dijual lagi. Periksa riwayat lama tetap terbaca.

### Stok Masuk

- [ ] Catat barang masuk dengan nomor nota terisi. Periksa stok bertambah.
- [ ] Catat barang masuk dengan nomor nota dikosongkan. Sistem harus tetap menyimpan.
- [ ] Pembelian yang dibayar tunai membuat baris Pengeluaran otomatis dengan jumlah yang sama.
- [ ] Batalkan entri yang salah. Periksa statusnya menjadi Batal, bukan hilang.

### Stok Keluar

- [ ] Catat part terjual langsung tanpa servis. Periksa stok berkurang dan tidak ada baris Pemasukan otomatis dari entri ini.
- [ ] Catat barang rusak atau hilang dengan alasan yang benar.
- [ ] Coba keluarkan jumlah melebihi stok. Sistem harus menolak dan stok tidak boleh minus.

### Pemasukan

- [ ] Daftar pemasukan tampil. Baris otomatis dari Servis Lunas ada dengan jumlah dan metode yang sama seperti di Servis.
- [ ] Tambah pemasukan manual.
- [ ] Saring per periode dan per metode bayar.
- [ ] Total per hari dan per bulan benar.

### Pengeluaran

- [ ] Daftar pengeluaran tampil per kategori.
- [ ] Tambah pengeluaran manual dengan kategori, keterangan, metode bayar, jumlah, dan penerima.
- [ ] Saring per kategori dan periode.
- [ ] Total per kategori dalam sebulan benar.
- [ ] Baris otomatis dari Stok Masuk ditandai jelas sebagai otomatis.

### Pengaturan

- [ ] Nama bengkel tampil sebagai JPT Garage di semua halaman.
- [ ] Daftar Jasa Baku tampil dan bisa ditambah atau dihapus.
- [ ] Ganti PIN, lalu keluar dan masuk lagi dengan PIN baru.
- [ ] URL Web App Apps Script tersimpan dan Tes Koneksi berhasil.
- [ ] Kode Apps Script bisa disalin.
- [ ] Struktur 8 tab Sheets tampil dengan kolom yang benar.
- [ ] Tombol Isi Data Dummy mengisi semua halaman. Tombol Hapus Semua Data mengosongkan transaksi dan barang, tanpa menghapus Jasa Baku dan Pengaturan.

### Sync Satu Arah (Sedang Dibangun)

- [ ] Tekan Sync ke Sheets. Periksa ringkasan sebelum kirim: baris baru, baris berubah, dan baris yang ada di Sheets tapi tidak ada di web.
- [ ] Sync berhasil. Periksa tanggal dan jam Sync terakhir tampil, dan data di Sheets sama dengan data web.
- [ ] Tekan Sync lagi di hari yang sama. Sistem harus menolak dan menampilkan pesan sudah Sync hari ini, bisa Sync lagi besok.
- [ ] Sync yang gagal atau dibatalkan tidak dihitung sebagai Sync hari itu.
- [ ] Buat conflict antar perangkat (data berbeda di dua perangkat), lalu tekan Sync. Sistem harus berhenti dan menampilkan daftar conflict untuk dipilih manual, bukan menimpa diam-diam.

### Mobile 360px dan Drawer Burger

- [ ] Buka di HP lebar 360px. Tidak ada overflow horizontal.
- [ ] Sidebar tidak terlihat secara default. Tombol burger tampil di kiri topbar.
- [ ] Klik burger: drawer muncul dari kiri dengan semua 8 menu lengkap.
- [ ] Pilih satu menu: drawer menutup dan halaman berpindah.
- [ ] Klik area gelap di luar drawer: drawer menutup.
- [ ] Tabel berubah menjadi kartu. Formulir satu kolom. Tombol mudah ditekan satu jempol.
- [ ] Bottom navigation tidak ada lagi. Bila masih muncul, catat sebagai gagal.

### Desktop

- [ ] Sidebar kiri selalu terlihat di lebar di atas 760px.
- [ ] Semua menu bisa diklik dan status aktif terlihat jelas.
- [ ] Tidak ada overflow horizontal.

## Uji yang Belum Bisa Dilakukan

- Sync satu arah belum selesai dibangun saat dokumen ini ditulis. Checklist Sync di atas hanya bisa diuji setelah build Sync selesai dan kode Apps Script versi 2 ditempel ulang dan di-deploy ulang.
- Tes Koneksi saat ini hanya memeriksa Apps Script merespons. Web tidak otomatis memuat isi Sheets saat dibuka.
