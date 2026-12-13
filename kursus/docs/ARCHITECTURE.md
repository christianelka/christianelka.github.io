# ARCHITECTURE - Sistem Les Musik

## Ringkasan

Mengikuti pola JPT Garage. Tiga lapis, tanpa server sendiri dan tanpa database berbayar.

```text
Pemakai (HP atau laptop)
  |
  v
GitHub Pages: satu file HTML, CSS, JavaScript
  |  HTTPS, fetch ke URL Web App
  v
Google Apps Script: Web App, Execute as Me, akses Anyone
  |  SpreadsheetApp
  v
Google Sheets: satu file, banyak tab
```

GitHub Pages hanya menampilkan web. Apps Script adalah perantara yang membaca dan menulis Sheets sekaligus menegakkan aturan data. Sheets adalah gudang data.

Gemini Canvas hanya dipakai sebagai prototipe tampilan dashboard dengan data dummy. Ia bukan bagian arsitektur operasional, karena hasilnya snapshot dan tautan berbaginya publik.

## Komponen

### 1. Web Statis Satu File

- Semua halaman, gaya, dan logika dalam satu file HTML, seperti `jopat/index.html`.
- Navigasi sidebar di desktop, drawer dari kiri lewat tombol burger di mobile.
- Login PIN bersama. Tidak ada PIN bawaan di kode, perangkat baru membuat PIN sendiri.
- Data tersimpan di localStorage perangkat, perubahan dikirim otomatis ke Sheets sekitar 2 detik setelah disimpan, mengantre saat internet mati.
- Modal Sync Wajib saat aplikasi dibuka, seperti JPT Garage, supaya perangkat tidak bekerja dengan data basi.
- Grafik memakai Chart.js dengan cadangan tampilan sederhana bila CDN gagal, tabel tetap tampil penuh.

### 2. Google Apps Script

- Kode ditempel di Extensions, Apps Script, di dalam file Sheets, lalu di-deploy sebagai Web App.
- Fungsi: `setupSheets()` membuat tab dan judul kolom, `doGet` untuk membaca dan memeriksa sync, `doPost` untuk menerima perubahan dengan upsert berdasarkan kolom `id`.
- Validasi aturan kritis dilakukan di server, bukan hanya di tampilan: bentrok jadwal, saldo kredit tidak negatif, tagihan bulanan tidak ganda, dan PIN atau token permintaan.
- Penulisan bersamaan dikunci dengan LockService supaya dua admin yang menyimpan bersamaan tidak saling menimpa.
- Operasi buat tagihan dan buat sesi bersifat idempoten: menjalankan ulang perintah yang sama menghasilkan jawaban sudah ada, bukan baris kedua.

### 3. Google Sheets

Satu file, baris pertama tiap tab adalah judul kolom, setiap baris data wajib punya ID unik di kolom pertama.

| Tab | Isi utama |
| --- | --- |
| keluarga | id, nama_keluarga, nama_orang_tua, no_wa, alamat, keterangan, aktif |
| siswa | id, keluarga_id, nama, tanggal_lahir, sekolah, status, tanggal_mulai, tanggal_berhenti, aktif |
| guru | id, nama, instrumen, level_diajar, no_wa, tarif_honor, status, aktif |
| program | id, nama, instrumen, jenis_privat_grup, durasi_menit, level, kapasitas, tarif_spp, tarif_paket, jumlah_pertemuan_paket, biaya_pendaftaran, aktif |
| enrollment | id, siswa_id, program_id, guru_id, hari, jam_mulai, durasi_menit, ruangan, tanggal_mulai, tanggal_akhir, tarif_snapshot, status |
| sesi | id, enrollment_id, tanggal, jam_mulai, jam_selesai, guru_id, guru_aktual_id, ruangan, jenis, status_sesi, sesi_asal_id, keterangan |
| sesi_peserta | id, sesi_id, siswa_id, status_absensi, catatan_les, materi_terakhir, dampak_kredit, dampak_honor |
| kredit_ledger | id, siswa_id, enrollment_id, jenis_kredit, arah, jumlah, sesi_id, tanggal, tanggal_kedaluwarsa, keterangan, status |
| tagihan | id, keluarga_id, periode, tanggal_terbit, jatuh_tempo, total, total_terbayar, status, kunci_unik |
| tagihan_item | id, tagihan_id, siswa_id, program_id, guru_id, jenis, keterangan, jumlah, harga_snapshot, diskon, subtotal |
| pembayaran | id, tagihan_id, tanggal, metode_bayar, jumlah, keterangan, status |
| pemasukan | id, tanggal, sumber, keterangan, metode_bayar, jumlah, tagihan_id, status |
| pengeluaran | id, tanggal, kategori, keterangan, metode_bayar, jumlah, penerima, status |
| honor | id, guru_id, periode, jumlah_sesi, total_honor, status_bayar, tanggal_dibayar |
| honor_rincian | id, honor_id, sesi_id, siswa_id, tarif_snapshot, jumlah |
| leads_trial | id, nama, no_wa, instrumen, tanggal_trial, guru_id, status, siswa_id, keterangan |
| progress | id, siswa_id, program_id, level_saat_ini, jalur_ujian, tanggal_ujian_terakhir, hasil_ujian, tanggal_ujian_berikutnya |
| hari_libur | id, tanggal, keterangan |
| pengaturan | kunci, nilai |
| audit_log | id, waktu, aktor, aksi, tabel, baris_id, keterangan |

