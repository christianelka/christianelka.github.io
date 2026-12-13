# Penawaran Sistem Les Musik

Dokumen penawaran tiga jalur pengembangan sistem operasional tempat les musik.

Tanggal: 14 Desember 2026

## 1. Latar Belakang

Tempat les musik membutuhkan satu sistem untuk mencatat siswa, guru, program, jadwal, absensi, kredit kelas pengganti dan paket, tagihan SPP, pembayaran, pemasukan, pengeluaran, honor guru, serta calon siswa trial.

Prototipe sistem sudah dibuat dan dapat dicoba pada alamat berikut:

https://christianelka.github.io/kursus/

Prototipe mempunyai dua tingkat PIN. PIN prototipe hanya Mode Baca Saja, sehingga sistem hanya bisa dilihat dan belum bisa menulis data, dan pengaturan sync disembunyikan. PIN pemilik membuka semua akses.

Dokumen ini menawarkan tiga jalur untuk memakai sistem tersebut:

- **Opsi A, Sistem Saat Ini**: web statis, Google Sheets, dan Apps Script. Ringan, cepat dipakai, biaya operasional hampir nol, tetapi belum ada akun per orang.
- **Jalur Tengah, Database Gratis**: tampilan web tetap di hosting statis gratis, database dan akun memakai layanan database gratis. Akun Public, Siswa, Guru, dan Admin bisa dibuat sungguhan tanpa biaya hosting dan domain bulanan, selama pemakaian masih di dalam kuota gratis penyedia.
- **Opsi B, Hosting dan Framework**: aplikasi web proper di hosting atau VPS dengan framework, database, akun per pengguna, dan domain sendiri. Paling terkendali untuk jangka panjang, dengan biaya domain dan server berkala.

## 2. Fitur yang Sudah Ada pada Prototipe

Yang ada saat ini adalah prototipe untuk membuktikan alur sistem, bukan batas akhir fiturnya. **Ketiga jalur sama-sama masih bisa dikembangkan fiturnya sesuai permintaan**, misalnya laporan khusus, alur persetujuan, pengingat otomatis, atau modul baru mengikuti cara kerja tempat les. Fitur tambahan dihitung sebagai ruang lingkup baru dan estimasinya disampaikan tertulis sebelum dikerjakan.

Ketiga jalur memakai rancangan fitur dasar yang sama:

- Dashboard ringkasan siswa aktif, les hari ini, piutang, pemasukan, pengeluaran, kredit pengganti, dan paket hampir habis.
- Data keluarga, siswa, status aktif, cuti, dan berhenti, level atau grade, dan jalur ujian.
- Data guru dan tarif honor per sesi.
- Program dan tarif untuk SPP bulanan dan paket pertemuan.
- Enrollment siswa dengan pemeriksaan bentrok guru, ruangan, dan siswa.
- Generator sesi bulanan yang aman dijalankan ulang tanpa membuat jadwal dobel.
- Absensi hadir, terlambat, izin, sakit, alpa, batal guru, dan batal libur, lengkap dengan catatan les.
- Kredit paket dan kelas pengganti dengan riwayat ledger, batas kredit, dan masa kedaluwarsa.
- Tagihan SPP per keluarga, tagihan manual, diskon kakak beradik, pembayaran sebagian, dan piutang.
- Tombol WhatsApp untuk tagihan, kwitansi, dan tindak lanjut trial.
- Pemasukan, pengeluaran, dan rekap honor guru per periode.
- Trial dan calon siswa sampai menjadi siswa.
- Pengaturan kebijakan tempat les dan hari libur.

### Contoh Tampilan Prototipe

Berikut contoh tampilan prototipe dengan data dummy, bukan data siswa asli.

![Contoh halaman Dashboard prototipe dengan data dummy](gambar/contoh-dashboard.jpg)

![Contoh halaman Jadwal dan Sesi tampilan Mingguan prototipe dengan data dummy](gambar/contoh-jadwal.jpg)

![Contoh detail jadwal Harian, Sesi, Guru, dan Murid prototipe dengan data dummy](gambar/contoh-jadwal-harian.jpg)

![Contoh halaman Siswa dan Keluarga prototipe dengan data dummy](gambar/contoh-siswa.jpg)

## 3. Opsi A, Sistem Saat Ini

### Cara Kerja

Sistem berupa satu halaman web yang dibuka dari browser HP dan laptop. Data disimpan di Google Sheets sebagai database, dan Google Apps Script menjadi perantara baca tulis data.

