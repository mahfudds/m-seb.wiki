# M-SEB – Moodle Secure Exam Browser Plugin

> Plugin Moodle lokal untuk mengamankan pengerjaan kuis dari berbagai platform: Android, iOS, dan PC/Laptop.

---

## 📦 Informasi Plugin

| Item | Detail |
|------|--------|
| **Component** | [local_mseb](cci:1://file:///home/mahfudds/development/seb/mseb_plugin/mseb/lib.php:243:0-285:1) |
| **Versi Terbaru** | `23.3` (`2026032001`) |
| **Moodle Minimum** | 4.1+ |
| **Maturity** | STABLE |
| **Lisensi** | GNU GPL v3 or later |

---

## ✨ Fitur Utama

### 🔒 Android System Lock
Memaksa penggunaan aplikasi **M-SEB Android** resmi.  
Memblokir semua browser biasa (Chrome, Samsung, Firefox, dll).

### 🍎 iOS Pro Guard
Perlindungan tingkat tinggi untuk iPhone/iPad.  
Mendeteksi: pindah aplikasi, app switcher, background.  
Sanksi timer hukuman **persisten** (anti-refresh via `localStorage`).

### 🖥️ PC/Laptop Protection
Opsional mengizinkan Google Chrome dengan JS Guard aktif.  
Deteksi fokus jendela dan tab switching.

### ⏱️ Minimum Time Enforcement
Mencegah siswa submit kuis sebelum waktu minimal yang ditentukan berlalu.

### ✅ Minimum Answered Questions
Mencegah submit kuis jika persentase soal dijawab belum memenuhi target.

### 🌐 Multi-Language
Mendukung penuh **Bahasa Indonesia** dan **Bahasa Inggris**.

---

## 🚀 Instalasi

1. Download `local_mseb_2026032001.zip` dari halaman [Releases](../../releases)
2. Ekstrak dan upload folder [mseb](cci:1://file:///home/mahfudds/development/seb/mseb_plugin/mseb/lib.php:243:0-285:1) ke direktori `/local/` di Moodle
3. Login sebagai Admin → lakukan upgrade database
4. Aktifkan di pengaturan setiap kuis

---

## 📋 Changelog

### v23.3 (2026-03-20)
- 🔧 **AMD Build Fix** – Rebuild `amd/build/` menggunakan grunt Moodle (Babel + UglifyJS), sesuai standar Prechecker
- ➕ Source map files (`*.min.js.map`) ditambahkan

### v23.2 (2026-03-16)
- 🐛 Fix coding style & boilerplate issues (Moodle Prechecker)
- 📝 Perbaikan indentasi, whitespace, dan dokumentasi PHP/JS

### v23.1 (2026-03-15)
- ⚙️ Persistent Penalty via `localStorage`
- 🌐 Lokalisasi penuh ID & EN
- 🍎 Refined iOS detection algorithm

---

## 🔗 Tautan

- [Moodle Plugin Directory](https://moodle.org/plugins/local_mseb)
- [Releases](../../releases)
- [Issues](../../issues)
