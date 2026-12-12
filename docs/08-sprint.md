# Sprint Plan: Scrum-lite untuk 3,5 hari

**Status:** v0.2 · 12 Des 2026 (tambah #26 packing, catatan Sprint 2) · v0.1 disepakati di Sprint Planning Jumat 08.00
**Rujukan:** issue dan pemilik di [05-development-plan.md](05-development-plan.md), keputusan di [06-decision-log.md](06-decision-log.md).

## Kenapa dua sprint, bukan satu sprint seminggu

Demo Senin 14 Des 13.00, kode mulai Jumat pagi. Sprint seminggu berarti review pertama terjadi setelah demo, jadi tidak ada kesempatan memotong scope tepat waktu. Dua sprint pendek memberi satu titik cek di Sabtu siang: kalau Sprint 1 meleset, scope Sprint 2 dipotong saat itu juga, bukan Minggu malam.

| | Sprint 1 | Sprint 2 | Stabilisasi |
|---|---|---|---|
| Waktu | Jumat 11 Des 08.00 sampai Sabtu 12 Des 13.00 | Sabtu 12 Des 13.00 sampai Minggu 13 Des 20.00 | Minggu 20.00 sampai Senin 11.00 |
| Isi | Fondasi data: pelanggan, layanan, nota tersimpan | Alur penuh, tagihan, tracking, dashboard | Uji, bukti, README, latihan demo. **Tanpa fitur baru.** |

## Sprint 1

**Sprint goal:** *Staf bisa mendaftarkan pelanggan dan mencatat nota baru dari HP, dan nota tersimpan di database dengan total yang dihitung server.*

Tes goal: bisa dicek (buat nota di HP lalu lihat di Prisma Studio), bernilai (inilah pencatatan yang sekarang masih manual), fleksibel (daftar nota boleh sederhana dulu, asal nota tersimpan benar).

| Prioritas | ID | Pekerjaan | PIC | Keterangan |
|---|---|---|---|---|
| 1 | S2 | db:deploy + db:seed ke Neon, login berhasil | PM | Harus selesai Jumat 09.00, semua menunggu ini |
| 2 | 05-#4 | API pelanggan | Anggota 3 | |
| 3 | 05-#5 | API layanan | Anggota 3 | |
| 4 | 05-#3 | Login dan layout dengan database asli | Anggota 2 | |
| 5 | 05-#6 | API buat nota | PM | **Jalur kritis** |
| 6 | 05-#11 | Halaman pelanggan | Anggota 2 | |
| 7 | 05-#20 | Halaman layanan | Anggota 2 | |
| 8 | 05-#12 | Formulir nota + tombol WA | Anggota 2 | Butuh #6 |
| 9 | 05-#7 | API daftar nota (cari, filter, urut, pagination) | Anggota 3 | Butuh #6 |
| 10 | 05-#8 | API detail, ubah, hapus nota | PM | Butuh #6 |
| stretch | 05-#21a | API pengguna dan ganti password | Anggota 3 | Dikerjakan kalau #4, #5, #7 sudah selesai |

**Sprint 1 berhasil** jika prioritas 1 sampai 8 selesai. #7 dan #8 boleh pindah ke awal Sprint 2 tanpa menggagalkan goal.

## Sprint 2

**Sprint goal:** *Satu nota bisa diikuti dari diterima sampai diserahkan dan lunas, pelanggan bisa melacaknya lewat tautan, dan pemilik bisa melunasi tagihan bulanan serta melihat dashboard yang cocok dengan data.*

| Prioritas | ID | Pekerjaan | PIC |
|---|---|---|---|
| 1 | 05-#9 | API lanjut tahap (compare-and-set) | PM |
| 2 | 05-#10 | API serah terima + lunasi (transaksi utama) | PM |
| 3 | 05-#14 | Halaman detail nota | Anggota 2 |
| 4 | 05-#13 | Halaman daftar nota | Anggota 2 |
| 5 | 05-#19a | API dashboard | Anggota 3 |
| 6 | 05-#19b | Halaman dashboard (polling 30 detik) | Anggota 2 |
| 7 | 05-#16a | API daftar tagihan | Anggota 3 |
| 8 | 05-#16b | API pelunasan bulanan (transaksi) | PM |
| 9 | 05-#17 | Halaman tagihan | Anggota 2 |
| 10 | 05-#18a | API tracking publik | Anggota 3 |
| 11 | 05-#18b | Halaman tracking `/t/:token` | Anggota 2 |
| 12 | 05-#15 | Halaman Kerja Hari Ini | Anggota 2 |
| 13 | 05-#21b | Halaman pengguna dan ganti password | Anggota 2 |
| 14 | 05-#22 | Naskah uji + unit test | PM |
| stretch | 05-#25 | Grafik pendapatan | Anggota 2 |
| tambahan | 05-#26 | Tahap packing + status per bagian nota (D-16, D-17) | PM |

Prioritas 1 sampai 11 adalah ketentuan wajib brief (alur status, transaksi, dashboard). Jika waktu habis, potong dari bawah: #25, simpan PDF di #18b, tombol ingatkan WA di #17, lalu #15 (tab antrean bisa diganti filter di daftar nota).

**Perubahan scope Sabtu 12 Des (keputusan PM):** #26 masuk Sprint 2 setelah ditemukan kebutuhan bisnis tahap packing (D-16) dan nota campur (D-17). KPI staf dan branding per laundry ditolak dari scope (D-18, D-19).

**Progres per Sabtu 12 Des malam:** #6, #8, #9, #10, #16b, dan #26 selesai di branch PM dan menunggu review PR. Migrasi packing sudah dijalankan di Neon, jadi setiap anggota perlu `git pull` lalu `npm install` / `npx prisma generate` setelah PR digabung.

## Kapasitas

Kapasitas ditetapkan tim di Sprint Planning, bukan oleh PM. Isi jam fokus nyata setelah dikurangi kuliah, tidur, dan urusan lain.

| Anggota | Jam fokus Sprint 1 | Jam fokus Sprint 2 |
|---|---|---|
| PM | [isi saat planning] | [isi saat planning] |
| Anggota 2 | [isi saat planning] | [isi saat planning] |
| Anggota 3 | [isi saat planning] | [isi saat planning] |

**Slack 20%:** jangan rencanakan penuh. Slack menyerap bug integrasi, kendala Neon atau deploy, dan review PR.

**Cek beban:** Anggota 2 memegang 12 halaman frontend, dan itu beban terbesar tim. Jika di Sprint 2 total perkiraan Anggota 2 melebihi jam fokusnya, pindahkan #19b atau #21b ke Anggota 3 (setelah API-nya selesai) atau ke PM.

## Risiko dan dependensi

| Risiko | Pemilik | Dibutuhkan sebelum | Rencana cadangan |
|---|---|---|---|
| #6 buat nota terlambat, menahan #7, #8, #12, #18a | PM | Jumat 15.00 | Anggota 2 membuat formulir dengan data dummy berbentuk persis respons API (docs/04 §6), lalu ganti ke `fetch` |
| Migrasi atau seed gagal di Neon (belum pernah diuji) | PM | Jumat 09.00 | PostgreSQL lokal sementara, Neon diperbaiki paralel |
| Anggota 2 kelebihan beban halaman | PM | Review Sprint 1 | Pindahkan #19b atau #21b, lihat cek beban |
| Kontrak API berubah di tengah jalan | Semua | Jumat 08.30 | Kontrak dibekukan di planning; perubahan wajib update docs/04 dan diumumkan di grup |
| Anggota tidak bisa dihubungi | PM | Daily Scrum | Issue dipindah ke anggota lain di Daily Scrum berikutnya |

**Yang paling mungkin menggagalkan:** #10 (serah terima + lunasi) belum selesai Sabtu malam, karena dashboard, tagihan, dan naskah uji bergantung padanya.

## Ritme

| Acara | Waktu | Durasi | Isi |
|---|---|---|---|
| Sprint Planning 1 | Jumat 08.00 | 30 menit | Kontrak API dibekukan, kapasitas diisi, goal disepakati |
| Daily Scrum | Setiap hari 08.00 (call) | maks 15 menit | Tiga pertanyaan di bawah |
| Cek malam | Setiap hari 20.00 (tulis di grup WA) | 5 menit | Tiga pertanyaan yang sama, tertulis |
| Review Sprint 1 + Planning 2 | Sabtu 13.00 | 45 menit | Demo yang sudah jalan di localhost, putuskan potongan scope Sprint 2 |
| Retro Sprint 1 | Setelah review | 10 menit | Satu hal dipertahankan, satu hal diubah |
| Review Sprint 2 | Minggu 20.00 | 45 menit | Demo internal seluruh alur = **feature freeze** |
| Retro Sprint 2 | Setelah review | 10 menit | Bahan bagian refleksi README |

**Tiga pertanyaan Daily Scrum** (untuk koordinasi, bukan laporan ke PM):
1. Apa yang selesai sejak Daily terakhir?
2. Apa yang dikerjakan sampai Daily berikutnya?
3. Ada yang menghalangi? (Terhalang lebih dari 30 menit: langsung tulis di grup, jangan tunggu Daily.)

## Di mana status dicatat

Satu tempat untuk status sprint: **Google Sheets FAFE Laundry FP Scrum**, sheet *Product Backlog* (status `To Do`, `In Progress`, `Blocked`, `In Review`, `Done`). PIC mengubah status itemnya sendiri dan mengisi *Waktu Done* saat selesai; sheet *Sprint 1*/*Sprint 2* (kapasitas, burndown) dan *Dashboard* menghitung sendiri. Catatan Daily Scrum masuk sheet *Daily Scrum*, hasil review dan retro masuk sheet *Review & Retro*.
GitHub Issues tetap dipakai untuk detail teknis dan menautkan PR (`Closes #N`), tanpa board status kedua.

## Catatan review dan retro

| Sprint | Goal tercapai? | Selesai | Pindah ke sprint berikutnya | Dipertahankan | Diubah |
|---|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
