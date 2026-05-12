# BAINVES App

Platform edukasi berhadiah dengan sistem affiliate 10 level.

## 🚀 Cara Deploy ke Vercel

### Metode 1: Via GitHub (Recommended)

1. **Buat akun GitHub** di github.com (gratis)
2. **Buat repository baru** → klik tombol "+" → "New repository"
3. **Upload semua file** ini ke repository
4. **Buka vercel.com** → Login dengan GitHub
5. Klik **"Add New Project"**
6. **Import** repository BAINVES
7. Klik **Deploy** → tunggu 1-2 menit
8. ✅ **Dapat URL** seperti `bainves-app.vercel.app`

### Metode 2: Via Vercel CLI

```bash
npm install -g vercel
vercel login
vercel --prod
```

### Metode 3: Drag & Drop (Paling Mudah!)

1. Buka **vercel.com**
2. Login / daftar gratis
3. Klik **"Add New Project"**
4. Pilih **"Upload"** atau drag folder ini
5. Deploy!

## 📁 Struktur File

```
bainves/
├── index.html          ← Entry point
├── package.json        ← Dependencies
├── vite.config.js      ← Build config
├── vercel.json         ← Routing config
└── src/
    ├── main.jsx        ← React entry
    └── App.jsx         ← Aplikasi utama
```

## ⚙️ Setup Database

Setelah deploy, buka app → klik "Setup DB" → copy SQL → paste di Supabase SQL Editor.

## 👤 Login Admin

- Email: `admin@bainves.com`
- Password: (isi bebas)
