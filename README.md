# Iyan Portfolio — edisi lokal
Node.js 24, SQLite bawaan. Tidak memerlukan npm install. Di VS Code buka folder ini, lalu jalankan melalui terminal:

```powershell
Copy-Item .env.example .env
code .env
node --env-file=.env server.mjs
```
Isi ADMIN_PASSWORD dengan kata sandi unik minimal 16 karakter sebelum menjalankan server. Gunakan http://127.0.0.1:3000 dan /admin. Di dashboard, buka New entry atau entri yang tersedia, isi koleksi, judul, isi, status; klik Save. Published tampil untuk pengunjung, draft dan archived privat. Delete permanen. Inbox menyimpan pesan kontak; tidak mengirim email. Stop server sebelum menyalin portfolio.sqlite sebagai backup. Jangan publikasikan file DB atau .env.

Verifikasi: `node check.mjs`. Tes memakai database dalam memori, bukan data pribadi. Pengujian HTTP mencakup rute, status privat, sesi, publikasi, penghapusan, validasi kontak dan inbox. Browser dan Lighthouse belum diuji. Runtime khusus loopback, bukan untuk Vercel atau akses jaringan publik. Next.js, PostgreSQL/Supabase, upload media, analytics dan i18n belum terintegrasi.
