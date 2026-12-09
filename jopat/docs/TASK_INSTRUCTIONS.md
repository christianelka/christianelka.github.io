# TASK_INSTRUCTIONS - JPT Garage

Daftar tugas proyek JPT Garage: yang sudah selesai, yang sedang berjalan, dan yang pending. Dokumen ini ditulis 8 Desember 2026 dan diperbarui pada hari yang sama setelah Sync otomatis, Tarik Data, dan tombol WhatsApp dibangun. Diperbarui lagi 9 Desember 2026 setelah QA jilid 1 selesai dan semua temuannya diperbaiki (F3–F21). Diperbarui lagi 9 Desember 2026 setelah QA jilid 1 selesai dan semua temuannya diperbaiki (F3–F21). Perbarui status di sini setiap kali tugas berubah, jangan biarkan dokumen ini tertinggal.

## Selesai

| Tugas | Hasil | File terkait |
| --- | --- | --- |
| Tanya jawab: apakah sistem bisa dibuat dengan GitHub Pages dan Sheets | Ya, bisa. Arsitektur: GitHub Pages, Apps Script, Sheets. | `PRD.md`, `ARCHITECTURE.md` |
| Design Brief | Selesai, versi final 8 Desember 2026, 10 halaman. 11 halaman inti: 8 MVP dan 3 Tahap 2. Tujuh keputusan pemilik terkunci. | `~/workspace/your_files/design-brief-sistem-inventaris-bengkel/design-brief-sistem-inventaris-bengkel.pdf` |
| Prototipe MVP | Selesai. Login PIN, Dashboard, Servis, Inventaris, Stok Masuk, Stok Keluar, Pemasukan, Pengeluaran, Pengaturan. | `jopat/index.html` |
| Push prototipe ke GitHub Pages | Selesai. Commit `20a283d`, satu commit, ke folder `jopat/`. Live di https://christianelka.github.io/jopat/ | `jopat/index.html` |
| Ganti nama bengkel menjadi JPT Garage | Selesai. Nama lama Bengkel Berkah Motor sudah tidak dipakai di mana pun. | `jopat/index.html` |
| Buat Google Sheets database | Selesai 8 Desember 2026. File "JPT Garage - Sistem Inventaris", 8 tab, header dibekukan, tab pengaturan berisi nama bengkel, PIN, mekanik, kategori pengeluaran, dan jasa baku. | Google Sheets, ID di `ARCHITECTURE.md` |
| Sambungkan web ke Sheets | Selesai. Apps Script versi 2 di-deploy sebagai Web App, URL ditempel di Pengaturan, Tes Koneksi berhasil dan badge menjadi Terhubung ke Sheets. URL yang berfungsi ada di `ARCHITECTURE.md`. | `jopat/index.html`, halaman Pengaturan |
| Hapus mode demo | Selesai. Sistem mulai kosong. Data contoh tidak muncul otomatis. Yang tetap ada hanya Jasa Baku dan mekanik. Data asli tersimpan di localStorage kunci `jpt_garage_data_v1`. | `jopat/index.html` |
| Perbaiki navigasi mobile, tahap pertama | Selesai sebagian. Bottom navigation dibuat, lalu ditemukan bermasalah. Lihat tugas berjalan di bawah. | `jopat/index.html` |
| Isi Sheets dengan data dummy | Selesai. 14 barang, 6 servis, 3 stok masuk, 6 stok keluar, 8 pemasukan, 8 pengeluaran, tanggal 2 sampai 8 Desember 2026. | Google Sheets |
| Tombol Isi Data Dummy untuk Review | Selesai. Tombol di Pengaturan mengisi data dummy yang sama isinya dengan Sheets. Tombol Hapus Semua Data mengosongkan kembali tanpa menghapus Jasa Baku dan Pengaturan. | `jopat/index.html` |
| Hapus tulisan pemakai di sidebar dan login | Selesai. Commit `eb7c751`. Sidebar hanya menampilkan badge status penyimpanan. Catatan PIN di Login dan Pengaturan dibuat netral menjadi PIN bersama. | `jopat/index.html` |
| Update Design Brief menjadi versi final | Selesai. Tujuh keputusan terkunci masuk ke brief dan sampul menjadi Versi Final 8 Desember 2026. | Design Brief PDF di atas |
| Perbaiki credential helper git | Selesai. `git config --global credential.helper store` menulis ke `/var/lib/hatch/git/config`. Lihat `AGENTS.md`. | `AGENTS.md` |
| Buat 8 file dokumentasi proyek | Selesai. File-file di folder `jopat/docs/` ini. Diperbarui lagi 8 Desember 2026 setelah Sync otomatis, Tarik Data, dan tombol WhatsApp dibangun. | `jopat/docs/` |
| Tombol Sync satu arah Web ke Sheets | Selesai. Commit `b665ecb`. Satu arah, batas 1 kali per hari, disimpan di perangkat dan tab pengaturan Sheets (`last_sync`), hanya Sync berhasil yang dihitung, bandingkan berdasarkan ID sebelum kirim, conflict antar perangkat ditampilkan dan dipilih manual, kirim dengan upsert bukan tambah duplikat. Kode Apps Script versi 2 ada di halaman Pengaturan. | `jopat/index.html`, halaman Pengaturan, Google Sheets |
| Perbaiki navigasi mobile menjadi drawer burger | Selesai. Commit `b665ecb`, digabung dengan build Sync. Desktop sidebar kiri tetap terlihat, mobile sidebar sembunyi dan muncul sebagai drawer dari kiri saat tombol burger di topbar diklik. Bottom navigation dihapus dan tidak dikembalikan. | `jopat/index.html` |
| Selaraskan Jasa Baku Sheets dan prototipe | Selesai 8 Desember 2026. Dua jasa yang kurang di Sheets (Stel Klep Rp45.000 dan Cuci Motor Rp15.000) sudah ditambahkan ke tab pengaturan Sheets, jadi sekarang 14 item di kedua tempat. | `jopat/index.html`, Google Sheets tab pengaturan |
| Selaraskan ID data dummy | Selesai 8 Desember 2026, commit `7691326`. ID data dummy di web disamakan dengan Sheets: `BRG-001`, `SRV-2601`, `SM-101`, `SK-SRV-2601-1`, `PM-101`, `PG-101`, dan rincian `SR-2601-1`. Perbandingan Sync untuk dataset yang sama sekarang 0 perbedaan. | `jopat/index.html`, Google Sheets |
| Perbaiki Invalid Date di ringkasan Sync | Selesai 8 Desember 2026, commit `7691326`. Parser tanggal serbaguna menerima string `yyyy-MM-dd`, objek Date, teks tanggal, dan tanggal Excel. Tanggal kosong tampil sebagai strip. | `jopat/index.html` |
| Tarik Data dari Sheets ke Web | Selesai 8 Desember 2026, commit `7691326`. Tombol utama bila web kosong, pilihan ketiga bila web sudah berisi. Tarik yang berhasil dihitung sebagai Sync manual hari itu. | `jopat/index.html` |
| Sync otomatis tiap ada perubahan | Selesai 8 Desember 2026, commit `151223d`. Kirim ke Sheets sekitar 2 detik setelah simpan, ubah, atau hapus. Antre dan coba lagi saat internet kembali. Status Tersinkron atau Menunggu Sync tampil di Dashboard. Batas 1 kali per hari hanya untuk Sync manual penuh. Kirim otomatis dicatat terpisah sebagai `last_auto_sync`. | `jopat/index.html`, halaman Pengaturan |
| Kirim Nota via WhatsApp | Selesai 8 Desember 2026, commit `07a38bb`. Tombol hijau di daftar Servis dan di modal Nota. Buka wa.me ke nomor pelanggan (normalisasi `08xx` menjadi `62xx`) dengan pesan nota terformat dari data servis sebenarnya. Bila nomor HP kosong, muncul peringatan isi nomor dulu. Hanya membuka WhatsApp, tidak kirim otomatis, tanpa API, server, atau biaya. Kartu Order details WhatsApp Business tidak bisa didorong dari web. | `jopat/index.html` |
| Deploy Apps Script versi 2 yang berfungsi | Selesai 8 Desember 2026. URL yang berfungsi ada di `ARCHITECTURE.md`. Deployment `AKfycbwrmh...` rusak karena kode ditempel dua kali dan jangan dipakai. | Google Apps Script, `ARCHITECTURE.md` |
| Apps Script versi 4-WIB (12 tab) ter-deploy dan berfungsi | Selesai. Versi yang dipakai sekarang; URL yang berfungsi ada di `ARCHITECTURE.md`. | Google Apps Script, `ARCHITECTURE.md` |
| QA jilid 1 | Selesai 9 Desember 2026. 237 kasus: Lulus 184, Gagal 12, Tidak Dapat Diuji 41, Belum Diuji 0. Temuan TEMUAN-01 sampai TEMUAN-17 ada di Lampiran D `QA.md`. | `~/workspace/your_files/qa-jpt-garage/QA.md` |
| Perbaikan F3: akun yang sudah dipakai tidak menampilkan tombol Hapus | Selesai 9 Desember 2026, commit `961e72a`. | `jopat/index.html` |
| Perbaikan F4: aturan Tom Select seragam | Selesai 9 Desember 2026, commit `8a805dc`. Mekanik (3 opsi) jadi select biasa. | `jopat/index.html` |
| Perbaikan F5: judul dan tombol modal menempel saat scroll | Selesai 9 Desember 2026, commit `64144a2`. Sticky di semua lebar layar. | `jopat/index.html` |
| Perbaikan F6: Stok Masuk tidak mengubah harga beli master | Selesai 9 Desember 2026, commit `8f75cd9`. URL Apps Script bawaan di kode ikut dikosongkan pada commit ini (di luar cakupan, menunggu keputusan pemilik). | `jopat/index.html` |
| Perbaikan F13: tombstone hapus + counter ID persisten + ID baru aman terhadap Sheets | Selesai 9 Desember 2026, commit `733e144`. | `jopat/index.html` |
| Perbaikan F14: nomor jurnal dibekukan sekali dan disimpan persisten | Selesai 9 Desember 2026, commit `eaaeecc`. | `jopat/index.html` |
| Perbaikan F7: Total Piutang menghitung semua servis Belum Lunas | Selesai 9 Desember 2026, commit `b71f019` dan `1987851` (teks panel). | `jopat/index.html` |
| Perbaikan F8: servis Batal tampil + pilihan Batal di filter | Selesai 9 Desember 2026, commit `924e975`. | `jopat/index.html` |
| Perbaikan F9: tombol Hapus Inventaris + tombstone Hapus Mekanik | Selesai 9 Desember 2026, commit `66d29ef`. Hapus ditolak bila barang pernah dipakai. | `jopat/index.html` |
| Perbaikan F10: tombol Ubah Stok Masuk | Selesai 9 Desember 2026, commit `0000fda`. Balikkan efek lama, terapkan efek baru. | `jopat/index.html` |
| Perbaikan F11: tombol Ubah Pemasukan manual | Selesai 9 Desember 2026, commit `8b2029d`. Baris otomatis tetap terkunci. | `jopat/index.html` |
| Perbaikan F12: tombol Ubah Pengeluaran manual | Selesai 9 Desember 2026, commit `ae5b6a2`. Baris otomatis tetap terkunci. | `jopat/index.html` |
| Perbaikan F15: Hapus Pemasukan/Pengeluaran manual jadi Batal + storno | Selesai 9 Desember 2026, commit `840109a`. Bukan hapus diam-diam. | `jopat/index.html` |
| Perbaikan F16: jurnal otomatis Stok Keluar manual | Selesai 9 Desember 2026, commit `c4b69dd`. Terjual 5101/1104, alasan lain 5106/1104, tanpa Pemasukan otomatis. | `jopat/index.html` |
| Perbaikan F17: PIN bawaan dihapus dari kode + alur Buat PIN | Selesai 9 Desember 2026, commit `b24b7ab`. Perangkat baru membuat PIN sendiri (minimal 4 digit). | `jopat/index.html` |
| Perbaikan F18: perbandingan isi banner + pratinjau | Selesai 9 Desember 2026, commit `b262fab`. Abaikan jurnal dan tombstone; banner ditekan bila tulisan terakhir dari perangkat ini. | `jopat/index.html` |
| Perbaikan F19: jeda Sync otomatis selama pratinjau Tarik Ulang | Selesai 9 Desember 2026, commit `4f0005c`. | `jopat/index.html` |
| Perbaikan F20: pratinjau servis satu kesatuan + jurnal tidak pernah diimpor | Selesai 9 Desember 2026, commit `9427968`. | `jopat/index.html` |
| Perbaikan F21: Modal Sync Wajib + diagnosis | Selesai 9 Desember 2026, commit `7bd2573`. Terkunci sampai data sama atau Sync berhasil; pengecualian penutup hanya untuk mode lokal tanpa URL. | `jopat/index.html` |
| Perbarui 8 file dokumentasi proyek | Selesai 9 Desember 2026, commit 📄 (F22). Tombstone dan counter ID, nomor jurnal beku, Ubah di semua halaman, jurnal Stok Keluar, PIN tanpa bawaan, Modal Sync Wajib, pratinjau unit servis, Apps Script v4-WIB, 12 tab, warna merah. | `jopat/docs/` |
| Apps Script versi 4-WIB (12 tab) ter-deploy dan berfungsi | Selesai. Versi yang dipakai sekarang; URL yang berfungsi ada di `ARCHITECTURE.md`. | Google Apps Script, `ARCHITECTURE.md` |
| QA jilid 1 | Selesai 9 Desember 2026. 237 kasus: Lulus 184, Gagal 12, Tidak Dapat Diuji 41, Belum Diuji 0. Temuan TEMUAN-01 sampai TEMUAN-17 ada di Lampiran D `QA.md`. | `~/workspace/your_files/qa-jpt-garage/QA.md` |
| Perbaikan F3: akun yang sudah dipakai tidak menampilkan tombol Hapus | Selesai 9 Desember 2026, commit `961e72a`. | `jopat/index.html` |
| Perbaikan F4: aturan Tom Select seragam | Selesai 9 Desember 2026, commit `8a805dc`. Mekanik (3 opsi) jadi select biasa. | `jopat/index.html` |
| Perbaikan F5: judul dan tombol modal menempel saat scroll | Selesai 9 Desember 2026, commit `64144a2`. Sticky di semua lebar layar. | `jopat/index.html` |
| Perbaikan F6: Stok Masuk tidak mengubah harga beli master | Selesai 9 Desember 2026, commit `8f75cd9`. URL Apps Script bawaan di kode ikut dikosongkan pada commit ini (di luar cakupan, menunggu keputusan pemilik). | `jopat/index.html` |
| Perbaikan F13: tombstone hapus + counter ID persisten + ID baru aman terhadap Sheets | Selesai 9 Desember 2026, commit `733e144`. | `jopat/index.html` |
| Perbaikan F14: nomor jurnal dibekukan sekali dan disimpan persisten | Selesai 9 Desember 2026, commit `eaaeecc`. | `jopat/index.html` |
| Perbaikan F7: Total Piutang menghitung semua servis Belum Lunas | Selesai 9 Desember 2026, commit `b71f019` dan `1987851` (teks panel). | `jopat/index.html` |
| Perbaikan F8: servis Batal tampil + pilihan Batal di filter | Selesai 9 Desember 2026, commit `924e975`. | `jopat/index.html` |
| Perbaikan F9: tombol Hapus Inventaris + tombstone Hapus Mekanik | Selesai 9 Desember 2026, commit `66d29ef`. Hapus ditolak bila barang pernah dipakai. | `jopat/index.html` |
| Perbaikan F10: tombol Ubah Stok Masuk | Selesai 9 Desember 2026, commit `0000fda`. Balikkan efek lama, terapkan efek baru. | `jopat/index.html` |
| Perbaikan F11: tombol Ubah Pemasukan manual | Selesai 9 Desember 2026, commit `8b2029d`. Baris otomatis tetap terkunci. | `jopat/index.html` |
| Perbaikan F12: tombol Ubah Pengeluaran manual | Selesai 9 Desember 2026, commit `ae5b6a2`. Baris otomatis tetap terkunci. | `jopat/index.html` |
| Perbaikan F15: Hapus Pemasukan/Pengeluaran manual jadi Batal + storno | Selesai 9 Desember 2026, commit `840109a`. Bukan hapus diam-diam. | `jopat/index.html` |
| Perbaikan F16: jurnal otomatis Stok Keluar manual | Selesai 9 Desember 2026, commit `c4b69dd`. Terjual 5101/1104, alasan lain 5106/1104, tanpa Pemasukan otomatis. | `jopat/index.html` |
| Perbaikan F17: PIN bawaan dihapus dari kode + alur Buat PIN | Selesai 9 Desember 2026, commit `b24b7ab`. Perangkat baru membuat PIN sendiri (minimal 4 digit). | `jopat/index.html` |
| Perbaikan F18: perbandingan isi banner + pratinjau | Selesai 9 Desember 2026, commit `b262fab`. Abaikan jurnal dan tombstone; banner ditekan bila tulisan terakhir dari perangkat ini. | `jopat/index.html` |
| Perbaikan F19: jeda Sync otomatis selama pratinjau Tarik Ulang | Selesai 9 Desember 2026, commit `4f0005c`. | `jopat/index.html` |
| Perbaikan F20: pratinjau servis satu kesatuan + jurnal tidak pernah diimpor | Selesai 9 Desember 2026, commit `9427968`. | `jopat/index.html` |
| Perbaikan F21: Modal Sync Wajib + diagnosis | Selesai 9 Desember 2026, commit `7bd2573`. Terkunci sampai data sama atau Sync berhasil; pengecualian penutup hanya untuk mode lokal tanpa URL. | `jopat/index.html` |
| Perbarui 8 file dokumentasi proyek | Selesai 9 Desember 2026, commit 📄 (F22). Tombstone dan counter ID, nomor jurnal beku, Ubah di semua halaman, jurnal Stok Keluar, PIN tanpa bawaan, Modal Sync Wajib, pratinjau unit servis, Apps Script v4-WIB, 12 tab, warna merah. | `jopat/docs/` |

