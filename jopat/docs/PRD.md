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
| Login | Gerbang masuk. Perangkat yang belum punya PIN tersimpan membuka alur Buat PIN (PIN baru minimal 4 digit, diisi dua kali dan harus sama) sebelum bisa masuk; perangkat yang sudah punya PIN memakai PIN-nya seperti biasa. Tidak ada PIN bawaan di kode sejak 9 Desember 2026. Login tidak diingat antar refresh. |
| Dashboard | Ringkasan hari ini: Pemasukan Hari Ini, Pengeluaran Hari Ini, Servis Berjalan, Stok Kritis, daftar stok kritis, daftar servis berjalan, daftar piutang, grafik pemasukan 7 hari, tombol cepat Servis Baru, Stok Masuk, Catat Pengeluaran, tombol Sync ke Sheets, dan status Sync (Tersinkron atau Menunggu Sync). |
| Servis / Order Kerja | Catatan pengerjaan motor: tanggal, pelanggan, nomor HP, kendaraan, nomor polisi, keluhan, mekanik, status pengerjaan (Masuk, Dikerjakan, Menunggu Part, Selesai), status bayar (Belum Lunas, Lunas). Rincian jasa dari daftar tarif baku yang harganya bisa di-custom per servis. Rincian part dari Inventaris. Total tagihan dihitung otomatis (total jasa tambah total part). Nota atau kwitansi keluar saat servis selesai, sebelum dibayar. Servis Batal tetap tampil di tabel dengan lencana Batal dan pilihan Batal di filter Status Kerja. Total Piutang menghitung SEMUA servis Belum Lunas, berapa pun status kerjanya. |
| Inventaris | Daftar sparepart: kode, nama, kategori, merek, satuan, stok, stok minimum, harga beli, harga jual, lokasi rak. Cari berdasarkan nama atau kode, saring per kategori, tampilkan hanya stok kritis. Tambah, ubah, dan hapus barang. Hapus hanya boleh bila barang belum pernah dipakai di transaksi apa pun (bila sudah pernah dipakai, sistem menolak dan menyarankan Nonaktifkan). Barang yang tidak dijual lagi dinonaktifkan, bukan dihapus. |
| Stok Masuk | Barang datang dari supplier. Formulir: tanggal, barang, jumlah, harga beli, supplier, nomor nota (boleh kosong), keterangan. Simpan menambah stok otomatis. Pembelian yang dibayar tunai juga membuat baris Pengeluaran otomatis. Ada tombol Ubah: mengubah jumlah/harga/supplier/nota/keterangan membalikkan efek lama (stok, Pengeluaran otomatis, jurnal) lalu menerapkan efek baru; barangnya terkunci dan tidak bisa diganti; baris Batal tidak bisa diubah. Harga beli yang diisi di formulir TIDAK mengubah harga beli master barang. |
| Stok Keluar | Barang terpakai di luar servis: Terjual, Rusak, Hilang, Koreksi. Formulir: tanggal, barang, jumlah, alasan, keterangan. Simpan mengurangi stok. Sistem menolak bila jumlah keluar melebihi stok. Stok tidak boleh minus. Stok Keluar manual dibuatkan jurnal otomatis (Terjual: Harga Pokok Part Terjual 5101 melawan Persediaan Part 1104; alasan lain: Beban Lainnya 5106 melawan 1104), sebesar jumlah × harga beli master. Stok Keluar Terjual tetap TIDAK membuat baris Pemasukan otomatis. |
| Pemasukan | Semua uang masuk. Baris otomatis dari Servis yang sudah Lunas, plus input manual untuk pemasukan lain. Saring per periode dan metode bayar (Tunai, Transfer, QRIS, Lainnya). Baris manual bisa diubah; baris otomatis tetap terkunci. Menghapus baris manual TIDAK menghapus keras: baris ditandai Batal dan jurnalnya dibalik dengan storno. |
| Pengeluaran | Semua uang keluar. Kategori: Pembelian Stok, Gaji, Listrik dan Air, Sewa, Peralatan, Transportasi, Konsumsi, Lain-lain. Formulir: tanggal, kategori, keterangan, metode bayar, jumlah, penerima. Saring per kategori dan periode. Kategori Pembelian Stok tetap otomatis saja dari Stok Masuk dan tidak muncul di pilihan formulir. Baris manual bisa diubah; baris otomatis tetap terkunci. Menghapus baris manual TIDAK menghapus keras: baris ditandai Batal dan jurnalnya dibalik dengan storno. |
| Pembukuan | Bagan Akun, Jurnal Umum, Buku Besar, Neraca Saldo, Laba Rugi, Neraca. Jurnal otomatis diturunkan dari transaksi (servis, stok masuk, stok keluar manual, pemasukan, pengeluaran) dan jurnal manual yang dibuat di perangkat ini. Nomor jurnal (`JU-YYMM-NNN`) ditetapkan sekali saat dibuat dan tidak pernah berubah. Storno mendapat nomornya sendiri. |
| Pengaturan | URL Web App Apps Script, Tes Koneksi, kode Apps Script, struktur tab Sheets, daftar Jasa Baku, profil bengkel (nama bengkel, ganti PIN), tombol Sync, tombol Isi Data Dummy untuk Review, tombol Hapus Semua Data. Bila PIN perangkat belum pernah diganti, tampil peringatan "PIN masih bawaan, ganti demi keamanan." |

