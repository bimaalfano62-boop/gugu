# Panduan Instalasi

## A. Vencord Desktop (aplikasi)

1. Pastikan Vencord sudah terpasang (lihat [vencord.dev](https://vencord.dev) kalau belum).
2. Download salah satu file flavor dari folder [`themes/`](../themes) di repo ini — misalnya `SakuraSunset.theme.css`.
3. Buka Discord → **User Settings** (ikon gear) → **Vencord** → **Themes**.
4. Klik **"Open Themes Folder"**. Ini akan membuka folder di file explorer:
   - Windows: `%appdata%\Vencord\themes`
   - macOS: `~/Library/Application Support/Vencord/themes`
   - Linux: `~/.config/Vencord/themes`
5. Taruh file `.theme.css` yang sudah di-download ke folder tersebut.
6. Kembali ke tab **Themes** di Discord, klik ikon **refresh**, lalu **centang** tema yang mau dipakai.
7. Kalau tidak langsung terasa, tekan `Ctrl+R` (Cmd+R di Mac) untuk reload Discord.

## B. Vencord versi Browser (extension Chrome/Firefox)

Versi browser tidak bisa mengakses folder lokal seperti aplikasi desktop, jadi ada dua cara:

### Cara 1 — QuickCSS (paling cepat, tanpa hosting)

1. Discord (browser) → **Settings → Vencord → Themes**.
2. Cari bagian **QuickCSS**, buka editornya.
3. Copy seluruh isi file `.theme.css` pilihanmu, paste ke editor QuickCSS.
4. Simpan — perubahan berlaku langsung tanpa reload.

### Cara 2 — Online Theme Link (biar bisa di-toggle seperti tema biasa)

Vencord versi browser membaca tema dari **URL**, bukan file lokal. Karena repo ini ada di GitHub, kamu sudah punya URL-nya:

1. Buka file flavor pilihanmu di GitHub, klik tombol **"Raw"**.
2. Copy URL raw-nya, contoh:
   `https://raw.githubusercontent.com/USERNAME/REPO/main/themes/SakuraSunset.theme.css`
3. Discord → **Settings → Vencord → Themes → Online Themes**.
4. Paste URL itu ke kolom **Theme Links**, lalu klik di luar kolom (atau tekan Enter) untuk menerapkan.
5. Toggle tema-nya on di daftar Themes.

> Kalau kamu edit file CSS-nya lagi di GitHub, Discord akan otomatis memuat versi terbaru saat direfresh — tidak perlu upload ulang manual.

## Masalah Umum

| Gejala | Penyebab & Solusi |
|---|---|
| Tema tidak muncul di daftar | Pastikan ekstensi file `.css`, bukan `.txt`. Restart Discord. |
| Font Poppins/Quicksand tidak berubah | `@import` Google Fonts diblokir CSP di versi browser. Hapus baris `@import` paling atas file, tema tetap jalan tapi font balik ke default Discord. |
| Sebagian style hilang setelah Discord update | Discord kadang mengganti nama class internal. Cek [Issues](../../issues) repo ini atau laporkan class yang berubah. |
| Animasi bikin lag di laptop lemah | Disable dulu `QuickCSS`/tema untuk konfirmasi. Kalau benar penyebabnya, kurangi jumlah lapisan kelopak — lihat `docs/CUSTOMIZATION.md`. |
| Ingin pakai lebih dari satu flavor bergantian | Cukup ganti file mana yang di-enable/paste ke QuickCSS, jangan aktifkan dua flavor bersamaan (variabel warnanya akan bentrok/timpa-menimpa). |