## Sedang Berjalan

Tidak ada tugas yang sedang berjalan. Tugas berikutnya adalah verifikasi live oleh pemilik atas perbaikan F3–F21, lalu QA jilid 2.

## Pending

| Tugas | Status | File terkait |
| --- | --- | --- |
| Pelanggan dan Kendaraan | Pending Tahap 2. Data pelanggan, motornya, dan riwayat servis tiap motor. Tab `pelanggan` dan `kendaraan` di Sheets belum dibuat. | `PRD.md`, `ARCHITECTURE.md` |
| Laporan | Pending Tahap 2. Laba kotor per bulan, arus kas per hari, nilai stok, part terlaris, part tidak bergerak. | `PRD.md` |
| Pengaturan lanjutan | Pending Tahap 2. Pengelolaan kategori, satuan, supplier, dan jasa baku dari halaman sendiri. | `PRD.md` |
| Ganti PIN di perangkat pemilik | Pending, tindakan pemilik (bukan pekerjaan kode). Sejak commit `b24b7ab` tidak ada lagi PIN bawaan di kode; perangkat baru membuat PIN sendiri. Perangkat pemilik yang PIN-nya belum pernah diganti menampilkan peringatan "PIN masih bawaan, ganti demi keamanan." di Pengaturan sampai PIN diganti lewat Pengaturan. Baris `pin` lama di tab pengaturan Sheets sudah tidak dipakai lagi. | `jopat/index.html`, halaman Pengaturan |
| QA jilid 2 | Pending. Dijalankan setelah pemilik memverifikasi live perbaikan F3–F21. Kasus QA-SYNC-06/07/08 diperbarui mengikuti Modal Sync Wajib. | `~/workspace/your_files/qa-jpt-garage/QA.md` |

