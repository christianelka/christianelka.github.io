# ARCHITECTURE - JPT Garage

## Ringkasan

Sistem ini terdiri dari tiga lapis. Tidak ada server sendiri dan tidak ada database berbayar.

```
Pemakai (HP atau laptop)
  |
  v
GitHub Pages: jopat/index.html (satu file HTML, CSS, JavaScript)
  |  HTTPS, fetch ke URL Web App
  v
Google Apps Script: Web App, Execute as Me, akses Anyone
  |  SpreadsheetApp
  v
Google Sheets: "JPT Garage - Sistem Inventaris" (1 file, 12 tab)
```

GitHub Pages hanya menampilkan web. Apps Script adalah perantara yang membaca dan menulis Sheets. Sheets adalah gudang data. Pemakai tidak perlu membuka Sheets secara langsung.

## Komponen

### 1. Web: `jopat/index.html`

- Satu file HTML yang berisi semua halaman, gaya, dan logika.
- Live di https://christianelka.github.io/jopat/
- Halaman dirender oleh JavaScript di browser. Navigasi: sidebar kiri di desktop, drawer dari kiri lewat tombol burger di mobile.
- Login memakai PIN yang disimpan di state aplikasi dan di localStorage perangkat itu. Sejak 9 Desember 2026 (commit `b24b7ab`) tidak ada lagi PIN bawaan di kode: perangkat yang belum punya PIN tersimpan membuka alur Buat PIN (PIN baru minimal 4 digit, diisi dua kali dan harus sama) sebelum bisa masuk; perangkat yang sudah punya PIN tetap memakai PIN-nya. Penanda `pinChanged` mencatat apakah PIN perangkat sudah pernah diganti; Pengaturan menampilkan peringatan bila belum. Status login hanya disimpan di memori halaman (`state.loggedIn`), tidak disimpan di localStorage. Karena itu setiap refresh halaman minta PIN lagi. Itu keputusan pemilik 8 Desember 2026.
- Data asli tersimpan di perangkat lewat localStorage dengan kunci `jpt_garage_data_v1`. Isinya: data transaksi dan barang, daftar Jasa Baku, daftar mekanik, nama bengkel, PIN, penanda `pinChanged`, URL Apps Script, jumlah perubahan yang belum terkirim (`pendingSync`), waktu kirim otomatis terakhir (`lastAutoSync`), counter ID persisten (`idCounter`), peta nomor jurnal (`nomorJurnal`), dan daftar tombstone baris terhapus (`terhapus`).
- Sistem mulai kosong secara default. Mode demo sudah dihapus. Yang tetap ada sejak awal hanya daftar Jasa Baku dan daftar mekanik.
- Tombol Isi Data Dummy di Pengaturan mengisi data review (14 barang, 6 servis, 3 stok masuk, 6 stok keluar, 8 pemasukan, 8 pengeluaran, tanggal 2 sampai 8 Desember 2026). ID data dummy di web sudah sama persis dengan ID di Sheets, contoh `BRG-001`, `SRV-2601`, `SM-101`, `SK-SRV-2601-1`, `PM-101`, `PG-101`. Tombol Hapus Semua Data mengosongkan kembali transaksi dan barang, tanpa menghapus Jasa Baku dan Pengaturan.
- Tanggal di semua ringkasan dan daftar diproses lewat parser `parseAnyDate`, yang menerima string `yyyy-MM-dd`, objek Date, teks tanggal Indonesia atau Inggris, dan tanggal Excel. Tanggal kosong atau tidak terbaca tampil sebagai strip, bukan Invalid Date. Perbaikan ini masuk commit `7691326`.

### 2. Google Apps Script

