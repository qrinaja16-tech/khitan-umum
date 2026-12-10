# Halaman Pendaftaran Umum — Khitan Massal Gratis Al Fatih

Folder ini adalah situs statis mandiri yang siap di-push ke repository GitHub terpisah dan di-deploy langsung ke Vercel.

## Cara Push ke GitHub Terpisah
Jalankan di dalam folder `umum/`:
```bash
git init
git add .
git commit -m "Halaman pendaftaran umum Khitan Massal Al Fatih"
git branch -M main
git remote add origin https://github.com/USERNAME/REPO-BARU.git
git push -u origin main
```

Lalu import repository tersebut di Vercel (Framework Preset: **Other** / Static, Root Directory: `.`) — langsung online!
Status buka/tutup pendaftaran, jumlah terdaftar (82/150), kontak WhatsApp Admin 1 & 2, serta statistik kunjungan otomatis tersinkron ke dashboard Admin utama (`https://adverta-khitan.vercel.app/admin`).