### Kelebihan

- Biaya operasional hampir nol, tidak ada biaya hosting bulanan.
- Cepat dipakai, prototipe sudah berjalan dan terhubung ke Sheets.
- Data mudah dilihat pemilik di Google Sheets.
- Cocok untuk satu tempat les dengan pemilik dan admin yang sama.
- Perawatan ringan, tidak perlu mengelola server.

### Batasan

- **Penting soal akun dan 4 level akses:** Opsi A tidak mempunyai akun per orang. Aksesnya memakai PIN pemilik untuk akses penuh dan PIN prototipe untuk Mode Baca Saja. Empat level Public, Siswa, Guru, dan Admin dengan akun masing-masing **tidak aman dikerjakan di Opsi A versi Google Sheets**, karena PIN bersama tidak bisa membedakan guru satu dengan guru lain, dan siswa tidak bisa dibatasi hanya melihat datanya sendiri secara sungguhan. Bila 4 level dengan akun pribadi adalah kebutuhan utama, pilih Jalur Tengah atau Opsi B.
- Guru dan orang tua belum bisa masuk dengan akun sendiri.
- Keamanan bergantung pada PIN, Token Sync, dan akun Google pemilik. PIN 4 digit adalah kunci pintu depan prototipe, bukan pengganti akun dan kata sandi server.
- Google Sheets bukan database aplikasi, sehingga jumlah data besar dan banyak pengguna bersamaan akan terasa lambat.
- Riwayat perubahan terbatas, belum ada hak akses berbeda untuk pemilik, admin, guru, dan orang tua.
- Alamat sistem memakai domain GitHub Pages, bukan domain usaha sendiri. Gambaran alamatnya misalnya doremi.github.io atau doremi-solo.github.io, tergantung ketersediaan nama alamatnya.

### Batasan Fitur Bila Memilih Opsi A

| Fitur | Keadaan |
| --- | --- |
| Dashboard ringkasan dan piutang | Bisa |
| Data keluarga, siswa, guru, program, dan tarif | Bisa |
| Promo program berupa nominal | Bisa |
| Enrollment dengan pemeriksaan bentrok guru, ruangan, siswa | Bisa |
| Generator jadwal dan sesi bulanan | Bisa |
| Absensi oleh admin | Bisa |
| Absensi oleh guru dari akun sendiri | Tidak aman, PIN bersama |
| Feedback atau catatan les dari guru | Terbatas, atas nama PIN bersama |
| Bukti foto atau video tiap sesi | Tidak disarankan, akses per orang tua tidak bisa dibatasi |
| Kredit paket dan kelas pengganti | Bisa |
| Plot ulang siswa izin ke hari, guru, dan jam lain | Bisa, dikerjakan admin |
| Honor guru, guru asal tidak dibayar saat siswa izin, tarif mengikuti guru pengganti | Bisa |
| Tagihan SPP, pembayaran sebagian, dan piutang | Bisa |
| WhatsApp tagihan, kwitansi, honor, dan reminder | Bisa manual, admin menekan kirim |
| Pemasukan dan pengeluaran | Bisa |
| Trial dan calon siswa | Bisa |
| Form pendaftaran calon siswa untuk publik | Terbatas, perlindungan sederhana dan cek manual |
| Halaman pengumuman | Terbatas, penonton dibedakan PIN |
| Cuti siswa dengan rentang waktu dan reminder | Bisa |
| Empat level Public, Siswa, Guru, Admin | Tidak aman, hanya PIN per peran |
| Siswa hanya melihat data dan tagihannya sendiri | Tidak bisa dibatasi sungguhan |
| Upload foto atau video ke Google Drive | Terbatas, lambat dan akses dijaga manual |
| Database JSON | Tidak mengubah keamanan |
| Pembayaran online atau QRIS otomatis | Tidak termasuk |
| Pengingat WhatsApp otomatis tanpa ditekan | Tidak termasuk |
| Banyak pengguna memakai bersamaan | Terbatas, Sheets dapat tertimpa dan lambat |
| Backup data | Mengandalkan Google Sheets |
| Domain usaha sendiri | Tidak, memakai GitHub Pages, misalnya doremi.github.io atau doremi-solo.github.io tergantung ketersediaan alamat |
| Laporan lanjutan dan ekspor khusus | Terbatas, mengikuti data Sheets |
| Cabang tambahan | Terbatas |
| Aplikasi Android atau iOS khusus | Tidak termasuk |