- Kode ada di halaman Pengaturan prototipe dan bisa disalin dari sana. Kode ini ditempel di Extensions, Apps Script, di dalam file Sheets.
- Kode versi 4-WIB sudah ter-deploy dan berfungsi. URL Web App yang berfungsi saat ini: `https://script.google.com/macros/s/AKfycbw7QBErAnI2xvHXwhZcdQMKp18_mdECDJiNWdbsPXWzdmFJlguWmZnsBo6_1U04DdfZ/exec` (deployment di akun asli sejak 17 Desember 2026; deployment dan file Sheets lama dipertahankan sebagai cadangan dan lingkungan tes)
- Deployment lain dengan ID `AKfycbwrmh...` rusak dan jangan dipakai. Deployment itu mengembalikan halaman Error `Identifier 'HEADERS' has already been declared`, karena kode ditempel dua kali di project itu. Deployment yang berfungsi adalah yang URL-nya di atas.
- Fungsi yang ada di kode versi 4-WIB:
  - `setupSheets()`: membuat 12 tab dan judul kolom otomatis. Dijalankan sekali.
  - `doGet(e)`: tanpa parameter mengembalikan satu tab sebagai JSON (dipakai Tes Koneksi). Dengan parameter `aksi=cekSync` mengembalikan semua baris per tab beserta `last_sync`, `last_auto_sync`, `sync_perangkat`, dan `script_version`.
  - `doPost(e)`: endpoint push Sync. Menerima seluruh dataset, melakukan upsert berdasarkan kolom `id` (baris baru ditambah, baris lama diperbarui), lalu memperbarui penanda waktu. Kirim otomatis ditandai `otomatis: true` dan dicatat sebagai `last_auto_sync`. Sync manual dicatat sebagai `last_sync`.
- Deploy: Deploy, New deployment, Web App, Execute as Me, Who has access Anyone. URL hasil deploy berakhiran `/exec` dan ditempel di kolom URL Web App di Pengaturan, lalu diuji dengan Tes Koneksi.
- Perhatian: kode Apps Script di Pengaturan pernah diperbarui lagi setelah commit `151223d` untuk memisahkan `last_auto_sync`. Bila Apps Script belum ditempel ulang dengan kode terbaru itu, kirim otomatis tetap jalan (upsert sama), hanya penanda waktu di Sheets yang masih memakai `last_sync`. Tempel ulang dan deploy ulang bila ingin penanda `last_auto_sync` aktif penuh.

### 3. Google Sheets

- Nama file: JPT Garage - Sistem Inventaris
- ID: `1BoEPMaSzq38sw5_tqToyANxQSPHQZGxUU7IA-mLD9bQ`
- URL: https://docs.google.com/spreadsheets/d/1BoEPMaSzq38sw5_tqToyANxQSPHQZGxUU7IA-mLD9bQ/edit
- 12 tab. Baris pertama tiap tab adalah judul kolom. Setiap baris data wajib punya ID unik di kolom pertama.

| Tab | Kolom |
| --- | --- |
| barang | id, kode, nama, kategori, merek, satuan, stok, stok_minimum, harga_beli, harga_jual, lokasi_rak, aktif |
| stok_masuk | id, tanggal, barang_id, jumlah, harga_beli, supplier, no_nota, keterangan, status |
| stok_keluar | id, tanggal, barang_id, jumlah, alasan, servis_id, keterangan, status |
| servis | id, tanggal, pelanggan, no_hp, kendaraan, no_polisi, keluhan, mekanik, status, total_jasa, total_part, total_tagihan, status_bayar, metode_bayar, tanggal_lunas |
| servis_rincian | id, servis_id, jenis, nama_item, barang_id, jumlah, harga, subtotal |
| pemasukan | id, tanggal, sumber, keterangan, metode_bayar, jumlah, servis_id, status |
| pengeluaran | id, tanggal, kategori, keterangan, metode_bayar, jumlah, penerima, stok_masuk_id, status |
| akun | id, kode, nama, kelompok, saldo_normal, saldo_awal, aktif |
| jurnal | id, tanggal, no_jurnal, keterangan, akun_kode, debit, kredit, sumber, jenis |
| jasa_baku | id, nama, harga, aktif |
| mekanik | id, nama, aktif |
| pengaturan | kunci, nilai |

Catatan: brief final menulis kolom kendaraan di tab servis sebagai motor. Prototipe dan Sheets memakai nama kolom `kendaraan`. Nama kolom yang dipakai adalah `kendaraan`.

Isi tab pengaturan yang sudah ada: `nama_bengkel` (JPT Garage), `mekanik` (Rian, Dedi, Bima), `kategori_pengeluaran`, 14 baris `jasa_baku`, `last_sync`, `last_auto_sync`, `sync_perangkat`, dan `sync_keterangan`. Baris `pin` lama di tab ini sudah tidak dipakai lagi oleh web sejak 9 Desember 2026 (PIN hanya tersimpan per perangkat di localStorage). Jasa Baku di prototipe dan di Sheets sudah sama, 14 item, setelah dua jasa yang kurang di Sheets (Stel Klep Rp45.000 dan Cuci Motor Rp15.000) ditambahkan.

## Data Induk

