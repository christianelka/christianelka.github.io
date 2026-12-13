# DESIGN - Sistem Les Musik

## Prinsip

- Mobile-first. Admin dan guru paling sering membuka dari HP di sela les.
- Satu aksen warna utama. Warna akhir menunggu identitas tempat les, jangan memakai merah JPT Garage dan jangan mengarang brand.
- Hijau hanya untuk sukses dan tombol WhatsApp, amber untuk piutang dan paket hampir habis, merah marun gelap untuk hapus dan batal.
- Tanpa emoji sebagai ikon antarmuka, tanpa gradien dan glow, radius seragam, tombol minimal 44px.
- Angka uang memakai tabular-nums dan format Rupiah Indonesia.
- Semua label antarmuka Bahasa Indonesia dengan Title Case yang benar. Satu label salah berarti periksa semua label sejenisnya.
- Tanpa em-dash di copy yang terlihat pengguna.

## Navigasi

Desktop memakai sidebar kiri. Mobile memakai tombol burger di topbar yang membuka drawer kiri berisi semua menu:

Dashboard, Jadwal dan Sesi, Siswa dan Keluarga, Guru, Program dan Tarif, Tagihan, Pembayaran dan Pemasukan, Pengeluaran, Honor Guru, Trial dan Calon Siswa, Pengaturan.

## Dashboard

Urutan dari atas:

1. Kartu KPI: Siswa Aktif, Les Hari Ini, Piutang Belum Lunas, Pemasukan Bulan Ini, Pengeluaran Bulan Ini, Kredit Pengganti Belum Dipakai.
2. Daftar aksi: Tagihan Lewat Jatuh Tempo dengan tombol WhatsApp, Les Hari Ini Belum Diabsen, Paket Hampir Habis, Trial Belum Di-follow-up.
3. Jadwal hari ini per jam, guru, dan ruangan.
4. Grafik Pemasukan dan Pengeluaran 6 Bulan, Pendapatan per Instrumen, Siswa Aktif, Baru, dan Berhenti per Bulan.

Dashboard adalah halaman kerja, bukan halaman pamer grafik. Setiap angka penting harus bisa diklik menuju daftar yang membentuk angka itu.

## Komponen

- Tabel bisa dicari, disaring, dan diurutkan. Di HP tabel berubah menjadi kartu per baris, bukan tabel lebar yang harus digeser.
- Formulir memakai pilihan dari data induk, bukan teks bebas, untuk siswa, guru, program, ruangan, dan metode bayar.
- Pilihan kurang dari lima memakai select biasa, mengikuti aturan JPT Garage.
- Setiap penghapusan atau pembatalan meminta konfirmasi sekali dan menjelaskan dampaknya ke kredit, tagihan, atau honor.
- Status selalu berupa lencana teks, bukan hanya warna.

## Login

Layar PIN sederhana dengan nama tempat les. Perangkat baru membuka alur Buat PIN. Keputusan apakah PIN diminta lagi tiap refresh mengikuti keputusan pemilik, jangan menyalin keputusan JPT Garage tanpa ditanya.
