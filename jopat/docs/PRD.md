# PRD - JPT Garage

Dokumen kebutuhan produk. Versi final mengikuti Design Brief versi final 8 Desember 2026. Pemilik: Christian. Bengkel: JPT Garage, bengkel motor.

## Masalah

Bengkel motor mencatat stok sparepart, servis, pemasukan, dan pengeluaran tanpa sistem yang menyatukan semuanya. Akibatnya stok tidak terpantau, piutang pelanggan yang bayar belakangan mudah terlewat, dan pemasukan serta pengeluaran tidak tercatat rapi di satu tempat.

## Pengguna

Hanya dua orang, keduanya membuka semua halaman:

| Pengguna | Tugas harian |
| --- | --- |
| Pemilik | Melihat pemasukan, pengeluaran, stok kritis, daftar piutang, dan laporan bulanan. Bisa input data bila perlu. |
| Istri pemilik | Input servis, terima pembayaran, catat stok masuk dan keluar, catat pengeluaran harian. |

Masuk memakai satu PIN bersama. Tidak ada login terpisah per orang dan tidak ada login mekanik. Status login hanya disimpan di memori halaman, jadi setiap refresh halaman minta PIN lagi. Itu keputusan pemilik 8 Desember 2026 dan sengaja dibiarkan seperti itu.

## Tujuan

1. Satu catatan untuk satu motor yang dikerjakan, dari masuk sampai dibayar lunas.
2. Stok sparepart selalu punya riwayat: kapan masuk, kapan keluar, dan kenapa.
3. Pemasukan tercatat saat uang benar-benar diterima, bukan saat servis selesai.
4. Piutang (servis selesai tapi belum dibayar) selalu terlihat di Dashboard.
5. Sistem gratis: hosting GitHub Pages, database Google Sheets.

## Ruang Lingkup

### MVP (Tahap 1, sudah dibangun)

| Halaman | Fungsi |
| --- | --- |
| Login | Gerbang masuk. Satu kolom PIN, satu tombol Masuk. PIN bersama. Login tidak diingat antar refresh. |
| Dashboard | Ringkasan hari ini: Pemasukan Hari Ini, Pengeluaran Hari Ini, Servis Berjalan, Stok Kritis, daftar stok kritis, daftar servis berjalan, daftar piutang, grafik pemasukan 7 hari, tombol cepat Servis Baru, Stok Masuk, Catat Pengeluaran, tombol Sync ke Sheets, dan status Sync (Tersinkron atau Menunggu Sync). |
| Servis / Order Kerja | Catatan pengerjaan motor: tanggal, pelanggan, nomor HP, kendaraan, nomor polisi, keluhan, mekanik, status pengerjaan (Masuk, Dikerjakan, Menunggu Part, Selesai), status bayar (Belum Lunas, Lunas). Rincian jasa dari daftar tarif baku yang harganya bisa di-custom per servis. Rincian part dari Inventaris. Total tagihan dihitung otomatis (total jasa tambah total part). Nota atau kwitansi keluar saat servis selesai, sebelum dibayar. |
| Inventaris | Daftar sparepart: kode, nama, kategori, merek, satuan, stok, stok minimum, harga beli, harga jual, lokasi rak. Cari berdasarkan nama atau kode, saring per kategori, tampilkan hanya stok kritis. Tambah dan ubah barang. Barang yang tidak dijual lagi dinonaktifkan, bukan dihapus. |
| Stok Masuk | Barang datang dari supplier. Formulir: tanggal, barang, jumlah, harga beli, supplier, nomor nota (boleh kosong), keterangan. Simpan menambah stok otomatis. Pembelian yang dibayar tunai juga membuat baris Pengeluaran otomatis. |
| Stok Keluar | Barang terpakai di luar servis: Terjual, Rusak, Hilang, Koreksi. Formulir: tanggal, barang, jumlah, alasan, keterangan. Simpan mengurangi stok. Sistem menolak bila jumlah keluar melebihi stok. Stok tidak boleh minus. |
| Pemasukan | Semua uang masuk. Baris otomatis dari Servis yang sudah Lunas, plus input manual untuk pemasukan lain. Saring per periode dan metode bayar (Tunai, Transfer, QRIS, Lainnya). |
| Pengeluaran | Semua uang keluar. Kategori: Pembelian Stok, Gaji, Listrik dan Air, Sewa, Peralatan, Transportasi, Konsumsi, Lain-lain. Formulir: tanggal, kategori, keterangan, metode bayar, jumlah, penerima. Saring per kategori dan periode. |
| Pengaturan | URL Web App Apps Script, Tes Koneksi, kode Apps Script, struktur tab Sheets, daftar Jasa Baku, profil bengkel (nama bengkel, ganti PIN), tombol Sync, tombol Isi Data Dummy untuk Review, tombol Hapus Semua Data. |

### Dibangun Setelah MVP (8 Desember 2026)

| Fitur | Status |
| --- | --- |
| Sync otomatis ke Sheets | Selesai, commit `151223d`. Setiap perubahan data dikirim ke Sheets sekitar 2 detik setelah disimpan. Bila internet mati, perubahan mengantre di perangkat dan terkirim sendiri saat internet kembali. Batas 1 kali per hari hanya berlaku untuk Sync manual penuh, bukan untuk kirim otomatis. |
| Tarik Data dari Sheets ke Web | Selesai, commit `7691326`. Tombol utama bila web masih kosong, pilihan ketiga bila web sudah berisi. Tarik yang berhasil dihitung sebagai Sync manual hari itu. |
| Kirim Nota via WhatsApp | Selesai, commit `07a38bb`. Tombol hijau di daftar Servis dan di modal Nota. Membuka WhatsApp lewat wa.me ke nomor pelanggan dengan pesan nota terformat dari data servis sebenarnya. Hanya membuka WhatsApp, tidak mengirim otomatis, tanpa API, server, atau biaya. Kartu Order details WhatsApp Business tidak bisa didorong dari web. |

