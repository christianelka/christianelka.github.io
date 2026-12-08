# TASK_INSTRUCTIONS - JPT Garage

Daftar tugas proyek JPT Garage: yang sudah selesai, yang sedang berjalan, dan yang pending. Dokumen ini ditulis 8 Desember 2026 dan diperbarui pada hari yang sama setelah Sync otomatis, Tarik Data, dan tombol WhatsApp dibangun. Perbarui status di sini setiap kali tugas berubah, jangan biarkan dokumen ini tertinggal.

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

## Sedang Berjalan

| Tugas | Status | File terkait |
| --- | --- | --- |
| Perbarui 8 file dokumentasi proyek | Sedang berjalan. Pembaruan ini: Sync otomatis, Tarik Data, perbaikan Invalid Date, ID dummy yang disamakan, tombol WhatsApp, PIN tiap refresh, dan URL Apps Script yang berfungsi. | `jopat/docs/` |

## Pending

| Tugas | Status | File terkait |
| --- | --- | --- |
| Pelanggan dan Kendaraan | Pending Tahap 2. Data pelanggan, motornya, dan riwayat servis tiap motor. Tab `pelanggan` dan `kendaraan` di Sheets belum dibuat. | `PRD.md`, `ARCHITECTURE.md` |
| Laporan | Pending Tahap 2. Laba kotor per bulan, arus kas per hari, nilai stok, part terlaris, part tidak bergerak. | `PRD.md` |
| Pengaturan lanjutan | Pending Tahap 2. Pengelolaan kategori, satuan, supplier, dan jasa baku dari halaman sendiri. | `PRD.md` |
| Ganti PIN default 1234 | Pending. PIN masih 1234 di web dan di tab pengaturan Sheets. Ganti setelah sistem mulai dipakai sungguhan, lalu perbarui nilai `pin` di Sheets. | `jopat/index.html`, Google Sheets tab pengaturan |

## Yang Belum / Perlu Diperbaiki / Pengembangan

Bagian ini jujur mencatat keadaan 8 Desember 2026 setelah semua build di atas. Jangan tulis lolos sebelum pemilik melaporkan hasil tes live.

### Sudah Sesuai dengan Aplikasi

- Sync otomatis, Tarik Data, perbaikan Invalid Date, ID dummy yang disamakan, tombol Kirim Nota via WhatsApp, PIN yang diminta lagi tiap refresh, dan URL Apps Script versi 2 sudah sesuai antara `index.html` dan dokumen ini. Semua sudah diverifikasi dari sumber kode.
- Jasa Baku sudah 14 item di prototipe dan di Sheets.
- Navigasi mobile drawer burger, Dashboard, dan semua halaman MVP sudah sesuai dengan `DESIGN.md` dan `PRD.md`.

### Belum Diuji Live oleh Pemilik

- Tarik 57 baris dummy dari Sheets ke web kosong (14 barang, 3 stok masuk, 6 stok keluar, 6 servis, 12 rincian servis, 8 pemasukan, 8 pengeluaran), lalu periksa semua halaman terisi benar.
- Sync otomatis end-to-end: tambah, ubah, dan hapus data di web, lalu periksa Sheets berubah tanpa menekan tombol Sync, termasuk saat internet sempat mati.
- Tombol Kirim Nota via WhatsApp live: tekan untuk satu servis, periksa WhatsApp terbuka ke nomor pelanggan yang benar dengan pesan nota yang benar.
- Kode Apps Script terbaru (penanda `last_auto_sync` terpisah) sudah ditempel ulang dan di-deploy ulang, atau masih memakai kode lama. Kirim otomatis tetap jalan dengan kode lama, hanya penanda waktunya yang masih memakai `last_sync`.
- Drawer burger di HP pemilik setelah commit `b665ecb`.
- Data dummy sudah dihapus dari perangkat pemilik sebelum data asli dipakai.
- PIN default 1234 sudah diganti setelah sistem mulai dipakai sungguhan.

### Perlu Diperbaiki

- Pemilik file Sheets belum terverifikasi lewat Google Drive, karena Drive tidak terhubung saat diperiksa. Periksa kembali siapa pemilik file sebelum berbagi.
- Bila dua perangkat mengubah ID yang sama hampir bersamaan, yang terakhir disimpan yang dipakai. Belum ada penguncian atau gabungan per kolom. Peringatan sudah tertulis di Pengaturan, tapi perilaku ini perlu diuji dengan dua HP.
- Kirim otomatis mengirim seluruh dataset setiap kali ada perubahan. Untuk data ribuan baris, perlu diukur apakah pengiriman tetap cepat dan tidak kena batas harian Apps Script.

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
