# Decision Log

Keputusan yang mengubah bisnis, skema, alur, atau arsitektur. Tambahkan baris baru di bawah; jangan ubah baris lama, tulis keputusan pengganti dan rujuk nomornya.

| # | Tanggal | Keputusan | Alasan | Alternatif yang ditolak | Diputuskan oleh |
|---|---|---|---|---|---|
| D-01 | 10 Des 2026 | Masalah inti: pelanggan tidak tahu status cucian dan sungkan bertanya | Hasil wawancara PM (anak pemilik laundry) | Fokus ke pembukuan keuangan | PM |
| D-02 | 10 Des 2026 | Status disimpan per nota, rute dihitung dari layanan (`needsWash`, `needsIron`) | Memberi percabangan nyata: setrika saja, cuci saja, ambil atau antar | Status per item | PM + arsitektur |
| D-03 | 10 Des 2026 | Pelanggan LANGSUNG bayar saat serah terima; serah terima + lunas dalam satu transaksi | Cucian tidak pernah keluar sebelum lunas; aksi multi-record dengan log | Bayar di depan | PM |
| D-04 | 10 Des 2026 | Pelanggan BULANAN selalu masuk tagihan; lewat tempo tetap dilayani dan diingatkan WA | Kebiasaan nyata laundry | Tahan cucian saat menunggak | PM |
| D-05 | 10 Des 2026 | Pelunasan bulanan: semua nota tercentang, boleh dikurangi; tanpa cicilan nominal | Menangani bayar sebagian dengan aman sebelum demo | Cicilan per nominal | PM |
| D-06 | 10 Des 2026 | WhatsApp lewat tautan `wa.me`, tautan tracking menjadi nota digital | Gratis, tidak bisa gagal saat demo, tanpa melanggar aturan WhatsApp | WhatsApp API resmi, whatsapp-web.js | PM |
| D-07 | 10 Des 2026 | Karpet: 9 baris layanan (ukuran x tingkat kotor) | Skema tetap sederhana, harga bisa diubah pemilik | Tabel varian / biaya tambahan | PM + arsitektur |
| D-08 | 10 Des 2026 | Seed production: layanan asli, tanpa nota contoh | Aplikasi langsung dipakai ibu pemilik | Seed kosong, seed demo | PM |
| D-09 | 10 Des 2026 | Ketuk ganda dicegah dengan compare-and-set (`updateMany` + cek `count`) | Atomik di PostgreSQL tanpa lock manual | Tabel idempotency key | Arsitektur |
| D-10 | 10 Des 2026 | Uang disimpan integer rupiah; berat `Decimal(6,2)` tanpa pembulatan | Tidak ada selisih pembulatan; berat tidak dibulatkan (fakta bisnis) | Float | PM + arsitektur |
| D-11 | 10 Des 2026 | Login wajib, cookie httpOnly 30 hari; ganti password hanya oleh pemilik | Aplikasi di-deploy dengan data pelanggan asli | Tanpa login | PM |
| D-12 | 10 Des 2026 | JavaScript ESM, dua repo kode + repo `laundry-tracker` untuk docs | Cepat untuk 3,5 hari; tautan repo frontend dan backend terpisah sesuai brief | TypeScript, monorepo | PM |
| D-13 | 10 Des 2026 | Deploy: VPS + domain `.my.id` + Neon, satu origin lewat Nginx | Selalu menyala, cookie tanpa CORS, backup bawaan Neon | Layanan gratis yang tidur | PM |
| D-14 | 10 Des 2026 | Tampilan utilitarian dengan navy logo FAFE Laundry | Pengguna lulusan SD dan boomer: teks besar, kontras tinggi | Gaya dekoratif | PM |
| D-15 | 10 Des 2026 | Tanpa branch `develop`; feature branch langsung ke `main` lewat PR | 3 orang, 3 hari: satu tahap merge cukup | Git flow `main` + `develop` | PM |
| D-16 | 12 Des 2026 | Tahap baru `DIKEMAS` (packing). Layanan punya penanda `needsPacking` yang diatur pemilik, tidak bergantung pada setrika: rute cuci → setrika → kemas → selesai | Karpet, sepatu, dan boneka perlu dikemas tersendiri; kelak packing bisa dikerjakan divisi sendiri saat usaha membesar | Packing otomatis hanya untuk layanan tanpa setrika; packing digabung ke tahap setrika | PM |
| D-17 | 12 Des 2026 | Menggantikan D-02: status disimpan **per bagian nota** (`OrderItem.status`). Item dengan rute sama = satu bagian, dilanjutkan bersama. Status nota = bagian paling lambat; serah terima dan pembayaran tetap per nota | Nota campur (pakaian disetrika + sepatu dikemas) harus bisa dikerjakan paralel tanpa saling menunggu, dan pelanggan cukup menerima satu tautan | Pecah otomatis jadi dua nota; satu status untuk seluruh nota | PM |
| D-18 | 12 Des 2026 | Laporan kinerja/KPI staf **ditunda**. Jika dibuat kelak: kredit untuk staf yang **menyelesaikan** tahap, dihitung dari `OrderLog` | Laundry masih kecil, pemilik melihat langsung siapa mengerjakan apa; fokus ke masalah pelanggan. Data log sudah mencatat pelaku setiap aksi | Bangun KPI sebelum demo; kredit untuk yang memulai tahap | PM |
| D-19 | 12 Des 2026 | Profil usaha dan branding per laundry (logo, tema, tampilan status) dicatat sebagai **update besar**, bukan scope demo | Aplikasi saat ini untuk satu laundry; branding per laundry baru bernilai di mode multi-laundry. Nilai demo ada di aturan bisnis yang bisa diatur, bukan kosmetik | Halaman pengaturan tema sebelum demo | PM |
