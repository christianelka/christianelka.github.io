# DESIGN - JPT Garage

## Prinsip

Sistem ini dipakai di area kerja bengkel: tangan bisa kotor, layar sering terkena cahaya terang, dan HP lebih sering dipakai daripada laptop. Karena itu tampilan mengutamakan keterbacaan, bukan dekorasi.

## Mobile-First

- Desain dibuat untuk layar HP dulu, baru melebar ke laptop.
- Uji utama di lebar 360px. Tidak boleh ada overflow horizontal.
- Formulir satu kolom di HP, label di atas kolom isian.
- Tabel lebar berubah menjadi daftar kartu di HP, bukan tabel yang harus digeser ke samping.

## Navigasi

- Urutan menu mengikuti urutan kerja harian, bukan urutan abjad: Dashboard, Servis, Inventaris, Stok Masuk, Stok Keluar, Pemasukan, Pengeluaran, Pengaturan.
- Desktop (lebar di atas 760px): sidebar kiri selalu terlihat. Berisi logo JPT Garage dan semua menu.
- Mobile (lebar 760px ke bawah): sidebar disembunyikan secara default. Tombol burger (ikon tiga garis) tampil di kiri topbar. Saat burger diklik, menu muncul sebagai drawer yang bergeser dari kiri dan berisi semua menu lengkap dengan ikon, label, dan status aktif. Drawer ditutup saat salah satu menu dipilih, saat tombol X diklik, saat area gelap di luar drawer diklik, atau saat tombol burger diklik lagi.
- Bottom navigation sudah dihapus. Pola itu bermasalah: di HP hanya tombol Beranda yang terlihat, menu lain terpotong. Jangan kembalikan bottom navigation tanpa persetujuan pemilik.
- Menu Servis menampilkan lencana piutang bila ada servis selesai yang Belum Lunas.

## Warna

- Latar utama putih dan abu terang.
- Teks utama hitam keabuan `#14181B` untuk kontras tinggi.
- Warna aksen merah `#C8102E` (terang) atau `#F26D7D` (gelap) hanya untuk tombol utama dan angka penting. Hijau hanya untuk sukses (Lunas, Tersinkron, pemasukan), amber untuk piutang dan stok kritis, tombol hapus atau batal merah marun gelap `#7F1D1D` dibedakan dari tombol utama.
- Hijau untuk pemasukan dan status selesai atau Lunas.
- Merah untuk pengeluaran, stok kritis, status batal, dan Belum Lunas.
- Warna tidak pernah menjadi satu-satunya penanda. Status selalu disertai teks.

## Huruf dan Angka

- Satu jenis huruf sans-serif yang bersih untuk semua teks.
- Angka uang dan stok tampil lebih besar dan tebal daripada teks biasa.
- Format uang selalu Rupiah penuh, contoh: Rp 150.000.
- Tanggal selalu tampil lengkap, contoh: 8 Desember 2026. Tanggal kosong atau tidak terbaca tampil sebagai strip, bukan Invalid Date.

## Komponen

- Kartu angka untuk Dashboard.
- Kolom pencarian yang selalu di posisi yang sama di setiap halaman daftar.
- Lencana status berwarna dengan teks: Masuk, Dikerjakan, Menunggu Part, Selesai, Belum Lunas, Lunas, Aktif, Batal.
- Tombol utama selalu di kanan bawah formulir, dengan kata kerja yang jelas: Simpan Servis, Simpan Pengeluaran.
- Setiap tindakan menghapus atau membatalkan meminta konfirmasi sekali.
- Daftar yang masih kosong menampilkan kalimat penjelas dan satu tombol tindakan, contoh: belum ada data servis, dengan tombol Servis Baru.
- Halaman butuh penanda memuat yang jelas dan pesan gagal beserta tombol Coba Lagi.
- Status Sync di Dashboard dan Pengaturan: lencana Terhubung ke Sheets dengan waktu Tersinkron terakhir, atau lencana Menunggu Sync dengan jumlah perubahan yang belum terkirim bila internet mati atau Apps Script gagal.
- Tombol Kirim Nota via WhatsApp: tombol hijau dengan ikon chat, di daftar Servis di samping tombol Nota, dan di modal Nota Servis. Labelnya: Kirim Nota via WhatsApp.
- Layar Ringkasan Sync: tabel per tab (Baru di Web, Berubah, Hanya di Sheets), daftar conflict, dan tiga tombol pilihan: Batalkan Sync, Lanjutkan Pakai Data Web, Tarik Data dari Sheets ke Web. Bila web masih kosong, Tarik Data menjadi tombol utama.

