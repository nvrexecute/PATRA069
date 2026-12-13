# Pusat Pembelajaran Terpadu (Learning Hub)

Website statis terpusat untuk menyimpan catatan kuliah, pembahasan soal UTS/UAS, dan *cheat sheet* dalam format HTML yang rapi dan interaktif. Kompatibel penuh dengan **GitHub** dan **Vercel** (zero-build static deployment).

## Struktur Folder
```text
├── index.html                          # Landing page utama (beranda, katalog matkul, tracker)
├── vercel.json                         # Konfigurasi Vercel (cleanUrls & security headers)
├── .gitignore
├── README.md
└── materi/
    └── termodinamika-dasar-a/
        └── uas.html                    # Pembahasan Lengkap UAS TK3081 (2020–2026)
```

## Cara Deploy ke GitHub + Vercel (2 Menit)
1. Buat repository baru di **GitHub**, lalu upload/push seluruh isi folder ini:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Learning Hub & UAS Termodinamika"
   git branch -M main
   git remote add origin https://github.com/<username>/<nama-repo>.git
   git push -u origin main
   ```
2. Buka **vercel.com** → **Add New Project** → pilih repository GitHub kamu.
3. Framework Preset biarkan **Other** (Static), Build Command kosong, Output Directory `.` → klik **Deploy**.

## Cara Menambah Halaman Materi Baru ke Depannya
1. Simpan file HTML barumu di dalam folder `materi/<nama-matkul>/<nama-halaman>.html`.
2. Buka `index.html`, cari array `MODULES` di bagian `<script>`, lalu tambahkan 1 objek baru dengan `url: "materi/<nama-matkul>/<nama-halaman>.html"` dan `status: "ready"`.
3. `git add . && git commit -m "Tambah materi baru" && git push` — Vercel otomatis memperbarui websitemu dalam hitungan detik!
