# Tic-Tac-Toe 🎮

Aplikasi permainan klasik **Tic-Tac-Toe** berbasis web yang interaktif dan responsif. Proyek ini dibangun menggunakan **React** dan **Vite** untuk memberikan performa cepat dan pengalaman bermain yang mulus.

## ✨ Fitur Utama

- **Mode 2 Pemain (Player vs Player):** Bermain bergantian secara lokal pada satu perangkat (Pemain **X** melawan Pemain **O**).
- **Deteksi Pemenang & Seri Otomatis:** Sistem secara otomatis mengecek kombinasi kemenangan (horizontal, vertikal, diagonal) maupun kondisi seri (*Draw*).
- **Reset Permainan:** Tombol untuk memulai ulang papan permainan kapan saja dengan cepat.
- **Tampilan Responsif:** Nyaman dimainkan baik melalui layar desktop maupun perangkat mobile.

## 🛠️ Teknologi yang Digunakan

- [React](https://react.dev/) – Pustaka JavaScript untuk membangun antarmuka pengguna
- [Vite](https://vitejs.dev/) – *Build tool* modern dengan fitur *Hot Module Replacement* (HMR)
- CSS – Untuk tata letak papan permainan dan desain responsif

## 🚀 Cara Menjalankan Proyek Secara Lokal

Ikuti langkah-langkah berikut untuk menjalankan proyek ini di komputer Anda:

### 1. Prasyarat
Pastikan Anda sudah menginstal [Node.js](https://nodejs.org/) (disarankan versi LTS) beserta `npm`.

### 2. Clone Repositori
```bash
git clone [https://github.com/fikriandarlan/TicTacToe.git](https://github.com/fikriandarlan/TicTacToe.git)
cd TicTacToe
```

### 3. Instal Dependensi
```bash
npm install
```

### 4. Jalankan Server Pengembangan
```bash
npm run dev
```
Setelah berjalan, buka browser dan akses alamat lokal yang muncul di terminal (biasanya `http://localhost:5173`).

## 📦 Build untuk Produksi

Jika ingin mem-build aplikasi menjadi file statis siap *deploy*:

```bash
npm run build
```

Hasil build akan tersimpan di dalam folder `dist/`.

## 📂 Struktur Proyek

```text
TicTacToe/
├── public/          # Aset statis publik
├── src/             # Kode sumber utama aplikasi (komponen, logika game, styling)
│   ├── App.jsx      # Komponen utama permainan
│   └── main.jsx     # Titik masuk (entry point) React
├── index.html       # Template HTML utama
├── package.json     # Daftar dependensi dan skrip npm
└── vite.config.js   # Konfigurasi Vite
```

## 👤 Pembuat

**Fikri Andarlan**
- GitHub: [@fikriandarlan](https://github.com/fikriandarlan)
