# Serpent AnimeStream 🐍🎥

![Version](https://img.shields.io/badge/Versi-0.1-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

Serpent AnimeStream adalah platform streaming anime **Offline-First** berbasis web (Single Page Application) yang sangat ringan, cepat, dan anti-iklan yang mengganggu. Dibuat murni menggunakan HTML, CSS, dan JavaScript Vanilla tanpa perlu web server database kompleks (seperti MySQL/PHP). Semua data (judul, sinopsis, link video, link download) dimuat secara lokal dari satu file JSON raksasa.

Dirancang oleh **[SERPENTSECHUNTER](https://github.com/SerpentSecHunter2006)**.

---

## 🎯 Fitur Utama

- ⚡ **Kecepatan Instan (Offline-First)**: Membaca database raksasa berformat JSON Lines (JSONL) berukuran ~37MB+ hanya dalam waktu kurang dari sedetik. Bebas lag.
- 🚫 **Anti Pop-Up & Redirect Berbahaya**: Menggunakan arsitektur Iframe Sandboxing (`sandbox="allow-scripts allow-same-origin allow-forms"`) yang ketat untuk memastikan tidak ada situs server video (seperti Filedon, Dailymotion, dll.) yang bisa membuka iklan tab baru atau mengalihkan (*redirect*) paksa halaman Anda.
- 🤖 **Smart Server Sorting**: Algoritma cerdas yang secara otomatis menilai tingkat keamanan server video dan selalu memutar video dari server paling aman/bersih terlebih dahulu.
- 🔍 **Pencarian Cepat & Mandiri**: Mencari dari ratusan judul anime dan puluhan ribu episode secara instan tanpa perlu akses internet ke API pencarian.
- 📥 **Tautan Unduhan (Download Link)**: Menampilkan tautan unduhan berdasarkan berbagai kualitas video (360p, 480p, 720p, 1080p) dan dari berbagai sumber server.
- 🎨 **Desain Premium & Modern**: UI responsif menggunakan Bootstrap 5, ikon Bootstrap, dan tipografi modern (Outfit Font) dengan skema warna gelap *neon-red* ala Serpent.

---

## 📂 Struktur Repositori

Proyek ini sangat portabel. Anda hanya membutuhkan dua file utama ini untuk menjalankannya di lingkungan apa pun:

```text
📁 Serpent-AnimeStream/
├── 📄 index.html                   # Core antarmuka (UI) dan logika JavaScript aplikasi.
├── 📄 all_episodes_combined.json   # (Data Tidak Disertakan) Database raksasa berformat JSON Lines hasil proses Web Scraping.
└── 📄 README.md                    # Dokumentasi repositori ini.
```

> **⚠️ Penting**: File `all_episodes_combined.json` tidak disertakan langsung di repository jika ukurannya terlalu besar. Anda harus meletakkan file hasil *scraping* Anda di direktori yang sama dengan `index.html`.

---

## 🚀 Cara Menjalankan (Penggunaan Lokal)

Karena browser modern terkadang memblokir `fetch()` untuk file `file://` (CORS/Kebijakan Keamanan), sangat disarankan menjalankannya di web server statis ringan lokal.

### Metode 1: Menggunakan VS Code (Disarankan)
1. Unduh atau clone repositori ini: `git clone https://github.com/SerpentSecHunter2006/Serpent-AnimeStream.git`
2. Buka folder repositori di **Visual Studio Code**.
3. Pastikan file data bernama `all_episodes_combined.json` ada di dalam folder.
4. Gunakan ekstensi **Live Server**. Klik kanan pada `index.html` dan pilih **"Open with Live Server"**.

### Metode 2: Menggunakan Python
Jika Anda sudah menginstal Python di komputer Anda:
1. Buka Terminal / CMD dan arahkan ke folder ini.
2. Jalankan perintah: `python -m http.server 8000`
3. Buka browser Anda dan kunjungi: `http://localhost:8000`

---

## 💡 Mengapa JSON Lines (JSONL)?

File database `all_episodes_combined.json` dikemas dalam format **JSON Lines** di mana *satu baris merepresentasikan satu objek JSON yang valid*, bukan satu array raksasa. 
Pendekatan ini dipilih karena:
- Mencegah browser mengalami kehabisan memori (*Out Of Memory* / Crash) saat menggunakan metode klasik `JSON.parse()` terhadap file 30MB+.
- Memungkinkan pembacaan per baris (Stream parsing) yang jauh lebih tangguh dan secepat kilat.

---

## 🛠️ Potensi Masa Depan

Karena skalabilitas dan keringanan kodenya, proyek ini direncanakan akan **dibungkus (wrap) menjadi aplikasi Android (.APK)** secara *native* menggunakan WebView di Android Studio di versi mendatang.

---

## 👨‍💻 Pengembang

**SERPENTSECHUNTER**
- GitHub: [@SerpentSecHunter2006](https://github.com/SerpentSecHunter2006)
- Rilis Versi 0.1: September 2026

*Didedikasikan untuk pengalaman nonton anime tanpa batas dan gangguan.*
