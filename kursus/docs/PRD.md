# PRD - Sistem Les Musik

Dokumen kebutuhan produk, versi blueprint 13 Desember 2026. Nama tempat les dan tarif belum ditentukan pemilik, jadi dokumen ini memakai istilah generik dan tidak mengarang data usaha.

## Masalah

Tempat les musik mencatat siswa, jadwal, absensi, SPP, dan honor guru di tempat yang terpisah, biasanya chat WhatsApp, buku, dan spreadsheet lepas. Akibatnya jadwal guru atau ruangan bisa bentrok, SPP yang belum dibayar mudah terlewat, sisa paket dan kelas pengganti jadi bahan sengketa dengan orang tua, dan honor guru dihitung ulang manual tiap akhir bulan.

## Pengguna

Usulan awal, menunggu keputusan pemilik:

| Pengguna | Tugas harian |
| --- | --- |
| Pemilik | Melihat Dashboard, piutang, pemasukan, pengeluaran, beban guru, dan rekap honor. Bisa input data bila perlu. |
| Admin | Input siswa baru, jadwal, absensi, tagihan, dan pembayaran. Mengirim pengingat WhatsApp. |
| Guru | Melihat jadwalnya, input absensi dan catatan les. Hanya dibangun bila pemilik memutuskan guru ikut memakai sistem. |

Masuk memakai PIN bersama seperti JPT Garage untuk MVP. Bila guru ikut memakai, pertimbangkan PIN per guru di Tahap 2 supaya absensi dan catatan les jelas siapa yang mengisi.

## Tujuan

1. Satu catatan untuk satu siswa, dari trial, pendaftaran, jadwal tetap, sampai berhenti.
2. Jadwal tidak bentrok untuk guru, ruangan, dan siswa yang sama.
3. Tagihan terbit lebih dulu, pemasukan tercatat saat uang benar-benar diterima.
4. Piutang SPP selalu terlihat di Dashboard, lengkap dengan umur piutangnya.
5. Sisa paket dan kredit kelas pengganti selalu bisa diaudit per transaksi, tidak pernah negatif.
6. Honor guru terhitung dari sesi yang benar-benar terjadi.
7. Sistem gratis: hosting GitHub Pages, database Google Sheets.

## Keputusan Terkunci (13 Desember 2026)

Pemilik memilih rekomendasi nomor 1 untuk semua pertanyaan awal:

1. Model bayar keduanya: SPP bulanan untuk siswa rutin dan paket pertemuan untuk siswa fleksibel.
2. Izin dan sakit mendapat kelas pengganti dengan syarat kabar minimal 24 jam, batas kredit belum dipakai, dan tanggal kedaluwarsa. Nilai batas dan masa kedaluwarsa final diatur di Pengaturan.
3. Honor guru dihitung per sesi yang benar-benar terjadi, tarif menurut instrumen dan level.
4. Pemakai MVP adalah pemilik dan admin saja, masuk memakai PIN bersama. Guru belum ikut memakai sistem.
5. Prototipe dashboard data dummy dibangun lebih dulu sebelum sistem operasional.

Yang masih belum ditentukan: nama tempat les, instrumen yang dibuka, ruangan, durasi, tarif, jatuh tempo SPP, dan denda keterlambatan.

## Ruang Lingkup MVP

| Halaman | Fungsi |
| --- | --- |
| Login | Gerbang PIN bersama. Perangkat baru membuat PIN sendiri, tidak ada PIN bawaan di kode. |
| Dashboard | Siswa Aktif, Les Hari Ini, Piutang Belum Lunas, Pemasukan Bulan Ini, Pengeluaran Bulan Ini, Kredit Pengganti Belum Dipakai, daftar les hari ini yang belum diabsen, daftar tagihan lewat jatuh tempo dengan tombol WhatsApp, daftar paket hampir habis, grafik pemasukan dan pengeluaran 6 bulan, grafik pendapatan per instrumen, status Sync. |
| Siswa dan Keluarga | Data keluarga dan orang tua pembayar, nomor WhatsApp, anak-anak dalam keluarga yang sama, status aktif, cuti, atau berhenti beserta tanggalnya. |
| Guru | Nama, instrumen yang diajar, level yang diajar, tarif honor, status aktif. |
| Program dan Tarif | Instrumen, privat atau grup, durasi, level atau grade, kapasitas grup, tarif SPP atau paket, biaya pendaftaran. Tarif baku bisa di-custom per enrollment tanpa mengubah tarif baku. |
| Enrollment | Hubungan siswa, program, guru, jadwal tetap mingguan, ruangan, tanggal mulai, dan tanggal akhir. Satu siswa bisa punya lebih dari satu enrollment, misalnya piano dan vokal. |
| Jadwal dan Sesi | Kalender hari ini dan minggu ini. Sesi dibuat otomatis dari jadwal tetap, bisa ditambah manual untuk trial, kelas pengganti, dan les tambahan. Sistem menolak bentrok guru, ruangan, dan siswa. |
| Absensi | Status per peserta: Hadir, Terlambat, Izin, Sakit, Alpa, Batal Guru, Batal Libur. Guru aktual dicatat bila ada guru pengganti. Catatan les singkat dan lagu atau materi terakhir. |
| Kredit Paket dan Pengganti | Ledger masuk dan keluar. Saldo dihitung dari ledger, tidak bisa diketik langsung, tidak boleh negatif. Kredit pengganti punya tanggal kedaluwarsa. |
| Tagihan | Tagihan SPP, paket, pendaftaran, buku, ujian, dan konser. Harga disimpan sebagai snapshot saat tagihan terbit. Jatuh tempo, diskon kakak beradik sebagai baris tersendiri, pembayaran sebagian, status Belum Lunas, Lunas Sebagian, atau Lunas. Generator tagihan bulanan tidak boleh membuat tagihan ganda. |
| Pembayaran dan Pemasukan | Pembayaran tagihan dicatat per transaksi dengan metode Tunai, Transfer, QRIS, atau Lainnya. Pemasukan lain diinput manual. Kwitansi bisa dikirim via WhatsApp. |
| Pengeluaran | Kategori: Honor Guru, Sewa, Listrik dan Air, Peralatan, Buku dan Materi, Transportasi, Konsumsi, Lain-lain. |
| Honor Guru | Rekap per guru per periode dari sesi yang memenuhi syarat, tarif snapshot per sesi, status Belum Dibayar atau Sudah Dibayar. Rekap yang sudah dibayar dikunci, koreksi masuk periode berikutnya. |
| Trial dan Calon Siswa | Nama, nomor WhatsApp, instrumen, tanggal trial, status Belum Dihubungi, Trial Terjadwal, Daftar, atau Tidak Jadi. |
| Progress Sederhana | Level atau grade saat ini, jalur ujian, tanggal ujian terakhir dan berikutnya, catatan les terakhir. |
| Pengaturan | Nama tempat les, ruangan dan jam operasional, hari libur, kebijakan kelas pengganti, jatuh tempo SPP, denda keterlambatan bila ada, URL Apps Script, Tes Koneksi, kode Apps Script, struktur tab Sheets, tombol Sync, tombol Isi Data Dummy, tombol Hapus Semua Data. |