- Mekanik: Rian, Dedi, Bima.
- Kategori barang: Oli, Rem, Pengapian, Kelistrikan, Ban, Penggerak, Mesin, Lain-lain.
- Kategori pengeluaran: Pembelian Stok, Gaji, Listrik dan Air, Sewa, Peralatan, Transportasi, Konsumsi, Lain-lain.
- Jasa Baku: tarif tetap bengkel motor, 14 item: Servis Ringan / Tune Up Rp75.000, Servis Besar Rp175.000, Servis CVT (Matic) Rp60.000, Servis Injeksi Rp85.000, Ganti Oli Mesin (Jasa) Rp15.000, Ganti Kampas Rem Depan (Jasa) Rp25.000, Ganti Kampas Rem Belakang (Jasa) Rp25.000, Ganti Rantai dan Gir Set (Jasa) Rp50.000, Stel Klep Rp45.000, Ganti Aki (Jasa) Rp15.000, Ganti Ban Luar (Jasa) Rp30.000, Tambal Ban / Ganti Ban Dalam (Jasa) Rp20.000, Ganti Busi (Jasa) Rp10.000, Cuci Motor Rp15.000. Daftar lengkap ada di `index.html` dan tab pengaturan Sheets.
- Status pengerjaan servis: Masuk, Dikerjakan, Menunggu Part, Selesai.
- Status bayar servis: Belum Lunas, Lunas.
- Metode bayar: Tunai, Transfer, QRIS, Lainnya.
- Alasan Stok Keluar: Terjual, Rusak, Hilang, Koreksi, Servis.
- Status baris: Aktif, Batal. Baris Batal tidak dihapus, hanya tidak dihitung.

## ID dan Status

- Setiap baris di semua tab punya ID unik di kolom pertama, contoh `BRG-001`, `SRV-2601`, `SM-101`, `SK-101`, `PM-101`, `PG-101`. ID stok keluar dari servis memakai pola `SK-SRV-2601-1`, dan ID rincian servis memakai pola `SR-2601-1`.
- ID dipakai web untuk mengubah atau membatalkan satu baris tanpa mengacak baris lain, dan dipakai Sync untuk upsert.
- Stok di tab barang adalah hasil hitungan dari stok masuk, stok keluar, dan servis. Jangan ketik angka stok langsung di Sheets dan jangan ketik langsung di web.

## Alur Data

### Input Harian

1. Pemakai input di web.
2. Web menyimpan ke localStorage di perangkat itu.
3. Dashboard dan semua halaman membaca dari localStorage.
4. Perubahan dikirim otomatis ke Sheets (lihat bagian Sync Otomatis di bawah). Input tetap tersimpan di perangkat walau internet mati.

### Sync Otomatis Web ke Sheets (Utama, sejak 8 Desember 2026, commit `151223d`)

Aturan terkunci: perubahan data tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web. Sheets hanya gudang dan laporan.

1. Setiap perubahan data di web (tambah, ubah, hapus barang, servis, stok masuk, stok keluar, pemasukan, pengeluaran, termasuk Tandai Selesai dan Tandai Lunas) menaikkan hitungan perubahan yang belum terkirim dan menjadwalkan kirim otomatis sekitar 2 detik setelah perubahan terakhir.
2. Web mengirim seluruh dataset ke Apps Script lewat endpoint push Sync dengan tanda `otomatis: true`. Apps Script melakukan upsert berdasarkan kolom `id`: baris baru ditambah, baris yang berubah diperbarui, baris yang hanya ada di Sheets tidak dihapus, baris Batal tetap dipertahankan sebagai riwayat.
3. Kirim otomatis yang berhasil dicatat sebagai `last_auto_sync` di perangkat dan di tab pengaturan Sheets. Kirim otomatis tidak mengurangi jatah Sync manual 1 kali per hari.
4. Bila internet mati atau Apps Script gagal menjawab, perubahan tidak hilang. Data tetap di perangkat, status berubah menjadi Menunggu Sync dengan jumlah perubahan yang belum terkirim, dan sistem mencoba lagi otomatis saat internet kembali, saat aplikasi dibuka, atau saat ada perubahan berikutnya.
5. Bila URL Apps Script kosong, mode otomatis diam saja tanpa error berulang. Data tetap tersimpan di perangkat.
6. Peringatan yang tertulis di Pengaturan: bila dua perangkat mengubah data dengan ID yang sama di waktu yang hampir bersamaan, yang terakhir disimpan yang dipakai.

### Sync Manual Penuh dan Tarik Data (Tombol Sync ke Sheets)

Tombol Sync ke Sheets di Dashboard dan Pengaturan tetap ada untuk pemeriksaan penuh dan Tarik Data dari Sheets.

