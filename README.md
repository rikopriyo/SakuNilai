# SakuNilai

Buku catatan nilai raport sederhana: input nilai per semester, hitung rata-rata, lihat analisis, dan unduh hasilnya sebagai PNG atau PDF.

## Fitur

- Input nilai bebas per semester (mapel, KKM, dan jumlah semester bisa disesuaikan sendiri).
- Nilai kosong tidak dihitung sebagai 0.
- Rata-rata semester, rata-rata keseluruhan, konsistensi, tren, mapel tertinggi/terendah, dan status tuntas KKM.
- Grafik tren per semester dan radar kekuatan mapel.
- Ringkasan raport per semester dan per mapel.
- Ekspor hasil Analisis/Ringkasan ke PNG atau cetak/simpan sebagai PDF.
- Data tersimpan otomatis di `localStorage` browser.

## Teknologi

Satu file statis `index.html` dengan CDN:

- Tailwind CSS (Play CDN)
- Chart.js
- html2canvas
- Google Fonts

## Jalankan secara lokal

Cukup buka `index.html` di browser, atau jalankan server statis:

```bash
python -m http.server 8123
```

Lalu buka `http://localhost:8123`.

## Deploy ke GitHub Pages

1. Buat repository baru di GitHub (misal `sakunilai`).
2. Dari folder ini, jalankan:

```bash
git init -b main
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/USERNAME/sakunilai.git
git push -u origin main
```

3. Buka repository di GitHub → **Settings** → **Pages**.
4. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, lalu **Save**.
5. Tunggu 1–2 menit, situs tersedia di `https://USERNAME.github.io/sakunilai/`.

Catatan: halaman membutuhkan koneksi internet karena memuat Tailwind, Chart.js, html2canvas, dan Google Fonts dari CDN.