## Login

- Halaman Login tampil tiap kali halaman dimuat ulang, karena status login hanya disimpan di memori halaman dan tidak diingat antar refresh. Itu keputusan pemilik 8 Desember 2026, bukan bug.
- Satu kolom PIN dan satu tombol Masuk pada perangkat yang sudah punya PIN; perangkat baru membuka alur Buat PIN (PIN baru minimal 4 digit, diisi dua kali dan harus sama) sebelum bisa masuk. Catatan PIN bersama.

## Ukuran Sentuh

- Tombol minimal setinggi 44 piksel, mudah ditekan satu jempol.
- Target sentuh di drawer dan bottom area minimal 44 piksel.
- Jarak antar tombol cukup supaya tidak salah tekan.

## Copy dan Bahasa

- Semua teks antarmuka memakai Bahasa Indonesia dengan Title Case yang benar. Contoh benar: Upload Foto Sendiri. Contoh salah: Upload foto sendiri.
- Satu label yang salah berarti periksa semua label sejenisnya, bukan hanya label yang dilaporkan.
- Jangan memakai em-dash di copy yang terlihat pengguna.
- Jangan menulis siapa pemakainya secara eksplisit di antarmuka. Contoh yang sudah dihapus: "Pemakai: Pemilik dan Istri Pemilik, Satu PIN bersama". Cukup tulis "PIN bersama" bila perlu menyebut PIN.
- Nama bengkel yang tampil di mana-mana adalah JPT Garage. Nama lama Bengkel Berkah Motor sudah tidak dipakai.

## Halaman yang Sudah Diperiksa

- Dashboard: empat kartu angka, daftar stok kritis, daftar servis berjalan, daftar piutang, grafik pemasukan 7 hari, status Sync.
- Servis: formulir jasa dan part, status pengerjaan dan status bayar terpisah, nota atau kwitansi, tombol Kirim Nota via WhatsApp.
- Inventaris, Stok Masuk, Stok Keluar, Pemasukan, Pengeluaran: tabel atau kartu, formulir, dan saringan.
- Pembukuan: Bagan Akun, Jurnal Umum, Buku Besar, Neraca Saldo, Laba Rugi, Neraca. Nomor jurnal beku (`JU-YYMM-NNN`) tampil apa adanya dan tidak pernah berubah saat transaksi baru masuk.
- Pengaturan: URL Apps Script, kode Apps Script, struktur tab Sheets, daftar Jasa Baku, profil, tombol Sync, tombol Isi Data Dummy, tombol Hapus Semua Data, peringatan mode otomatis, peringatan PIN masih bawaan.
- QA jilid 1 selesai 9 Desember 2026 (237 kasus) dan semua temuannya diperbaiki (F3–F21). Verifikasi live oleh pemilik masih menunggu untuk: alur Buat PIN perangkat baru, Modal Sync Wajib, pratinjau beda dua sisi, dan nomor jurnal beku di Sheets. QA jilid 2 direncanakan sesudah itu.

## Aturan Anti-Slop

- Satu aksen (merah) untuk seluruh antarmuka; tanpa emoji di UI; tanpa gradien atau glow; radius seragam (kontrol 10px, kartu 12px, modal dan login 16px); tombol minimal 44px; angka uang memakai tabular-nums.
- Copy Bahasa Indonesia Title Case, tanpa em-dash. Satu label yang dikoreksi berarti seluruh label sejenis ikut diaudit.
- Modal: judul menempel di atas dan tombol Batal/Simpan menempel di bawah saat isi di-scroll (sticky di semua lebar layar).
- Modal Sync Wajib tampil terkunci sesudah login: tanpa tombol X, tanpa klik backdrop, dengan diagnosis bila Sheets tidak terjangkau.
