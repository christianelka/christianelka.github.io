# SECURITY - Sistem Les Musik

## Ringkasan Jujur

Sistem ini memakai PIN bersama dan endpoint Apps Script yang bisa dipanggil tanpa login Google, sama seperti JPT Garage. Itu cukup untuk menghalangi orang iseng, tetapi bukan keamanan setingkat aplikasi perbankan dan bukan autentikasi per pengguna.

## Data yang Dilindungi

Data tempat les berisi data anak dan orang tua: nama, kontak WhatsApp, jadwal les, tagihan, dan catatan belajar. Perlakukan sebagai data pribadi.

- Kumpulkan data seminimal mungkin. Tanggal lahir hanya bila memang dipakai untuk pengelompokan usia atau ujian.
- Jangan menaruh nomor WhatsApp, piutang per keluarga, atau honor guru di dashboard publik, termasuk tautan Gemini Canvas dan Sheets Canvas yang dipublish.
- Prototipe Gemini Canvas hanya memakai data dummy.
- File Google Sheets tidak dibagikan ke publik dan tidak dibagikan ke orang tua.
- PIN tidak dibagikan ke orang tua dan diganti bila ada admin atau guru yang keluar.

## PIN Bersama

- Tidak ada PIN bawaan di kode. Perangkat baru membuat PIN sendiri minimal 4 digit.
- PIN bersama tidak membuktikan siapa yang menginput. Audit log mencatat aktor yang dipilih pemakai, dan itu hanya alat penelusuran, bukan bukti identitas.
- Bila guru ikut memakai sistem dan jumlah pemakai bertambah, naikkan ke PIN per guru di Tahap 2.

## Google Apps Script

- Web App berjalan sebagai pemilik spreadsheet dan menerima permintaan dari siapa pun yang tahu URL-nya.
- Karena itu pemeriksaan PIN atau token dan validasi aturan wajib dilakukan di server Apps Script, bukan hanya disembunyikan di halaman web.
- Kode di GitHub Pages bersifat publik. Rahasia apa pun di file HTML atau JavaScript bisa dibaca orang, jadi jangan menaruh token, kunci API, atau PIN di kode.
- URL Apps Script yang ditempel di kode membuat perangkat baru mudah sync, tetapi siapa pun yang membaca kode bisa menemukan URL itu. Keputusan menempel atau mengosongkan URL bawaan ada di pemilik, dengan konsekuensi yang dijelaskan sebelum diputuskan.

## Risiko dan Mitigasi

| Risiko | Mitigasi |
| --- | --- |
| Orang luar menemukan URL Apps Script | Validasi PIN atau token di server, batasi aksi yang diterima, audit log |
| HP admin hilang | Ganti PIN, periksa audit log, data utama tetap di Sheets |
| Data diubah langsung di Sheets | Aturan satu pintu masuk lewat web, lindungi baris judul kolom, backup berkala |
| Dua perangkat mengubah data bersamaan | LockService di server, Modal Sync Wajib, pratinjau perbedaan sebelum menimpa |
| Tautan dashboard bocor | Dashboard publik hanya data dummy atau ringkasan tanpa nama, kontak, dan piutang per keluarga |

## Yang Tidak Aman Dilakukan

- Mengirim tautan Sheets ke orang tua sebagai cara melihat tagihan.
- Memakai data siswa asli untuk mencoba tutorial dashboard publik.
- Menyimpan PIN, token, atau kunci API di git, kode, atau dokumen.
- Menghapus baris transaksi untuk menutupi kesalahan. Pakai status Batal dan baris koreksi.
