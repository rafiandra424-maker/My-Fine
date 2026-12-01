# my fine — Smart Financial Budgeting App

Paket aplikasi **my fine** siap pakai (PWA / Progressive Web App) yang dapat diunggah langsung ke GitHub Pages, Netlify, atau Vercel dan dipasang ke layar utama HP (*Android / iPhone*) seperti aplikasi native.

## Isi Paket File
1. `index.html` — Aplikasi utama lengkap dengan seluruh fitur otomatis.
2. `manifest.json` — Konfigurasi PWA agar ikon dan nama aplikasi muncul saat di-install di HP.
3. `sw.js` — Service Worker agar aplikasi tetap berjalan cepat dan mendukung akses offline.
4. `icon.svg` — Ikon resmi aplikasi **my fine**.

## Cara Upload ke GitHub & Menjadikannya Aplikasi HP
1. Ekstrak file ZIP ini ke dalam satu folder.
2. Buat repositori baru di **GitHub** (misalnya bernama `my-fine`).
3. Klik **Add file -> Upload files**, lalu unggah **keempat file** di dalam folder ini (`index.html`, `manifest.json`, `sw.js`, `icon.svg`) dan klik **Commit changes**.
4. Masuk ke menu **Settings -> Pages** di repositori GitHub tersebut.
5. Pada bagian **Branch**, pilih `main` (folder `/root`), lalu klik **Save**.
6. Tunggu 1-2 menit hingga muncul tautan URL (`https://username.github.io/my-fine/`).
7. Buka tautan tersebut di browser HP (**Chrome** di Android atau **Safari** di iPhone), lalu pilih **Tambahkan ke Layar Utama / Install App**.
