# KELOLAIN — Smart Food Inventory & Waste Management

Prototype website untuk mengelola persediaan bahan makanan dan memantau potensi food waste. Branding dan antarmuka disesuaikan dari referensi desain Simpanin menjadi KELOLAIN.

## Fitur prototype

- Dashboard ringkasan stok, status masa simpan, kerugian, dan aktivitas bahan terbuang.
- Inventory: tambah, edit, hapus, cari, filter kategori, dan urutkan berdasarkan risiko.
- Shelf-life estimation berdasarkan kategori bahan dan lokasi penyimpanan.
- Indikator pengingat bahan yang mendekati/melewati estimasi kedaluwarsa.
- Food Waste Tracker untuk mencatat jumlah, tanggal, alasan, dan nilai kerugian bahan terbuang.
- Food Waste Cost Estimator melalui kalkulasi otomatis nilai bahan yang dibuang.
- Risk Ranking berdasarkan sisa masa simpan dan nilai bahan.
- Profil demo tanpa autentikasi.
- Data tersimpan di `localStorage` browser, sehingga tetap ada saat halaman dimuat ulang pada browser/perangkat yang sama.

> Catatan: ini prototype frontend tanpa backend/database server. Data hanya tersimpan di browser lokal. Pengingat ditampilkan di dalam aplikasi (toast), bukan email sungguhan. Estimasi masa simpan adalah aturan perkiraan untuk kebutuhan demo, bukan panduan keamanan pangan.

## Menjalankan di komputer

Persyaratan: Node.js 18+ dan npm.

```bash
npm install
npm run dev
```

Buka URL lokal yang ditampilkan Vite (umumnya `http://localhost:5173`). Tidak ada halaman login; aplikasi langsung membuka Dashboard.

## Build production

```bash
npm run build
npm run preview
```

Hasil build berada di folder `dist/`.

## Deploy gratis ke Vercel

1. Extract ZIP ini.
2. Buat repository baru di GitHub, lalu upload seluruh isi folder `kelolain` (bukan folder pembungkusnya).
3. Buka https://vercel.com/new dan import repository tersebut.
4. Framework preset: **Vite**. Build command: `npm run build`. Output directory: `dist`.
5. Klik **Deploy**. Vercel akan memberikan URL publik.

Alternatif Netlify: import repository di https://app.netlify.com/start, build command `npm run build`, publish directory `dist`.

## Teknologi

React 18, TypeScript, Vite, CSS, dan browser localStorage. Prototype ini sengaja dibuat tanpa Laravel/auth agar bisa langsung dicoba sebagai demo sesuai permintaan.
