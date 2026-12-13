# RESEARCH - Sistem Les Musik

Ringkasan research 13 Desember 2026. Sumber dibaca melalui indeks web pada tanggal itu. Angka harga yang disebut adalah contoh dari lembaga atau vendor tertentu, bukan standar Indonesia dan bukan tarif yang disarankan untuk proyek ini.

## Modul yang Berulang di Software Les Musik

Software mapan seperti Opus1, Jackrabbit, Teachworks, My Music Staff, dan Fons, serta produk berorientasi Indonesia seperti Nexora, CTYP Music Course, dan Happy Kamper, sama-sama berpusat pada lima hal:

1. Data siswa, keluarga, guru, dan program.
2. Jadwal berulang mingguan dengan pencegahan bentrok guru, ruangan, dan siswa.
3. Absensi per sesi, termasuk izin, sakit, alpa, dan batal oleh guru.
4. Tagihan, pembayaran sebagian, dan piutang.
5. Komunikasi ke orang tua, di Indonesia dominan lewat WhatsApp.

Di sekelilingnya ada kredit kelas pengganti, honor guru, catatan progress dan grade, trial atau calon siswa, konser siswa, dan inventaris atau sewa alat.

Sumber contoh: https://opus1.io/capabilities/ , https://www.teachworks.com/getting-started/introduction , https://music.ctyp.my.id/ , https://happykamper.io/id/solutions/music-dance , https://nexorasekolahmusik.com/

## Praktik Indonesia yang Terdokumentasi

- SPP bulanan umumnya untuk 4 kali pertemuan, seminggu sekali. Ada lembaga yang memakai 3 sampai 4 kali sebulan dan minggu kelima kosong.
- Biaya pendaftaran dibayar sekali di awal. Ada juga paket pertemuan, misalnya 8, 10, atau 12 kali.
- Kebijakan izin dan sakit sangat bervariasi. Ada lembaga yang menghanguskan pertemuan, ada yang memberi kelas pengganti. Karena itu kebijakan ini harus menjadi pengaturan di sistem, bukan aturan keras di kode.
- Jika guru berhalangan, umumnya disediakan guru pengganti atau jam pengganti.
- Cuti bisa berbatas dan berbayar. Siswa yang lama tanpa kabar dianggap berhenti di sebagian lembaga.
- Grade dan ujian mengikuti jalur internal, Yamaha, ABRSM, atau Trinity, ditambah konser siswa berkala.
- Pembayaran memakai transfer, QRIS, dan e-wallet. Pengingat tagihan memakai WhatsApp.
- Honor guru umumnya dihitung per pertemuan dari presensi, dengan tarif menurut instrumen dan level siswa.

Sumber contoh: https://kitaanaknegeri.com/pendaftaran-online/ , http://www.zianturikursusmusik.com/kursus.html , https://artemy.id/karier-tutor/

Tidak ditemukan regulasi nasional yang menetapkan tarif SPP, honor guru les musik, atau kebijakan kelas pengganti. Semua itu keputusan tiap tempat les.

## KPI Dashboard Pemilik

Yang paling berguna untuk tempat les kecil:

| KPI | Cara hitung |
| --- | --- |
| Siswa Aktif | Siswa dengan enrollment berjalan pada hari ini |
| Les Hari Ini dan Minggu Ini | Sesi terjadwal pada rentang itu, dikelompokkan per guru dan ruangan |
| Tingkat Kehadiran | Sesi hadir dan terlambat dibagi sesi yang seharusnya berjalan |
| Piutang Belum Lunas | Sisa tagihan yang sudah jatuh tempo, dipecah umur 1 sampai 30 hari, 31 sampai 60 hari, dan di atas 60 hari |
| Pemasukan dan Pengeluaran Bulan Ini | Dari pembayaran yang benar-benar diterima dan pengeluaran tercatat |
| Kredit Kelas Pengganti Belum Dipakai | Saldo kredit pengganti aktif, termasuk yang mau kedaluwarsa |
| Paket Hampir Habis | Saldo sesi paket tersisa 1 atau kurang |
| Beban Guru | Jumlah sesi dan jam mengajar per guru per minggu |
| Konversi Trial | Trial yang menjadi siswa dibagi trial yang selesai |
| Siswa Baru, Cuti, dan Berhenti | Dari riwayat status enrollment per bulan |

Semua KPI di atas bisa dihitung dari tabel Google Sheets sederhana, asalkan sesi disimpan sebagai baris per tanggal, bukan hanya pola mingguan, dan tagihan menyimpan harga saat terbit serta tanggal jatuh tempo.

## Gemini Canvas, Sheets Canvas, dan Pola JPT Garage

Ada tiga permukaan yang sering tercampur:

| Aspek | Gemini Canvas dengan lampiran Sheets | Sheets Canvas di dalam Sheets | Web statis plus Apps Script, pola JPT Garage |
| --- | --- | --- | --- |
| Data | Snapshot hasil generate, perlu dibuat ulang saat data berubah | Live dua arah dengan sheet sumber | Live lewat sync otomatis |
| Edit balik ke Sheets | Tidak dijanjikan, data aplikasi terpisah | Bisa, bila punya akses edit | Bisa, terkontrol lewat validasi |
| Aturan bisnis | Lemah, bergantung pembacaan model | Terbatas, aturan lintas tabel tidak ditegakkan | Kuat untuk skala kecil: anti bentrok, kredit tidak negatif, tagihan tidak ganda |
| Berbagi | Tautan publik, siapa pun dengan tautan bisa melihat dan mengedit data aplikasi | Mengikuti izin spreadsheet, versi publish bersifat baca saja tetapi data dasarnya terkirim ke browser penonton | PIN bersama, sheet tetap privat, endpoint wajib divalidasi di server |
| Mobile | Tautan bersama hanya terbuka di web Gemini | Tidak tersedia di aplikasi Sheets mobile menurut bantuan resmi | Mobile-first bisa dirancang penuh |
| Cocok untuk | Prototipe tampilan dashboard | Dashboard baca live dari tabel datar | Sistem operasional harian |

Sumber resmi: https://support.google.com/gemini/answer/16047321 , https://support.google.com/docs/answer/17035851 , https://developers.google.com/apps-script/manifest/web-app-api-executable

Kesimpulan untuk proyek ini: ikuti tutorial Gemini Canvas untuk melihat bentuk dashboard yang diinginkan memakai data dummy, lalu bangun sistem operasionalnya dengan pola JPT Garage. Data siswa, nomor WhatsApp orang tua, piutang, dan honor guru tidak boleh masuk ke tautan dashboard publik.

## Aturan Data yang Paling Sering Jadi Sumber Sengketa

1. Jadwal bentrok guru, ruangan, atau siswa yang sama.
2. Saldo kredit paket atau kelas pengganti menjadi negatif.
3. Absensi dan tagihan tidak cocok, misalnya SPP bulanan dikurangi karena izin padahal kebijakannya tidak begitu.
4. Kelas pengganti tidak jelas syarat, batas, dan kedaluwarsanya.
5. Siswa cuti atau berhenti, tetapi tagihan dan jadwalnya masih jalan.
6. Tarif berubah di tengah paket, lalu tagihan lama ikut berubah.
7. Kakak beradik ditagih terpisah tanpa diskon yang jelas.
8. Tagihan bulanan terbit dua kali karena generator dijalankan dua kali.
9. Honor guru dihitung dari jadwal, bukan dari sesi yang benar-benar terjadi dan guru aktualnya.
10. Kelas grup: satu siswa absen, guru tetap mengajar, kredit dan honor harus tetap masuk akal.
