# Manual Book Sistem Les Musik

Panduan penggunaan untuk pemilik dan admin tempat les musik.

Alamat sistem: https://christianelka.github.io/kursus/

Versi panduan: 13 Desember 2026

## 1. Gambaran Singkat

Sistem Les Musik membantu pemilik dan admin mencatat siswa, guru, program, jadwal les, absensi, kredit kelas pengganti dan paket, tagihan SPP, pembayaran, pemasukan, pengeluaran, honor guru, serta calon siswa trial.

Sistem berjalan di browser HP dan laptop. Data tersimpan di perangkat, lalu terkirim otomatis ke Google Sheets sebagai database pusat bila sync sudah terhubung.

Aturan terpenting: data hanya diubah lewat web ini. Jangan mengubah isi Google Sheets secara langsung, karena perubahan manual di Sheets bisa tertimpa atau membuat data tidak cocok.

## 2. Masuk ke Sistem

1. Buka alamat sistem di browser.
2. Masukkan PIN, lalu tekan **Masuk**.
3. PIN diminta lagi setiap halaman dimuat ulang atau browser ditutup lalu dibuka lagi.

Ada dua tingkat PIN:

- **PIN pemilik**: membuka semua akses. Data bisa ditambah, diubah, dan dihapus, dan bagian Sync Google Sheets tampil.
- **PIN prototipe**: hanya Mode Baca Saja untuk melihat-lihat sistem. Data tidak bisa diubah dan bagian Sync Google Sheets disembunyikan.

Tidak ada menu buat PIN baru dan tidak ada menu ganti PIN di dalam sistem, supaya orang lain yang membuka alamat sistem tidak bisa membuat PIN sendiri lalu masuk. Nilai PIN tidak ditulis di manual ini.

Bila PIN salah 5 kali berturut-turut, tombol Masuk terkunci 1 menit.

Jangan membagikan PIN, Token Sync, dan akses Google Sheets kepada orang yang tidak berkepentingan.

Masuk memakai PIN prototipe membuat sistem berada pada **Mode Baca Saja**. Semua halaman bisa dilihat dan disaring, tetapi data tidak bisa ditambah, diubah, dihapus, atau dikirim ke Sheets. Tombol WhatsApp juga tidak bekerja pada mode ini.

Untuk mengubah data, muat ulang halaman lalu masuk memakai PIN pemilik. Pada akses pemilik, tombol **Kunci Kembali ke Mode Baca Saja** di Pengaturan menurunkan akses tanpa memuat ulang halaman.

## 3. Dashboard

Dashboard adalah halaman pertama setelah masuk. Isinya ringkasan keadaan tempat les:

- Siswa aktif, siswa baru, siswa cuti, dan siswa berhenti.
- Les hari ini dan les minggu ini.
- Tagihan belum lunas dan total piutang.
- Pemasukan dan pengeluaran bulan berjalan.
- Kredit kelas pengganti yang belum dipakai.
- Paket pertemuan yang hampir habis.
- Daftar hal yang perlu ditindaklanjuti, misalnya tagihan lewat jatuh tempo dan trial yang belum dihubungi.

Tekan kartu atau daftar aksi untuk langsung pindah ke halaman terkait.

## 4. Urutan Pengisian Awal

Supaya tidak bingung, isi data dengan urutan berikut:

1. **Pengaturan**: nama tempat les, ruangan, jam operasional, dan kebijakan.
2. **Guru**: nama guru, instrumen, nomor WhatsApp, dan tarif honor per sesi.
3. **Program dan Tarif**: instrumen, privat atau grup, durasi, tarif SPP, tarif paket, dan biaya pendaftaran.
4. **Siswa dan Keluarga**: data keluarga atau orang tua pembayar, lalu data siswa.
5. **Enrollment**: menghubungkan siswa, program, guru, hari, jam, dan ruangan.
6. **Jadwal dan Sesi**: membuat sesi les dan mencatat absensi.
7. **Tagihan**: membuat tagihan SPP atau paket, lalu mencatat pembayaran.

## 5. Siswa dan Keluarga

Halaman ini menyimpan data keluarga dan siswa.

- Satu keluarga bisa mempunyai lebih dari satu siswa, misalnya kakak dan adik.
- Nomor WhatsApp keluarga dipakai untuk tombol kirim tagihan dan kwitansi.
- Status siswa: Aktif, Cuti, atau Berhenti.
- Level atau grade dan jalur ujian bisa dicatat pada data siswa, misalnya grade internal, Yamaha, ABRSM, atau Trinity.