1. Pemakai menekan Sync ke Sheets.
2. Sistem memeriksa batas harian Sync manual. Batas dicatat per perangkat di `state.lastSync`. Hanya Sync manual yang berhasil yang dihitung, maksimal 1 kali per hari kalender. Pengiriman otomatis tidak memakai jatah ini dan tidak dihitung di sini.
3. Sistem menarik dulu semua data Sheets lewat `aksi=cekSync` dan membandingkannya dengan data web berdasarkan ID di tab-tab data web.
4. Sistem menampilkan ringkasan sebelum ada yang dikirim: baris baru di web, baris yang berubah di web, dan baris yang ada di Sheets tapi tidak ada di web.
5. Bila ada conflict antar perangkat (data di Sheets berasal dari perangkat lain dan belum ada di perangkat ini, atau ID sama tapi isinya berbeda), Sync berhenti. Pemakai memilih satu dari tiga: Lanjutkan, Pakai Data Web; Batalkan Sync; atau Tarik Data dari Sheets ke Web. Tidak ada penimpaan diam-diam.
6. Tarik Data dari Sheets ke Web (commit `7691326`): semua data dari Sheets dipetakan kembali ke format web (barang, stok masuk, stok keluar, pemasukan, pengeluaran langsung; rincian jasa dan part servis disusun kembali dari tab servis_rincian; status, status bayar, metode bayar, dan tanggal lunas ikut terbawa). Tarik menjadi tombol utama bila web masih kosong, dan pilihan ketiga bila web sudah berisi. Data web yang tidak ada di Sheets tetap tersimpan, hanya baris dengan ID yang sama yang diperbarui mengikuti versi Sheets. Tarik yang berhasil dihitung sebagai Sync manual hari itu.
7. Bila pemakai memilih Lanjutkan, Pakai Data Web, data web dikirim ke Apps Script dengan upsert seperti di atas, lalu `last_sync` diperbarui di perangkat dan di Sheets. Badge berubah menjadi Terhubung ke Sheets, Terakhir Sync tanggal dan jam.

### Kirim Nota via WhatsApp (wa.me, sejak 8 Desember 2026, commit `07a38bb`)

- Tombol Kirim Nota via WhatsApp ada di daftar Servis dan di modal Nota Servis.
- Ditekan, web membuka `https://wa.me/<nomor>?text=<pesan>` di tab baru. Nomor HP pelanggan dinormalisasi otomatis: spasi, strip, titik, dan kurung dihapus, `08xx` menjadi `62xx`, `+62xx` menjadi `62xx`, `8xx` menjadi `62xx`.
- Pesan nota terformat dari data servis sebenarnya: nama bengkel, kode servis, pelanggan, motor dan nomor polisi, keluhan bila ada, rincian jasa dan part beserta harga dan subtotal, Total Jasa, Total Part, Total Tagihan, Status Servis, dan Status Bayar (dengan metode bayar bila Lunas; bila Belum Lunas ditambah baris silakan bayar via Transfer atau QRIS).
- Bila nomor HP pelanggan kosong, muncul modal yang meminta isi nomor HP dulu, dengan tombol langsung ke formulir servis itu. Bila nomor tidak valid, muncul pesan periksa nomor.
- Tombol ini hanya membuka WhatsApp. Pesan tidak terkirim otomatis, data servis tidak berubah, dan tidak ada server, API, atau biaya tambahan. Kartu Order details WhatsApp Business tidak bisa didorong dari web, karena kartu itu dibuat WhatsApp Business sendiri saat pelanggan memesan lewat katalog.

### Membaca Data

- Tes Koneksi hanya memeriksa apakah Apps Script merespons. Web tidak otomatis memuat isi Sheets saat dibuka, kecuali lewat Tarik Data di layar Sync manual.
- Data dummy review ada di dua tempat dengan isi dan ID yang sama persis: di Google Sheets dan di tombol Isi Data Dummy di Pengaturan.

## Perubahan dari Perbaikan QA (9 Desember 2026)

QA jilid 1 selesai (237 kasus: Lulus 184, Gagal 12, Tidak Dapat Diuji 41) dan semua temuannya diperbaiki dalam 19 commit (F3–F21). Mekanisme berikut ditambahkan ke arsitektur; jangan dihapus tanpa memahami dampaknya.

### Tombstone dan Counter ID (commit `733e144`)

