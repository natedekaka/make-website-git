# Matriks Pilihan Stack

Dipakai pada langkah 2 & 4 workflow. Prinsip: pilih stack paling
sederhana yang memenuhi kebutuhan yang dinyatakan pengguna pada intake —
bukan yang paling baru.

## Ringkasan keputusan

| Stack | Pakai bila | Hosting target | Catatan |
|---|---|---|---|
| **Astro (SSG, stabil) + Tailwind CSS v4** ⭐ default | Landing/situs artikel/blog yang "hidup": konten dari file Markdown, banyak halaman, perlu pencarian/tema interaktif | GitHub Pages via GitHub Actions build | Persis pola omarchy.org; konten dibaca saat build, hasil akhir HTML statis; fitur v2: CSS nesting, container queries (jika aktif), tema toggle, aspect-ratio native |
| **HTML/CSS/JS murni** | Situs sangat sederhana (1–3 halaman, tanpa artikel dari file), atau menghindari Node sama sekali | GitHub Pages langsung dari folder/branch | Tanpa build step; artikel dikelola manual di HTML — cepat lelah untuk blog |
| Next.js / React penuh | Aplikasi web kompleks di sisi klien (state berat, routing aplikasi) | Perlu pertimbangan khusus | Overkill untuk landing/artikel; jangan dipilih hanya karena "modern" |
| Laravel + Blade | Butuh login, database, komentar, presensi, CRUD multi-pengguna | Server pengguna — **bukan** skill ini | Dikerjakan skill backend seperti `laravel-webapp` bila tersedia di mesin pengguna; di sini cukup arahkan |

## Mode default: Astro (SSG) + Tailwind CSS v4 (pola omarchy.org)

Alasan default ini dipegang: keluaran build-nya HTML statis murni
(cepat, aman, murah — cocok GitHub Pages), kontennya file Markdown di
Git (cocok untuk artikel pembelajaran & bantuan agent), dan
interaktivitas ditambahkan sebagai islands hanya di bagian yang perlu.

*Fitur v2:* CSS nesting (*biasanya* aktif otomatis di Tailwind CSS v4),
container queries (jika diaktifkan via `container-type` di root), sistem
tema toggle dengan `localStorage`, dan gambar dengan `aspect-ratio` native.

### Menyiapkan proyek (ringkas, versi resmi)

```bash
# di folder kerja pilihan pengguna (contoh di mesin penulis: ~/Work)
cd ~/Work
npm create astro@latest <nama-situs>   # pilih TypeScript, template kosong/blog
cd <nama-situs>
npx astro add tailwind                 # Tailwind CSS v4 via integrasi resmi
npm install                            # dependensi lokal
npm run dev                            # pratinjau lokal
npm run build                          # hasil statis di dist/
```

Periksa `node -v` di mesin pengguna (butuh Node LTS modern — versi 24 seperti pola omarchy.org); CI GitHub memakai Node 24 — hasil build statisnya tidak bergantung pada versi persis itu.

### Struktur konten yang disiapkan sejak scaffold

```
<nama-situs>/
├── content/
│   ├── artikel/<YYYY>/<MM>/<slug>.md    (situs pembelajaran)
│   └── news/<YYYY>/<MM>/<slug>.md       (situs berita umum)
├── public/            aset statis: gambar per artikel boleh di folder
│                      yang sama dengan artikelnya
├── src/
│   ├── pages/         rute: index, artikel/[...slug], arsip per kelas/tag
│   ├── layouts/       layout dasar (header/footer/tema)
│   ├── components/    komponen statis + islands interaktif
│   └── styles/        token desain (variabel CSS) + Tailwind
      ├── variables.css    variabel semantik: --color-bg, --color-text,
                              --color-accent, --color-border, skala tipografi
      └── theme-toggle.css logika toggle tema terang/gelap (opsional)
└── .github/workflows/pages.yml
```

### Pedoman teknis mode Astro + Tailwind

- **Token dulu**: definisikan variabel CSS semantik
  (`--color-bg`, `--color-surface`, `--color-text`,
  `--color-text-secondary`, `--color-border`, `--color-accent`) dan satu
  sakelar tema (terang/gelap; sistem toggle via `localStorage` kunci
  `site-theme`). Komponen memakai token, bukan hex mentah.
- **CSS Nesting**: gunakan selector bersarang `.card { & .title { ... } }`
  di komponen Tailwind/TypeScript — build akan di-transpile ke CSS umum
  yang kompatibel semua browser modern.
- **Container Queries** (opsional): tambahkan `container-type: inline-size`
  di root `:root` jika ingin komponen responsif berdasarkan lebar komponen.
  Gunakan `@container` di stylesheet untuk aturan yang tergantung konteks.
  *Catatan:* fitur ini sebagian bergantung pada pengaturan build Astro;
  jika belum aktif, tetap gunakan desain mobile-first standar.
- **Islands seperlunya**: pencarian artikel (disarankan Pagefind —
  indeks situs statis, murni client-side), pemilih tema, kuis latihan.
  Sisanya render statis; JS hanya dimuat untuk island yang hadir.
- **Kode contoh**: manfaatkan highlighting bawaan Astro (Shiki) untuk
  blok Python dsb.; uji setiap cuplikan kode dari artikel.
- **Feed & SEO**: generate `rss.xml`, `sitemap.xml`, meta
  Open Graph/Twitter, dan judul/deskripsi unik per artikel — murah saat
  build, mahal bila ditambal kemudian.
- **Gambar**: WebP, dimensi eksplisit (hindari CLS), `alt` bermakna
  untuk diagram; gambar artikel berdampingan dengan file artikelnya.
  Gunakan `aspect-ratio: 16 / 9` di variabel CSS + `object-fit: cover`.
- **prefers-reduced-motion**: definisikan di root `:root { -- ReducedMotion: reduce; }`
  lalu gunakan `@media (prefers-reduced-motion: reduce) { ... }` untuk
  mematikan animasi non-essential. Sistem ini terintegrasi ke seluruh
  komponen melalui variabel CSS.
- **i18n**: hanya bila diminta eksplisit (omarchy.org melakukannya
  dengan 29 situs bahasa — itu proyek tersendiri, bukan v1).
- **Import Map**: Astro modern dapat menambah `<script type="importmap">` di `head`
  untuk manajemen modulen JS yang lebih jelas.

## Mode ringan: HTML/CSS/JS murni

Dipilih bila situs hanya beberapa halaman dan hampir tidak berubah.
Strukturnya cukup folder yang di-commit apa adanya; GitHub Pages
menyajikan langsung (`Deploy from a branch`). Peringatan yang wajib
disampaikan pada proposal: menambah artikel berarti mengedit HTML secara
manual — untuk situs artikel pembelajaran, mode ini hampir selalu
kalah oleh Astro.

## Batas yang dijaga

Apa pun stack-nya, keluaran akhir skill ini adalah **situs statis yang
di-hosting GitHub** (Pages, dengan Cloudflare opsional di depan untuk
domain sendiri). Kebutuhan di luar itu diserahkan ke `laravel-webapp`
dengan penjelasan singkat kepada pengguna, bukan diam-diam dipaksakan.