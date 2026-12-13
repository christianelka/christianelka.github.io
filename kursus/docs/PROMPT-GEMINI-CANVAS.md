# PROMPT-GEMINI-CANVAS - Prototipe Dashboard Les Musik

Tiga prompt siap salin untuk mengikuti tutorial dashboard Google Sheets memakai Gemini Canvas, disesuaikan untuk tempat les musik.

Peringatan: pakai data dummy saja. Jangan lampirkan Sheets berisi nama siswa asli, nomor WhatsApp orang tua, piutang per keluarga, atau honor guru, karena tautan berbagi Gemini Canvas bersifat publik dan data aplikasi di dalamnya bisa dilihat serta diedit siapa pun yang punya tautan.

## Siapkan Data Dummy

Buat satu Google Sheets dummy dengan tab datar bernama `DashboardData`, satu baris untuk satu sesi les, kolomnya:

`tanggal`, `bulan`, `instrumen`, `program`, `guru`, `ruangan`, `status_absensi`, `jumlah_siswa`, `tagihan_bulan_ini`, `terbayar_bulan_ini`, `piutang`, `pengeluaran_bulan_ini`, `kredit_pengganti_belum_dipakai`, `paket_hampir_habis`

Isi beberapa puluh baris dummy yang masuk akal supaya grafiknya terlihat.

## Prompt 1: Baca Dulu, Jangan Buat Dashboard

```text
Saya melampirkan Google Sheets data dummy tempat les musik. Baca semua tab dan kolomnya terlebih dahulu. Jangan buat dashboard dulu.

Laporkan kembali:
1. Nama tab dan kolom yang kamu temukan.
2. Arti tiap kolom menurut pemahamanmu.
3. Angka ringkasan yang bisa dihitung dari data ini, misalnya siswa aktif, les hari ini, piutang belum lunas, pemasukan bulan ini, dan pengeluaran bulan ini.
4. Kolom yang membingungkan atau datanya tidak konsisten.

Jangan mengarang kolom atau angka yang tidak ada di Sheets.
```

Periksa laporan Gemini terhadap Sheets dummy. Bila ada kolom yang salah dibaca, betulkan dulu sebelum lanjut.

## Prompt 2: Buat Dashboard di Canvas

```text
Sekarang buat dashboard interaktif di Canvas dari data dummy yang sudah kamu baca.

Judul: Dashboard Les Musik

Bagian atas, kartu KPI:
- Siswa Aktif
- Les Hari Ini
- Piutang Belum Lunas
- Pemasukan Bulan Ini
- Pengeluaran Bulan Ini
- Kredit Pengganti Belum Dipakai

Bagian tengah:
- Grafik batang Pemasukan dan Pengeluaran 6 Bulan Terakhir
- Grafik Pendapatan per Instrumen
- Grafik Tingkat Kehadiran per Bulan

Bagian bawah, daftar aksi:
- Tagihan Lewat Jatuh Tempo
- Les Hari Ini Belum Diabsen
- Paket Hampir Habis
- Trial Belum Di-follow-up

Tambahkan filter Bulan, Instrumen, dan Guru. Semua kartu, grafik, dan daftar harus berubah mengikuti filter.

Tampilan: bersih, satu warna aksen, tanpa gradien, angka uang format Rupiah Indonesia, label Bahasa Indonesia dengan Title Case, nyaman dibaca di HP dan laptop.
```

## Prompt 3: Periksa dan Rapikan

```text
Periksa dashboard yang baru kamu buat terhadap data di Sheets.

1. Cocokkan tiap kartu KPI dengan hitungan manual dari data. Sebutkan angka dashboard dan angka dari Sheets, tandai yang tidak sama.
2. Pastikan filter Bulan, Instrumen, dan Guru benar-benar mengubah semua kartu, grafik, dan daftar.
3. Rapikan label yang belum Title Case dan angka uang yang belum format Rupiah.
4. Jangan menambah metrik, nama, atau angka yang tidak ada di Sheets.

Laporkan hasil pemeriksaanmu sebelum mengubah apa pun yang mengubah angka.
```

## Sesudah Prototipe Jadi

Catat bagian dashboard yang disukai dan yang tidak, lalu bawa keputusan itu ke build sistem operasional pola JPT Garage. Prototipe Canvas tidak dipakai untuk data asli dan tidak menggantikan sistem web, karena datanya snapshot dan tidak menegakkan aturan jadwal, kredit, tagihan, dan honor.
