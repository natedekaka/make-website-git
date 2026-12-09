# Matriks Pilihan Stack

Dipakai pada langkah 2 & 4 workflow. Prinsip: pilih stack paling
sederhana yang memenuhi kebutuhan yang dinyatakan pengguna pada intake —
bukan yang paling baru.

## Ringkasan keputusan

| Stack | Pakai bila | Hosting target | Catatan |
|---|---|---|---|
| **Astro + Tailwind CSS** ⭐ default | Landing/situs artikel/blog yang "hidup": konten dari file Markdown, banyak halaman, perlu pencarian/tema interaktif | GitHub Pages via GitHub Actions build | Persis pola omarchy.org; konten dibaca saat build, hasil akhir HTML statis |
| **HTML/CSS/JS murni** | Situs sangat sederhana (1–3 halaman, tanpa artikel dari file), atau menghindari Node sama sekali | GitHub Pages langsung dari folder/branch | Tanpa build step; artikel dikelola manual di HTML — cepat lelah untuk blog |
| Next.js / React penuh | Aplikasi web kompleks di sisi klien (state berat, routing aplikasi) | Perlu pertimbangan khusus | Overkill untuk landing/artikel; jangan dipilih hanya karena "modern" |
| Laravel + Blade | Butuh login, database, komentar, presensi, CRUD multi-pengguna | Server pengguna — **bukan** skill ini | Dikerjakan skill backend seperti `laravel-webapp` bila tersedia di mesin pengguna; di sini cukup arahkan |

## Mode default: Astro + Tailwind (pola omarchy.org)

Alasan default ini dipegang: keluaran build-nya HTML statis murni
(cepat, aman, murah — cocok GitHub Pages), kontennya file Markdown di
Git (cocok untuk artikel pembelajaran & bantuan agent), dan
interaktivitas ditambahkan sebagai islands hanya di bagian yang perlu.

### Menyiapkan proyek (ringkas, versi perintah resmi)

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

Periksa `node -v` di mesin pengguna (butuh Node LTS modern); CI GitHub
memakai Node 24 seperti pola omarchy.org — hasil build statisnya tidak
bergantung pada versi persis itu.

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
└── .github/workflows/pages.yml
```

### Pedoman teknis mode Astro

- **Token dulu**: definisikan variabel CSS semantik
  (`--color-bg`, `--color-surface`, `--color-text`,
  `--color-text-secondary`, `--color-border`, `--color-accent`) dan satu
  sakelar tema (terang/gelap; banyak tema ala omarchy hanya bila
  eksplisit diminta). Komponen memakai token, bukan hex mentah.
- **Islands seperlunya**: pencarian artikel (disarankan Pagefind —
  indeks situs statis, murni client-side), pemilih tema, kuis latihan.
  Sisanya render statis; JS hanya dimuat untuk island yang hadir.
- **Kode contoh**: manfaatkan highlighting bawaan Astro (Shiki) untuk
  blok Python dsb.; uji setiap cuplikan kode dari artikel.
- **Feed & SEO**: generate `rss.xml`, `sitemap.xml`, meta
  Open Graph/Twitter, dan judul/deskripsi unik per artikel sejak v1 —
  murah saat build, mahal bila ditambal kemudian.
- **Gambar**: WebP, dimensi eksplisit (hindari CLS), `alt` bermakna
  untuk diagram; gambar artikel berdampingan dengan file artikelnya.
- **i18n**: hanya bila diminta eksplisit (omarchy.org melakukannya
  dengan 29 situs bahasa — itu proyek tersendiri, bukan v1).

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
