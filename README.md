# FAFE Laundry Tracker: ruang kerja tim

Repo ini menyatukan dokumen proyek dan kedua repo kode dalam satu folder kerja.

| Folder | Isi |
|---|---|
| `docs/` | Dokumen Phase 1 sampai 5: analisis, PRD, alur bisnis, desain sistem, rencana kerja |
| `backend/` | Submodule [laundry-tracker-backend](https://github.com/Afahmisan/laundry-tracker-backend) |
| `frontend/` | Submodule [laundry-tracker-frontend](https://github.com/Afahmisan/laundry-tracker-frontend) |

## Mulai kerja
```
git clone --recurse-submodules https://github.com/Afahmisan/laundry-tracker.git
cd laundry-tracker
```
Buka folder `laundry-tracker` ini di editor, supaya `docs/`, `backend/`, dan `frontend/` terlihat sekaligus.

Cara menjalankan backend dan frontend ada di README masing-masing.

## Commit di dalam submodule
`backend/` dan `frontend/` adalah repo sendiri. Kerjakan issue di dalamnya seperti biasa:
```
cd backend
git switch -c feat/4-api-pelanggan
# ... kerja, commit, push, lalu buat PR di repo backend
```
Ambil perubahan terbaru dari kedua repo:
```
git pull
git submodule update --remote --merge
```