Kesimpulannya, Opsi A kuat untuk operasional pemilik dan admin: dashboard, data siswa dan guru, jadwal, absensi oleh admin, plot ulang, promo nominal, tagihan, honor, cuti berentang, dan pengingat WhatsApp manual. Fitur yang melibatkan akun pribadi guru dan siswa, bukti video tiap sesi, dan pembatasan data per orang adalah wilayah Jalur Tengah atau Opsi B.

### Cocok Untuk

Tempat les yang ingin segera rapi tanpa biaya bulanan, jumlah siswa masih puluhan, dan yang mengoperasikan sistem hanya pemilik atau satu admin tepercaya.

### Estimasi Waktu

Sistem sudah jadi. Penyesuaian nama tempat, program, tarif, ruangan, dan kebijakan diperkirakan 3 sampai 7 hari kerja, dihitung sejak kesepakatan ditandatangani, pembayaran awal atau DP diterima, dan data awal diterima.

## 4. Jalur Tengah, Database Gratis Tanpa Biaya Bulanan

### Cara Kerja

Tampilan web tetap berupa halaman statis di hosting gratis, sehingga tidak ada biaya hosting dan domain bulanan. Yang berubah adalah fondasi datanya: Google Sheets diganti layanan database gratis, misalnya Supabase, lengkap dengan sistem akun dan aturan akses per peran.

Dengan fondasi ini, empat level akses bisa dibuat sungguhan:

- **Public** hanya melihat halaman depan, program dan promo, serta form pendaftaran calon siswa.
- **Siswa** masuk dengan akun sendiri dan hanya melihat jadwal, pengumuman, feedback les, dan tagihannya sendiri.
- **Guru** masuk dengan akun sendiri, melihat jadwalnya, mengabsen siswa, menulis feedback, dan mengunggah bukti foto atau video les.
- **Admin** mengakses semua halaman, termasuk pengaturan, keuangan, honor guru, dan plot ulang jadwal siswa yang izin.

### Kelebihan

- Tidak ada biaya hosting dan domain bulanan selama pemakaian di dalam kuota gratis penyedia.
- Akun per orang dengan kata sandi masing-masing, bukan PIN bersama.
- Siswa dibatasi hanya melihat datanya sendiri, guru hanya melihat jadwal dan siswanya.
- Absensi oleh guru, feedback, dan bukti video tiap sesi bisa dikerjakan dengan aman.
- Database aplikasi sungguhan, lebih cepat dan lebih rapi daripada spreadsheet.

### Batasan

- Kuota gratis penyedia ada batasnya. Sebagai gambaran per Desember 2026, paket gratis Supabase memberi database 500 MB, ruang simpan file 1 GB, transfer data 5 GB per bulan, dan akun sampai 50.000 pengguna aktif per bulan. Database 500 MB sangat cukup untuk data siswa, jadwal, tagihan, dan honor puluhan sampai ratusan siswa. Pemakai ruang terbesar adalah video bukti les: video 1 menit dari HP kira-kira 10 sampai 30 MB, sehingga ruang 1 GB menampung kira-kira 35 sampai 100 video. Karena itu video dibatasi durasi dan ukurannya, dikompres sebelum disimpan, dan video lama dihapus atau diarsipkan sesudah masa simpan yang disepakati, misalnya 30 sampai 60 hari, supaya pemakaian tetap di dalam kuota gratis. Angka kuota adalah kebijakan penyedia dan dapat berubah.
- Proyek gratis dapat berhenti sementara bila sekitar satu minggu tidak ada aktivitas, misalnya selama libur panjang, dan perlu diaktifkan kembali. Data tidak hilang selama masa berhenti sementara itu.
- Backup otomatis terbatas pada paket gratis, sehingga backup berkala tetap perlu dijadwalkan.
- Alamat sistem memakai alamat hosting statis gratis, misalnya doremi.github.io atau doremi-solo.github.io tergantung ketersediaan nama alamatnya, bukan domain usaha sendiri, kecuali pemilik membeli domain sendiri nanti.
- Kebijakan kuota gratis adalah keputusan penyedia dan dapat berubah. Bila kuota terlampaui, pilihan berikutnya adalah naik paket penyedia atau pindah ke Opsi B, dan data dapat dipindahkan.

### Batasan Fitur Bila Memilih Jalur Tengah