Siswa yang berhenti jangan dihapus dari riwayat. Ubah statusnya menjadi Berhenti supaya catatan tagihan dan les lama tetap utuh.

## 6. Guru

Halaman Guru menyimpan nama guru, instrumen yang diajar, nomor WhatsApp, dan tarif honor per sesi.

Tarif honor dipakai saat menghitung rekap honor. Bila tarif guru berubah, sesi lama tetap memakai tarif saat sesi itu terjadi, jadi riwayat honor tidak berubah.

## 7. Program dan Tarif

Program adalah jenis les yang dijual, contohnya Piano Privat 45 menit atau Gitar Grup 60 menit.

Setiap program mempunyai:

- Instrumen.
- Jenis privat atau grup dan kapasitas siswa.
- Durasi les.
- Level.
- Tarif SPP bulanan.
- Tarif paket pertemuan dan jumlah pertemuannya.
- Biaya pendaftaran.

Ada dua model bayar yang didukung:

- **SPP bulanan** untuk siswa rutin, umumnya 4 kali pertemuan per bulan.
- **Paket pertemuan** untuk siswa yang jadwalnya fleksibel.

Bila tarif program berubah, tagihan dan enrollment lama tetap memakai tarif lama. Tarif baru berlaku untuk enrollment dan tagihan berikutnya.

## 8. Enrollment

Enrollment adalah pendaftaran seorang siswa ke satu program dengan guru, hari, jam, dan ruangan tertentu.

Saat enrollment disimpan, sistem menolak jadwal yang bentrok:

- Guru yang sama pada jam yang sama.
- Ruangan yang sama pada jam yang sama.
- Siswa yang sama pada jam yang sama.

Setelah enrollment dibuat, gunakan tombol generator sesi untuk membuat sesi les bulan berjalan. Generator aman dijalankan lebih dari sekali, sesi yang sudah ada tidak dibuat dobel.

Pengaturan minggu kelima menentukan apakah minggu kelima dalam sebulan kosong atau tetap les. Sesi yang jatuh pada hari libur ditandai Batal Libur.

## 9. Jadwal dan Sesi

Halaman Jadwal dan Sesi dipakai setiap hari untuk melihat les dan mencatat kehadiran.

1. Pilih tanggal, guru, atau status untuk menyaring daftar sesi.
2. Buka sesi yang berlangsung.
3. Tandai kehadiran siswa: Hadir, Terlambat, Izin, Sakit, Alpa, Batal Guru, atau Batal Libur.
4. Isi guru aktual bila guru pengganti yang mengajar.
5. Tulis catatan les dan materi terakhir bila perlu.

Sesi manual bisa dibuat untuk trial, kelas pengganti, atau les tambahan di luar jadwal rutin.

Mengubah status kehadiran akan membalikkan dampak lama lalu menerapkan dampak baru, jadi kredit dan honor tidak terhitung dobel.

## 10. Kredit Paket dan Kelas Pengganti

Kredit adalah jatah pertemuan yang dimiliki siswa. Ada dua jenis:

- **Kredit paket**: sisa pertemuan dari paket yang dibeli. Siswa hadir mengurangi kredit paket sebanyak 1.
- **Kredit pengganti**: jatah kelas pengganti karena izin, sakit, atau guru membatalkan les.

Aturan awal yang dipakai, dan bisa diubah di Pengaturan:

- Izin atau sakit mendapat kelas pengganti bila kabar masuk minimal 24 jam sebelumnya.
- Kredit pengganti yang belum dipakai dibatasi maksimal 3.
- Kredit pengganti kedaluwarsa setelah 60 hari.
- Batal dari guru selalu memberi kredit pengganti.

Saldo kredit tidak bisa diketik langsung. Saldo selalu dihitung dari riwayat kredit, supaya jelas kredit bertambah dan berkurang karena apa. Saldo tidak boleh minus, dan siswa paket yang saldonya habis tidak bisa ditandai hadir sebelum paket diperpanjang.

## 11. Tagihan dan Pembayaran

Halaman Tagihan dipakai untuk membuat dan memantau tagihan.

