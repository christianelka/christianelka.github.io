# TASK_INSTRUCTIONS - Sistem Les Musik

## Selesai

- Research kebutuhan sistem les musik, 13 Desember 2026. Ringkasan di `RESEARCH.md`.
- Blueprint file .md mengikuti pola dokumentasi JPT Garage: README, RESEARCH, PRD, ARCHITECTURE, DESIGN, SECURITY, DEPLOYMENT, TESTING, TASK_INSTRUCTIONS, AGENTS, dan PROMPT-GEMINI-CANVAS.
- Pemetaan modul JPT Garage ke modul les musik ada di `../README.md`.

## Keputusan Pemilik (13 Desember 2026)

Pemilik memilih rekomendasi nomor 1 semua: model bayar SPP bulanan plus paket pertemuan, kelas pengganti dengan syarat kabar minimal 24 jam, honor guru per sesi, pemakai pemilik dan admin saja dengan PIN bersama, lalu lanjut prototipe dashboard data dummy.

## Sedang Berjalan

- Prototipe dashboard data dummy selesai 13 Desember 2026. Pemilik belum sempat mengeceknya dan menyuruh lanjut build MVP operasional, lalu push ke GitHub folder `kursus/`.
- MVP operasional selesai dibangun dan lulus uji logika 26 kasus, di-push ke `kursus/index.html` di repo GitHub Pages pemilik. Google Sheets "Sistem Les Musik - Database" sudah dibuat dengan 20 tab dan header.
- Apps Script sudah di-deploy pemilik dan sync terhubung 13 Desember 2026. Celah cekSync tanpa token sudah ditutup dan terverifikasi ditolak dari luar.
- Prototipe dikunci dua tingkat PIN (nilai PIN tidak dicatat di dokumen): PIN pemilik akses penuh, PIN prototipe Mode Baca Saja dengan bagian Sync Google Sheets disembunyikan.
- Manual book ada di `MANUAL-BOOK.md`, dokumen penawaran dua opsi ada di `PENAWARAN.md`.
- Menunggu pemilik: uji pemakaian di HP, melengkapi data usaha asli, dan mengganti Token Sync yang pernah terkirim lewat chat.

## Pertanyaan Terbuka untuk Pemilik

Data usaha yang perlu dilengkapi sebelum build operasional: nama tempat les, instrumen yang dibuka, jumlah dan nama ruangan, durasi les, tarif SPP dan paket, biaya pendaftaran, jatuh tempo SPP, dan ada denda keterlambatan atau tidak.

## Pending Sesudah Prototipe

1. Build MVP satu file web mengikuti `PRD.md` dan `ARCHITECTURE.md`.
3. Buat Google Sheets dan Apps Script, lalu sambungkan sync.
4. Isi data dummy, uji live di HP dan desktop memakai `TESTING.md`.
5. Push ke GitHub Pages sesudah pemilik menyetujui push itu.
6. QA jilid 1, perbaiki temuan, lalu QA jilid 2.

## Aturan Mengubah Dokumen Ini

- Keputusan pemilik yang sudah diambil dipindah ke bagian keputusan terkunci di `PRD.md` dengan tanggalnya.
- Jangan mengarang nama tempat les, tarif, nomor WhatsApp, atau kebijakan usaha. Tulis menunggu keputusan pemilik.
- Satu perubahan berarti periksa dokumen terkait yang ikut terdampak.