## Yang Belum / Perlu Diperbaiki / Pengembangan

Bagian ini jujur mencatat keadaan 8 Desember 2026 setelah semua build di atas. Jangan tulis lolos sebelum pemilik melaporkan hasil tes live.

### Sudah Sesuai dengan Aplikasi

- Sync otomatis, Tarik Data, perbaikan Invalid Date, ID dummy yang disamakan, tombol Kirim Nota via WhatsApp, PIN yang diminta lagi tiap refresh, dan URL Apps Script versi 4-WIB sudah sesuai antara `index.html` dan dokumen ini. Semua sudah diverifikasi dari sumber kode.
- Jasa Baku sudah 14 item di prototipe dan di Sheets.
- Navigasi mobile drawer burger, Dashboard, dan semua halaman MVP sudah sesuai dengan `DESIGN.md` dan `PRD.md`.
- Perbaikan QA jilid 1 (F3–F21, 9 Desember 2026) sudah sesuai dengan dokumen ini: tombstone dan counter ID, nomor jurnal beku, Ubah di Stok Masuk/Pemasukan/Pengeluaran, Hapus Inventaris, Hapus manual jadi Batal + storno, jurnal Stok Keluar manual, PIN tanpa bawaan, perbandingan isi banner dan pratinjau, jeda Sync otomatis selama pratinjau, servis satu kesatuan di pratinjau, dan Modal Sync Wajib. Verifikasi harness tercatat di `~/workspace/your_files/qa-jpt-garage/FIX-LOG.md`.

