# AuraFlow — Smart Finance Hub (PWA)

Dashboard keuangan futuristik berbasis Web & PWA (siap pasang di Android, iPhone, dan Desktop).

## File Wajib di Root Repository
- `index.html` — Aplikasi utama AuraFlow (sudah dilengkapi tag manifest & registrasi service worker)
- `manifest.json` — Konfigurasi Web App Manifest
- `service-worker.js` — Service Worker untuk cache & mode offline
- `icon-192.png` — Ikon aplikasi ukuran 192x192 px
- `icon-512.png` — Ikon aplikasi ukuran 512x512 px

## Cara Hosting di GitHub Pages (Gratis)
1. Buat repository baru (**Public**) di GitHub, misalnya `auraflow-finance`.
2. Upload kelima file di atas langsung ke folder utama (*root*) repository.
3. Masuk ke **Settings > Pages > Build and deployment**.
4. Pilih **Deploy from a branch**, Branch **`main`**, folder **`/ (root)`**, lalu **Save**.
5. Tunggu 1-2 menit hingga URL `https://<username>.github.io/auraflow-finance/` aktif.

## Install sebagai Aplikasi
- **Android (Chrome)**: Menu titik tiga (⋮) > **Install app / Tambahkan ke layar utama**.
- **iPhone (Safari)**: Ikon **Share** > **Tambah ke Layar Utama**.
- **Desktop (Chrome / Edge)**: Klik ikon **Install** di pojok kanan address bar.