- Setiap baris yang dihapus di perangkat dicatat sebagai tombstone di `DB.terhapus` (salinan lengkap barisnya). Saat Sync, tombstone dikirim ke Sheets sebagai baris dengan status Batal (transaksi) atau aktif:false (master: barang, jasa baku, mekanik, akun). Baris live dengan kunci yang sama selalu menang atas tombstone bila ID dibuat ulang.
- ID tidak pernah dipakai ulang. Counter per jenis (`state.idCounter`) menyimpan nomor tertinggi yang PERNAH dipakai dan tersimpan persisten di perangkat. ID baru memakai max(counter lokal, nomor tertinggi jenis itu di Sheets dari cekSync terakhir) + 1; bila Sheets tidak terjangkau, dipakai counter lokal.
- Hapus Semua Data mencatat semua ID yang ada sebagai tombstone sebelum mengosongkan, supaya Sync berikutnya menandai semuanya Batal atau nonaktif di Sheets. Tombstone lama dipertahankan. PIN dan Pengaturan tidak ikut dihapus.

### Nomor Jurnal Beku (commit `eaaeecc`)

- Nomor jurnal (`JU-YYMM-NNN`) ditetapkan sekali saat jurnal dibuat (otomatis maupun manual) dan disimpan persisten di peta `DB.nomorJurnal` (kunci entri) dan di `m.noJurnal` (jurnal manual). Render memakai nomor tersimpan dan tidak pernah menghitung ulang. Storno mendapat nomornya sendiri.
- Jurnal yang sudah ada sebelum perbaikan ini diberi nomor sekali (urut kronologis, per bulan) lalu dibekukan. Nomor yang sudah diadopsi dari Sheets tidak pernah ditimpa oleh nomor lokal. Kolom `no_jurnal` di tab jurnal Sheets membawa nomor tersimpan ini.

### Jurnal Otomatis

Jurnal diturunkan dari transaksi oleh `jurnalOtomatis()` dan dari jurnal manual. Aturannya:

- Servis: pendapatan jasa (4101) dan pendapatan part (4102) melawan Piutang (1103) saat Belum Lunas, lalu Kas/Bank saat Lunas; HPP part servis (5101 melawan 1104).
- Stok Masuk: Persediaan (1104) melawan Kas (1101) bila tunai atau Utang Usaha (2101) bila utang; hanya Pengeluaran Aktif yang terhubung yang dihitung.
- Stok Keluar manual: Terjual 5101 melawan 1104; alasan lain 5106 melawan 1104; sebesar jumlah × harga beli master. Stok Keluar yang terhubung ke servis tidak dijurnal sendiri.
- Pemasukan manual: Kas/Bank melawan 4101 atau 4102 menurut sumber. Pengeluaran manual: akun beban melawan Kas/Bank.
- Hapus baris manual Pemasukan/Pengeluaran menandai baris Batal dan membuat storno yang membalik jurnal asalnya (commit `840109a`). Baris Batal tidak dihitung di total mana pun.
- Nuansa yang masih menunggu verifikasi live: setelah Stok Masuk tunai dibatalkan, entri jurnal asalnya menampilkan kredit Utang Usaha (2101) karena Pengeluaran terhubung sudah Batal; pasangan asal + storno tetap neto nol.

### Perbandingan Isi, Banner, dan Pratinjau (commit `b262fab`, `4f0005c`, `9427968`)

- Banner "Data di Sheets Lebih Baru" dan pratinjau Tarik Ulang memakai perbandingan isi (`diffSyncIsi`), bukan stempel waktu. Perbandingan ini mengabaikan tab jurnal (jurnal lokal diturunkan dari transaksi) dan mengabaikan baris tombstone di Sheets (status Batal atau aktif:false yang tidak ada di lokal berarti sudah dihapus, bukan baru).
- Banner ditekan bila tulisan terakhir di Sheets berasal dari perangkat ini sendiri, dari jawaban cekSync (`sync_perangkat` dibandingkan dengan label perangkat). Sync manual tetap memakai perbandingan mentah (`diffSync()`).
- Saat Tarik Ulang diklik, sistem langsung mengambil snapshot Sheets tanpa flush Sync otomatis dulu. Selama pratinjau terbuka, Sync otomatis dijeda (`pullAutoSyncPaused`): perubahan lokal masuk antrean dan terkirim setelah pratinjau ditutup atau diterapkan. Sync manual tidak dijeda.
- Di pratinjau, servis dan seluruh rinciannya diperlakukan sebagai satu kesatuan (`grup` `srv:<id>`): pilihan Pakai Sheets atau Pakai Perangkat Ini berlaku untuk header dan semua rinciannya. Baris jurnal TIDAK PERNAH diimpor lewat pratinjau. Tarik Data penuh dan tarik otomatis tetap mengimpor jurnal seperti sebelumnya.

