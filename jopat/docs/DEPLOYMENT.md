# DEPLOYMENT - JPT Garage

## Ringkasan

Ada tiga langkah deploy: push file ke GitHub Pages, buat file Google Sheets, lalu sambungkan keduanya lewat Google Apps Script. Setelah itu data terkirim otomatis ke Sheets tiap ada perubahan.

## 1. Deploy Web ke GitHub Pages

Repo: `christianelka/christianelka.github.io`. Cabang: `main`. Folder: `jopat/`. File: `jopat/index.html`.

1. Pastikan file `jopat/index.html` sudah benar di clone lokal (`~/workspace/gitwork/christianelka.github.io`).
2. Tarik perubahan terbaru: `git fetch origin`, lalu `git pull --rebase`.
3. Salin file hasil build ke `jopat/index.html`.
4. Commit satu kali dengan pesan diawali emoji, contoh: `✨ JPT Garage: tambah tombol Isi Data Dummy untuk review`.
5. Push: `git push origin main`.
6. Buka https://christianelka.github.io/jopat/

Catatan: GitHub Pages mengambil dari cabang `main`. Tidak ada langkah build. File HTML langsung ditayangkan.

## 2. Buat Google Sheets

File sudah dibuat pada 8 Desember 2026. Bila perlu membuat ulang, ikuti langkah ini:

1. Buat file Google Sheets baru dengan nama "JPT Garage - Sistem Inventaris".
2. Buat 12 tab dengan nama persis: barang, stok_masuk, stok_keluar, servis, servis_rincian, pemasukan, pengeluaran, akun, jurnal, jasa_baku, mekanik, pengaturan.
3. Isi baris pertama tiap tab dengan judul kolom sesuai tabel di `ARCHITECTURE.md`.
4. Bekukan baris pertama tiap tab.
5. Isi tab pengaturan dengan kunci dan nilai: `nama_bengkel` (JPT Garage), `mekanik`, `kategori_pengeluaran`, 14 baris `jasa_baku`, `last_sync`, `last_auto_sync`, `sync_perangkat`, dan `sync_keterangan`. Baris `pin` lama di tab ini sudah tidak dipakai lagi oleh web sejak 9 Desember 2026 (PIN hanya tersimpan per perangkat).
6. Jangan ubah nama tab atau urutan kolom setelah sistem berjalan.

## 3. Sambungkan Lewat Google Apps Script

1. Buka file Sheets, lalu klik Extensions, Apps Script.
2. Hapus semua isi editor yang ada. Bila project sudah punya dua file yang berisi kode yang sama, hapus salah satunya. Kode yang ditempel dua kali membuat deployment error `Identifier 'HEADERS' has already been declared`.
3. Buka web JPT Garage, masuk dengan PIN, buka Pengaturan, scroll ke Kode Apps Script, klik Salin Kode.
4. Tempel kode itu di editor Apps Script, lalu simpan.
5. Pilih fungsi `setupSheets()` di kotak atas editor, klik Run. Bila muncul minta izin, pilih akun Google yang punya file Sheets, klik Advanced, lalu Go to, lalu Allow. Langkah ini sekali saja dan membuat 12 tab beserta judul kolom otomatis.
6. Klik Deploy, New deployment, pilih Web app.
7. Isi Execute as: Me, Who has access: Anyone, lalu Deploy dan Allow lagi.
8. Salin URL Web App yang muncul. URL berakhiran `/exec`.
9. Kembali ke web JPT Garage, buka Pengaturan, tempel URL itu di kolom URL Web App Google Apps Script, klik Simpan URL, lalu klik Tes Koneksi.
10. Bila berhasil, badge berubah menjadi Terhubung ke Sheets.

