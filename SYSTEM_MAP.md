# SYSTEM_MAP

## Tujuan
Peta ringkas struktur dan alur aplikasi MasterPart.

## Caller
Pengguna browser yang membuka aplikasi; browser juga memuat manifest dan service worker.

## Dependensi
HTML, Web APIs, Web App Manifest, dan Service Worker.

## Main Functions
- `index.html`: entry point UI dan logika client-side.
- `manifest.json`: metadata dan konfigurasi instalasi aplikasi.
- `sw.js`: lifecycle service worker dan perilaku cache/network.

## Side Effects
UI dapat berinteraksi dengan Web APIs; service worker dapat mengelola cache dan request jaringan. Detail perlu diverifikasi dari implementasi.

## Alur Utama
Browser -> `index.html` -> UI/client-side logic; browser -> `manifest.json` untuk metadata; browser -> `sw.js` untuk lifecycle dan request/cache.