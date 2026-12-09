# AGENTS.md - JPT Garage

Panduan kerja agen di repo ini. Repo: `christianelka/christianelka.github.io`, folder `jopat/`, file utama `jopat/index.html`. Live di https://christianelka.github.io/jopat/

## Gambaran Proyek

JPT Garage adalah sistem inventaris dan keuangan bengkel motor. Satu file HTML statis di GitHub Pages, Google Sheets sebagai database, Google Apps Script sebagai perantara. Pemakai: pemilik dan istri pemilik, satu PIN bersama. Detail produk ada di `PRD.md`, arsitektur di `ARCHITECTURE.md`.

Status 9 Desember 2026: QA jilid 1 selesai (237 kasus: Lulus 184, Gagal 12, Tidak Dapat Diuji 41) dan SEMUA temuannya sudah diperbaiki dalam 19 commit (F3–F21, lihat `TASK_INSTRUCTIONS.md` dan `~/workspace/your_files/qa-jpt-garage/FIX-LOG.md`). Yang masih menunggu verifikasi live oleh pemilik: alur Buat PIN perangkat baru, Modal Sync Wajib, pratinjau beda dua sisi, dan nomor jurnal beku di Sheets. QA jilid 2 direncanakan sesudah verifikasi live itu.

## Lokasi File

| Path | Isi |
| --- | --- |
| `jopat/index.html` | Satu-satunya file aplikasi. HTML, CSS, dan JavaScript dalam satu file. Jangan pecah jadi banyak file tanpa persetujuan pemilik. |
| `jopat/docs/` | Dokumentasi proyek ini: AGENTS, PRD, ARCHITECTURE, DESIGN, SECURITY, TESTING, DEPLOYMENT, TASK_INSTRUCTIONS. |
| `jopat/.gitkeep` | Penanda folder. Jangan hapus. |
| Google Sheets "JPT Garage - Sistem Inventaris" | Database. ID ada di `ARCHITECTURE.md`. Bukan file repo. |

## Cara Kerja

1. Baca `TASK_INSTRUCTIONS.md` dulu sebelum mulai. Kerjakan tugas sesuai statusnya, jangan kerjakan tugas pending tanpa persetujuan pemilik.
2. Baca `PRD.md` dan `ARCHITECTURE.md` sebelum mengubah fitur. Keputusan terkunci 8 Desember 2026 tidak boleh diubah diam-diam.
3. Jelaskan rencana dengan bahasa sederhana sebelum membangun. Pemilik memutuskan dengan satu kata.
4. Satu perubahan, satu commit. Jangan kirim dua rilis sekaligus dan jangan push sebelum pemilik menguji hasil sebelumnya bila ia sedang menguji.
5. Setelah selesai, laporkan apa yang berubah, file yang disentuh, dan apa yang belum terverifikasi.

## Aturan dari Perbaikan QA (9 Desember 2026, Jangan Dilanggar)

Aturan ini lahir dari QA jilid 1 dan perbaikannya (F3–F21). Detail tiap perbaikan ada di `~/workspace/your_files/qa-jpt-garage/FIX-LOG.md`.

- Hapus baris dicatat tombstone (`DB.terhapus`): saat Sync, baris yang dihapus dikirim ke Sheets sebagai Batal (transaksi) atau aktif:false (master). ID yang sudah dipakai TIDAK BOLEH dipakai ulang: counter per jenis tersimpan persisten di perangkat, dan ID baru memakai max(counter lokal, nomor tertinggi di Sheets dari cekSync terakhir) + 1.
- Nomor jurnal (`JU-YYMM-NNN`) ditetapkan sekali saat jurnal dibuat dan SIMPAN persisten (peta `DB.nomorJurnal` dan `m.noJurnal` untuk jurnal manual). Render tidak pernah menghitung ulang nomor. Storno mendapat nomornya sendiri.
- Hapus baris manual Pemasukan/Pengeluaran TIDAK menghapus keras: baris ditandai Batal dan jurnalnya dibalik dengan storno (seperti Batalkan). Baris Batal tidak dihitung di total mana pun.
- Stok Keluar manual punya jurnal otomatis: Terjual 5101/1104, alasan lain 5106/1104, sebesar jumlah × harga beli master. Baris Stok Keluar yang terhubung ke servis JANGAN dijurnal sendiri (HPP-nya sudah ada di jurnal servis).
- Modal Sync Wajib muncul sekali tiap aplikasi dibuka sesudah login (kecuali perangkat kosong, yang diserahkan ke tarik otomatis). Modal terkunci sampai data sama atau tombol Sync ke Sheets berhasil; diagnosis bila Sheets tidak terjangkau. Modal hanya punya satu tombol merah Sync ke Sheets yang tugasnya mengambil data terbaru dari Sheets lewat pratinjau per baris (commit `7dfaddb`, 9 Desember 2026). Satu-satunya pengecualian penutup adalah mode lokal tanpa URL. Keputusan ini masih menunggu konfirmasi pemilik untuk pengecualian tersebut.
- Pratinjau Tarik Ulang: perbandingan isi (`diffSyncIsi`) mengabaikan tab jurnal dan baris tombstone; Sync otomatis dijeda selama pratinjau terbuka; servis dan rinciannya satu kesatuan pilihan; baris jurnal TIDAK PERNAH diimpor lewat pratinjau.
- URL Apps Script bawaan di kode DIKEMBALIKAN atas keputusan pemilik (2026-12-09, commit pengembalian menyusul `786b1a1`): perangkat baru langsung bisa Sync tanpa menempel URL manual. URL sempat dikosongkan pada commit `8f75cd9` atas audit keamanan builder. PERINGATAN PEMELIHARAAN: pengembalian ini dilakukan lewat edit langsung di repo karena audit pipeline artifact menolak menerbitkan URL di kode — setiap export artifact berikutnya akan menghapus URL ini lagi, jadi terapkan ulang satu baris `DEFAULT_APPS_URL` sesudah edit artifact apa pun, sebelum commit. Perangkat yang sudah menyimpan URL tidak terpengaruh.