- Generator SPP membuat tagihan bulanan per keluarga. Satu keluarga dengan dua anak menerima satu tagihan dengan rincian per anak.
- Generator aman dijalankan lebih dari sekali, tagihan periode yang sama tidak dibuat dobel.
- Tagihan manual bisa dibuat untuk pendaftaran, buku, ujian, atau paket pertemuan.
- Diskon kakak beradik tampil sebagai baris tersendiri, bukan disembunyikan di harga.
- Jatuh tempo SPP dan denda keterlambatan mengikuti Pengaturan.

Status tagihan berubah otomatis mengikuti pembayaran:

- **Belum Lunas**: belum ada pembayaran.
- **Lunas Sebagian**: sudah dibayar sebagian, sisa piutang masih tampil.
- **Lunas**: pembayaran sudah menutup total tagihan.

Cara mencatat pembayaran:

1. Buka tagihan.
2. Tekan tombol pembayaran.
3. Isi jumlah, tanggal, dan metode: Tunai, Transfer, QRIS, atau Lainnya.
4. Simpan. Pemasukan tercatat otomatis.

Tombol WhatsApp pada tagihan membuka WhatsApp dengan pesan tagihan yang sudah terisi. Tombol kwitansi membuka WhatsApp dengan pesan bukti pembayaran. Sistem hanya membuka WhatsApp, pengiriman tetap ditekan sendiri oleh admin.

## 12. Pemasukan dan Pengeluaran

Pembayaran tagihan otomatis menjadi pemasukan, jadi tidak perlu dicatat dua kali.

Pemasukan manual dipakai untuk uang masuk di luar tagihan. Pengeluaran dipakai untuk biaya operasional, misalnya sewa, listrik, alat tulis, dan perawatan alat musik.

Data yang salah tidak dihapus permanen, melainkan dibatalkan, supaya riwayat keuangan tetap bisa ditelusuri.

## 13. Honor Guru

Honor dihitung per sesi yang benar-benar terjadi, memakai tarif guru pada program tersebut.

1. Buka halaman Honor Guru.
2. Pilih periode.
3. Periksa rekap per guru dan rincian per sesi.
4. Bila sudah dibayar, tekan **Tandai Sudah Dibayar**.

Setelah ditandai sudah dibayar, rekap terkunci dan pengeluaran Honor Guru tercatat otomatis. Honor saat siswa alpa mengikuti Pengaturan, awalnya tidak dihitung.

## 14. Trial dan Calon Siswa

Halaman Trial dan Calon Siswa mencatat calon siswa yang bertanya atau mencoba les.

Statusnya: Belum Dihubungi, Trial Terjadwal, Daftar, atau Tidak Jadi.

Tombol WhatsApp membuka pesan tindak lanjut yang sudah terisi. Bila calon siswa jadi mendaftar, tekan **Jadikan Siswa** supaya datanya berubah menjadi data siswa tanpa diketik ulang.

## 15. Pengaturan

Halaman Pengaturan berisi:

- Nama tempat les, ruangan, dan jam operasional.
- Syarat kabar kelas pengganti dalam jam.
- Batas kredit pengganti dan masa kedaluwarsanya.
- Tanggal jatuh tempo SPP dan denda keterlambatan.
- Aturan minggu kelima.
- Honor guru saat siswa alpa.
- Diskon kakak beradik.
- Hari libur.
- Sync Google Sheets.

Perubahan kebijakan berlaku untuk kejadian berikutnya. Riwayat lama tidak diubah.

## 16. Sync Google Sheets

Bagian ini hanya tampil pada akses pemilik. Pada Mode Baca Saja, URL Web App dan Token Sync tidak ditampilkan sama sekali.

Google Sheets adalah database pusat. Web adalah pintu masuknya.

- Perubahan di web tersimpan di perangkat, lalu terkirim otomatis sekitar 2 detik setelah disimpan bila URL Web App Apps Script terisi.
- Bila internet putus, perubahan mengantre dan terkirim saat internet kembali.
- Setelah masuk, bila data perangkat berbeda dengan Sheets, muncul modal sync wajib. Tekan **Sync ke Sheets** dan tunggu sampai selesai sebelum bekerja.
- **Tarik Data dari Sheets** mengganti data perangkat dengan isi Sheets. Pakai hanya bila yakin data Sheets yang benar.
- **Tes Koneksi** memeriksa apakah Apps Script menjawab.

Dua istilah yang sering tertukar:

