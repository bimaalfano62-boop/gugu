# Kustomisasi

Semua nilai yang paling sering ingin diubah dikumpulkan di blok `:root { ... }` paling atas tiap file tema. Kamu tidak perlu menyentuh bagian lain file untuk perubahan dasar.

```css
:root {
  --sakura-pink-1: #ffd1e3;   /* warna pink paling terang */
  --sakura-pink-2: #ff9ebb;   /* warna aksen utama (tombol, border, glow) */
  --sakura-pink-3: #ff6f9c;   /* pink lebih gelap */
  --sakura-magenta: #d94f8c;
  --sakura-purple-deep: #3a2246;  /* warna background utama */
  --sakura-purple-mid: #5c2d5e;
  --sakura-orange: #ffb37b;
  --sakura-peach: #ffd9a8;
  --sakura-accent: #ff5c8a;   /* warna tombol brand, badge, dsb */

  --petal-speed-1: 11s;   /* makin kecil = kelopak jatuh makin cepat */
  --petal-speed-2: 17s;
  --petal-speed-3: 23s;
  --petal-opacity: 0.85;  /* 0 - 1, seberapa terlihat kelopaknya */
}
```

## Contoh perubahan umum

### Membuat kelopak jatuh lebih pelan (santai)
```css
--petal-speed-1: 20s;
--petal-speed-2: 30s;
--petal-speed-3: 40s;
```

### Membuat kelopak lebih samar (kalau dirasa mengganggu saat baca chat)
```css
--petal-opacity: 0.4;
```

### Mengurangi jumlah lapisan kelopak (untuk perangkat yang lebih lemah)
Hapus salah satu blok berikut di bagian **"5. KELOPAK SAKURA BERGUGURAN"**:
- `body::before { ... }` beserta `@keyframes sakura-fall-1`, ATAU
- `#app-mount::after { ... }` beserta `@keyframes sakura-fall-3`

Dua lapisan saja biasanya sudah cukup terasa efeknya dengan beban lebih ringan.

### Mengganti warna aksen jadi tema lain (misal biru/lavender)
Cukup ganti nilai `--sakura-pink-2` dan `--sakura-accent` — keduanya dipakai di hampir semua tempat (border, glow, tombol, badge), jadi cukup ubah dua variabel ini untuk mengubah "warna khas" tema secara keseluruhan.

### Mematikan kursor kustom
Hapus / komentari bagian **"6. KURSOR KUSTOM"** kalau ingin tetap pakai kursor bawaan sistem/Discord.

### Mengganti font
Ganti nilai di:
```css
--sakura-font-body: 'Poppins', 'gg sans', 'Helvetica Neue', sans-serif;
--sakura-font-display: 'Quicksand', 'gg sans', 'Helvetica Neue', sans-serif;
```
Kalau font penggantinya bukan dari Google Fonts default Discord, tambahkan/ubah baris `@import` di baris paling atas file (setelah blok metadata `/** ... */`).

## Membuat flavor sendiri

1. Copy salah satu file di `themes/` jadi nama baru, misalnya `SakuraOwn.theme.css`.
2. Ubah `@name` dan `@description` di blok metadata paling atas.
3. Ubah nilai-nilai warna di `:root` sesuai selera.
4. Simpan, taruh di folder themes Vencord seperti biasa (lihat `INSTALL.md`).
