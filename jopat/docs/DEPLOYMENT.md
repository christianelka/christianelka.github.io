# DEPLOYMENT - JPT Garage

## Ringkasan

Ada tiga langkah deploy: push file ke GitHub Pages, buat file Google Sheets, lalu sambungkan keduanya lewat Google Apps Script. Setelah itu lakukan Sync pertama.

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
2. Buat 8 tab dengan nama persis: barang, stok_masuk, stok_keluar, servis, servis_rincian, pemasukan, pengeluaran, pengaturan.
3. Isi baris pertama tiap tab dengan judul kolom sesuai tabel di `ARCHITECTURE.md`.
4. Bekukan baris pertama tiap tab.
5. Isi tab pengaturan dengan kunci dan nilai: `nama_bengkel` (JPT Garage), `pin` (1234), `mekanik`, `kategori_pengeluaran`, baris `jasa_baku`, `last_sync`, `sync_perangkat`, dan `sync_keterangan`.
6. Jangan ubah nama tab atau urutan kolom setelah sistem berjalan.

## 3. Sambungkan Lewat Google Apps Script

1. Buka file Sheets, lalu klik Extensions, Apps Script.
2. Hapus semua isi editor yang ada.
3. Buka web JPT Garage, masuk dengan PIN, buka Pengaturan, scroll ke Kode Apps Script, klik Salin Kode.
4. Tempel kode itu di editor Apps Script, lalu simpan.
5. Pilih fungsi `setupSheets()` di kotak atas editor, klik Run. Bila muncul minta izin, pilih akun Google yang punya file Sheets, klik Advanced, lalu Go to, lalu Allow. Langkah ini sekali saja dan membuat 8 tab beserta judul kolom otomatis.
6. Klik Deploy, New deployment, pilih Web app.
7. Isi Execute as: Me, Who has access: Anyone, lalu Deploy dan Allow lagi.
8. Salin URL Web App yang muncul. URL berakhiran `/exec`.
9. Kembali ke web JPT Garage, buka Pengaturan, tempel URL itu di kolom URL Web App Google Apps Script, klik Simpan URL, lalu klik Tes Koneksi.
10. Bila berhasil, badge berubah menjadi Terhubung ke Sheets.

Catatan: kode Apps Script versi 2 (untuk tombol Sync) harus ditempel ulang dan di-deploy ulang. Kode lama hanya bisa tambah baris, tidak bisa memperbarui baris lama berdasarkan ID. Setelah deploy ulang, URL Web App bisa berubah. Tempel URL baru di Pengaturan dan uji lagi dengan Tes Koneksi.

## 4. Sync Pertama

1. Pastikan data di web sudah benar. Bila masih ada data dummy review, tekan Hapus Semua Data dulu di Pengaturan, lalu input data asli.
2. Tekan Sync ke Sheets di Dashboard atau Pengaturan.
3. Baca ringkasan sebelum kirim: baris baru, baris berubah, dan baris yang ada di Sheets tapi tidak ada di web.
4. Bila ada conflict antar perangkat, pilih manual per baris. Jangan lanjutkan bila ragu.
5. Setelah Sync berhasil, periksa tanggal dan jam Sync terakhir, lalu buka Sheets dan periksa beberapa baris di tab barang, servis, pemasukan, dan pengeluaran.
6. Ingat batasnya: Sync yang berhasil hanya 1 kali per hari kalender.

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
- Periksa internet. Tanpa internet, web tidak bisa memanggil Apps Script.

### Push Git Gagal: could not read Username

- Penyebab: `credential.helper=store` ditulis di `~/.gitconfig`, tetapi git wrapper di VM memakai config global di `/var/lib/hatch/git/config`.
- Perbaikan: jalankan `git config --global credential.helper store`, lalu push lagi.
- Jangan set credential helper di config repo lokal. Wrapper akan menyingkirkannya.

### Data di Web dan Sheets Tidak Sama

- Periksa kapan terakhir Sync berhasil. Data web hanya pindah ke Sheets saat Sync ditekan dan berhasil.
- Periksa apakah ada yang mengubah data langsung di Sheets. Itu dilarang. Semua perubahan hanya lewat sistem web.
- Periksa apakah dua perangkat dipakai bergantian tanpa Sync di antaranya. Lakukan Sync dari perangkat yang datanya paling lengkap, lalu periksa conflict sebelum menimpa.
- Jangan tekan Hapus Semua Data di web bila data asli belum pernah Sync ke Sheets.

### Data Hilang Setelah Ganti HP atau Bersihkan Browser

- Data web tersimpan di localStorage perangkat itu saja. Ganti HP atau bersihkan data browser berarti data lokal hilang bila belum Sync.
- Bila data sudah pernah Sync ke Sheets, data masih ada di Sheets sebagai laporan. Input ulang data yang hilang lewat web, lalu Sync lagi.