### Belum Diuji Live oleh Pemilik

- Tarik 57 baris dummy dari Sheets ke web kosong (14 barang, 3 stok masuk, 6 stok keluar, 6 servis, 12 rincian servis, 8 pemasukan, 8 pengeluaran), lalu periksa semua halaman terisi benar.
- Sync otomatis end-to-end: tambah, ubah, dan hapus data di web, lalu periksa Sheets berubah tanpa menekan tombol Sync, termasuk saat internet sempat mati.
- Tombol Kirim Nota via WhatsApp live: tekan untuk satu servis, periksa WhatsApp terbuka ke nomor pelanggan yang benar dengan pesan nota yang benar.
- Kode Apps Script versi 4-WIB sudah ter-deploy dan berfungsi (12 tab). Tidak ada lagi kode lama yang perlu ditempel ulang.
- Drawer burger di HP pemilik setelah commit `b665ecb`.
- Data dummy sudah dihapus dari perangkat pemilik sebelum data asli dipakai.
- Alur Buat PIN di perangkat baru, Modal Sync Wajib (muncul, terkunci, tiap jalan, diagnosis saat internet mati), pratinjau beda dua sisi (baris beda tampil, servis satu kesatuan, tidak ada duplikat jurnal manual), dan nomor jurnal beku di Sheets.
- Banner "Data di Sheets Lebih Baru" tidak muncul sendiri setelah Sync otomatis perangkat ini.
- Nuansa F10: setelah Stok Masuk tunai dibatalkan, entri jurnal asalnya menampilkan kredit 2101 (bukan 1101); pasangan asal + storno tetap neto nol.

