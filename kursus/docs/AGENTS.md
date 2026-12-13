# AGENTS.md - Sistem Les Musik

Panduan kerja agen di proyek ini. Sistem operasional tempat les musik kecil: satu file web statis di GitHub Pages, Google Sheets sebagai database, Google Apps Script sebagai perantara. Pola acuan adalah Sistem JPT Garage.

## Cara Kerja

1. Baca `TASK_INSTRUCTIONS.md` dulu. Jangan membangun fitur yang masih menunggu keputusan pemilik.
2. Baca `PRD.md`, `ARCHITECTURE.md`, dan `RESEARCH.md` sebelum mengubah fitur.
3. Jelaskan rencana dengan bahasa sederhana sebelum membangun. Pemilik memutuskan dengan satu kata atau nomor pilihan.
4. Satu perubahan, satu commit. Pesan commit diawali emoji, tanpa commit bernomor seperti (1/4).
5. Push hanya sesudah pemilik menyetujui push itu.
6. Sesudah selesai, laporkan apa yang berubah, file yang disentuh, dan apa yang belum terverifikasi live.

## Aturan Data yang Jangan Dilanggar

- Saldo kredit paket dan kelas pengganti hanya berubah lewat ledger, tidak pernah diketik langsung, tidak boleh negatif.
- Harga dan tarif pada tagihan dan honor adalah snapshot. Tarif baru tidak mengubah tagihan lama.
- Generator tagihan dan sesi bersifat idempoten. Menjalankan ulang tidak boleh membuat baris kedua.
- Bentrok guru, ruangan, dan siswa diperiksa di server Apps Script, bukan hanya di tampilan.
- Data lama menjadi Batal, Cuti, atau Berhenti, bukan dihapus permanen. ID tidak pernah dipakai ulang.
- Perubahan data tidak pernah dilakukan langsung di Sheets. Satu-satunya pintu masuk adalah sistem web.
- Kebijakan kelas pengganti, jatuh tempo, denda, dan minggu kelima adalah pengaturan pemilik, bukan aturan keras di kode.

## Larangan

- Jangan mengarang nama tempat les, tarif, nomor WhatsApp, nama siswa, atau angka keuangan.
- Jangan memakai data siswa asli di prototipe Gemini Canvas atau dashboard publik. Data dummy saja.
- Jangan menyimpan PIN, token, atau kunci API di git, kode, log, atau dokumen.
- Jangan mengubah nama tab atau urutan kolom Sheets sesudah sistem berjalan tanpa rencana migrasi.
- Jangan membangun fitur Tahap 2 sebelum pemilik menyuruh.

## Copy dan Bahasa

- Semua teks antarmuka Bahasa Indonesia dengan Title Case yang benar.
- Tanpa em-dash di copy yang terlihat pengguna.
- Penjelasan teknis memakai bahasa sederhana dan pelan.

## Dokumen Terkait

- `RESEARCH.md`: temuan research dan sumbernya.
- `PRD.md`: apa yang dibangun dan kenapa.
- `ARCHITECTURE.md`: cara kerja teknis dan struktur data.
- `DESIGN.md`: aturan tampilan.
- `SECURITY.md`: batasan keamanan dan data anak.
- `TESTING.md`: cara menguji.
- `DEPLOYMENT.md`: urutan deploy.
- `TASK_INSTRUCTIONS.md`: status tugas dan pertanyaan terbuka.
- `PROMPT-GEMINI-CANVAS.md`: tiga prompt prototipe dashboard.
