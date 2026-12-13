# TESTING - Sistem Les Musik

## Dataset Test

Data dummy untuk review, semua nama dan nomor jelas dummy:

- 3 keluarga, salah satunya punya dua anak untuk uji diskon kakak beradik.
- 5 siswa, 2 guru, 3 program: piano privat 45 menit, gitar privat 30 menit, vokal grup 60 menit.
- Jadwal tetap yang menghasilkan sesi bulan ini, termasuk satu sesi izin, satu sakit, satu alpa, dan satu batal guru.
- Satu tagihan lunas, satu lunas sebagian, satu lewat jatuh tempo.
- Satu paket sisa 1 pertemuan dan satu kredit kelas pengganti yang mau kedaluwarsa.
- Satu trial yang belum di-follow-up.

## Checklist Per Halaman

### Login dan Sync

- Perangkat baru membuka alur Buat PIN, PIN yang tidak sama ditolak.
- Perubahan data terkirim otomatis ke Sheets dan status menjadi Tersinkron.
- Internet mati saat input, data tetap tersimpan dan terkirim saat internet kembali.
- Perangkat kosong bisa Tarik Data dari Sheets ke Web.

### Siswa, Guru, dan Program

- Satu keluarga bisa punya dua anak dan satu tagihan keluarga.
- Siswa cuti dan berhenti tidak lagi dibuatkan sesi dan tagihan baru, riwayat lama tetap tampil.
- Tarif program diubah, tagihan lama tidak ikut berubah.

### Jadwal dan Absensi

- Jadwal bentrok guru ditolak, bentrok ruangan ditolak, bentrok siswa ditolak.
- Kelas grup menolak peserta melebihi kapasitas program.
- Sesi pada hari libur menjadi Batal Libur, bukan hilang.
- Guru pengganti tercatat sebagai guru aktual dan honor masuk ke guru pengganti.
- Absensi izin, sakit, dan alpa mengikuti kebijakan kelas pengganti di Pengaturan.

### Kredit Paket dan Pengganti

- Sesi hadir mengurangi kredit paket tepat satu.
- Saldo kredit tidak bisa menjadi negatif dan tidak bisa diketik langsung.
- Kredit pengganti kedaluwarsa sesuai tanggalnya dan tampil di daftar aksi sebelum kedaluwarsa.
- Riwayat ledger bisa menjelaskan saldo ke orang tua per transaksi.

### Tagihan dan Pembayaran

- Generator tagihan bulanan yang dijalankan dua kali tidak membuat tagihan kedua.
- Pembayaran sebagian mengubah status menjadi Lunas Sebagian dan sisa piutang benar.
- Tagihan lewat jatuh tempo tampil di Dashboard dengan umur piutang dan tombol WhatsApp yang membuka nomor orang tua yang benar.
- Kwitansi WhatsApp hanya terkirim sesudah pembayaran tercatat.

### Honor Guru

- Honor hanya dari sesi yang memenuhi syarat dan guru aktualnya.
- Sesi trial, kelas pengganti, dan sesi batal mengikuti aturan honor di Pengaturan.
- Rekap yang sudah dibayar terkunci, koreksi masuk periode berikutnya.

### Mobile dan Desktop

- Semua halaman diuji live sesudah login dengan data dummy pada lebar HP, tablet, dan desktop.
- Drawer burger mobile berisi semua menu dan bisa dipakai dengan satu tangan.
- Tabel di HP tampil sebagai kartu, tombol minimal 44px, tidak ada teks yang tumpang tindih.

## Uji yang Belum Dilakukan

Semua uji di atas belum dilakukan karena sistemnya belum dibangun. Dokumen ini adalah checklist untuk fase build dan QA, mengikuti cara QA JPT Garage.