| Fitur | Keadaan |
| --- | --- |
| Dashboard ringkasan dan piutang | Bisa |
| Data keluarga, siswa, guru, program, dan tarif | Bisa |
| Promo program berupa nominal | Bisa |
| Enrollment dengan pemeriksaan bentrok guru, ruangan, siswa | Bisa |
| Generator jadwal dan sesi bulanan | Bisa |
| Absensi oleh admin | Bisa |
| Absensi oleh guru dari akun sendiri | Bisa |
| Feedback atau catatan les dari guru | Bisa, atas nama guru |
| Bukti foto atau video tiap sesi | Bisa, dibatasi ukuran dan masa simpan video |
| Kredit paket dan kelas pengganti | Bisa |
| Plot ulang siswa izin ke hari, guru, dan jam lain | Bisa |
| Honor guru, guru asal tidak dibayar saat siswa izin, tarif mengikuti guru pengganti | Bisa |
| Tagihan SPP, pembayaran sebagian, dan piutang | Bisa |
| WhatsApp tagihan, kwitansi, honor, dan reminder | Bisa manual, otomatis adalah tambahan opsional |
| Pemasukan dan pengeluaran | Bisa |
| Trial dan calon siswa | Bisa |
| Form pendaftaran calon siswa untuk publik | Bisa, dengan perlindungan formulir publik |
| Halaman pengumuman | Bisa, penonton dibedakan akun dan peran |
| Cuti siswa dengan rentang waktu dan reminder | Bisa |
| Empat level Public, Siswa, Guru, Admin | Bisa, akun masing-masing |
| Siswa hanya melihat data dan tagihannya sendiri | Bisa |
| Upload foto atau video ke Google Drive | Bisa sebagai pilihan penyimpanan, atau memakai penyimpanan layanan database |
| Database JSON | Database aplikasi, data fleksibel dapat berbentuk JSON di dalamnya |
| Pembayaran online atau QRIS otomatis | Tambahan opsional |
| Pengingat WhatsApp otomatis tanpa ditekan | Tambahan opsional |
| Banyak pengguna memakai bersamaan | Bisa, mengikuti kuota gratis |
| Backup data | Backup berkala terjadwal, otomatis terbatas di paket gratis |
| Domain usaha sendiri | Tidak, memakai hosting statis gratis misalnya doremi.github.io, domain dapat dibeli terpisah |
| Laporan lanjutan dan ekspor khusus | Tambahan opsional |
| Cabang tambahan | Bisa dikembangkan, mengikuti kuota gratis |
| Aplikasi Android atau iOS khusus | Tidak termasuk, web dibuka dari browser HP |

Kesimpulannya, Jalur Tengah menutup hampir semua permintaan, termasuk akun empat level, absensi guru, feedback, dan bukti video, tanpa biaya bulanan. Batas utamanya adalah kuota gratis penyedia, terutama ruang simpan video, backup otomatis yang terbatas, dan alamat yang belum memakai domain usaha sendiri.

### Cocok Untuk

Tempat les yang membutuhkan akun Public, Siswa, Guru, dan Admin serta absensi guru dengan bukti video, tetapi belum ingin memikirkan biaya hosting dan domain bulanan.

### Estimasi Waktu

Pembangunan fondasi database dan akun, pemindahan alur prototipe, pengujian hak akses tiap peran, dan pelatihan pemakaian 1 sesi untuk admin dan guru diperkirakan 3 sampai 6 minggu, dihitung sejak kesepakatan ditandatangani, pembayaran awal atau DP diterima, dan data awal diterima.

## 5. Opsi B, Hosting dan Framework

### Cara Kerja

Sistem dibangun ulang sebagai aplikasi web proper memakai framework, misalnya Laravel, dengan database MySQL atau PostgreSQL. Aplikasi dipasang di hosting atau VPS dengan domain usaha sendiri, misalnya namatempatles.com.

### Kelebihan

- Akun per pengguna dengan kata sandi masing-masing.
- Hak akses berbeda untuk pemilik, admin, guru, dan orang tua.
- Guru dapat mencatat absensi dan catatan les dari akun sendiri.
- Orang tua dapat melihat jadwal, sisa paket, dan tagihan anaknya.
- Keamanan tingkat server, sesi login, dan pencatatan aktivitas pengguna lebih rapi.
- Database aplikasi lebih cepat dan lebih aman untuk data yang terus bertambah.
- Backup terjadwal dan pemulihan data lebih terkendali.
- Domain usaha sendiri, terlihat profesional saat dibagikan.
- Siap dikembangkan ke pembayaran online, pengingat WhatsApp otomatis, laporan lanjutan, dan cabang tambahan.