## Konvensi Git

- Push memakai git langsung, bukan connector. Clone kerja ada di `~/workspace/gitwork/christianelka.github.io`.
- Satu commit per perubahan. Pesan commit diawali emoji, contoh: `✨ JPT Garage v2: hapus mode demo, bottom nav mobile, nama JPT Garage`.
- Jangan pecah satu perubahan jadi beberapa commit bernomor seperti "(1/4)".
- Cabang utama: `main`. Deploy GitHub Pages mengikuti `main`.
- Sebelum commit, tarik dulu perubahan terbaru (`git fetch origin` lalu `git pull --rebase`) supaya tidak tertinggal.

## Konvensi Kredensial Git (Penting)

- `git` di VM ini adalah wrapper `hatch-git`. Config global yang efektif ada di `/var/lib/hatch/git/config`, BUKAN `~/.gitconfig`.
- `credential.helper=store` harus disetel lewat `git config --global credential.helper store`. Menulisnya di `~/.gitconfig` tidak terbaca dan push gagal dengan `could not read Username`.
- Jangan set credential helper di config repo lokal. Wrapper memindahkan `.git/config` ke `.git/config.untrusted.*` dan membuang key yang bukan ditulis git sendiri.
- Token GitHub (PAT) tersimpan di `~/.git-credentials` (mode 600). Jangan tampilkan isinya, jangan commit file itu, jangan tempel token di chat, file, atau kode.

## Larangan

- Jangan mengubah nama tab atau urutan kolom Google Sheets setelah sistem berjalan.
- Jangan menghapus baris lama di Sheets. Ubah statusnya menjadi Batal.
- Jangan mengubah data langsung di Sheets. Satu-satunya pintu masuk data adalah sistem web. Sheets hanya gudang dan laporan. Lihat `ARCHITECTURE.md` bagian Sync.
- Jangan mengarang data pemilik: jangan karang nomor WhatsApp, alamat, nama pelanggan sungguhan, testimoni, atau angka keuangan.
- Jangan mengarang nama, tanggal, atau angka di dokumentasi. Tulis hanya yang ada di sumber: brief final, `index.html`, atau Sheets yang sudah dibuat.
- Jangan menyimpan token, kunci API, PIN, atau kredensial apa pun di git, di `index.html`, atau di file docs.
- Jangan menulis nilai PIN apa pun ke dalam kode, log, toast, atau dokumentasi. Sejak perbaikan 9 Desember 2026 (commit `b24b7ab`) tidak ada lagi PIN bawaan di kode: perangkat baru membuat PIN sendiri (minimal 4 digit) sebelum bisa masuk, dan perangkat yang sudah punya PIN tetap memakai PIN-nya. Peringatan "PIN masih bawaan" di Pengaturan memakai penanda `pinChanged`, bukan perbandingan terhadap nilai lama. Jangan mengubah nama bengkel JPT Garage tanpa persetujuan pemilik.
- Jangan mengubah cara login (PIN diminta lagi tiap refresh) tanpa persetujuan pemilik. Itu keputusan pemilik 8 Desember 2026.
- Jangan membangunkan fitur Tahap 2 yang masih pending (Pelanggan dan Kendaraan, Laporan) sebelum pemilik menyuruh. Tombol Kirim Nota via WhatsApp sudah dibangun dan bukan lagi pending, lihat `TASK_INSTRUCTIONS.md`.

## Copy dan Bahasa

- Semua teks antarmuka memakai Bahasa Indonesia dengan Title Case yang benar. Satu label yang salah berarti periksa semua label sejenisnya.
- Jangan memakai em-dash di copy yang terlihat pengguna.
- Penjelasan teknis memakai bahasa sederhana dan pelan.

## Dokumen Terkait

- `PRD.md`: apa yang dibangun dan kenapa.
- `ARCHITECTURE.md`: cara kerja teknis dan struktur data.
- `DESIGN.md`: aturan tampilan.
- `SECURITY.md`: batasan keamanan.
- `TESTING.md`: cara menguji.
- `DEPLOYMENT.md`: cara deploy dan sambung ke Sheets.
- `TASK_INSTRUCTIONS.md`: status tugas.