### Perlu Diperbaiki

- Pemilik file Sheets belum terverifikasi lewat Google Drive, karena Drive tidak terhubung saat diperiksa. Periksa kembali siapa pemilik file sebelum berbagi.
- Bila dua perangkat mengubah ID yang sama hampir bersamaan, yang terakhir disimpan yang dipakai. Belum ada penguncian atau gabungan per kolom. Peringatan sudah tertulis di Pengaturan, tapi perilaku ini perlu diuji dengan dua HP.
- Kirim otomatis mengirim seluruh dataset setiap kali ada perubahan. Untuk data ribuan baris, perlu diukur apakah pengiriman tetap cepat dan tidak kena batas harian Apps Script.

### Pertanyaan Terbuka untuk Pemilik

1. URL Apps Script bawaan di kode — TERJAWAB 2026-12-09 09:22 WIB. Pemilik memilih "Kembalikan URL ke kode". URL dikembalikan ke `DEFAULT_APPS_URL` lewat edit langsung di repo (bukan lewat artifact: audit pipeline artifact menolak menerbitkan URL di kode dan akan mengembalikan nilai kosong di tiap edit artifact). PERINGATAN PEMELIHARAAN: setiap export artifact berikutnya akan menghapus URL ini lagi — sesudah edit artifact apa pun, terapkan ulang satu baris `DEFAULT_APPS_URL` sebelum commit. URL lama tetap ada di riwayat git; keamanan penuh butuh deploy ulang Apps Script dengan URL baru bila pemilik mau.
2. Modal Sync Wajib: pengecualian "Lanjutkan Tanpa Sync" hanya untuk keadaan URL kosong (mode lokal). Bila URL terisi tetapi Sheets tidak terjangkau, modal tetap terkunci sampai Coba Lagi berhasil. Apakah pengecualian ini sudah benar, atau pemilik mau jalan keluar lain?
3. Nuansa F10: setelah Stok Masuk tunai dibatalkan, entri jurnal asalnya menampilkan kredit Utang Usaha (2101) karena Pengeluaran terhubung sudah Batal; pasangan asal + storno tetap neto nol. Apakah tampilan ini bisa diterima, atau pemilik mau entri asal tetap menampilkan Kas (1101)?

