# Veltera Scalp Tools Crypto — Landing Page

Landing page terpisah untuk paket **Crypto**. Tidak menyentuh folder `scalp-pro-landing`
(gold/forex).

## Isi folder

```
veltera-crypto-landing\
├─ index.html     halaman utama (HTML + CSS + JS jadi satu file)
└─ robots.txt
```

Tidak ada dependensi build. Cukup buka `index.html` di browser, atau upload foldernya
ke hosting statis (Vercel / Netlify / cPanel).

## Struktur halaman

| Urutan | Section | Anchor |
|---|---|---|
| 1 | Bar brand paling atas + promo countdown | — |
| 2 | Navbar (brand + menu + CTA) | — |
| 3 | Hero: **Scalping dan Swing di Crypto** | `#home` |
| 4 | Kenapa butuh build khusus (pip, spread, lot) | — |
| 5 | Dua ritme: Scalping M15 vs Swing H4 + tabel | `#ritme` |
| 6 | Isi paket (6 komponen) | `#paket` |
| 7 | Cara pasang (3 langkah + tabel file) | `#alur` |
| 8 | Materi (2 PDF) | `#materi` |
| 9 | Harga (3 paket) | `#harga` |
| 10 | FAQ (8 pertanyaan) | `#faq` |
| 11 | Form -> WhatsApp | `#daftar` |
| 12 | Footer + peringatan risiko | — |

## Yang perlu diedit sebelum dipakai

1. **Harga** — cari komentar `<!-- EDIT HARGA DI SINI -->` di dalam `<section id="harga">`.
   Angka saat ini: 999.000 / 1.399.000 / 3.000.000.
2. **Nomor WhatsApp admin** — variabel `ADMIN` di bagian `<script>` paling bawah.
   Saat ini `6285189117408`.
3. **Email** — di footer, `vipotcontrol@gmail.com`.
4. **Domain canonical & OG URL** — ganti `https://veltera-crypto.vercel.app/` di `<head>`
   setelah domain final diketahui.
5. **Tanggal promo** — countdown memakai `Date.UTC(2026, 11, 31, 16, 59, 59)`.

## Catatan desain

- Palet mengikuti brand: latar `#06080d`, aksen mint `#00e5a8`, emas `#f5c451`.
- Scalping = aksen mint, Swing = aksen emas, supaya dua ritme langsung terbaca.
- Font: Space Grotesk (judul) + Inter (isi), dari Google Fonts. Kalau offline,
  otomatis jatuh ke font sistem.
- Tanpa gambar eksternal: semua visual berupa SVG inline, jadi halaman tetap ringan
  dan tidak ada file gambar yang bisa gagal dimuat.
