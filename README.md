<p align="center">
  <img src="assets/banner.svg" alt="Sakura Vencord Theme banner" width="100%">
</p>

# 🌸 Sakura Vencord Theme

Tema Vencord bertema **bunga sakura berguguran**, dengan efek angin (kelopak bergerak zig-zag, bukan sekadar jatuh lurus/loop kaku), lengkap dengan animasi interaksi di hampir seluruh bagian UI Discord: mengetik, mengirim pesan, reaction, voice speaking ring, toast notifikasi, context menu, dan lainnya.

Tersedia dalam **3 flavor**, tinggal pilih salah satu:

| Flavor | File | Deskripsi |
|---|---|---|
| 🌇 Sunset (default) | [`themes/SakuraSunset.theme.css`](themes/SakuraSunset.theme.css) | Langit senja gradasi ungu → magenta → oranye → peach |
| 🌙 Night | [`themes/SakuraNight.theme.css`](themes/SakuraNight.theme.css) | Langit malam indigo berbintang + bulan, kelopak memancarkan cahaya lembut |
| ☀️ Day | [`themes/SakuraDay.theme.css`](themes/SakuraDay.theme.css) | Langit siang pastel biru-pink, versi terang/cerah |

> Cuma perlu **satu** file saja yang di-enable. Jangan aktifkan ketiganya sekaligus (akan bentrok).

## ✨ Fitur

- **Kelopak sakura berguguran, 3 lapisan kedalaman** — masing-masing punya ukuran, kecepatan, dan pola gerak zig-zag (angin) sendiri, jadi terasa lebih hidup dan tidak terlihat seperti animasi loop yang kaku/berulang secara jelas.
- **Langit tematik** — gradient background penuh (senja/malam/siang) yang menembus ke seluruh aplikasi, plus elemen matahari/bulan+bintang statis.
- **Font kustom** — Poppins untuk teks biasa, Quicksand untuk judul/header. Kode tetap pakai monospace.
- **Kursor kustom** — bentuk kelopak sakura untuk pointer biasa maupun saat hover tombol/link.
- **Animasi pesan masuk** — fade + naik lembut setiap pesan baru muncul.
- **Highlight hover pesan** — gradient pink tipis saat kursor di atas pesan.
- **Avatar interaktif** — membesar + glow pink saat di-hover.
- **Kotak ketik "bernapas"** — border berdenyut pelan, menyala saat difokus.
- **Tombol kirim + burst kelopak** — membesar & miring saat hover, meledakkan kelopak-kelopak kecil saat diklik.
- **Reaction memantul**, **indikator mengetik bertitik pink**, **badge notifikasi berdenyut**.
- **Voice speaking ring** — cincin bercahaya pink berdenyut di avatar yang sedang bicara.
- **Toast, modal, context menu, emoji/GIF picker** ikut ditemakan.
- **Aksesibilitas** — animasi otomatis mati kalau sistem pengguna mengaktifkan `prefers-reduced-motion`.
- **Mudah dikustomisasi** — variabel kecepatan & kepadatan kelopak, serta seluruh palet warna, dikumpulkan di satu tempat (`:root`) di awal file. Lihat [`docs/CUSTOMIZATION.md`](docs/CUSTOMIZATION.md).

## 📦 Instalasi

Panduan lengkap (termasuk untuk **Vencord versi browser/extension**, bukan cuma aplikasi desktop) ada di [`docs/INSTALL.md`](docs/INSTALL.md).

Ringkas untuk Vencord Desktop:

1. Download salah satu file `.theme.css` dari folder [`themes/`](themes/)
2. Discord → **User Settings → Vencord → Themes → Open Themes Folder**
3. Taruh file di sana
4. Kembali ke tab Themes, klik refresh, lalu **enable** tema yang dipilih

## 🎨 Kustomisasi

Mau ubah kecepatan kelopak, warna, atau densitas? Semua dijelaskan di [`docs/CUSTOMIZATION.md`](docs/CUSTOMIZATION.md) — nggak perlu paham CSS mendalam, tinggal ubah nilai variabel di bagian atas file.

## ⚠️ Catatan

- Ini adalah **client mod theme**, dibuat untuk dipakai bersama [Vencord](https://vencord.dev). Menggunakan client mod berada di luar Terms of Service resmi Discord, meski secara praktik jarang berdampak pada akun (lihat FAQ Vencord).
- Class CSS internal Discord bisa berubah sewaktu-waktu tanpa pemberitahuan setiap kali Discord update, yang bisa membuat sebagian efek berhenti bekerja. Kalau itu terjadi, buka issue di repo ini.
- Font Google Fonts (`@import`) mungkin tidak jalan di versi browser Vencord karena Content Security Policy. Lihat solusi di `docs/INSTALL.md`.

## 📄 Lisensi

MIT — lihat [`LICENSE`](LICENSE).
