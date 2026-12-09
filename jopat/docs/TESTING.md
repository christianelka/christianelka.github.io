# TESTING - JPT Garage

Pengujian dilakukan manual, karena aplikasi ini satu file HTML tanpa test otomatis. Uji di HP (lebar 360px) dan di laptop. Catat hasil tiap uji: lolos atau gagal, dan langkah yang gagal.

## Dataset Test: Data Dummy untuk Review

- Jangan uji dengan data asli sebelum sistem siap dipakai. Pakai tombol Isi Data Dummy di Pengaturan.
- Isi dataset: 14 barang, 6 servis SRV-2601 sampai SRV-2606 tanggal 2 sampai 8 Desember 2026, 3 stok masuk, 6 stok keluar, 8 pemasukan, 8 pengeluaran.
- Dataset ini ada di dua tempat dengan isi dan ID yang sama persis: di Google Sheets dan di tombol Isi Data Dummy prototipe. ID-nya sudah disamakan, contoh `BRG-001`, `SRV-2601`, `SM-101`, `SK-SRV-2601-1`, `PM-101`, `PG-101`. Perbandingan Sync berdasarkan ID sekarang menghasilkan 0 perbedaan untuk dataset yang sama.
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
- [ ] Masukkan PIN perangkat (perangkat baru membuka alur Buat PIN, bukan halaman Masuk): masuk ke Dashboard.
- [ ] Muat ulang halaman: sistem minta PIN lagi. Itu keputusan pemilik, bukan bug.
- [ ] Tidak ada tulisan yang menyebut siapa pemakainya secara eksplisit di layar Login atau sidebar.

### Dashboard

- [ ] Empat kartu angka tampil: Pemasukan Hari Ini, Pengeluaran Hari Ini, Servis Berjalan, Stok Kritis.
- [ ] Daftar stok kritis tampil dan urut dari stok paling sedikit.
- [ ] Daftar servis berjalan tampil dengan nama pelanggan dan statusnya.
- [ ] Daftar piutang tampil: servis Selesai yang Belum Lunas, lengkap dengan total tagihan dan total semua piutang.
- [ ] Grafik pemasukan 7 hari tampil.
- [ ] Tombol cepat Servis Baru, Stok Masuk, dan Catat Pengeluaran berfungsi.
- [ ] Status Sync tampil: Tersinkron dengan waktu terakhir, atau Menunggu Sync bila ada perubahan yang belum terkirim.

### Servis / Order Kerja

- [ ] Buat servis baru: isi pelanggan, nomor HP, kendaraan, nomor polisi, keluhan, mekanik.
- [ ] Pilih jasa dari daftar tarif baku. Ubah harganya untuk servis itu. Periksa tarif baku di Pengaturan tidak ikut berubah.
- [ ] Tambah part dari Inventaris. Periksa total tagihan sama dengan total jasa tambah total part.
- [ ] Simpan sebagai Selesai. Periksa stok part berkurang dan nota atau kwitansi keluar dengan status Belum Lunas.
- [ ] Servis Selesai yang Belum Lunas muncul di daftar piutang Dashboard.
- [ ] Tekan Tandai Lunas dan pilih metode bayar Transfer, QRIS, atau Tunai. Periksa satu baris Pemasukan tercipta otomatis dengan jumlah dan metode yang sama, dan piutang berkurang.
- [ ] Cari servis berdasarkan nomor polisi atau nama pelanggan.
- [ ] Status pengerjaan berurutan: Masuk, Dikerjakan, Menunggu Part, Selesai.

### Kirim Nota via WhatsApp

- [ ] Buka daftar Servis. Tombol Kirim Nota via WhatsApp tampil di samping tombol Nota tiap baris.
- [ ] Buka modal Nota satu servis. Tombol yang sama tampil di bawah modal.
- [ ] Tekan tombol untuk servis yang nomor HP-nya terisi. WhatsApp terbuka ke nomor pelanggan itu, dengan pesan nota yang sudah terisi: nama bengkel, kode servis, pelanggan, motor dan nomor polisi, keluhan, rincian jasa dan part, Total Jasa, Total Part, Total Tagihan, Status Servis, dan Status Bayar.
- [ ] Periksa nomor HP dinormalisasi: `08xx` menjadi `62xx` di tautan wa.me.
- [ ] Periksa pesan untuk servis Belum Lunas berisi baris silakan bayar via Transfer atau QRIS, dan untuk servis Lunas berisi metode bayarnya.
- [ ] Tekan tombol untuk servis yang nomor HP-nya kosong. Sistem menampilkan pesan isi nomor HP dulu, dengan tombol ke formulir servis itu.
- [ ] Periksa data servis tidak berubah setelah tombol ditekan, dan pesan tidak terkirim sendiri tanpa ditekan kirim di WhatsApp.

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
- [ ] Daftar Jasa Baku tampil dan bisa ditambah atau dihapus. Periksa ada 14 item, termasuk Stel Klep Rp45.000 dan Cuci Motor Rp15.000.
- [ ] Ganti PIN, lalu keluar dan masuk lagi dengan PIN baru.
- [ ] URL Web App Apps Script tersimpan dan Tes Koneksi berhasil.
- [ ] Kode Apps Script bisa disalin.
- [ ] Struktur 12 tab Sheets tampil dengan kolom yang benar.
- [ ] Tombol Isi Data Dummy mengisi semua halaman. Tombol Hapus Semua Data mengosongkan transaksi dan barang, tanpa menghapus Jasa Baku dan Pengaturan.
- [ ] Peringatan mode otomatis tampil di Pengaturan: bila dua perangkat mengubah data yang sama, yang terakhir disimpan yang dipakai.

