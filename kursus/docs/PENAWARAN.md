# Penawaran Sistem Les Musik

Dokumen penawaran dua opsi pengembangan sistem operasional tempat les musik.

Tanggal: 13 Desember 2026

## 1. Latar Belakang

Tempat les musik membutuhkan satu sistem untuk mencatat siswa, guru, program, jadwal, absensi, kredit kelas pengganti dan paket, tagihan SPP, pembayaran, pemasukan, pengeluaran, honor guru, serta calon siswa trial.

Prototipe sistem sudah dibuat dan dapat dicoba pada alamat berikut:

https://christianelka.github.io/kursus/

Prototipe mempunyai dua tingkat PIN. PIN prototipe hanya Mode Baca Saja, sehingga sistem hanya bisa dilihat dan belum bisa menulis data, dan pengaturan sync disembunyikan. PIN pemilik membuka semua akses.

Dokumen ini menawarkan dua jalan untuk memakai sistem tersebut:

- **Opsi A, Sistem Saat Ini**: web statis, Google Sheets, dan Apps Script. Ringan, cepat dipakai, biaya operasional hampir nol.
- **Opsi B, Hosting dan Framework**: aplikasi web proper di hosting atau VPS dengan framework, database, akun per pengguna, dan domain sendiri. Lebih aman, lebih rapi untuk jangka panjang, dan siap dikembangkan.

## 2. Fitur yang Sudah Ada pada Prototipe

Yang ada saat ini adalah prototipe untuk membuktikan alur sistem, bukan batas akhir fiturnya. **Opsi A dan Opsi B sama-sama masih bisa dikembangkan fiturnya sesuai permintaan**, misalnya laporan khusus, alur persetujuan, pengingat otomatis, atau modul baru mengikuti cara kerja tempat les. Fitur tambahan dihitung sebagai ruang lingkup baru dan estimasinya disampaikan tertulis sebelum dikerjakan.

Kedua opsi memakai rancangan fitur dasar yang sama:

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

- **Penting soal akun dan 4 level akses:** Opsi A tidak mempunyai akun per orang. Aksesnya memakai PIN pemilik untuk akses penuh dan PIN prototipe untuk Mode Baca Saja. Empat level Public, Siswa, Guru, dan Admin dengan akun masing-masing **tidak aman dikerjakan di Opsi A versi Google Sheets**, karena PIN bersama tidak bisa membedakan guru satu dengan guru lain, dan siswa tidak bisa dibatasi hanya melihat datanya sendiri secara sungguhan. Bila 4 level dengan akun pribadi adalah kebutuhan utama, pilih Opsi B, atau jalur tengah database gratis pada catatan di bawah.
- Guru dan orang tua belum bisa masuk dengan akun sendiri.
- Keamanan bergantung pada PIN, Token Sync, dan akun Google pemilik. PIN 4 digit adalah kunci pintu depan prototipe, bukan pengganti akun dan kata sandi server.
- Google Sheets bukan database aplikasi, sehingga jumlah data besar dan banyak pengguna bersamaan akan terasa lambat.
- Riwayat perubahan terbatas, belum ada hak akses berbeda untuk pemilik, admin, guru, dan orang tua.
- Alamat sistem memakai domain GitHub Pages, bukan domain usaha sendiri.

### Cocok Untuk

Tempat les yang ingin segera rapi tanpa biaya bulanan, jumlah siswa masih puluhan, dan yang mengoperasikan sistem hanya pemilik atau satu admin tepercaya.

### Estimasi Waktu

Sistem sudah jadi. Penyesuaian nama tempat, program, tarif, ruangan, dan kebijakan diperkirakan 3 sampai 7 hari kerja setelah data awal diterima.

## 4. Opsi B, Hosting dan Framework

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

## 5. Perbandingan Dua Opsi

| Hal | Opsi A, Sistem Saat Ini | Opsi B, Hosting dan Framework |
| --- | --- | --- |
| Biaya operasional | Hampir nol | Domain dan hosting atau VPS berkala |
| Kecepatan mulai | Sudah berjalan | 4 sampai 8 minggu |
| Database | Google Sheets | MySQL atau PostgreSQL |
| Akses masuk | PIN pemilik dan PIN prototipe baca saja | Akun per pengguna |
| Hak akses | Pemilik dan admin saja, tanpa akun per orang | Public, Siswa, Guru, Admin dengan akun masing-masing |
| Keamanan | PIN dan Token Sync | Keamanan server dan sesi login |
| Domain | GitHub Pages | Domain usaha sendiri |
| Backup | Mengandalkan Google Sheets | Backup terjadwal di server |
| Skala data | Puluhan siswa | Ratusan siswa dan banyak pengguna |
| Pengembangan lanjutan | Terbatas | Siap pembayaran online dan otomatisasi |

