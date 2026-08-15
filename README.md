# Demo Bisnis Klinik — Landing Page Klinik Gigi

> **⚠️ Ini demo desain. Bisnisnya tidak ada.**
>
> "Padma Dental Studio" adalah klinik fiktif yang dibuat untuk keperluan latihan
> dan portfolio. **Tidak ada klinik dengan nama ini.** Jangan menghubungi nomor
> mana pun di halaman ini, dan jangan memperlakukan isinya sebagai informasi
> kesehatan.

Landing page satu halaman untuk klinik gigi, dibuat sebagai studi desain oleh
[fedweb](https://github.com/Fed-Web). Fokusnya pada satu pertanyaan: bagaimana
membuat halaman klinik gigi yang tidak terlihat seperti template, tanpa
kehilangan kesan bersih yang wajib dimiliki fasilitas kesehatan.

## Apa yang palsu di halaman ini

Semuanya. Ini penting untuk dinyatakan terang-terangan karena halaman ini
menyerupai situs layanan kesehatan sungguhan:

| Elemen | Status |
|---|---|
| Nama klinik, alamat, nomor telepon, WhatsApp | Fiktif / placeholder |
| Harga layanan | Angka karangan, bukan tarif riil |
| "Sejak 2016", "4.100+ pasien" | Angka karangan |
| Foto dokter | Foto stok. Bukan dokter gigi, dan bukan orang yang berpraktik di klinik mana pun |
| Nomor STR | Placeholder `[NOMOR]`, sengaja tidak diisi |
| Testimoni pasien | Karangan. Foto avatar adalah foto stok |
| Foto sebelum/sesudah | **Bukan pasangan asli.** Dua foto stok berbeda yang ditaruh bersebelahan. Tidak menggambarkan hasil perawatan siapa pun |
| Peta | Menunjuk area Kebayoran Baru secara umum, bukan lokasi klinik |

Kalau kamu memakai repo ini sebagai titik awal untuk klinik sungguhan: seluruh
baris di tabel di atas wajib diganti dengan data asli, dan foto sebelum/sesudah
wajib berasal dari dokumentasi kasus klinik itu sendiri disertai izin tertulis
pasien. Menampilkan hasil perawatan yang tidak pernah terjadi adalah masalah
hukum, bukan sekadar masalah etika.

## Menjalankan

Tidak ada proses build. Buka `index.html` langsung di browser.

```
index.html          versi final — putih + navy
index-hijau.html    varian palet hijau, disimpan sebagai pembanding
img/                foto (JPEG)
```

## Catatan teknis

- HTML statis satu file, Tailwind lewat Play CDN. **Play CDN tidak untuk
  produksi** — ada flash of unstyled content dan ~400 KB JavaScript. Untuk
  dipakai sungguhan, port ke Astro atau build Tailwind secara proper.
- Font: [Fraunces](https://fonts.google.com/specimen/Fraunces) (display, sumbu
  `SOFT`/`WONK` disetel ke 0 supaya tegas) + [Plus Jakarta
  Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) (teks).
- Setiap `<img>` punya `width`/`height` eksplisit dan rasio dikunci lewat
  `aspect-*`, jadi tidak ada layout shift. Hero pakai `preload` +
  `fetchpriority="high"`.
- Kontras warna sudah dicek terhadap WCAG AA.
- Gambar masih JPEG. Konversi ke WebP/AVIF sebaiknya dilakukan di tahap build.
- SEO: satu `<h1>`, meta title/description, Open Graph, Twitter Card, canonical,
  dan structured data `schema.org/Dentist`. `sitemap.xml` dan `robots.txt` belum
  ada karena baru relevan saat deploy.

## Kredit foto

Seluruh foto dari [Pexels](https://www.pexels.com), dipakai di bawah
[lisensi Pexels](https://www.pexels.com/license/) (bebas dipakai, atribusi tidak
diwajibkan — dicantumkan di sini supaya mudah dilacak dan diganti).

ID foto: `6812453`, `4270095`, `9062525`, `15752232`, `32254658`, `32254667`,
`15073697`, `12474261`, `6502742`, `7479536`, `6627526`, `12216245`, `8459997`,
`8459996`, `17247995`, `3794145`, `7298650`.

Setiap foto dapat dibuka di `https://www.pexels.com/photo/<id>/`.

## Lisensi

Kode bebas dipakai. Foto tunduk pada lisensi Pexels.
