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
- Alamat sistem memakai domain GitHub Pages, bukan domain usaha sendiri.

### Batasan Fitur Bila Memilih Opsi A

Supaya tidak ada salah paham, berikut batasan fitur yang sering diminta, khusus bila memilih Opsi A:

| Fitur yang Diminta | Di Opsi A | Keterangan |
| --- | --- | --- |
| Absensi siswa oleh guru | Terbatas | Guru memakai PIN bersama, sehingga tidak tercatat guru mana yang mengabsen. Absensi tetap bisa dicatat admin seperti prototipe saat ini. |
| Feedback les dari guru | Terbatas | Catatan les bisa ditulis, tetapi atas nama PIN bersama, bukan akun guru pribadi. |
| Bukti foto atau video tiap sesi | Tidak disarankan | Video harus disimpan di Google Drive pemilik dan tautannya dicatat manual atau semi otomatis. Akses video tidak bisa dibatasi per orang tua secara sungguhan, dan ruang Drive gratis cepat penuh. |
| Plot ulang siswa izin ke hari, guru, dan jam lain | Bisa | Admin menjadwalkan sesi pengganti dan honor mengikuti guru pengganti. Guru asal tidak dibayar untuk sesi yang izin. |
| Promo program berupa nominal | Bisa | Promo nominal dengan tanggal berlaku, harga sesudah promo tercatat sebagai snapshot di tagihan. |
| Honor guru dan reminder tagihan lewat WhatsApp | Bisa, manual | Tombol WhatsApp membuka pesan siap kirim, admin tetap menekan kirim. Pengiriman otomatis tanpa ditekan tidak termasuk Opsi A. |
| Form pendaftaran calon siswa untuk publik | Terbatas | Formulir publik bisa dibuat dan hasilnya masuk daftar calon siswa, tetapi perlindungannya sederhana karena tidak ada akun dan server. Perlu pemeriksaan manual untuk kiriman palsu atau spam. |
| Empat level Public, Siswa, Guru, Admin | Tidak aman | Hanya bisa ditiru dengan PIN berbeda per peran. Siswa tidak bisa dibatasi hanya melihat datanya sendiri, dan guru tidak bisa dibedakan satu sama lain. |
| Cuti siswa dengan rentang waktu dan reminder | Bisa | Tanggal mulai dan selesai cuti dicatat, dashboard mengingatkan admin saat cuti mendekati atau melewati batas. Data siswa diarsipkan, tidak langsung dihapus. |
| Halaman pengumuman | Terbatas | Pengumuman bisa ditampilkan di sistem, tetapi siapa yang boleh melihatnya hanya dibedakan dengan PIN, bukan akun pribadi. |
| Upload foto atau video ke Google Drive | Terbatas | Bisa disimpan ke Drive pemilik, tetapi unggahan lewat Apps Script lambat untuk video besar dan pengaturan siapa boleh melihat harus dijaga manual. |
| Database JSON | Tidak mengubah keamanan | JSON hanya format data. File JSON di tempat publik berbahaya, dan JSON di Drive mempunyai risiko yang sama dengan spreadsheet tanpa kelebihan akun per orang. |
| Pembayaran online otomatis | Tidak termasuk | Pembayaran dicatat manual sesudah transfer atau QRIS diterima. Otomatisasi pembayaran adalah tambahan opsional dan lebih tepat di Jalur Tengah atau Opsi B. |
| Banyak admin atau guru memakai bersamaan | Terbatas | Google Sheets bukan database aplikasi, pemakaian bersamaan oleh banyak orang dapat menimbulkan data tertimpa dan terasa lambat. |

Kesimpulannya, Opsi A kuat untuk operasional pemilik dan admin: jadwal, absensi oleh admin, plot ulang, promo, tagihan, honor, cuti, dan pengingat WhatsApp manual. Fitur yang melibatkan akun pribadi guru dan siswa, bukti video tiap sesi, dan pembatasan data per orang adalah wilayah Jalur Tengah atau Opsi B.

### Cocok Untuk

Tempat les yang ingin segera rapi tanpa biaya bulanan, jumlah siswa masih puluhan, dan yang mengoperasikan sistem hanya pemilik atau satu admin tepercaya.

### Estimasi Waktu

Sistem sudah jadi. Penyesuaian nama tempat, program, tarif, ruangan, dan kebijakan diperkirakan 3 sampai 7 hari kerja setelah data awal diterima.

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

- Kuota gratis penyedia ada batasnya, misalnya ruang simpan file dan ukuran database. Video bukti les tiap sesi adalah pemakai ruang terbesar, sehingga video perlu dibatasi durasi dan ukurannya, dan video lama dihapus atau diarsipkan sesudah masa simpan yang disepakati, misalnya 30 sampai 60 hari.
- Proyek gratis dapat berhenti sementara bila lama tidak ada aktivitas, misalnya selama libur panjang, dan perlu diaktifkan kembali.
- Backup otomatis terbatas pada paket gratis, sehingga backup berkala tetap perlu dijadwalkan.
- Alamat sistem memakai alamat hosting statis gratis, bukan domain usaha sendiri, kecuali pemilik membeli domain sendiri nanti.
- Kebijakan kuota gratis adalah keputusan penyedia dan dapat berubah. Bila kuota terlampaui, pilihan berikutnya adalah naik paket penyedia atau pindah ke Opsi B, dan data dapat dipindahkan.

