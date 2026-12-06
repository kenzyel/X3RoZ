# MyAudio (X3RoZ) — Premium IEM Store

Website katalog dan toko online statis (*front-end*) untuk **MyAudio Studio**, sebuah toko perlengkapan audio Hi-Fi yang berfokus pada **In-Ear Monitor (IEM)**, **Portable DAC & Amp**, serta **kabel dan aksesoris audio**. Dibangun menggunakan HTML5, CSS3, Vanilla JavaScript, dan Bootstrap 5 dengan tampilan responsif.

---

## Fitur Utama

- **Beranda (`index.html`)**:
  - Carousel banner promosi produk audio unggulan.
  - Etalase ringkas untuk **Koleksi IEM**, **Portable DAC & Amps**, serta **Kabel & Aksesoris**.
  - Informasi kontak resmi studio (WhatsApp & Instagram) lengkap dengan embed **Google Maps** lokasi studio.
- **Katalog Semua Produk (`product.html`)**:
  - Menampilkan seluruh koleksi produk lengkap dengan label stok dan diskon.
  - Fitur **filter berdasarkan kategori** dan **pencarian produk** secara langsung di sisi klien.
  - Simulasi fitur **Beli Sekarang** yang menyimpan produk ke keranjang menggunakan `localStorage` (`myaudio_cart`).
- **Halaman Kategori IEM Khusus**:
  - **Entry Level (`product_el.html`)**: Koleksi IEM harga terjangkau untuk pemula audio Hi-Fi.
  - **Mid-Range (`product_mr.html`)**: Koleksi IEM kelas menengah dengan info spesifikasi teknis dan promo.
  - **Flagship (`product_f.html`)**: Koleksi IEM kelas atas / edisi terbatas lengkap dengan detail spesifikasi dan fitur unggulan.
- **Buku Tamu (`buku-tamu.html`)**:
  - Formulir pesan dan testimoni pengunjung (nama, email, WhatsApp, jenis kunjungan, pesan) dilengkapi **rating bintang (1–5)** interaktif yang langsung muncul pada daftar pesan pengunjung.
- **Halaman Login (`login.html`)**:
  - Antarmuka form login pengguna dengan opsi *Ingat saya* dan navigasi kembali ke beranda.
- **Navigasi Responsif**:
  - Header atas dengan kolom pencarian serta *collapsible sidebar navigation* yang menyesuaikan layar desktop maupun perangkat mobile.

---

## Teknologi yang Dipakai

- **Markup & Styling**: HTML5, CSS3 (`style.css`)
- **Framework UI**: Bootstrap 5 (CDN `v5.3.3` & aset lokal `v5.3.8` di folder `asset/`)
- **Ikon**: Bootstrap Icons (`v1.11.1`)
- **Interaktivitas**: Vanilla JavaScript (`script.js` & skrip per halaman, `localStorage`)
- **Aset Media**: Gambar produk teroptimasi dalam format WebP (`img/*.webp`)

---

## Cara Instalasi & Menjalankan

Karena proyek ini adalah website statis (*pure front-end*), tidak diperlukan instalasi dependensi atau konfigurasi database.

1. **Clone repository**
   ```bash
   git clone https://github.com/kenzyel/X3RoZ.git
   cd X3RoZ
   ```

2. **Jalankan website**
   Pilih salah satu cara berikut:
   - **Langsung di Browser**: Buka file `index.html` dengan klik ganda atau seret ke browser pilihan Anda.
   - **Menggunakan VS Code Live Server**: Buka folder proyek di VS Code, klik kanan `index.html`, lalu pilih **Open with Live Server**.
   - **Menggunakan Local HTTP Server** (opsional):
     ```bash
     # Menggunakan Python
     python -m http.server 8000

     # Atau menggunakan Node.js (npx)
     npx serve .
     ```
     Lalu buka `http://localhost:8000` di browser.

---

## Struktur Folder

```text
X3RoZ/
├── asset/
│   ├── css/                # File CSS Bootstrap lokal (v5.3.8) beserta source map
│   └── js/                 # File JS Bootstrap lokal (v5.3.8) beserta source map
├── img/                    # Koleksi gambar produk & banner (.webp)
├── index.html              # Halaman utama (Beranda)
├── product.html            # Halaman katalog seluruh produk + filter & pencarian
├── product_el.html         # Halaman kategori IEM Entry Level
├── product_mr.html         # Halaman kategori IEM Mid-Range
├── product_f.html          # Halaman kategori IEM Flagship
├── buku-tamu.html          # Halaman buku tamu & rating pengunjung
├── login.html              # Halaman login pengguna
├── script.js               # Skrip utama navigasi sidebar, pencarian, & data produk
├── style.css               # Stylesheet kustom aplikasi
├── .gitignore              # Daftar file/folder yang diabaikan Git
├── LICENSE                 # Lisensi proyek (MIT)
└── README.md               # Dokumentasi proyek
```

---

## Lisensi

Proyek ini dilisensikan di bawah **MIT License**. Lihat file [LICENSE](LICENSE) untuk informasi lebih lanjut.