### Sync Otomatis

- [ ] Tambah satu barang baru. Tunggu sekitar 2 detik. Periksa status menjadi Tersinkron dan baris itu muncul di Sheets.
- [ ] Ubah satu servis, lalu hapus satu pemasukan manual. Periksa perubahan terkirim tanpa menekan tombol Sync.
- [ ] Matikan internet, tambah satu pengeluaran, lalu nyalakan internet lagi. Periksa status sempat Menunggu Sync dengan jumlah perubahan yang belum terkirim, lalu berubah menjadi Tersinkron dan baris itu muncul di Sheets.
- [ ] Periksa kirim otomatis tidak mengurangi jatah Sync manual hari itu: setelah kirim otomatis berhasil, tombol Sync manual masih bisa dipakai.
- [ ] Periksa tanggal di ringkasan dan daftar tidak pernah tampil Invalid Date. Tanggal kosong tampil sebagai strip.

### Sync Manual dan Tarik Data

- [ ] Tekan Sync ke Sheets. Periksa ringkasan sebelum kirim: baris baru, baris berubah, dan baris yang ada di Sheets tapi tidak ada di web.
- [ ] Sync manual berhasil. Periksa tanggal dan jam Sync terakhir tampil, dan data di Sheets sama dengan data web.
- [ ] Tekan Sync manual lagi di hari yang sama. Sistem harus menolak dan menampilkan pesan sudah Sync hari ini, bisa Sync lagi besok. Periksa kirim otomatis tetap jalan walau Sync manual sudah dipakai.
- [ ] Sync manual yang gagal atau dibatalkan tidak dihitung sebagai Sync hari itu.
- [ ] Kosongkan web dengan Hapus Semua Data, lalu tekan Sync. Periksa tombol Tarik Data dari Sheets ke Web menjadi tombol utama. Tekan tombol itu. Periksa 57 baris dummy masuk ke web (14 barang, 3 stok masuk, 6 stok keluar, 6 servis, 12 rincian servis, 8 pemasukan, 8 pengeluaran), lalu Dashboard tampil dengan data terisi.
- [ ] Tekan Sync manual setelah Tarik Data berhasil di hari yang sama. Sistem harus menolak, karena Tarik Data dihitung sebagai Sync manual hari itu.
- [ ] Buat conflict antar perangkat (data berbeda di dua perangkat), lalu tekan Sync. Sistem harus berhenti dan menampilkan tiga pilihan (Lanjutkan Pakai Data Web, Batalkan Sync, Tarik Data dari Sheets), bukan menimpa diam-diam.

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

## Daftar Uji Perbaikan QA Jilid 1 (9 Desember 2026)

QA jilid 1 selesai: 237 kasus, Lulus 184, Gagal 12, Tidak Dapat Diuji 41. Semua temuan diperbaiki dalam 19 commit (F3–F21) dan diverifikasi dengan harness Node atas fungsi asli (rincian di `~/workspace/your_files/qa-jpt-garage/FIX-LOG.md`). Daftar uji di bawah ini adalah yang harus dicek live oleh pemilik untuk tiap perbaikan.

### Buat PIN Perangkat Baru

- [ ] Buka aplikasi di perangkat atau browser yang belum pernah dipakai: halaman Buat PIN muncul (bukan halaman Masuk).
- [ ] Buat PIN 2 digit: ditolak. Buat PIN dengan dua isian berbeda: ditolak. Buat PIN 4 digit yang sama dua kali: berhasil dan langsung masuk.
- [ ] Muat ulang halaman: sistem minta PIN yang baru dibuat, bukan Buat PIN lagi.
- [ ] Buka Pengaturan di perangkat lama yang PIN-nya belum pernah diganti: peringatan "PIN masih bawaan, ganti demi keamanan." tampil. Ganti PIN, peringatan hilang.

### Ubah dan Hapus