Tab `event` dan `inventaris` ditambahkan di Tahap 2 bila konser dan sewa alat dibangun.

## ID dan Status

- ID berurutan per jenis dan tidak pernah dipakai ulang, contoh `KEL-001` keluarga, `SIS-001` siswa, `GUR-001` guru, `PRG-001` program, `ENR-001` enrollment, `SES-2601` sesi, `TAG-2601` tagihan, `BYR-001` pembayaran, `PM-101` pemasukan, `PG-101` pengeluaran.
- Counter ID tersimpan persisten di perangkat dan dibandingkan dengan nomor tertinggi di Sheets, seperti perbaikan QA JPT Garage.
- Penghapusan dicatat sebagai tombstone dan dikirim ke Sheets sebagai status Batal atau aktif false.
- Status absensi: Hadir, Terlambat, Izin, Sakit, Alpa, Batal Guru, Batal Libur.
- Status tagihan: Belum Lunas, Lunas Sebagian, Lunas, Batal.
- Metode bayar: Tunai, Transfer, QRIS, Lainnya.

## Aturan Data Kritis

1. Bentrok jadwal diperiksa untuk guru aktual, ruangan, dan tiap siswa peserta pada tanggal dan jam yang tumpang tindih. Kelas grup memeriksa kapasitas program.
2. Saldo kredit selalu dihitung dari `kredit_ledger`. Sesi hadir pada paket mengurangi satu kredit. Bila saldo nol, sistem memblokir atau menandai perlu perpanjangan sesuai pengaturan, tidak diam-diam negatif.
3. Dampak absensi dipisah tiga: dampak kredit, dampak tagihan, dan dampak honor. SPP bulanan tidak otomatis berkurang karena izin kecuali kebijakan mengaturnya.
4. Kredit kelas pengganti menyimpan sesi asalnya, syarat pemberitahuan, batas jumlah belum dipakai, dan tanggal kedaluwarsa. Kredit karena guru batal dibedakan jenisnya dari kredit izin siswa.
5. Siswa cuti atau berhenti memakai tanggal efektif. Generator sesi dan tagihan berhenti mengikuti status itu, riwayat dan piutang lama tetap ada.
6. Tagihan dan honor menyimpan harga dan tarif snapshot. Mengubah tarif program tidak mengubah tagihan lama.
7. Tagihan keluarga berisi rincian per anak dan program. Diskon kakak beradik adalah baris diskon tersendiri.
8. Kunci unik tagihan adalah keluarga, periode, dan jenis tagihan. Generator yang dijalankan dua kali tidak membuat tagihan kedua.
9. Pembayaran adalah baris tersendiri. Status tagihan dihitung dari total pembayaran. Koreksi memakai baris pembalik, bukan mengedit pembayaran lama tanpa jejak.
10. Honor dihitung dari sesi dengan guru aktual dan status yang memenuhi syarat. Sesi trial, kelas pengganti, dan sesi batal punya aturan honor yang eksplisit di Pengaturan.
11. Hari libur dan aturan minggu kelima adalah pengaturan. Sesi pada hari libur ditandai Batal Libur, bukan dihapus.
12. Perubahan tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web.

## Batasan Arsitektur

- Aman untuk pemakai sedikit, sekitar pemilik, admin, dan beberapa guru. Dua perangkat yang mengubah baris yang sama hampir bersamaan, yang terakhir disimpan yang dipakai, dan hal itu dicatat di audit log.
- Nyaman sampai ribuan baris. Data bertahun-tahun perlu diarsip ke file Sheets terpisah.
- Input tetap tersimpan di perangkat tanpa internet dan terkirim saat internet kembali.
- Akun Google gratis punya batas pemakaian harian Apps Script. Untuk skala les kecil, batas ini umumnya tidak tercapai.
- PIN bersama adalah kunci bersama, bukan autentikasi per orang. Lihat `SECURITY.md`.