### Dibangun Setelah MVP (8 Desember 2026)

| Fitur | Status |
| --- | --- |
| Sync otomatis ke Sheets | Selesai, commit `151223d`. Setiap perubahan data dikirim ke Sheets sekitar 2 detik setelah disimpan. Bila internet mati, perubahan mengantre di perangkat dan terkirim sendiri saat internet kembali. Batas 1 kali per hari hanya berlaku untuk Sync manual penuh, bukan untuk kirim otomatis. |
| Tarik Data dari Sheets ke Web | Selesai, commit `7691326`. Tombol utama bila web masih kosong, pilihan ketiga bila web sudah berisi. Tarik yang berhasil dihitung sebagai Sync manual hari itu. |
| Kirim Nota via WhatsApp | Selesai, commit `07a38bb`. Tombol hijau di daftar Servis dan di modal Nota. Membuka WhatsApp lewat wa.me ke nomor pelanggan dengan pesan nota terformat dari data servis sebenarnya. Hanya membuka WhatsApp, tidak mengirim otomatis, tanpa API, server, atau biaya. Kartu Order details WhatsApp Business tidak bisa didorong dari web. |

### Perbaikan QA Jilid 1 (9 Desember 2026)

QA jilid 1 selesai: 237 kasus, Lulus 184, Gagal 12, Tidak Dapat Diuji 41. Semua temuan diperbaiki dalam 19 commit (F3–F21) selagi pemilik tidur, atas perintah "gas". Rincian tiap perbaikan, hasil verifikasi, dan yang masih perlu verifikasi live ada di `~/workspace/your_files/qa-jpt-garage/FIX-LOG.md`.

| Perbaikan | Commit |
| --- | --- |
| Akun yang sudah dipakai tidak menampilkan tombol Hapus | `961e72a` |
| Aturan Tom Select seragam (pilihan kurang dari 5 jadi select biasa) | `8a805dc` |
| Judul dan tombol modal menempel saat isi di-scroll | `64144a2` |
| Stok Masuk tidak lagi mengubah harga beli master | `8f75cd9` |
| Tombstone hapus sampai ke Sheets + counter ID persisten + ID baru aman terhadap Sheets | `733e144` |
| Nomor jurnal dibekukan sekali dan disimpan persisten | `eaaeecc` |
| Total Piutang menghitung semua servis Belum Lunas | `b71f019`, `1987851` |
| Servis Batal tampil di tabel + pilihan Batal di filter | `924e975` |
| Tombol Hapus Inventaris (tolak bila pernah dipakai) + tombstone Hapus Mekanik | `66d29ef` |
| Tombol Ubah Stok Masuk (balikkan efek lama, terapkan efek baru) | `0000fda` |
| Tombol Ubah Pemasukan manual | `8b2029d` |
| Tombol Ubah Pengeluaran manual | `ae5b6a2` |
| Hapus Pemasukan/Pengeluaran manual jadi Batal + storno | `840109a` |
| Jurnal otomatis Stok Keluar manual | `c4b69dd` |
| PIN bawaan dihapus dari kode + alur Buat PIN | `b24b7ab` |
| Perbandingan isi banner + pratinjau (abaikan jurnal dan tombstone) | `b262fab` |
| Jeda Sync otomatis selama pratinjau Tarik Ulang | `4f0005c` |
| Pratinjau: servis satu kesatuan + jurnal tidak pernah diimpor | `9427968` |
| Modal Sync Wajib + diagnosis saat aplikasi dibuka | `7bd2573` |
| Dokumentasi diperbarui (dokumen ini) | commit 📄 F22 |

### Tahap 2 (Belum Dibangun)

| Halaman / Fitur | Status |
| --- | --- |
| Pelanggan dan Kendaraan | Pending. Data pelanggan, motornya, dan riwayat servis tiap motor. |
| Laporan | Pending. Laba kotor per bulan, arus kas per hari, nilai stok, part terlaris, part tidak bergerak. |
| Pengaturan lanjutan | Pending. Pengelolaan kategori, satuan, supplier, dan jasa baku dari halaman sendiri. Saat ini sebagian sudah ada di Pengaturan MVP. |

### Tahap 3 (Bila Perlu)

Peringatan stok kritis otomatis dan arsip data tahun lama. Dibangun hanya bila kebutuhan nyatanya muncul.