- [ ] Ubah Stok Masuk tunai menjadi utang: stok benar, Pengeluaran otomatis lama Batal, tidak ada Pengeluaran baru, Jurnal Umum mengkredit 2101.
- [ ] Ubah Stok Masuk dengan jumlah baru melebihi stok: ditolak dan tidak ada data yang berubah.
- [ ] Ubah Pemasukan manual dan Ubah Pengeluaran manual: nilai baru tampil di Jurnal Umum dan Buku Besar, nilai lama tidak tertinggal, ID dan nomor jurnal tidak berubah.
- [ ] Baris otomatis (Pemasukan dari servis, Pengeluaran dari Stok Masuk) tidak punya tombol Ubah atau Hapus.
- [ ] Hapus Pemasukan manual dan Hapus Pengeluaran manual: baris tetap ada dengan status Batal, Jurnal Umum menampilkan asal dan storno yang saling meniadakan, total bulan tidak menghitung baris Batal, Sheets menerima status Batal setelah Sync.
- [ ] Hapus barang Inventaris yang belum pernah dipakai: baris hilang di web dan menjadi nonaktif di Sheets setelah Sync. Hapus barang yang pernah dipakai: ditolak dengan pesan yang menyarankan Nonaktifkan.
- [ ] Akun yang sudah dipakai di jurnal atau Saldo Awalnya tidak nol tidak menampilkan tombol Hapus.

### Jurnal dan Piutang

- [ ] Stok Keluar manual Terjual: Jurnal Umum menampilkan debit 5101 dan kredit 1104 sebesar jumlah × harga beli. Alasan Rusak: debit 5106 dan kredit 1104. Stok Keluar yang terhubung ke servis tidak membuat jurnal sendiri.
- [ ] Total Piutang di Dashboard sama dengan daftar piutang, termasuk servis Belum Lunas yang status kerjanya belum Selesai.
- [ ] Servis Batal tampil di tabel dengan lencana Batal dan bisa dipilih di filter Status Kerja.
- [ ] Nomor jurnal (`JU-YYMM-NNN`) tidak berubah saat transaksi baru ditambahkan; buka Jurnal Umum dua kali dan bandingkan. Periksa juga nomor yang sama tampil di tab jurnal Sheets.

### Pratinjau, Banner, dan Modal Sync Wajib

- [ ] Edit data di web, lalu segera Tarik Ulang: pratinjau menampilkan baris beda (bukan "Data sudah sama").
- [ ] Edit data selama pratinjau terbuka: perubahan mengantre dan terkirim setelah pratinjau ditutup.
- [ ] Tarik Ulang saat data sudah sama: tampil "Data sudah sama, tidak ada yang perlu ditarik" (tidak ada lagi 35 baris jurnal yatim).
- [ ] Banner "Data di Sheets Lebih Baru" tidak muncul sendiri setelah Sync otomatis perangkat ini.
- [ ] Tarik Ulang servis yang beda di dua perangkat: pilihan header dan rincian bergerak bersama (satu kesatuan), hasil gabungan utuh dari satu sisi, tidak ada duplikat jurnal manual.
- [ ] Buka aplikasi sesudah login: Modal Sync Wajib muncul dan tidak bisa ditutup dengan X atau klik backdrop. Bila data beda, tekan satu-satunya tombol merah Sync ke Sheets, lalu Terapkan Pilihan di pratinjau. Bila data sudah sama, tekan Lanjutkan. Modal tertutup setelah data sama.
- [ ] Matikan internet lalu buka aplikasi yang sudah terbuka: modal menampilkan diagnosis yang jelas dengan tombol Coba Lagi dan Buka Pengaturan.

## Uji yang Belum Dilakukan Live

Yang di bawah ini sudah dibangun dan sudah diuji di sumber atau di sandbox oleh pembangun, tapi belum diuji langsung oleh pemilik di HP atau laptopnya. Jangan tulis lolos sebelum pemilik melaporkan hasilnya.

- Tarik 57 baris dummy dari Sheets ke web kosong, lalu periksa semua halaman terisi benar.
- Sync otomatis end-to-end: tambah, ubah, dan hapus data di web, lalu periksa Sheets berubah tanpa menekan tombol Sync, termasuk saat internet sempat mati.
- Tombol Kirim Nota via WhatsApp live: tekan untuk satu servis, periksa WhatsApp terbuka ke nomor pelanggan yang benar dengan pesan nota yang benar.
- Periksa kode Apps Script terbaru (penanda `last_auto_sync` terpisah) sudah ditempel ulang dan di-deploy ulang, atau catat bila masih memakai kode lama.
- Periksa drawer burger di HP pemilik setelah commit `b665ecb`.
- Periksa data dummy sudah dihapus dari perangkat pemilik sebelum data asli dipakai.
- Periksa pemilik sudah mengganti PIN di perangkatnya sendiri lewat Pengaturan (peringatan "PIN masih bawaan" hilang setelah diganti).