Catatan: kode Apps Script versi 4-WIB sudah ter-deploy dan berfungsi di URL `https://script.google.com/macros/s/AKfycbw7QBErAnI2xvHXwhZcdQMKp18_mdECDJiNWdbsPXWzdmFJlguWmZnsBo6_1U04DdfZ/exec` (deployment di akun asli sejak 17 Desember 2026). Deployment dengan ID `AKfycbwrmh...` rusak dan jangan dipakai. Bila kode Apps Script di Pengaturan diperbarui lagi, tempel ulang seluruh kode dan deploy ulang. Bila memakai Manage deployments lalu Edit lalu New version, URL tetap sama. Bila memakai New deployment, URL berubah dan harus ditempel ulang di Pengaturan.

Catatan: sejak 17 Desember 2026 kode web membawa URL deployment akun asli sebagai URL bawaan, jadi perangkat baru langsung terhubung tanpa menempel URL. Perangkat yang masih menyimpan URL lama tidak perlu mengganti URL manual: sesudah login muncul pemberitahuan Pindah ke Akun Asli, ketuk Pindah Sekarang sekali, URL berganti dan data perangkat dikosongkan fresh. Memilih Nanti Saja menunda pindah dan pemberitahuan muncul lagi pada login berikutnya. File Sheets dan deployment lama dipertahankan sebagai cadangan dan lingkungan tes.

## 4. Sync Pertama dan Cara Kerja Sekarang

1. Pastikan data di web sudah benar. Bila masih ada data dummy review, tekan Hapus Semua Data dulu di Pengaturan, lalu input data asli.
2. Setelah URL Web App tersimpan dan Tes Koneksi berhasil, perubahan data terkirim otomatis ke Sheets sekitar 2 detik setelah disimpan. Tidak perlu menekan tombol Sync untuk pengiriman harian.
3. Tombol Sync ke Sheets di Dashboard atau Pengaturan dipakai untuk pemeriksaan penuh dan Tarik Data dari Sheets. Baca ringkasan sebelum kirim: baris baru, baris berubah, dan baris yang ada di Sheets tapi tidak ada di web.
4. Bila web masih kosong dan Sheets sudah berisi data, pilih Tarik Data dari Sheets ke Web di layar Sync. Tarik yang berhasil dihitung sebagai Sync manual hari itu.
5. Bila ada conflict antar perangkat, pilih satu dari tiga: Lanjutkan Pakai Data Web, Batalkan Sync, atau Tarik Data dari Sheets. Jangan lanjutkan bila ragu.
6. Setelah Sync manual berhasil, periksa tanggal dan jam Sync terakhir, lalu buka Sheets dan periksa beberapa baris di tab barang, servis, pemasukan, dan pengeluaran.
7. Ingat batasnya: Sync manual penuh yang berhasil hanya 1 kali per hari kalender. Pengiriman otomatis tidak memakai jatah itu.

## Troubleshooting

### Halaman GitHub Pages 404 Sesaat Setelah Push

- Normal. GitHub Pages butuh waktu deploy. Tunggu 1 sampai 2 menit, lalu muat ulang halaman.
- Periksa alamatnya: https://christianelka.github.io/jopat/ (diakhiri garis miring).
- Periksa file `jopat/index.html` sudah ada di cabang `main` di GitHub.

### Extensions, Apps Script Tidak Bisa Dibuka

Pesan yang muncul: "Maaf, saat ini tidak dapat membuka file. Periksa alamatnya, lalu coba lagi."

- Penyebab paling sering: browser login lebih dari satu akun Google. Sheets kebuka pakai akun A, Apps Script malah kebuka pakai akun B.
- Perbaikan: buka jendela Incognito atau profil Chrome baru, login hanya satu akun Google saja, yaitu akun yang punya file Sheets JPT Garage. Buka lagi Sheets dari link, lalu klik Extensions, Apps Script.
- Bila masih gagal, coba browser lain atau HP lain dengan satu akun saja.
- Jalan pintas bila tetap gagal: buat Apps Script terpisah di script.google.com (standalone), bukan dari dalam Sheets. Kode di prototipe perlu disesuaikan memakai ID Sheets, bukan `getActiveSpreadsheet()`.

### Tes Koneksi Gagal