## Keputusan Terkunci (8 Desember 2026, ditambah 9 Desember 2026)

1. Bengkel motor saja. Daftar jasa, kategori, dan satuan part khusus motor.
2. Harga jasa sudah baku, tapi bisa di-custom per servis bila ada tambahan pekerjaan. Tarif baku tidak ikut berubah.
3. Penjualan part rata-rata bersamaan dengan servis. Alasan Terjual di Stok Keluar tidak membuat baris Pemasukan otomatis di MVP.
4. Pemakai hanya pemilik dan istri pemilik, satu PIN bersama. Tidak ada peran terpisah, tidak ada login mekanik.
5. Nota atau kwitansi keluar dulu, pelanggan bayar belakangan via transfer atau QRIS. Servis selesai berstatus Belum Lunas dan tampil di daftar piutang Dashboard. Pemasukan dicatat saat uang diterima, yaitu saat status berubah menjadi Lunas.
6. Nomor nota supplier boleh kosong. Kolom nomor nota di Stok Masuk tidak wajib diisi.
7. Kirim ringkasan tagihan via WhatsApp awalnya ditunda ke Tahap 2. Pada 8 Desember 2026 pemilik menyuruh membangunnya sebagai tombol wa.me (buka WhatsApp, tidak kirim otomatis). Selesai, commit `07a38bb`.
8. Sync berubah dari manual menjadi otomatis tiap ada perubahan (8 Desember 2026, commit `151223d`). Batas 1 kali per hari hanya untuk Sync manual penuh. Kirim otomatis tidak mengurangi jatah itu.
9. Login tidak diingat antar refresh. Setiap refresh halaman minta PIN lagi. Keputusan pemilik 8 Desember 2026, jangan diubah tanpa persetujuan pemilik.
10. Tidak ada PIN bawaan di kode sejak 9 Desember 2026 (commit `b24b7ab`): perangkat baru membuat PIN sendiri (minimal 4 digit) sebelum bisa masuk; perangkat yang sudah punya PIN tetap memakai PIN-nya.
11. Hapus baris dicatat tombstone dan sampai ke Sheets (Batal atau nonaktif); ID tidak pernah dipakai ulang (counter persisten per jenis).
12. Nomor jurnal (`JU-YYMM-NNN`) ditetapkan sekali saat dibuat dan disimpan persisten; tidak pernah dihitung ulang.
13. Setiap aplikasi dibuka sesudah login, muncul Modal Sync Wajib yang tidak bisa ditutup sampai data sama atau Sync/Tarik berhasil; bila Sheets tidak terjangkau, modal mendiagnosis penyebabnya. Pengecualian penutup hanya untuk mode lokal tanpa URL (masih menunggu konfirmasi pemilik).
14. Pratinjau Tarik Ulang: servis dan rinciannya satu kesatuan pilihan; baris jurnal tidak pernah diimpor lewat pratinjau; perbandingan isi mengabaikan tab jurnal dan baris tombstone; Sync otomatis dijeda selama pratinjau terbuka.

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
- Setiap penghapusan atau pembatalan meminta konfirmasi sekali. Data lama diubah statusnya menjadi Batal, bukan dihapus permanen dari Sheets. Menghapus baris manual Pemasukan atau Pengeluaran menandai baris itu Batal dan membalik jurnalnya dengan storno; baris Batal tidak dihitung di total mana pun.
- Stok Keluar manual dibuatkan jurnal otomatis (Terjual: 5101/1104; alasan lain: 5106/1104). Stok Keluar yang terhubung ke servis tidak dijurnal sendiri karena HPP-nya sudah ada di jurnal servis.
- Di pratinjau Tarik Ulang, satu servis beserta seluruh rinciannya diperlakukan sebagai satu kesatuan: pilihan Pakai Sheets atau Pakai Perangkat Ini pada satu servis berlaku untuk semua rinciannya. Baris jurnal tidak pernah diimpor lewat pratinjau.
- Perubahan data tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web. Pengecualian yang sudah terjadi dan tercatat: pembuatan struktur awal, pengisian data dummy atas permintaan pemilik, dan penambahan dua Jasa Baku yang hilang. Jangan jadikan itu izin umum untuk mengedit data operasional langsung di Sheets.

## Kriteria Sukses

- Pemilik bisa membuka Dashboard dan langsung tahu pemasukan hari ini, piutang yang belum dibayar, dan stok yang menipis.
- Satu servis yang selesai dan lunas tercatat benar di tiga tempat: stok part berkurang, nota keluar, dan pemasukan tercatat dengan metode bayar yang benar.
- Stok tidak pernah minus.
- Data web dan Sheets sama setelah pengiriman otomatis berhasil.
- Semua halaman bisa dipakai dari HP, termasuk tombol dan formulir.
