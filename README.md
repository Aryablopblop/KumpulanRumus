# Rumus Bangun

Website interaktif berisi rumus bangun datar dan bangun ruang. Pilih bentuk, isi ukurannya, lalu lihat gambar, rumus, dan langkah hitungnya.

## Isi

- Bangun datar: persegi, persegi panjang, segitiga, jajar genjang, trapesium, belah ketupat, layang-layang, lingkaran
- Bangun ruang: kubus, balok, tabung, kerucut, bola, limas segi empat, prisma segitiga siku-siku
- Pilihan nilai π (3,14, 22/7, atau π kalkulator) dan satuan (mm sampai km)
- Halaman "Semua rumus" sebagai ringkasan
- Link langsung ke satu bentuk, contoh: `/#lingkaran`

## Cara publish lewat GitHub Pages

1. Buat repositori baru di GitHub, lalu unggah `index.html` (dan `README.md`) ke branch `main`.
2. Buka Settings, lalu Pages.
3. Pada Build and deployment, pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu sekitar satu menit. Alamatnya: `https://USERNAME.github.io/NAMA-REPO/`

Tidak ada proses build. Seluruh program ada di satu file `index.html` (HTML, CSS, dan JavaScript murni). Font dimuat dari Google Fonts; kalau offline, tampilan memakai font bawaan perangkat.