- Periksa URL ditempel lengkap dan berakhiran `/exec`.
- Periksa deployment Web App sudah dibuat dengan Who has access Anyone.
- Periksa kode Apps Script sudah disimpan dan di-deploy ulang setelah perubahan terakhir.
- Periksa project Apps Script hanya punya satu file kode. Kode yang ditempel dua kali membuat Web App mengembalikan halaman Error, bukan JSON.
- Periksa internet. Tanpa internet, web tidak bisa memanggil Apps Script.
- Catatan: Tes Koneksi hanya memeriksa Apps Script merespons. Tes Koneksi yang berhasil tidak berarti endpoint cek Sync sudah ada. Bila URL masih mengarah ke deployment kode lama, Sync manual gagal walau Tes Koneksi berhasil.

### Sync Manual Gagal atau Data Sheets Tidak Bisa Ditarik

- Periksa URL di Pengaturan adalah URL deployment kode versi 4-WIB yang berfungsi, bukan deployment `AKfycbwrmh...` yang rusak.
- Periksa kode versi 4-WIB sudah ditempel ulang dan di-deploy ulang, lalu tunggu sekitar 1 menit sebelum mencoba lagi.
- Sync yang gagal tidak dihitung sebagai Sync hari itu. Silakan coba lagi.

### Status Menunggu Sync Tidak Berubah Menjadi Tersinkron

- Periksa internet di perangkat itu. Perubahan mengantre di perangkat sampai internet kembali.
- Periksa URL Web App masih benar dan Tes Koneksi berhasil.
- Buka lagi aplikasi atau buat satu perubahan kecil, supaya percobaan kirim otomatis berjalan lagi.

### Data di Web dan Sheets Tidak Sama

- Periksa status Sync di Dashboard: Tersinkron atau Menunggu Sync, dan kapan terakhir terkirim.
- Periksa apakah ada yang mengubah data langsung di Sheets. Itu dilarang. Semua perubahan hanya lewat sistem web.
- Periksa apakah dua perangkat dipakai bergantian tanpa kirim otomatis di antaranya. Bila web kosong dan Sheets berisi data, pakai Tarik Data dari Sheets di layar Sync manual.
- Jangan tekan Hapus Semua Data di web bila data asli belum pernah terkirim ke Sheets.

### Data Hilang Setelah Ganti HP atau Bersihkan Browser

- Data web tersimpan di localStorage perangkat itu saja. Ganti HP atau bersihkan data browser berarti data lokal hilang bila belum terkirim.
- Bila data sudah pernah terkirim ke Sheets, data masih ada di Sheets sebagai laporan. Pakai Tarik Data dari Sheets di layar Sync manual untuk menariknya kembali ke web, atau input ulang data yang hilang lewat web.

### Modal Sync Wajib Tidak Bisa Ditutup

- Itu memang desainnya sejak 9 Desember 2026: modal terkunci sampai data perangkat sudah sama dengan Sheets atau Sync sudah dilakukan.
- Bila modal menampilkan diagnosis, ikuti daftar periksa di dalamnya: periksa URL di Pengaturan, periksa deployment masih aktif, periksa kode sudah di-deploy ulang sebagai versi baru, periksa spreadsheet masih ada dan aksesnya tidak dicabut, lalu tekan Coba Lagi.
- Bila perangkat belum punya URL (mode lokal), modal menampilkan tombol Lanjutkan Tanpa Sync. Itu satu-satunya jalan keluar tanpa Sync, dan hanya muncul bila URL memang kosong.
- Bila perangkat kosong saat dibuka, modal tidak muncul dan aplikasi langsung menawarkan tarik data dari Sheets.

### Setiap Refresh Minta PIN Lagi

- Itu keputusan pemilik, bukan bug. Status login hanya disimpan di memori halaman. Jangan ubah tanpa persetujuan pemilik.
- Perangkat baru tidak membuka halaman Masuk, melainkan alur Buat PIN (PIN baru minimal 4 digit, diisi dua kali). Setelah PIN dibuat, perangkat itu memakai PIN tersebut seperti biasa.