### Batasan

- Ada biaya domain dan hosting atau VPS yang dibayar berkala.
- Waktu pembangunan lebih lama daripada Opsi A.
- Perlu perawatan berkala, misalnya pembaruan framework dan pemantauan server.
- Data tidak lagi diedit dari Google Sheets, semua lewat aplikasi.

### Batasan Fitur Bila Memilih Opsi B

| Fitur | Keadaan |
| --- | --- |
| Dashboard ringkasan dan piutang | Bisa |
| Data keluarga, siswa, guru, program, dan tarif | Bisa |
| Promo program berupa nominal | Bisa |
| Enrollment dengan pemeriksaan bentrok guru, ruangan, siswa | Bisa |
| Generator jadwal dan sesi bulanan | Bisa |
| Absensi oleh admin | Bisa |
| Absensi oleh guru dari akun sendiri | Bisa |
| Feedback atau catatan les dari guru | Bisa, atas nama guru |
| Bukti foto atau video tiap sesi | Bisa, ruang simpan mengikuti server |
| Kredit paket dan kelas pengganti | Bisa |
| Plot ulang siswa izin ke hari, guru, dan jam lain | Bisa |
| Honor guru, guru asal tidak dibayar saat siswa izin, tarif mengikuti guru pengganti | Bisa |
| Tagihan SPP, pembayaran sebagian, dan piutang | Bisa |
| WhatsApp tagihan, kwitansi, honor, dan reminder | Bisa manual, otomatis adalah tambahan opsional |
| Pemasukan dan pengeluaran | Bisa |
| Trial dan calon siswa | Bisa |
| Form pendaftaran calon siswa untuk publik | Bisa, dengan perlindungan formulir publik |
| Halaman pengumuman | Bisa, penonton dibedakan akun dan peran |
| Cuti siswa dengan rentang waktu dan reminder | Bisa |
| Empat level Public, Siswa, Guru, Admin | Bisa, akun masing-masing |
| Siswa hanya melihat data dan tagihannya sendiri | Bisa |
| Upload foto atau video ke Google Drive | Bisa sebagai pilihan penyimpanan, atau memakai penyimpanan server |
| Database JSON | Database aplikasi, data fleksibel dapat berbentuk JSON di dalamnya |
| Pembayaran online atau QRIS otomatis | Tambahan opsional |
| Pengingat WhatsApp otomatis tanpa ditekan | Tambahan opsional |
| Banyak pengguna memakai bersamaan | Bisa, mengikuti kemampuan server |
| Backup data | Backup terjadwal di server |
| Domain usaha sendiri | Bisa |
| Laporan lanjutan dan ekspor khusus | Tambahan opsional |
| Cabang tambahan | Bisa dikembangkan |
| Aplikasi Android atau iOS khusus | Tidak termasuk, web dibuka dari browser HP |

Kesimpulannya, Opsi B adalah jalur paling lengkap dan paling terkendali, termasuk domain usaha sendiri dan ruang simpan video yang mengikuti server. Batas utamanya bukan fitur, melainkan biaya domain dan server berkala serta kebutuhan perawatan server.

### Cocok Untuk

Tempat les yang berencana bertumbuh, mempunyai beberapa admin atau guru yang ikut memakai sistem, ingin memberi akses ke orang tua, atau ingin keamanan dan tampilan profesional jangka panjang.

### Estimasi Waktu

Pembangunan aplikasi, pemindahan data awal, pengujian, dan pelatihan pemakaian 1 sesi untuk admin dan guru diperkirakan 4 sampai 8 minggu, dihitung sejak kesepakatan ditandatangani, pembayaran awal atau DP diterima, dan data awal diterima.

## 6. Perbandingan Tiga Jalur