### Modal Sync Wajib (commit `7bd2573`)

- Setiap aplikasi dibuka sesudah login, muncul modal wajib yang meminta Sync ulang atau Tarik Data Terbaru. Modal tidak bisa ditutup (tanpa tombol X, tanpa klik backdrop) sampai data perangkat sudah sama dengan Sheets atau Sync sudah dilakukan. Perangkat kosong saat boot dilewati dan diserahkan ke tarik otomatis.
- Bila Sheets tidak terjangkau, modal mendiagnosis penyebabnya: tidak ada internet, URL kosong atau salah, deployment tidak aktif atau dihapus, kode belum di-deploy ulang sebagai versi baru, kode Apps Script error, spreadsheet dihapus atau akses dicabut, kuota Google terlampaui, atau layanan Google gangguan. Modal menampilkan daftar periksa dan tombol Buka Pengaturan serta Coba Lagi.
- Satu-satunya pengecualian penutup adalah mode lokal tanpa URL (tombol Lanjutkan Tanpa Sync). Pengecualian ini masih menunggu konfirmasi pemilik.
- Versi script yang diharapkan adalah `4-WIB` (`EXPECTED_SCRIPT_VERSION`); jawaban cekSync dengan versi lain memicu diagnosis versi lama.

### URL Apps Script Bawaan

- `DEFAULT_APPS_URL` di kode sempat dikosongkan pada commit `8f75cd9` (perubahan di luar cakupan perbaikan harga beli, atas tuntutan audit keamanan builder), lalu dikembalikan atas keputusan pemilik pada 9 Desember 2026 (commit `2842360`). Pada 17 Desember 2026 Sheets dipindahkan ke akun asli, datanya dikosongkan sampai fresh (transaksi, barang, dan mekanik kosong; jasa baku 14 dan bagan akun 16 standar tetap), dan URL bawaan diganti ke deployment akun asli (commit `3d03418`). Perangkat baru langsung terhubung tanpa menempel URL. Perangkat yang masih menyimpan URL lama dikenali lewat hash URL lama (`URL_LAMA_HASH`, tanpa menulis URL lama di kode) dan sesudah login ditawari pindah sekali ketuk (commit `9f92194`): memilih Pindah Sekarang mengganti URL ke bawaan baru dan mengosongkan data perangkat fresh persis keadaan Sheets baru (transaksi, barang, mekanik kosong; jasa baku 14 dan bagan akun 16 standar; tanpa tombstone, tanpa antrean Sync otomatis, counter ID mulai dari data fresh, PIN dan nama bengkel tetap), lalu penanda `migrasiAkunAsli` membuat tawaran tidak muncul lagi termasuk bila URL manual diganti kembali ke URL lama untuk tes. Memilih Nanti Saja tidak mengubah apa pun dan tawaran muncul lagi pada login berikutnya. Daftar mekanik tersimpan yang kosong dihormati saat data dimuat, nama bawaan hanya untuk perangkat yang belum pernah menyimpan daftar mekanik. URL ini tertulis di kode halaman publik atas keputusan pemilik yang sudah terinformasi risikonya. PERINGATAN PEMELIHARAAN: export artifact selalu mengembalikan `DEFAULT_APPS_URL` menjadi kosong, jadi terapkan ulang satu baris ini di file repo sesudah edit artifact apa pun, sebelum commit.

## Batasan Arsitektur

- Membuka halaman bisa butuh 1 sampai 3 detik karena lewat Apps Script.
- Aman untuk 2 pemakai. Dua perangkat bisa punya data lokal yang berbeda sampai kirim otomatis atau Tarik Data menyamakan keduanya. Bila dua perangkat mengubah ID yang sama hampir bersamaan, yang terakhir disimpan yang dipakai.
- Nyaman sampai ribuan baris. Data bertahun-tahun perlu diarsip ke file Sheets terpisah.
- Input data tetap tersimpan di perangkat tanpa internet, dan pengiriman otomatis mengantre sampai internet kembali. Sheets baru berubah setelah internet tersedia. Tidak ada mode luring penuh untuk membaca Sheets.
- Akun Google gratis punya batas pemakaian harian Apps Script. Untuk skala bengkel kecil, batas ini umumnya tidak tercapai.
