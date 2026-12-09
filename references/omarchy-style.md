# Anatomi omarchy.org — hasil verifikasi langsung

Sumber kebenaran: situs live `https://omarchy.org/` dan repo publiknya
`github.com/omacom/omarchy-site` (branch default `master`), diperiksa
2026-12-09. Artikel redesign di situs itu sendiri menaut ke repo tersebut
sebagai "the site repository".

## Model situs: statis, konten = file Git

Tidak ada backend aplikasi, database, atau CMS runtime. Alurnya:

```
push ke master (repo omarchy-site)
  → GitHub Actions: lint, typecheck, test,
    bin/build-news (Ruby + kramdown GFM), npm run build (Astro),
    npm run parity (cek paritas bahasa)
  → artifact dist/client di-upload, deploy ke GitHub Pages
  → di depan GitHub Pages ada Cloudflare (hosting + CDN, domain kustom)
  → pengunjung menerima HTML statis dari Cloudflare (cf-cache-status: HIT)
```

Footer situs menuliskan persis itu: "Hosting by Cloudflare", "Compute by
DigitalOcean" (runner CI-nya memakai profil Namespace — detail kecil
yang tidak perlu ditiru).

## Konten berita: satu file Markdown per artikel

- Path: `content/news/<YYYY>/<MM>/<slug>.md`; gambar artikel sefolder
  (`.webp`/`.png`).
- Frontmatter YAML: `title`, `date`, `author`, `author_url`,
  `description`. Itu saja yang dibutuhkan untuk listing, halaman
  artikel, dan RSS (`dc:creator` di RSS berasal dari `author`).
- URL publik terbentuk dari struktur folder: `/news/2026/12/<slug>/`.
- Listing `/news/`, section "What's been happening" di beranda, dan
  file `/news/rss.xml` semuanya **digenerate saat build** dari koleksi
  file yang sama — tidak ada daftar yang dirawat manual.
- Terjemahan berita ditangani workflow `translate-news.yml`; situs
  diluncurkan dalam 29 bahasa dengan subdomain per bahasa/domain lokal.

## Data yang diperbarui otomatis (bot terjadwal)

- `refresh-content.yml` (cron tiap 6 jam, menit ke-17): mengambil
  katalog plugin dari repo marketplace, versi rilis dari repo OS,
  katalog installer Mac bertanda tangan, dan angka (stars GitHub,
  unduhan ISO) dari GitHub API — lalu **commit hasilnya kembali ke
  repo** dan secara eksplisit memicu deploy (commit dengan token
  workflow tidak memicu workflow lain di GitHub, itu sebabnya ada
  langkah dispatch eksplisit).
- `refresh-manual.yml` me-regenerasi manual dari repo OS;
  `sync-workstations.yml` menyinkronkan halaman workstation.
- Sisanya (tema, tim, patron) adalah file data di repo yang diedit
  kontributor lewat commit/PR.

Pola yang layak ditiru: **data eksternal disinkronkan bot ke dalam repo,
lalu situs di-build ulang** — situs tetap statis, data tetap segar.

## Frontend: Astro + Tailwind + islands

- **Astro** (SSG): bukti `data-astro-*`, folder `_astro/`, ClientRouter
  dengan View Transitions (navigasi tanpa reload penuh).
- **Tailwind CSS**: utility classes (`max-w-6xl`, `backdrop-blur-lg`,
  `min-h-dvh`) dan variabel internal `--tw-*` pada CSS hasil build.
- **Islands architecture**: komponen interaktif hadir sebagai island
  terpisah dan di-hydrate di browser — `SiteHeader`, `HomePage`,
  `ThemePicker`, `SearchPalette`, `SiteFooter`, `MusicControl`,
  `PixelSnap`. Halaman selebihnya HTML statis tanpa JS.
- **Font**: Geist (sans) + JetBrains Mono, di-preload sebagai woff2
  subset latin.
- **Analitik**: Plausible (script eksternal, tanpa cookie) — situsnya
  sendiri tidak mengumpulkan data pengunjung.
- **SEO lengkap**: Open Graph + Twitter card, canonical, RSS alternate,
  dan `hreflang` untuk puluhan locale/subdomain.

## Sistem tema (ciri khas terkuat)

- Situs "memakai tema" Omarchy itu sendiri: 22 tema (catppuccin,
  catppuccin-latte, ethereal, everforest, flexoki-light, gruvbox,
  hackerman, kanagawa, last-horizon, lumon, lupine, matte-black, miasma,
  nord, osaka-jade, retro-82, ristretto, rose-pine, solitude,
  tokyo-night [default], vantablack, white).
- Pilihan disimpan di `localStorage` kunci `omarchy-site-theme`,
  diterapkan lewat variabel CSS (`--color-bg`, `--color-primary`,
  `--t-field-*`, …) sehingga satu klik mengganti seluruh permukaan
  situs; tombol "T" memutar tema.
- Kelas utilitas semantik situsnya (`bg-surface`, `text-text-secondary`,
  `border-border-subtle`, `bg-primary`) adalah pola yang baik: komponen
  memakai token semantik, bukan warna mentah.

## Struktur beranda (pola section yang bisa dipinjam)

Hero + CTA → manifesto/about berisi kutipan pendiri → grid video →
kartu instalasi per platform (`#install`) → showcase plugin (`#plugins`,
data ter-build dari katalog) → section agent (`#agents`) → pemilih tema
(`#themes`) → developer (`#developers`) → gaming → Windows VM → berita
terbaru (`#news`) → angka (`#figures`) → testimoni (`#voices`) →
tim (`#teams`) → patron → meetup → komunitas → footer besar
multi-kolom + daftar semua bahasa. Setiap section punya anchor pendek
yang stabil dan dipakai tautan header/footer.

## Yang boleh ditiru / yang tidak

Boleh: SSG Astro + Tailwind, islands seperlunya, token tema semantik,
konten Markdown di Git, bot refresh terjadwal, RSS ter-generate,
pola section editorial, GitHub Actions → Pages → Cloudflare.

Tidak boleh disalin mentah: logo/wordmark Omarchy, nama dan palet tema
resminya, teks artikel, foto orang, dan aset brand. Ambil *tekniknya*,
bangun identitas visual sendiri.