| Hal | Opsi A, Sistem Saat Ini | Jalur Tengah, Database Gratis | Opsi B, Hosting dan Framework |
| --- | --- | --- | --- |
| Biaya operasional | Hampir nol | Nol selama di dalam kuota gratis | Domain dan hosting atau VPS berkala |
| Kecepatan mulai | Sudah berjalan | 3 sampai 6 minggu | 4 sampai 8 minggu |
| Database | Google Sheets | Database layanan gratis | MySQL atau PostgreSQL di server sendiri |
| Akses masuk | PIN pemilik dan PIN prototipe baca saja | Akun per pengguna | Akun per pengguna |
| Hak akses | Pemilik dan admin saja, tanpa akun per orang | Public, Siswa, Guru, Admin dengan akun masing-masing | Public, Siswa, Guru, Admin dengan akun masing-masing |
| Absensi guru dan bukti video | Belum aman, PIN bersama | Bisa, dengan batas ruang simpan video | Bisa, ruang simpan mengikuti server |
| Keamanan | PIN dan Token Sync | Akun dan aturan akses per peran | Keamanan server dan sesi login |
| Domain | GitHub Pages | Hosting statis gratis | Domain usaha sendiri |
| Backup | Mengandalkan Google Sheets | Backup berkala terjadwal | Backup terjadwal di server |
| Skala data | Puluhan siswa | Puluhan sampai ratusan siswa, mengikuti kuota gratis | Ratusan siswa dan banyak pengguna |
| Pengembangan lanjutan | Terbatas | Siap, mengikuti kuota penyedia | Siap pembayaran online dan otomatisasi |

## 7. Estimasi Harga

Angka berikut adalah estimasi investasi jasa pengembangan yang dibuat ringan dan dapat dinegosiasikan mengikuti ruang lingkup final. Harga dipecah per modul supaya ruang lingkupnya jelas. Bila anggaran perlu disesuaikan, pengerjaan dapat dilakukan bertahap mengikuti prioritas tempat les, dan totalnya menyesuaikan tahap yang dikerjakan lebih dulu. Angka final dicantumkan pada kesepakatan tertulis setelah ruang lingkup final disepakati, sebelum pekerjaan dimulai.

### Opsi A, Sistem Saat Ini

| Komponen | Estimasi |
| --- | --- |
| Jasa penyesuaian sistem, setup Google Sheets dan Apps Script, pengisian data awal, pelatihan pemakaian 1 sesi untuk admin dan guru, dan manual book | Rp1.500.000 sampai Rp2.000.000, sekali bayar, dapat dinegosiasikan |
| Biaya hosting | Rp0, memakai GitHub Pages dan Google Sheets |
| Pendampingan dan perawatan, opsional | Rp100.000 sampai Rp250.000 per bulan |

Contoh rincian per modul pada batas atas Opsi A:

| Modul | Sifat | Estimasi |
| --- | --- | --- |
| Setup Google Sheets, Apps Script, keamanan token, dan penyesuaian nama tempat, program, tarif, ruangan, kebijakan | Inti | Rp500.000 |
| Dashboard, data keluarga, siswa, guru, program, dan tarif | Inti | Rp400.000 |
| Jadwal, generator sesi, absensi admin, kredit paket dan pengganti, plot ulang siswa izin | Inti | Rp400.000 |
| Tagihan SPP, pembayaran sebagian, piutang, WhatsApp tagihan, kwitansi, dan reminder manual | Inti | Rp300.000 |
| Honor guru, pemasukan, dan pengeluaran | Inti | Rp200.000 |
| Promo nominal, cuti berentang dan reminder, pengumuman, form pendaftaran calon siswa | Inti | Rp200.000 |
| Pengisian data awal, pelatihan pemakaian 1 sesi untuk admin dan guru, manual book, dan garansi perbaikan bug 6 bulan sejak serah terima | Termasuk | Rp0 |
| **Total contoh** |  | **Rp2.000.000** |

Bila pengerjaan dilakukan bertahap, tahap awal dapat dimulai dari kisaran Rp1.500.000, dan modul berikutnya menyusul dengan estimasi yang sama selama ruang lingkupnya tidak berubah.


### Jalur Tengah, Database Gratis

| Komponen | Estimasi |
| --- | --- |
| Jasa pembangunan fondasi database dan akun Public, Siswa, Guru, dan Admin, absensi guru dengan feedback dan bukti video, plot ulang jadwal, migrasi data dari Opsi A, pelatihan, dan garansi perbaikan bug 6 bulan sejak serah terima | Rp2.000.000 sampai Rp4.000.000, sekali bayar, dapat dinegosiasikan |
| Biaya hosting, domain, dan database | Rp0 selama pemakaian di dalam kuota gratis penyedia |
| Pendampingan, pemantauan kuota, dan backup berkala, opsional | Rp150.000 sampai Rp300.000 per bulan |

