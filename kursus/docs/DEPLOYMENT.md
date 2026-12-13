# DEPLOYMENT - Sistem Les Musik

Urutan deploy mengikuti pola JPT Garage. Belum dijalankan, menunggu keputusan pemilik di `TASK_INSTRUCTIONS.md`.

## 1. Prototipe Dashboard dengan Gemini Canvas

1. Siapkan data dummy tanpa nama dan kontak asli.
2. Ikuti tiga prompt di `PROMPT-GEMINI-CANVAS.md`.
3. Periksa beberapa angka hasil generate terhadap data dummy.
4. Pakai hasilnya hanya untuk memutuskan bentuk Dashboard, bukan untuk data operasional.

## 2. Buat Google Sheets

1. Buat satu file Google Sheets baru untuk sistem les musik.
2. Jangan mengisi data operasional manual di Sheets.
3. Struktur tab dibuat otomatis oleh fungsi `setupSheets()` di Apps Script.

## 3. Sambungkan Lewat Google Apps Script

1. Di file Sheets, buka Extensions lalu Apps Script.
2. Tempel kode Apps Script dari halaman Pengaturan sistem web.
3. Jalankan `setupSheets()` sekali dan setujui izin yang diminta Google.
4. Deploy sebagai Web App, Execute as Me, Who has access Anyone.
5. Salin URL hasil deploy yang berakhiran `/exec`.
6. Tempel URL itu di halaman Pengaturan sistem web, lalu tekan Tes Koneksi.

## 4. Deploy Web ke GitHub Pages

1. Folder proyek di repo GitHub Pages pemilik adalah `kursus/`, keputusan pemilik 13 Desember 2026, sehingga alamatnya https://christianelka.github.io/kursus/
2. Satu file `index.html` sebagai aplikasi, folder `docs/` berisi dokumen ini.
3. Satu perubahan satu commit, pesan commit diawali emoji, tanpa commit bernomor seperti (1/4).
4. Push hanya sesudah pemilik memberi persetujuan untuk push itu.

## 5. Sync Pertama

1. Buka web, buat PIN perangkat, isi nama tempat les dan pengaturan dasar.
2. Isi data dummy untuk review, periksa Dashboard dan semua halaman di HP dan laptop.
3. Hapus data dummy, lalu input data asli lewat web.
4. Periksa status Sync berubah menjadi Tersinkron dan tab Sheets terisi dari web.

## Troubleshooting

| Gejala | Periksa |
| --- | --- |
| Halaman GitHub Pages 404 sesaat setelah push | Tunggu deploy Pages selesai, lalu muat ulang tanpa cache |
| Tes Koneksi gagal | URL Apps Script harus berakhiran `/exec`, deployment masih aktif, dan aksesnya Anyone |
| Status Menunggu Sync tidak berubah | Internet perangkat, URL Apps Script, dan apakah kode Apps Script sudah di-deploy ulang sebagai versi baru |
| Data web dan Sheets tidak sama | Jalankan Sync manual dan baca pratinjau perbedaan, jangan menimpa tanpa memilih |
| Ganti HP lalu data kosong | Tarik Data dari Sheets ke Web di layar Sync, jangan input ulang manual |
| Tagihan bulanan terbit dua kali | Periksa kunci unik keluarga dan periode, ini bug yang harus menghentikan generator sampai diperbaiki |
