# TASK_INSTRUCTIONS - JPT Garage

Daftar tugas proyek JPT Garage: yang sudah selesai, yang sedang berjalan, dan yang pending. Dokumen ini ditulis 8 Desember 2026. Perbarui status di sini setiap kali tugas berubah, jangan biarkan dokumen ini tertinggal.

## Selesai

| Tugas | Hasil | File terkait |
| --- | --- | --- |
| Tanya jawab: apakah sistem bisa dibuat dengan GitHub Pages dan Sheets | Ya, bisa. Arsitektur: GitHub Pages, Apps Script, Sheets. | `PRD.md`, `ARCHITECTURE.md` |
| Design Brief | Selesai, versi final 8 Desember 2026, 10 halaman. 11 halaman inti: 8 MVP dan 3 Tahap 2. Tujuh keputusan pemilik terkunci. | `~/workspace/your_files/design-brief-sistem-inventaris-bengkel/design-brief-sistem-inventaris-bengkel.pdf` |
| Prototipe MVP | Selesai. Login PIN, Dashboard, Servis, Inventaris, Stok Masuk, Stok Keluar, Pemasukan, Pengeluaran, Pengaturan. | `jopat/index.html` |
| Push prototipe ke GitHub Pages | Selesai. Commit `20a283d`, satu commit, ke folder `jopat/`. Live di https://christianelka.github.io/jopat/ | `jopat/index.html` |
| Ganti nama bengkel menjadi JPT Garage | Selesai. Nama lama Bengkel Berkah Motor sudah tidak dipakai di mana pun. | `jopat/index.html` |
| Buat Google Sheets database | Selesai 8 Desember 2026. File "JPT Garage - Sistem Inventaris", 8 tab, header dibekukan, tab pengaturan berisi nama bengkel, PIN, mekanik, kategori pengeluaran, dan jasa baku. | Google Sheets, ID di `ARCHITECTURE.md` |
| Sambungkan web ke Sheets | Selesai. Apps Script di-deploy sebagai Web App, URL ditempel di Pengaturan, Tes Koneksi berhasil dan badge menjadi Terhubung ke Sheets. | `jopat/index.html`, halaman Pengaturan |
| Hapus mode demo | Selesai. Sistem mulai kosong. Data contoh tidak muncul otomatis. Yang tetap ada hanya Jasa Baku dan mekanik. Data asli tersimpan di localStorage kunci `jpt_garage_data_v1`. | `jopat/index.html` |
| Perbaiki navigasi mobile, tahap pertama | Selesai sebagian. Bottom navigation dibuat, lalu ditemukan bermasalah. Lihat tugas berjalan di bawah. | `jopat/index.html` |
| Isi Sheets dengan data dummy | Selesai. 14 barang, 6 servis, 3 stok masuk, 6 stok keluar, 8 pemasukan, 8 pengeluaran, tanggal 2 sampai 8 Desember 2026. | Google Sheets |
| Tombol Isi Data Dummy untuk Review | Selesai. Tombol di Pengaturan mengisi data dummy yang sama isinya dengan Sheets. Tombol Hapus Semua Data mengosongkan kembali tanpa menghapus Jasa Baku dan Pengaturan. | `jopat/index.html` |
| Hapus tulisan pemakai di sidebar dan login | Selesai. Commit `eb7c751`. Sidebar hanya menampilkan badge status penyimpanan. Catatan PIN di Login dan Pengaturan dibuat netral menjadi PIN bersama. | `jopat/index.html` |
| Update Design Brief menjadi versi final | Selesai. Tujuh keputusan terkunci masuk ke brief dan sampul menjadi Versi Final 8 Desember 2026. | Design Brief PDF di atas |
| Perbaiki credential helper git | Selesai. `git config --global credential.helper store` menulis ke `/var/lib/hatch/git/config`. Lihat `AGENTS.md`. | `AGENTS.md` |
| Buat 8 file dokumentasi proyek | Selesai. File-file di folder `jopat/docs/` ini. | `jopat/docs/` |
| Tombol Sync satu arah Web ke Sheets | Selesai. Commit `b665ecb`. Satu arah, batas 1 kali per hari, disimpan di perangkat dan tab pengaturan Sheets (`last_sync`), hanya Sync berhasil yang dihitung, bandingkan berdasarkan ID sebelum kirim, conflict antar perangkat ditampilkan dan dipilih manual, kirim dengan upsert bukan tambah duplikat. Kode Apps Script versi 2 ada di halaman Pengaturan dan harus ditempel ulang dan di-deploy ulang sebelum Sync dicoba penuh. | `jopat/index.html`, halaman Pengaturan, Google Sheets |
| Perbaiki navigasi mobile menjadi drawer burger | Selesai. Commit `b665ecb`, digabung dengan build Sync. Desktop sidebar kiri tetap terlihat, mobile sidebar sembunyi dan muncul sebagai drawer dari kiri saat tombol burger di topbar diklik. Bottom navigation dihapus dan tidak dikembalikan. | `jopat/index.html` |
| Selaraskan Jasa Baku Sheets dan prototipe | Selesai 8 Desember 2026. Dua jasa yang kurang di Sheets (Stel Klep Rp45.000 dan Cuci Motor Rp15.000) sudah ditambahkan ke tab pengaturan Sheets, jadi sekarang 14 item di kedua tempat. | `jopat/index.html`, Google Sheets tab pengaturan |

## Sedang Berjalan

| Tugas | Status | File terkait |
| --- | --- | --- |
| (Tidak ada) | - | - |

## Pending

| Tugas | Status | File terkait |
| --- | --- | --- |
| Kirim ringkasan tagihan via WhatsApp | Pending Tahap 2. Ditunda karena WhatsApp Bisnis sudah punya fitur serupa. Jangan dibangun di MVP. | `PRD.md` |
| Pelanggan dan Kendaraan | Pending Tahap 2. Data pelanggan, motornya, dan riwayat servis tiap motor. Tab `pelanggan` dan `kendaraan` di Sheets belum dibuat. | `PRD.md`, `ARCHITECTURE.md` |
| Laporan | Pending Tahap 2. Laba kotor per bulan, arus kas per hari, nilai stok, part terlaris, part tidak bergerak. | `PRD.md` |
| Pengaturan lanjutan | Pending Tahap 2. Pengelolaan kategori, satuan, supplier, dan jasa baku dari halaman sendiri. | `PRD.md` |
| Selaraskan ID data dummy | Pending. ID data dummy di prototipe memakai format berawalan d (contoh BRG-d01), di Sheets memakai BRG-001. Isi dan jumlahnya sama, ID-nya tidak sama persis. Ini sengaja dibedakan supaya data dummy di web tidak tertukar dengan data di Sheets saat Sync membandingkan berdasarkan ID. Tentukan satu format ID dan samakan bila data dummy perlu dibandingkan antar tempat. | `jopat/index.html`, Google Sheets |
| Ganti PIN default 1234 | Pending. PIN masih 1234 di web dan di tab pengaturan Sheets. Ganti setelah sistem mulai dipakai sungguhan, lalu perbarui nilai `pin` di Sheets. | `jopat/index.html`, Google Sheets tab pengaturan |

## Aturan Mengubah Dokumen Ini

- Saat tugas selesai, pindahkan barisnya dari Sedang Berjalan atau Pending ke Selesai, lengkap dengan hasil dan commit bila ada.
- Jangan hapus baris tugas yang selesai. Riwayat tugas tetap tercatat di sini.
- Bila keputusan baru terkunci, tambahkan ke `PRD.md` dan `ARCHITECTURE.md` juga, bukan hanya di sini.