Contoh rincian per modul pada batas atas Jalur Tengah:

| Modul | Sifat | Estimasi |
| --- | --- | --- |
| Fondasi database gratis dan akun Public, Siswa, Guru, Admin dengan aturan akses per peran | Inti | Rp1.200.000 |
| Dashboard, data keluarga, siswa, guru, program, tarif, enrollment, dan generator jadwal | Inti | Rp900.000 |
| Absensi guru, feedback les, dan bukti foto atau video tiap sesi | Inti | Rp700.000 |
| Plot ulang siswa izin dan aturan honor guru pengganti | Inti | Rp300.000 |
| Tagihan SPP, pembayaran, piutang, honor guru, pemasukan, pengeluaran, WhatsApp manual | Inti | Rp500.000 |
| Promo nominal, form pendaftaran publik, pengumuman, cuti berentang dan reminder | Inti | Rp400.000 |
| Migrasi data, pelatihan pemakaian 1 sesi untuk admin dan guru, manual book, dan garansi perbaikan bug 6 bulan sejak serah terima | Termasuk | Rp0 |
| **Total contoh** |  | **Rp4.000.000** |

Bila pengerjaan dilakukan bertahap, tahap awal dapat dimulai dari kisaran Rp2.000.000. Misalnya modul bukti video dikerjakan pada tahap berikutnya, total tahap awal contohnya menjadi Rp3.300.000.


### Opsi B, Hosting dan Framework

| Komponen | Estimasi |
| --- | --- |
| Jasa pembangunan aplikasi framework, akun Public, Siswa, Guru, dan Admin, migrasi data dari Opsi A atau Jalur Tengah, pemasangan di server, pelatihan, dan garansi perbaikan bug 6 bulan sejak serah terima | Rp2.000.000 sampai Rp4.000.000, sekali bayar, dapat dinegosiasikan |
| Domain dan hosting atau VPS tahun pertama, dibayar langsung ke penyedia | Sekitar Rp500.000 sampai Rp2.500.000 per tahun, tergantung hosting bersama atau VPS |
| Pendampingan, pemantauan, dan perawatan server, opsional | Rp250.000 sampai Rp500.000 per bulan |

Contoh rincian per modul pada batas atas Opsi B:

| Modul | Sifat | Estimasi |
| --- | --- | --- |
| Fondasi framework, database, pemasangan server, dan domain | Inti | Rp1.000.000 |
| Akun Public, Siswa, Guru, Admin dengan aturan akses per peran | Inti | Rp900.000 |
| Dashboard, data keluarga, siswa, guru, program, tarif, enrollment, dan generator jadwal | Inti | Rp700.000 |
| Absensi guru, feedback les, dan bukti foto atau video tiap sesi | Inti | Rp600.000 |
| Tagihan SPP, pembayaran, piutang, honor guru, pemasukan, pengeluaran, WhatsApp manual, plot ulang dan aturan honor guru pengganti | Inti | Rp500.000 |
| Promo nominal, form pendaftaran publik, pengumuman, cuti berentang dan reminder | Inti | Rp300.000 |
| Migrasi data, pelatihan pemakaian 1 sesi untuk admin dan guru, manual book, dan garansi perbaikan bug 6 bulan sejak serah terima | Termasuk | Rp0 |
| **Total contoh** |  | **Rp4.000.000** |

Bila pengerjaan dilakukan bertahap, tahap awal dapat dimulai dari kisaran Rp2.000.000, di luar biaya domain dan server yang dibayar langsung ke penyedia.


Gambaran harga pihak ketiga per Desember 2026: domain .com sekitar Rp109.900 untuk tahun pertama pada salah satu penyedia besar, dan VPS pemula sekitar Rp116.900 per bulan pada masa promo. Harga promo dan perpanjangan dapat berubah, jadi angka final mengikuti halaman penyedia saat pembelian. Domain dan server dibeli atas nama usaha sendiri supaya kepemilikannya jelas.

### Tambahan Opsional

| Tambahan | Estimasi |
| --- | --- |
| Pembayaran online melalui payment gateway atau QRIS otomatis | Rp1.000.000 sampai Rp1.500.000 |
| Pengingat WhatsApp otomatis | Rp1.000.000 sampai Rp2.000.000, belum termasuk biaya layanan WhatsApp |
| Laporan lanjutan dan ekspor Excel atau PDF khusus | Rp500.000 sampai Rp1.000.000 |

### Cara Pembayaran