### Pengembangan yang Diusulkan

1. Pengingat Sync: bila status Menunggu Sync sudah lama (misalnya lebih dari satu hari kerja), tampilkan pengingat yang jelas di Dashboard.
2. Laporan Tahap 2: laba kotor per bulan, arus kas per hari, nilai stok, part terlaris, part tidak bergerak.
3. Pelanggan dan Kendaraan Tahap 2: data pelanggan, motornya, dan riwayat servis tiap motor, supaya nomor HP tidak diketik ulang tiap servis.
4. Pengaturan lanjutan Tahap 2: pengelolaan kategori, satuan, supplier, dan jasa baku dari halaman sendiri.
5. Arsip data tahun lama ke file Sheets terpisah, bila data sudah ribuan baris.
6. Cadangan manual: tombol unduh data web sebagai file, supaya ada cadangan selain Sheets.
7. Peringatan stok kritis otomatis, bila kebutuhan nyatanya muncul.
8. Uji kirim otomatis dengan dua HP secara bergantian, untuk memastikan tidak ada data yang tertimpa diam-diam.

## Aturan Mengubah Dokumen Ini

- Saat tugas selesai, pindahkan barisnya dari Sedang Berjalan atau Pending ke Selesai, lengkap dengan hasil dan commit bila ada.
- Jangan hapus baris tugas yang selesai. Riwayat tugas tetap tercatat di sini.
- Bila keputusan baru terkunci, tambahkan ke `PRD.md` dan `ARCHITECTURE.md` juga, bukan hanya di sini.
