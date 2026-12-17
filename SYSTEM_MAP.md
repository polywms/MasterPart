# SYSTEM_MAP

## Tujuan
Peta ringkas struktur dan alur aplikasi MasterPart.

## Caller
Pengguna browser; browser memuat manifest dan service worker.

## Dependensi
Google Apps Script API, `localStorage` untuk sesi client, IndexedDB untuk cache inventori, Web App Manifest, dan Service Worker.

## Main Functions
- `index.html`: login, pencarian normal berdasarkan Tipe Unit, reverse search Nama Part ke daftar Tipe Unit, render katalog, sinkronisasi API, serta baca/tulis cache inventori.
- `manifest.json`: metadata dan konfigurasi instalasi aplikasi.
- `sw.js`: lifecycle service worker dan perilaku cache/network.

## Side Effects
`index.html` mengirim POST login/getData ke Google Apps Script, menyimpan sesi di `localStorage`, dan menyimpan inventori di IndexedDB. `sw.js` menyimpan asset statis ke Cache Storage.

## Alur Utama
Browser -> `index.html` -> validasi nomor HP ke Google Apps Script -> sesi lokal -> baca IndexedDB dan refresh inventori via API -> pencarian normal atau reverse search -> render UI. Browser memuat `manifest.json` dan menjalankan `sw.js` untuk cache asset statis.