### Tahap 2 (Belum Dibangun)

| Halaman / Fitur | Status |
| --- | --- |
| Pelanggan dan Kendaraan | Pending. Data pelanggan, motornya, dan riwayat servis tiap motor. |
| Laporan | Pending. Laba kotor per bulan, arus kas per hari, nilai stok, part terlaris, part tidak bergerak. |
| Pengaturan lanjutan | Pending. Pengelolaan kategori, satuan, supplier, dan jasa baku dari halaman sendiri. Saat ini sebagian sudah ada di Pengaturan MVP. |

### Tahap 3 (Bila Perlu)

Peringatan stok kritis otomatis dan arsip data tahun lama. Dibangun hanya bila kebutuhan nyatanya muncul.

## Keputusan Terkunci (8 Desember 2026)

1. Bengkel motor saja. Daftar jasa, kategori, dan satuan part khusus motor.
2. Harga jasa sudah baku, tapi bisa di-custom per servis bila ada tambahan pekerjaan. Tarif baku tidak ikut berubah.
3. Penjualan part rata-rata bersamaan dengan servis. Alasan Terjual di Stok Keluar tidak membuat baris Pemasukan otomatis di MVP.
4. Pemakai hanya pemilik dan istri pemilik, satu PIN bersama. Tidak ada peran terpisah, tidak ada login mekanik.
5. Nota atau kwitansi keluar dulu, pelanggan bayar belakangan via transfer atau QRIS. Servis selesai berstatus Belum Lunas dan tampil di daftar piutang Dashboard. Pemasukan dicatat saat uang diterima, yaitu saat status berubah menjadi Lunas.
6. Nomor nota supplier boleh kosong. Kolom nomor nota di Stok Masuk tidak wajib diisi.
7. Kirim ringkasan tagihan via WhatsApp awalnya ditunda ke Tahap 2. Pada 8 Desember 2026 pemilik menyuruh membangunnya sebagai tombol wa.me (buka WhatsApp, tidak kirim otomatis). Selesai, commit `07a38bb`.
8. Sync berubah dari manual menjadi otomatis tiap ada perubahan (8 Desember 2026, commit `151223d`). Batas 1 kali per hari hanya untuk Sync manual penuh. Kirim otomatis tidak mengurangi jatah itu.
9. Login tidak diingat antar refresh. Setiap refresh halaman minta PIN lagi. Keputusan pemilik 8 Desember 2026, jangan diubah tanpa persetujuan pemilik.

## Alur Utama

### Alur 1: Barang Datang

Pemakai membuka Stok Masuk, memilih barang, mengisi jumlah dan harga beli, lalu simpan. Stok bertambah dan, bila dibayar tunai, pengeluaran pembelian tercatat dalam satu langkah. Nomor nota boleh dikosongkan bila memang tidak ada. Perubahan terkirim otomatis ke Sheets sekitar 2 detik kemudian.

### Alur 2: Kendaraan Dikerjakan, Bayar Belakangan

Servis Baru dibuat, jasa dan part ditambahkan ke rincian. Part mengurangi stok saat servis disimpan sebagai Selesai. Nota atau kwitansi keluar lebih dulu dengan status Belum Lunas, dan servis masuk daftar piutang di Dashboard. Pelanggan membayar lewat transfer atau QRIS, lalu status diubah menjadi Lunas. Saat itulah satu baris Pemasukan tercipta otomatis dengan metode bayarnya. Nota bisa dikirim ke WhatsApp pelanggan lewat tombol Kirim Nota via WhatsApp di daftar Servis atau di modal Nota.

### Alur 3: Tutup Hari

Pemilik membuka Dashboard, memeriksa pemasukan dan pengeluaran hari ini, servis yang masih berjalan, stok kritis, dan piutang yang belum dibayar. Status Sync di Dashboard menunjukkan Tersinkron atau Menunggu Sync bila ada perubahan yang belum terkirim karena internet mati.

## Aturan yang Mengikat Semua Halaman

- Satu kejadian dicatat satu kali, lalu sistem yang menyebarkan dampaknya.
- Angka stok tidak bisa diketik langsung. Stok hanya berubah lewat Stok Masuk, Stok Keluar, dan Servis.
- Baris otomatis (dari Servis atau Stok Masuk) tidak diedit di halaman turunannya. Perbaikan dilakukan di halaman asalnya.
- Setiap penghapusan atau pembatalan meminta konfirmasi sekali. Data lama diubah statusnya menjadi Batal, bukan dihapus permanen dari Sheets.
- Perubahan data tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web. Pengecualian yang sudah terjadi dan tercatat: pembuatan struktur awal, pengisian data dummy atas permintaan pemilik, dan penambahan dua Jasa Baku yang hilang. Jangan jadikan itu izin umum untuk mengedit data operasional langsung di Sheets.

## Kriteria Sukses

- Pemilik bisa membuka Dashboard dan langsung tahu pemasukan hari ini, piutang yang belum dibayar, dan stok yang menipis.
- Satu servis yang selesai dan lunas tercatat benar di tiga tempat: stok part berkurang, nota keluar, dan pemasukan tercatat dengan metode bayar yang benar.
- Stok tidak pernah minus.
- Data web dan Sheets sama setelah pengiriman otomatis berhasil.
- Semua halaman bisa dipakai dari HP, termasuk tombol dan formulir.