## 6. Estimasi Harga

Angka berikut adalah estimasi investasi jasa pengembangan yang dibuat ringan dan dapat dinegosiasikan mengikuti ruang lingkup final. Angka final dicantumkan pada kesepakatan tertulis setelah ruang lingkup final disepakati, sebelum pekerjaan dimulai.

### Opsi A, Sistem Saat Ini

| Komponen | Estimasi |
| --- | --- |
| Jasa penyesuaian sistem, setup Google Sheets dan Apps Script, pengisian data awal, pelatihan pemakaian, dan manual book | Rp1.500.000 sampai Rp2.000.000, sekali bayar, dapat dinegosiasikan |
| Biaya hosting | Rp0, memakai GitHub Pages dan Google Sheets |
| Pendampingan dan perawatan, opsional | Rp100.000 sampai Rp250.000 per bulan |

### Opsi B, Hosting dan Framework

| Komponen | Estimasi |
| --- | --- |
| Jasa pembangunan aplikasi framework, akun pemilik, admin, guru, dan orang tua, migrasi data dari Opsi A, pemasangan di server, pelatihan, dan garansi perbaikan bug | Rp2.000.000 sampai Rp4.000.000, sekali bayar, dapat dinegosiasikan |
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

### Catatan Jalur Tengah Tanpa Biaya Bulanan

Bila keberatan utamanya adalah biaya hosting dan domain bulanan, ada jalur tengah: tampilan web tetap di hosting statis gratis, tetapi database dan akun memakai layanan database gratis seperti Supabase atau Cloudflare. Dengan cara ini akun Public, Siswa, Guru, dan Admin bisa dibuat sungguhan dengan aturan akses per peran, tanpa biaya bulanan selama pemakaian masih di dalam kuota gratis penyedia. Batasannya adalah kuota gratis, misalnya ruang simpan video yang terbatas dan proyek gratis yang bisa berhenti sementara bila lama tidak dipakai, sehingga video bukti les perlu dibatasi ukuran dan masa simpannya. Jalur tengah ini dihitung sebagai pengembangan Opsi B tanpa biaya server bulanan, dan estimasi jasanya mengikuti ruang lingkup Opsi B.

## 7. Rekomendasi

Rekomendasi kami adalah bertahap:

1. Mulai dari **Opsi A** untuk merapikan data dan membiasakan alur kerja, tanpa biaya bulanan.
2. Pakai sistem beberapa bulan, catat kebutuhan yang benar-benar terasa kurang.
3. Naik ke **Opsi B** bila guru dan orang tua perlu akun sendiri, data bertambah besar, atau usaha ingin memakai domain sendiri.

Dengan cara ini, biaya besar hanya dikeluarkan setelah kebutuhan terbukti, dan data dari Opsi A dapat dipindahkan ke Opsi B.

## 8. Yang Dibutuhkan dari Pemilik Usaha

- Nama tempat les dan logo bila ada.
- Daftar instrumen, program, durasi, dan tarif SPP serta paket.
- Daftar ruangan dan jam operasional.
- Kebijakan kelas pengganti, jatuh tempo SPP, dan denda keterlambatan.
- Data awal guru dan siswa bila sudah ada.
- Untuk Opsi B, pilihan nama domain dan akun penyedia hosting atas nama usaha.

## 9. Yang Belum Termasuk

- Pembayaran online otomatis melalui payment gateway.
- Pengiriman WhatsApp otomatis tanpa menekan tombol kirim.
- Aplikasi Android atau iOS khusus.
- Pembukuan jurnal akuntansi lengkap.
- Biaya domain, hosting, dan layanan pihak ketiga lain.

Fitur tersebut, dan fitur lain sesuai permintaan, dapat ditambahkan sebagai tahap berikutnya pada Opsi A maupun Opsi B, dengan catatan fitur yang butuh akun per pengguna, server, atau otomatisasi penuh lebih tepat dikerjakan pada Opsi B.

## 10. Penutup

Prototipe yang sudah berjalan membuktikan alur sistemnya. Opsi A adalah jalan tercepat dan termurah untuk mulai rapi. Opsi B adalah jalan yang benar untuk keamanan, banyak pengguna, dan pertumbuhan jangka panjang.

Silakan pilih opsi yang paling sesuai dengan keadaan usaha saat ini. Setelah opsi dipilih, ruang lingkup final, jadwal, dan nilai investasi dicantumkan tertulis sebelum pekerjaan dimulai.
