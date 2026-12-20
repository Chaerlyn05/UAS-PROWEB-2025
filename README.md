# UAS-PROWEB-2025 — Ayhac Cinema

Website statis bertema bioskop (**Ayhac Cinema**) yang dibuat untuk tugas UAS mata kuliah Pemrograman Web 2025 (IF2B — UNIBI).

## Pages & Features

- **Home (`Home.html`)** — halaman landing dengan hero banner dan tombol navigasi ke daftar film.
- **Movies / Booking (`Bioskop.html`)** — tampilan halaman daftar film & filter pemesanan.
- **Seat Selection (`theater.html`)** — halaman pemilihan kursi yang terhubung ke skrip JavaScript.
- **News (`News.html`)** — halaman berita film dengan tautan artikel eksternal.

## Tech Stack

- HTML5
- CSS3 *(dirujuk dari HTML)*
- JavaScript (`Script.js`)

## Getting Started

1. Clone repo:
   ```bash
   git clone https://github.com/Chaerlyn05/UAS-PROWEB-2025.git
   cd UAS-PROWEB-2025
   ```
2. Buka `Home.html` langsung di browser (atau jalankan lewat ekstensi **Live Server** di VS Code).

## Project Structure

```text
UAS-PROWEB-2025/
├── Home.html       # Halaman utama
├── Bioskop.html    # Halaman daftar & filter film
├── theater.html    # Halaman pemilihan kursi
├── News.html       # Halaman berita film
├── Script.js       # Logika interaktif JavaScript
└── README.md
```

## Screenshots

<!-- TODO: tambahkan screenshot Home, Bioskop, Theater, dan News -->
_TODO: screenshot belum ditambahkan._

## Status & Notes

- Status: arsip tugas kuliah UAS Pemrograman Web 2025.
- **Catatan kode yang ditemukan:** beberapa file CSS/gambar eksternal yang dirujuk di HTML (`StylHome.css`, `style.css`, `StylTheater.css`, `/IMG/...`) belum ikut ter-commit di repo ini, sehingga tampilan mungkin belum lengkap saat dibuka langsung.
- Pada `theater.html`, tag script menulis `script.js` (huruf kecil) sementara nama file di repo adalah `Script.js` — di sistem yang case-sensitive (Linux/GitHub Pages), ini dapat menyebabkan script gagal dimuat.