- **ID Penerapan** adalah identitas deployment Apps Script yang terlihat di dalam URL Web App. Ini bukan kata sandi.
- **Token Sync** adalah kata sandi rahasia buatan sendiri. Nilai yang sama harus diisi di Pengaturan web dan di tab pengaturan Sheets pada kunci token_sync. Tanpa token yang cocok, Apps Script menolak membaca dan menulis data.

Jangan mengubah isi Sheets secara langsung. Bila ada data yang salah, perbaiki lewat web.

## 17. Data Dummy dan Mengosongkan Data

Sistem mulai dalam keadaan kosong.

- **Isi Data Dummy** di Pengaturan mengisi contoh data untuk belajar dan mencoba fitur. Data dummy ikut terkirim ke Sheets bila sync terhubung.
- **Hapus Semua Data** mengosongkan data operasional di perangkat. Pengaturan tetap. Data di Sheets tidak berubah sampai sync berikutnya.
- Kedua tombol ini hanya tampil pada akses pemilik.

Sebelum data asli dimasukkan, kosongkan dulu data dummy, lalu sync, dan periksa Sheets sudah bersih.

## 18. Alur Kerja Harian, Mingguan, dan Bulanan

Harian:

1. Masuk memakai PIN.
2. Masuk memakai PIN pemilik bila perlu mengubah data.
3. Lihat Dashboard dan jadwal les hari ini.
4. Catat kehadiran setiap sesi selesai.
5. Catat pembayaran yang masuk hari itu.

Mingguan:

1. Periksa tagihan belum lunas dan kirim pengingat WhatsApp.
2. Periksa kredit pengganti yang belum dipakai dan paket yang hampir habis.
3. Tindak lanjuti trial yang belum dihubungi.

Bulanan:

1. Jalankan generator sesi untuk bulan berikutnya.
2. Jalankan generator tagihan SPP.
3. Periksa piutang dan umur piutang di Dashboard.
4. Rekap honor guru, bayar, lalu tandai sudah dibayar.
5. Periksa pemasukan dan pengeluaran bulan berjalan.

## 19. Pemecahan Masalah

**PIN salah terus.** Pastikan PIN pemilik yang dimasukkan. Setelah 5 kali salah, tunggu 1 menit. Tidak ada menu lupa PIN, hubungi pengembang bila PIN hilang.

**Data tidak bisa diubah.** Sistem sedang Mode Baca Saja karena masuk memakai PIN prototipe. Muat ulang halaman lalu masuk memakai PIN pemilik.

**Tes Koneksi gagal.** Periksa URL Web App Apps Script dan Token Sync. Token di web harus sama persis dengan token_sync di Sheets.

**Data di HP dan laptop berbeda.** Selesaikan sync di kedua perangkat. Perangkat yang datanya paling baru sync lebih dulu, perangkat lain menarik data dari Sheets.

**Jadwal ditolak karena bentrok.** Guru, ruangan, atau siswa sudah dipakai pada jam tersebut. Ubah jam, guru, atau ruangan.

**Siswa paket tidak bisa ditandai hadir.** Saldo paket habis. Perpanjang paket atau tambah kredit lebih dulu.

**Tagihan tidak muncul.** Pastikan enrollment siswa aktif dan generator SPP sudah dijalankan untuk periode tersebut.

## 20. Keamanan dan Batasan

- PIN pemilik membuka semua akses, PIN prototipe hanya Mode Baca Saja.
- Mode Baca Saja membuat prototipe hanya bisa dilihat, belum bisa menulis data, dan pengaturan sync disembunyikan.
- Token Sync mengunci database Sheets dari orang yang hanya tahu URL Apps Script.
- Bila Token Sync pernah terkirim lewat chat atau terlihat orang lain, segera ganti token di Sheets dan di Pengaturan web.
- Data asli siswa, nomor WhatsApp orang tua, tagihan, dan honor guru tidak boleh dimasukkan ke alat prototipe publik seperti Gemini Canvas.
- Sistem ini adalah prototipe operasional untuk pemilik dan admin. Guru dan orang tua belum mempunyai akun sendiri.
- Pembukuan jurnal lengkap, pembayaran online otomatis, dan pengingat WhatsApp otomatis belum termasuk.

Untuk kebutuhan yang lebih besar, misalnya akun per guru dan orang tua, hak akses berbeda, domain sendiri, dan keamanan tingkat server, tersedia opsi hosting dan framework yang dijelaskan pada dokumen penawaran terpisah.
