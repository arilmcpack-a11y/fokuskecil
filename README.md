# FokusKecil

Aplikasi daftar tugas ringan dengan timer fokus 25 menit. Dibuat tanpa framework atau dependency eksternal. Data tugas, sesi, dan tema disimpan lokal di browser; tidak ada akun atau server yang mengirim data keluar.

## Pakai langsung

Buka `index.html` di browser modern. Untuk pengalaman offline/PWA yang lengkap, jalankan lewat localhost atau host HTTPS:

```bash
python3 -m http.server 8000
```

Buka <http://localhost:8000> dari folder proyek. Pilih menu instal dari browser jika tersedia. Service worker hanya aktif pada HTTPS atau localhost.

## Fitur

- Tambah, tandai selesai, hapus, dan filter tugas.
- Timer fokus 25 menit: mulai, jeda, lanjut, dan ulang. Timer tetap menghitung saat tab ditutup dan akan diselaraskan saat dibuka kembali.
- Hitung sesi fokus selesai, disimpan lokal.
- Tema terang/gelap yang tersimpan.
- Ekspor dan impor JSON dengan pemeriksaan struktur dan konfirmasi sebelum data lama diganti.
- Service worker menyimpan shell aplikasi agar halaman bisa dibuka offline setelah kunjungan pertama.
- Tata letak responsif dan kontrol keyboard/aksesibilitas dasar.

## Penyimpanan dan batasan

Data memakai `localStorage` di profil browser yang sedang dipakai. Data tidak tersinkron antarperangkat, dan menghapus data situs/browser dapat menghapus catatan. Ekspor JSON secara berkala untuk cadangan. Ini aplikasi statis lokal, jadi tidak punya backend/cloud database; sengaja begitu supaya setup sederhana dan privasi lebih baik. Jangan menyimpan informasi sensitif.

## Pemeriksaan cepat otomatis

Jalankan server lokal, lalu buka `tests/smoke.html`. Tes otomatis memeriksa tambah/filter/tandai/hapus tugas, persistensi setelah reload, timer, tema, serta ekspor dan impor JSON.