## Tahap 2

| Fitur | Catatan |
| --- | --- |
| Portal Orang Tua | Lihat jadwal, tagihan, dan progress anak. Menambah permukaan keamanan, jadi sesudah MVP stabil. |
| Pembayaran Online Otomatis | QRIS atau virtual account dengan rekonsiliasi otomatis. MVP cukup catat metode bayar dan konfirmasi admin. |
| Rapor Progress Formal | Rapor berkala, practice log, dan berbagi file partitur atau audio. |
| Konser dan Ujian | Peserta, lagu yang ditampilkan, biaya, dan rundown. |
| Inventaris dan Sewa Alat | Unit per nomor seri, kondisi, peminjam, tanggal kembali, deposit. Naik ke MVP hanya bila sewa alat memang layanan utama sejak awal. |
| Pembukuan Lengkap | Jurnal, buku besar, dan neraca seperti JPT Garage, bila pemilik memang membutuhkannya. |
| PIN per Guru dan Peran | Bila guru ikut input absensi dan catatan les. |
| Multi Cabang | Hanya bila tempat les benar-benar membuka cabang kedua. |

## Alur Utama

### Alur 1: Siswa Baru Daftar

Admin mengisi data keluarga dan siswa, memilih program dan guru, menentukan jadwal tetap dan ruangan. Sistem memeriksa bentrok jadwal. Tagihan pendaftaran dan SPP atau paket pertama terbit, lalu dikirim via WhatsApp ke orang tua. Pemasukan tercatat saat pembayaran diterima.

### Alur 2: Les Berjalan Tiap Minggu

Sesi minggu ini sudah terbentuk dari jadwal tetap. Admin atau guru mengisi absensi dan catatan les. Sesi yang hadir mengurangi kredit paket. Izin atau sakit mengikuti kebijakan kelas pengganti yang diatur di Pengaturan. Honor guru bertambah hanya untuk sesi yang memenuhi syarat.

### Alur 3: Tagihan Bulanan dan Piutang

Di awal periode, admin menjalankan generator tagihan. Sistem membuat satu tagihan per keluarga untuk periode itu, dengan rincian per anak dan program, dan menolak membuat tagihan kedua untuk keluarga dan periode yang sama. Tagihan yang lewat jatuh tempo tampil di Dashboard dengan tombol pengingat WhatsApp. Pembayaran sebagian tetap tercatat dan sisa piutangnya terlihat.

### Alur 4: Tutup Bulan

Pemilik membuka Dashboard dan rekap honor. Pemasukan, pengeluaran, piutang, siswa baru dan berhenti, tingkat kehadiran, serta honor tiap guru terlihat dari data yang sama. Rekap honor yang sudah dibayar dikunci.

## Aturan yang Mengikat Semua Halaman

- Satu kejadian dicatat satu kali, lalu sistem yang menyebarkan dampaknya ke kredit, tagihan, dan honor.
- Saldo kredit tidak bisa diketik langsung. Kredit hanya berubah lewat ledger.
- Harga dan tarif disimpan sebagai snapshot pada tagihan dan sesi. Tarif baru hanya berlaku untuk tagihan dan periode berikutnya.
- Baris otomatis tidak diedit di halaman turunannya. Perbaikan dilakukan di halaman asalnya.
- Data lama diubah statusnya menjadi Batal, Cuti, atau Berhenti, bukan dihapus permanen dari Sheets.
- Perubahan data tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web.
- Kebijakan kelas pengganti, jatuh tempo, denda, dan minggu kelima adalah pengaturan, bukan aturan keras di kode.

## Kriteria Sukses

- Pemilik membuka Dashboard dan langsung tahu les hari ini, piutang yang belum dibayar, dan paket yang hampir habis.
- Tidak ada jadwal bentrok guru, ruangan, atau siswa yang lolos tanpa peringatan.
- Satu tagihan yang lunas tercatat benar di tiga tempat: tagihan, pemasukan, dan kwitansi WhatsApp.
- Sisa kredit paket dan kelas pengganti bisa dijelaskan per transaksi ke orang tua.
- Rekap honor guru cocok dengan absensi sesi pada periode itu.
- Semua halaman bisa dipakai dari HP, termasuk tombol dan formulir.
