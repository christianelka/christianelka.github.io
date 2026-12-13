# Sistem Les Musik

Blueprint sistem operasional tempat les atau kursus musik kecil, disusun 13 Desember 2026 dari tiga bahan:

1. Tutorial dashboard Google Sheets memakai Gemini Canvas dari postingan @swect di X, 6 Desember 2026.
2. Research kebutuhan sistem les musik, ringkasannya ada di `docs/RESEARCH.md`.
3. Pola Sistem JPT Garage yang sudah terbukti dipakai: satu file web di GitHub Pages, Google Sheets sebagai gudang data, Google Apps Script sebagai perantara, PIN bersama, sync otomatis, piutang tampil di Dashboard, dan tombol WhatsApp.

Nama tempat les, daftar instrumen, tarif, dan kebijakan izin belum ditentukan pemilik. Dokumen ini memakai nama generik Sistem Les Musik dan tidak mengarang nama brand, tarif, atau nomor WhatsApp.

## Kesimpulan Satu Kalimat

Gemini Canvas dipakai untuk prototipe tampilan dashboard saja, sedangkan sistem operasionalnya dibangun mengikuti pola JPT Garage, karena data siswa, tagihan SPP, kredit kelas pengganti, dan honor guru butuh aturan yang ditegakkan sistem, bukan snapshot dashboard.

## Urutan Baca

| File | Isi |
| --- | --- |
| `docs/RESEARCH.md` | Temuan research: modul software les musik, praktik Indonesia, KPI, dan batas Gemini Canvas |
| `docs/PRD.md` | Apa yang dibangun, MVP, Tahap 2, alur utama, dan keputusan yang menunggu pemilik |
| `docs/ARCHITECTURE.md` | Arsitektur, tabel Google Sheets, ID, sync, dan aturan data |
| `docs/DESIGN.md` | Aturan tampilan dan copy |
| `docs/SECURITY.md` | Batasan keamanan PIN, Apps Script, dan data anak |
| `docs/DEPLOYMENT.md` | Urutan deploy GitHub Pages, Sheets, dan Apps Script |
| `docs/TESTING.md` | Checklist uji per halaman dan kasus tepi |
| `docs/TASK_INSTRUCTIONS.md` | Status tugas dan pertanyaan terbuka untuk pemilik |
| `docs/AGENTS.md` | Panduan kerja agen di proyek ini |
| `docs/PROMPT-GEMINI-CANVAS.md` | Tiga prompt siap salin untuk mengikuti tutorial dashboard, dengan data dummy |

## Pemetaan dari JPT Garage

| JPT Garage | Sistem Les Musik |
| --- | --- |
| Servis / Order Kerja | Sesi Les terjadwal per tanggal |
| Pelanggan dan kendaraan | Keluarga, siswa, dan orang tua pembayar |
| Mekanik | Guru, termasuk guru pengganti |
| Jasa Baku | Program dan Tarif Baku: instrumen, privat atau grup, durasi, level |
| Stok Masuk dan Stok Keluar | Kredit Paket masuk dan keluar, dicatat sebagai ledger |
| Stok kritis di Dashboard | Paket hampir habis dan kredit kelas pengganti yang mau kedaluwarsa |
| Servis Belum Lunas atau piutang | Tagihan SPP atau paket Belum Lunas, lengkap dengan umur piutang |
| Nota keluar dulu, bayar belakangan | Tagihan terbit dulu, pemasukan tercatat saat uang diterima |
| Kirim Nota via WhatsApp | Kirim Tagihan, Pengingat Jadwal, dan Kwitansi via WhatsApp |
| Pemasukan dan Pengeluaran | Tetap, ditambah Honor Guru sebagai pengeluaran terhitung |
| Pembukuan jurnal lengkap | Ditunda ke Tahap 2, MVP cukup kas, piutang, dan rekap honor |
| PIN bersama, sync otomatis, Modal Sync Wajib | Dipakai lagi, disesuaikan dengan peran pemakai les musik |

## Keputusan Pemilik (13 Desember 2026)

1. Model bayar keduanya: SPP bulanan dan paket pertemuan.
2. Izin dan sakit mendapat kelas pengganti, syarat kabar minimal 24 jam, ada batas kredit dan kedaluwarsa.
3. Honor guru per sesi yang benar-benar terjadi.
4. Pemakai MVP pemilik dan admin saja, PIN bersama.
5. Lanjut prototipe dashboard data dummy lebih dulu.

Yang belum ditentukan: nama tempat les, instrumen yang dibuka, jumlah ruangan, durasi, dan tarif tiap program.
