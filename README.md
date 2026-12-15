# Bucket Storage (UAS Cloud Computing)

Aplikasi simulasi Bucket Storage berbasis web untuk institusi pendidikan.
Satu file statis (`index.html`): HTML + CSS + JavaScript, tanpa build step dan tanpa backend.

## Fitur
- 5 bucket: bucket-akademik, bucket-dosen, bucket-materi, bucket-administrasi, bucket-arsip
- Struktur folder per bucket, buat folder baru, navigasi breadcrumb
- Unggah file (tombol atau drag and drop), format PDF, DOCX, XLSX, JPG
- Pencarian file berdasarkan nama (seluruh folder dalam bucket aktif)
- Buat dan hapus bucket, hapus file/folder
- Tiap file contoh bisa dilihat isinya dan diunduh sebagai file asli

## Struktur proyek
```
bucket-storage/
  index.html   kode frontend (UI + logika)
  vercel.json  konfigurasi deploy Vercel
  README.md
```
Data bucket disimpan di localStorage browser (simulasi). Pustaka SheetJS dan JSZip dimuat dari cdnjs untuk membuat file XLSX dan DOCX.

## Deploy ke Vercel
### Lewat dashboard
1. Push folder ini ke repository GitHub.
2. Di vercel.com pilih Add New > Project, lalu import repository.
3. Framework Preset: Other. Build Command dan Output Directory dikosongkan.
4. Klik Deploy. URL publik: `https://<nama-proyek>.vercel.app`

### Lewat CLI
```
npm i -g vercel
cd bucket-storage
vercel --prod
```
