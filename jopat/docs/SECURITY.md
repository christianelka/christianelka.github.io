# SECURITY - JPT Garage

## Ringkasan Jujur

Sistem ini cukup untuk bengkel kecil yang dipakai dua orang yang saling percaya. Sistem ini bukan sistem keamanan tingkat bank dan bukan pembukuan akuntansi lengkap. Jangan simpan data yang sangat sensitif di sistem ini.

## PIN Bersama

- Masuk memakai satu PIN bersama per perangkat. Sejak 9 Desember 2026 (commit `b24b7ab`) tidak ada lagi PIN bawaan di kode: perangkat baru membuat PIN sendiri (minimal 4 digit) sebelum bisa masuk, dan perangkat yang sudah punya PIN tetap memakai PIN-nya.
- PIN ini pengaman sederhana. Ia hanya menahan orang iseng yang membuka HP atau laptop bengkel.
- PIN bukan enkripsi. Siapa pun yang bisa membuka file HTML atau localStorage di perangkat bisa membaca data.
- Jangan pakai PIN yang sama dengan PIN bank, PIN HP, atau kata sandi akun penting lain.
- Perangkat yang PIN-nya belum pernah diganti menampilkan peringatan "PIN masih bawaan, ganti demi keamanan." di Pengaturan. Pemilik mengganti PIN di perangkatnya sendiri lewat Pengaturan; peringatan hilang setelah PIN diganti.
- Jangan tulis nilai PIN apa pun di nota, di Sheets, di kode, di log, atau di dokumentasi. Baris `pin` lama di tab pengaturan Sheets sudah tidak dipakai lagi oleh web sejak 9 Desember 2026 (PIN hanya tersimpan per perangkat di localStorage).
- Status login hanya disimpan di memori halaman. Setiap refresh halaman minta PIN lagi. Itu keputusan pemilik 8 Desember 2026, supaya HP yang dipakai sebentar oleh orang lain tidak langsung membuka data. Jangan ubah menjadi ingat login tanpa persetujuan pemilik.

## Google Apps Script: Akses Anyone

- Web App di-deploy dengan Execute as Me dan Who has access Anyone. Artinya siapa pun yang punya URL Web App bisa memanggilnya.
- URL Web App adalah kunci akses ke Sheets. Jangan sebarkan URL itu ke orang luar, jangan tempel di tempat umum, dan jangan commit ke git.
- URL Web App yang berfungsi saat ini ada di `ARCHITECTURE.md`. Deployment dengan ID `AKfycbwrmh...` rusak (kode ditempel dua kali) dan jangan dipakai lagi.
- Apps Script versi 4-WIB punya cek Sync dan push Sync dengan upsert berdasarkan ID. Kirim otomatis ditandai terpisah dan dicatat sebagai `last_auto_sync`.
- Bila URL Web App bocor, buat deployment baru dan ganti URL di Pengaturan. Deployment lama bisa dihapus dari Apps Script.

## Google Sheets

- Perubahan data tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web. Sheets hanya gudang dan laporan.
- Aturan ini melindungi data dari edit manual yang tidak punya riwayat dan tidak bisa dilacak.
- Jangan ubah nama tab atau urutan kolom setelah sistem berjalan.
- Jangan menghapus baris lama. Ubah statusnya menjadi Batal.
- Jangan bagikan file Sheets ke orang luar. Berbagi hanya bila pemilik meminta dan hanya ke akun yang ia sebut.
- File Sheets saat ini dibuat lewat akun Google yang terhubung ke agen. Pemilik file adalah akun itu. Periksa kembali siapa pemilik file sebelum berbagi.

## Kirim Nota via WhatsApp

- Tombol Kirim Nota via WhatsApp hanya membuka `wa.me` dengan nomor pelanggan dan isi pesan nota. Pesan tidak terkirim otomatis, pemakai tetap menekan kirim di WhatsApp.
- Nomor HP pelanggan dan isi nota (nama, motor, total tagihan) terlihat di tautan yang dibuka. Jangan tekan tombol itu untuk nomor yang bukan milik pelanggan servis itu.
- Tidak ada API WhatsApp, token, atau kunci apa pun yang disimpan di sistem untuk fitur ini.

## Git dan GitHub Pages

- Repo ini publik di GitHub Pages. Siapa pun bisa membuka https://christianelka.github.io/jopat/ dan melihat halaman login.
- Jangan simpan token, kunci API, URL Web App, PIN, atau kredensial apa pun di git, di `index.html`, atau di file docs.
- Token GitHub (PAT) tersimpan di `~/.git-credentials` (mode 600) di VM. Jangan tampilkan isinya, jangan commit file itu.
- `index.html` adalah file statis. Semua logika berjalan di browser pemakai. Jangan anggap ada pemeriksaan server di baliknya.

## LocalStorage

- Data asli tersimpan di perangkat lewat localStorage dengan kunci `jpt_garage_data_v1`.
- Data di localStorage hanya ada di perangkat dan browser itu. Ganti HP, ganti browser, atau bersihkan data browser berarti data lokal hilang bila belum terkirim ke Sheets.
- Karena itu Sync otomatis ke Sheets adalah cadangan. Bila status menunjukkan Menunggu Sync, jangan bersihkan data browser sebelum perubahan terkirim.

## Risiko dan Mitigasi

| Risiko | Dampak | Mitigasi |
| --- | --- | --- |
| PIN diketahui orang luar | Orang luar bisa membuka data bengkel | Ganti PIN di perangkat itu lewat Pengaturan, jangan tulis PIN di tempat terlihat, kunci HP atau laptop saat ditinggal. Login minta PIN lagi tiap refresh |
| URL Web App bocor | Orang luar bisa membaca atau menulis Sheets lewat Apps Script | Jangan sebarkan URL, buat deployment baru bila bocor, ganti URL di Pengaturan |
| Dua perangkat mengubah ID yang sama hampir bersamaan | Data dari satu perangkat bisa menimpa data perangkat lain, karena yang terakhir disimpan yang dipakai | Peringatan mode otomatis di Pengaturan, cek conflict di Sync manual sebelum kirim, pilih manual bila ada conflict |
| Data lokal hilang sebelum terkirim | Transaksi hari itu hilang | Periksa status Tersinkron atau Menunggu Sync, jangan bersihkan data browser sebelum terkirim |
| Edit manual langsung di Sheets | Data web dan Sheets tidak sama, riwayat rusak | Jangan edit Sheets manual, semua perubahan hanya lewat sistem |
| Data dummy tertinggal saat mulai pakai sungguhan | Laporan tercampur data contoh | Tekan Hapus Semua Data di Pengaturan setelah selesai review, sebelum input data asli |
| Nota terkirim ke nomor yang salah | Pelanggan lain melihat data servis dan tagihan | Periksa nomor HP pelanggan di servis itu sebelum tekan Kirim Nota via WhatsApp |

## Yang TIDAK Aman Dilakukan

- Jangan memakai sistem ini untuk menyimpan nomor KTP, nomor rekening pelanggan, kata sandi, atau data medis.
- Jangan memakai PIN yang sama dengan akun penting lain.
- Jangan membagikan URL Web App, file Sheets, atau PIN ke grup chat umum.
- Jangan mengedit Sheets langsung untuk memperbaiki stok atau uang. Perbaiki lewat halaman asalnya di web.
- Jangan menonaktifkan konfirmasi hapus atau membatalkan Sync yang menampilkan conflict tanpa membaca daftarnya.