### Cocok Untuk

Tempat les yang membutuhkan akun Public, Siswa, Guru, dan Admin serta absensi guru dengan bukti video, tetapi belum ingin memikirkan biaya hosting dan domain bulanan.

### Estimasi Waktu

Pembangunan fondasi database dan akun, pemindahan alur prototipe, pengujian hak akses tiap peran, dan pelatihan pemakaian diperkirakan 3 sampai 6 minggu setelah ruang lingkup final disepakati.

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

### Cocok Untuk

Tempat les yang berencana bertumbuh, mempunyai beberapa admin atau guru yang ikut memakai sistem, ingin memberi akses ke orang tua, atau ingin keamanan dan tampilan profesional jangka panjang.

### Estimasi Waktu

Pembangunan aplikasi, pemindahan data awal, pengujian, dan pelatihan pemakaian diperkirakan 4 sampai 8 minggu setelah ruang lingkup final disepakati.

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

Angka berikut adalah estimasi investasi jasa pengembangan yang dibuat ringan dan dapat dinegosiasikan mengikuti ruang lingkup final. Angka final dicantumkan pada kesepakatan tertulis setelah ruang lingkup final disepakati, sebelum pekerjaan dimulai.

### Opsi A, Sistem Saat Ini

| Komponen | Estimasi |
| --- | --- |
| Jasa penyesuaian sistem, setup Google Sheets dan Apps Script, pengisian data awal, pelatihan pemakaian, dan manual book | Rp1.500.000 sampai Rp2.000.000, sekali bayar, dapat dinegosiasikan |
| Biaya hosting | Rp0, memakai GitHub Pages dan Google Sheets |
| Pendampingan dan perawatan, opsional | Rp100.000 sampai Rp250.000 per bulan |

### Jalur Tengah, Database Gratis

| Komponen | Estimasi |
| --- | --- |
| Jasa pembangunan fondasi database dan akun Public, Siswa, Guru, dan Admin, absensi guru dengan feedback dan bukti video, plot ulang jadwal, migrasi data dari Opsi A, pelatihan, dan garansi perbaikan bug | Rp2.000.000 sampai Rp4.000.000, sekali bayar, dapat dinegosiasikan |
| Biaya hosting, domain, dan database | Rp0 selama pemakaian di dalam kuota gratis penyedia |
| Pendampingan, pemantauan kuota, dan backup berkala, opsional | Rp150.000 sampai Rp300.000 per bulan |

### Opsi B, Hosting dan Framework

| Komponen | Estimasi |
| --- | --- |
| Jasa pembangunan aplikasi framework, akun Public, Siswa, Guru, dan Admin, migrasi data dari Opsi A atau Jalur Tengah, pemasangan di server, pelatihan, dan garansi perbaikan bug | Rp2.000.000 sampai Rp4.000.000, sekali bayar, dapat dinegosiasikan |
| Domain dan hosting atau VPS tahun pertama, dibayar langsung ke penyedia | Sekitar Rp500.000 sampai Rp2.500.000 per tahun, tergantung hosting bersama atau VPS |
| Pendampingan, pemantauan, dan perawatan server, opsional | Rp250.000 sampai Rp500.000 per bulan |

Gambaran harga pihak ketiga per Desember 2026: domain .com sekitar Rp109.900 untuk tahun pertama pada salah satu penyedia besar, dan VPS pemula sekitar Rp116.900 per bulan pada masa promo. Harga promo dan perpanjangan dapat berubah, jadi angka final mengikuti halaman penyedia saat pembelian. Domain dan server dibeli atas nama usaha sendiri supaya kepemilikannya jelas.

### Tambahan Opsional

| Tambahan | Estimasi |
| --- | --- |
| Pembayaran online melalui payment gateway atau QRIS otomatis | Rp1.000.000 sampai Rp1.500.000 |
| Pengingat WhatsApp otomatis | Rp1.000.000 sampai Rp2.000.000, belum termasuk biaya layanan WhatsApp |
| Laporan lanjutan dan ekspor Excel atau PDF khusus | Rp500.000 sampai Rp1.000.000 |

### Cara Pembayaran

Pembayaran jasa dilakukan bertahap: 50 persen di awal setelah ruang lingkup disepakati, dan 50 persen sesudah sistem selesai, diuji bersama, dan diserahterimakan. Estimasi di atas belum termasuk pajak bila ada kewajiban pajak yang berlaku.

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
- Data awal guru dan siswa bila sudah ada.
- Untuk Jalur Tengah, akun layanan database gratis atas nama usaha.
- Untuk Opsi B, pilihan nama domain dan akun penyedia hosting atas nama usaha.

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
