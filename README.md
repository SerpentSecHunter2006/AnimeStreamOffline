# 🐍 Serpent AnimeStream

<div align="center">

![Version](https://img.shields.io/badge/Versi-0.1-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Web%20%7C%20Android-orange?style=for-the-badge)

**Platform streaming anime Offline-First yang ringan, cepat, dan bebas iklan.**

[📦 Repository](https://github.com/SerpentSecHunter2006/AnimeStreamOffline) • [🐛 Laporkan Bug](https://github.com/SerpentSecHunter2006/AnimeStreamOffline/issues) • [👨‍💻 Developer](#-developer--hak-cipta)

</div>

---

## 📖 Tentang Proyek

**Serpent AnimeStream** adalah platform streaming anime berbasis web *(Single Page Application)* yang dirancang dengan prinsip **Offline-First** — artinya semua data dimuat secara lokal tanpa ketergantungan pada server eksternal atau database kompleks seperti MySQL/PHP.

Dibangun murni menggunakan **HTML, CSS, dan JavaScript Vanilla**, seluruh database anime (judul, sinopsis, link video, link unduhan) tersimpan dalam satu file JSON berperforma tinggi yang dapat dibaca dalam hitungan milidetik.

---

## 🎯 Fitur Utama

| Fitur | Deskripsi |
|-------|-----------|
| ⚡ **Kecepatan Instan** | Membaca database JSONL berukuran ~37MB+ dalam waktu kurang dari 1 detik |
| 🚫 **Anti Pop-Up & Redirect** | Iframe Sandboxing ketat mencegah iklan tab baru dan redirect paksa |
| 🤖 **Smart Server Sorting** | Algoritma otomatis memilih server video paling aman untuk diputar pertama |
| 🔍 **Pencarian Offline** | Cari ratusan judul dan puluhan ribu episode tanpa koneksi internet |
| 📥 **Multi-Kualitas Unduhan** | Tautan unduhan tersedia dalam resolusi 360p, 480p, 720p, hingga 1080p |
| 🎨 **UI Premium & Responsif** | Desain gelap *neon-red* menggunakan Bootstrap 5, Bootstrap Icons, dan Outfit Font |

---

## 📂 Struktur Repositori

```text
📁 Serpent-AnimeStream/
├── 📄 index.html                   # Antarmuka utama (UI) dan logika JavaScript
├── 📄 all_episodes_combined.json   # Database JSONL (tidak disertakan — lihat catatan di bawah)
└── 📄 README.md                    # Dokumentasi proyek ini
```

> **⚠️ Catatan Penting:** File `all_episodes_combined.json` **tidak disertakan** dalam repository karena ukurannya yang sangat besar. Letakkan file hasil *scraping* Anda di direktori yang sama dengan `index.html` sebelum menjalankan aplikasi.

---

## 🚀 Cara Menjalankan

Browser modern terkadang memblokir permintaan `fetch()` pada protokol `file://` karena kebijakan CORS. Gunakan salah satu metode berikut untuk menjalankan aplikasi secara lokal:

### Metode 1: VS Code + Live Server *(Disarankan)*

```bash
# 1. Clone repositori
git clone https://github.com/SerpentSecHunter2006/AnimeStreamOffline.git

# 2. Buka folder di Visual Studio Code
# 3. Pastikan file all_episodes_combined.json sudah ada di dalam folder
# 4. Klik kanan index.html → "Open with Live Server"
```

### Metode 2: Python HTTP Server

```bash
# Arahkan terminal ke folder proyek
cd Serpent-AnimeStream

# Jalankan server lokal
python -m http.server 8000

# Buka di browser: http://localhost:8000
```

---

## 💡 Mengapa Format JSON Lines (JSONL)?

File database dikemas dalam format **JSON Lines**, di mana setiap baris merepresentasikan satu objek JSON yang valid — berbeda dengan satu array JSON raksasa.

Keunggulan pendekatan ini:

- ✅ **Mencegah crash browser** — Menghindari *Out of Memory* saat mem-parsing file 30MB+ sekaligus
- ✅ **Stream parsing** — Pembacaan data dilakukan per baris, jauh lebih efisien dan tangguh
- ✅ **Performa optimal** — Waktu muat tetap cepat meski ukuran database terus bertambah

---

## 🛠️ Rencana Pengembangan

- [ ] 📱 Bungkus (*wrap*) menjadi aplikasi Android (.APK) via WebView di Android Studio
- [ ] 🔄 Pembaruan database otomatis
- [ ] 🌐 Mode PWA (Progressive Web App)
- [ ] ⭐ Fitur daftar favorit / watchlist

---

## 👨‍💻 Developer & Hak Cipta

<div align="center">

```
╔══════════════════════════════════════════════════════╗
║           © 2026 SERPENTSECHUNTER                    ║
║                                                      ║
║   Developer  : SerpentSecHunter                      ║
║   Versi      : 0.1                                   ║
║   Rilis      : September 2026                        ║
║   Lisensi    : MIT License                           ║
║   GitHub     : github.com/SerpentSecHunter2006       ║
╚══════════════════════════════════════════════════════╝
```

**[🐍 @SerpentSecHunter2006](https://github.com/SerpentSecHunter2006)**

</div>

---

## 📄 Lisensi

Proyek ini dilisensikan di bawah **[MIT License](LICENSE)**.

```
Copyright (c) 2026 SerpentSecHunter

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

<div align="center">

*Dibuat dengan ❤️ oleh **SerpentSecHunter** — Untuk pengalaman nonton anime tanpa batas dan gangguan.*

[![GitHub](https://img.shields.io/badge/GitHub-SerpentSecHunter2006-181717?style=flat-square&logo=github)](https://github.com/SerpentSecHunter2006/AnimeStreamOffline)

</div>
