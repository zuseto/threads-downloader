# 🧵 Threads Master Downloader

> Download Video & Foto dari Threads tanpa watermark — gratis, tanpa aplikasi.

Tool berbasis **satu file HTML** (HTML + CSS + JavaScript jadi satu), tanpa proses build, tanpa dependency lokal. Bisa langsung dibuka di browser **atau** ditempel sebagai widget di Blogger/Blogspot.

## 🔗 Demo

**https://zuseto.github.io/threads-downloader/**

## ✨ Fitur

- Download **Video & Foto** dari Threads
- Tanpa watermark
- Pratinjau hasil sebelum diunduh
- Antarmuka bersih & responsif (mobile friendly)
- Tombol "Cari Lagi" untuk postingan berikutnya
- 100% client-side — tidak ada data yang disimpan

## 🚀 Cara Penggunaan

1. Buka aplikasi atau situs **Threads**.
2. Buka postingan yang ingin diunduh, lalu ketuk ikon **bagikan → Salin tautan**.
3. Tempelkan link pada kotak input.
4. Klik **Mulai Unduh**.
5. Pilih **Video** atau **Foto** yang ingin disimpan (tanpa watermark).
6. Gunakan tombol **Cari Lagi** untuk mengunduh postingan lainnya.

## 🧩 Cara Menempel di Blogger / Blogspot

1. Buka **Blogger → Halaman / Entri baru → mode HTML**.
2. Salin isi `index.html` (bagian `<div ...>...</div>` beserta `<script>`-nya).
3. Tempel ke editor HTML.

> ⚠️ **Penting:** Blogger sering menyisipkan `<br>` di setiap baris kode sehingga JavaScript bisa rusak. Jika tampilan kacau, pakai **versi minified 1 baris** dari kode tersebut, lalu tempel sebagai satu baris utuh.

## 🛠️ Teknologi

- HTML + CSS inline + Vanilla JavaScript (tanpa framework)
- Font: Inter (Google Fonts)
- API downloader: `api.lexcode.biz.id`

## ⚠️ Catatan

- Tool ini bergantung pada API pihak ketiga (`api.lexcode.biz.id`). Jika API berubah/mati, fitur unduh bisa terpengaruh.
- Gunakan hanya untuk konten yang kamu punya izinnya. Hormati hak cipta & ketentuan layanan Threads.

## 📄 Lisensi

[MIT](LICENSE) © [zuseto](https://github.com/zuseto)