Pembayaran jasa dilakukan bertahap: 50 persen di awal setelah ruang lingkup disepakati, dan 50 persen sesudah sistem selesai, diuji bersama, dan diserahterimakan. Estimasi di atas belum termasuk pajak bila ada kewajiban pajak yang berlaku.

Pelatihan pemakaian dilakukan 1 sesi untuk admin dan guru, sudah termasuk dalam nilai jasa di atas tanpa biaya tambahan, dilengkapi manual book untuk dibaca ulang kapan saja. Garansi perbaikan bug berlaku 6 bulan sejak serah terima untuk kesalahan pada fitur yang disepakati. Permintaan fitur baru di luar ruang lingkup yang disepakati dihitung sebagai pengembangan berikutnya. Revisi tampilan, misalnya nama, warna, logo, dan susunan halaman, termasuk sebanyak 2 kali revisi. Perubahan alur yang jauh dari fitur yang disepakati tidak termasuk revisi dan dihitung sebagai fitur baru dengan estimasi tertulis sebelum dikerjakan.

Bukti foto dan video les dipakai sebagai laporan kepada orang tua siswa yang bersangkutan, dan hanya dibagikan kepada orang tua tersebut.

## 8. Rekomendasi

Rekomendasi kami mengikuti kebutuhan akunnya:

1. Bila yang mengoperasikan sistem hanya pemilik dan admin, mulai dari **Opsi A** untuk merapikan data dan membiasakan alur kerja, tanpa biaya bulanan.
2. Bila guru harus mengabsen dengan feedback dan bukti video, dan siswa perlu akun sendiri, tetapi biaya bulanan ingin dihindari, pilih **Jalur Tengah** sejak awal supaya fondasi akunnya benar.
3. Naik ke **Opsi B** bila usaha ingin domain sendiri, ruang simpan video besar, atau kendali penuh atas server dan backup.

Data dari Opsi A dapat dipindahkan ke Jalur Tengah maupun Opsi B, dan data Jalur Tengah dapat dipindahkan ke Opsi B, sehingga pilihan awal tidak mengunci masa depan sistem.

## 9. Yang Dibutuhkan dari Pemilik Usaha

- Nama tempat les dan logo bila ada.
- Daftar instrumen, program, durasi, dan tarif SPP serta paket.
- Daftar ruangan dan jam operasional.
- Kebijakan kelas pengganti, jatuh tempo SPP, dan denda keterlambatan.
- Data awal guru dan siswa bila sudah ada, cukup dalam bentuk file Excel atau Google Sheets sederhana. Format tabelnya akan diberikan, pemilik tinggal mengisi, dan pengisian awal ke sistem sudah termasuk.
- Untuk Jalur Tengah, akan dibuatkan akun khusus layanan database gratis atas nama usaha, kata sandi utamanya dipegang admin atau pemilik usaha, dan data di dalamnya adalah milik usaha.
- Untuk Opsi B, pilihan nama domain dan akun khusus penyedia hosting atas nama usaha, kata sandi utamanya dipegang admin atau pemilik usaha, dan data di dalamnya adalah milik usaha.

## 10. Yang Belum Termasuk

- Pembayaran online otomatis melalui payment gateway.
- Pengiriman WhatsApp otomatis tanpa menekan tombol kirim.
- Aplikasi Android atau iOS khusus.
- Pembukuan jurnal akuntansi lengkap.
- Biaya domain, hosting, dan layanan pihak ketiga lain.

Fitur tersebut, dan fitur lain sesuai permintaan, dapat ditambahkan sebagai tahap berikutnya pada ketiga jalur, dengan catatan fitur yang butuh akun per pengguna dikerjakan pada Jalur Tengah atau Opsi B, dan otomatisasi penuh lebih tepat pada Opsi B.

## 11. Penutup

Prototipe yang sudah berjalan membuktikan alur sistemnya. Opsi A adalah jalan tercepat dan termurah untuk mulai rapi. Jalur Tengah adalah jalan untuk akun empat level dan absensi guru tanpa biaya bulanan. Opsi B adalah jalan yang paling terkendali untuk domain sendiri, ruang simpan besar, dan pertumbuhan jangka panjang.

Silakan pilih jalur yang paling sesuai dengan keadaan usaha saat ini. Setelah opsi dipilih, ruang lingkup final, jadwal, dan nilai investasi dicantumkan tertulis sebelum pekerjaan dimulai.
