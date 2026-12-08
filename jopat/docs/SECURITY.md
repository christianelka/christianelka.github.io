# SECURITY - JPT Garage

## Ringkasan Jujur

Sistem ini cukup untuk bengkel kecil yang dipakai dua orang yang saling percaya. Sistem ini bukan sistem keamanan tingkat bank dan bukan pembukuan akuntansi lengkap. Jangan simpan data yang sangat sensitif di sistem ini.

## PIN Bersama

- Masuk memakai satu PIN bersama. PIN default 1234 dan bisa diganti di Pengaturan.
- PIN ini pengaman sederhana. Ia hanya menahan orang iseng yang membuka HP atau laptop bengkel.
- PIN bukan enkripsi. Siapa pun yang bisa membuka file HTML atau localStorage di perangkat bisa membaca data.
- Jangan pakai PIN yang sama dengan PIN bank, PIN HP, atau kata sandi akun penting lain.
- Ganti PIN default 1234 setelah sistem mulai dipakai sungguhan.
- Jangan tulis PIN di nota, di Sheets, atau di tempat yang terlihat pelanggan. Tab pengaturan Sheets saat ini berisi kunci `pin` dengan nilai 1234. Ganti nilai itu bila PIN diganti, dan sadari bahwa siapa pun yang bisa membuka Sheets bisa membaca PIN itu.

## Google Apps Script: Akses Anyone

- Web App di-deploy dengan Execute as Me dan Who has access Anyone. Artinya siapa pun yang punya URL Web App bisa memanggilnya.
- URL Web App adalah kunci akses ke Sheets. Jangan sebarkan URL itu ke orang luar, jangan tempel di tempat umum, dan jangan commit ke git.
- Apps Script versi awal hanya bisa membaca satu tab dan menambah satu baris. Versi 2 menambah cek Sync dan push Sync dengan upsert berdasarkan ID.
- Bila URL Web App bocor, buat deployment baru dan ganti URL di Pengaturan. Deployment lama bisa dihapus dari Apps Script.

## Google Sheets

- Perubahan data tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web. Sheets hanya gudang dan laporan.
- Aturan ini melindungi data dari edit manual yang tidak punya riwayat dan tidak bisa dilacak.
- Jangan ubah nama tab atau urutan kolom setelah sistem berjalan.
- Jangan menghapus baris lama. Ubah statusnya menjadi Batal.
- Jangan bagikan file Sheets ke orang luar. Berbagi hanya bila pemilik meminta dan hanya ke akun yang ia sebut.
- File Sheets saat ini dibuat lewat akun Google yang terhubung ke agen. Pemilik file adalah akun itu. Periksa kembali siapa pemilik file sebelum berbagi.

## Git dan GitHub Pages

- Repo ini publik di GitHub Pages. Siapa pun bisa membuka https://christianelka.github.io/jopat/ dan melihat halaman login.
- Jangan simpan token, kunci API, URL Web App, PIN, atau kredensial apa pun di git, di `index.html`, atau di file docs.
- Token GitHub (PAT) tersimpan di `~/.git-credentials` (mode 600) di VM. Jangan tampilkan isinya, jangan commit file itu.
- `index.html` adalah file statis. Semua logika berjalan di browser pemakai. Jangan anggap ada pemeriksaan server di baliknya.

## LocalStorage

- Data asli tersimpan di perangkat lewat localStorage dengan kunci `jpt_garage_data_v1`.
- Data di localStorage hanya ada di perangkat dan browser itu. Ganti HP, ganti browser, atau bersihkan data browser berarti data lokal hilang bila belum Sync ke Sheets.
- Karena itu Sync ke Sheets adalah cadangan. Lakukan Sync setiap hari kerja setelah data lengkap.

## Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| PIN diketahui orang luar | Orang luar bisa membuka data bengkel | Ganti PIN default, jangan tulis PIN di tempat terlihat, kunci HP atau laptop saat ditinggal |
| URL Web App bocor | Orang luar bisa membaca atau menulis Sheets lewat Apps Script | Jangan sebarkan URL, buat deployment baru bila bocor, ganti URL di Pengaturan |
| Dua perangkat Sync di hari yang sama | Data dari satu perangkat bisa menimpa data perangkat lain | Batas Sync 1 kali per hari, cek conflict sebelum kirim, pilih manual bila ada conflict |
| Data lokal hilang sebelum Sync | Transaksi hari itu hilang | Sync setiap hari, jangan bersihkan data browser sebelum Sync |
| Edit manual langsung di Sheets | Data web dan Sheets tidak sama, riwayat rusak | Jangan edit Sheets manual, semua perubahan hanya lewat sistem |
| Data dummy tertinggal saat mulai pakai sungguhan | Laporan tercampur data contoh | Tekan Hapus Semua Data di Pengaturan setelah selesai review, sebelum input data asli |

## Yang TIDAK Aman Dilakukan

- Jangan memakai sistem ini untuk menyimpan nomor KTP, nomor rekening pelanggan, kata sandi, atau data medis.
- Jangan memakai PIN yang sama dengan akun penting lain.
- Jangan membagikan URL Web App, file Sheets, atau PIN ke grup chat umum.
- Jangan mengedit Sheets langsung untuk memperbaiki stok atau uang. Perbaiki lewat halaman asalnya di web.
- Jangan menonaktifkan konfirmasi hapus atau membatalkan Sync yang menampilkan conflict tanpa membaca daftarnya.
