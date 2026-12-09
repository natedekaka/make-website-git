# Kartu Gaya: Omarchy (omarchy)

- Situs: https://omarchy.org/
- Tanggal bedah: 2026-12-09, dibedah dari: HTML live + repo publik
  `github.com/omacom/omarchy-site`
- Stack terdeteksi: Astro (SSG) + Tailwind CSS; hosting GitHub Pages
  di balik Cloudflare; analitik Plausible. Bedah teknis penuh:
  `../omarchy-style.md`

## Palet & token

- Tema default Tokyo Night (`#1a1b26`); 22 tema total diganti lewat
  variabel CSS semantik (`--color-bg`, `--color-surface`, `--color-primary`,
  `--color-text`, `--color-text-secondary`, `--color-border-*`,
  `--t-field-*` untuk gradasi logo).
- Pilihan tema tersimpan di `localStorage` (`omarchy-site-theme`);
  komponen memakai token semantik, bukan warna mentah.

## Tipografi

- Geist (sans untuk UI/teks) + JetBrains Mono (mono), subset latin
  di-preload sebagai woff2 self-host.

## Layout & pola section

- Kontainer konten `max-w-6xl`, halaman editorial panjang per section
  dengan anchor pendek stabil (`#install`, `#plugins`, `#themes`,
  `#news`, …).
- Urutan beranda: hero → manifesto/kutipan pendiri → video → instalasi
  → plugin → agent → tema → developer → gaming → Windows → berita →
  angka → testimoni → tim → patron → meetup → komunitas → footer besar.

## Komponen khas

- Header sticky dengan blur progresif; pemilih tema (grid titik warna,
  shortcut `T` untuk memutar tema); pemilih bahasa (globe);
  `SearchPalette` (pencarian ⌘K di sisi klien); kontrol musik mini;
  kartu katalog dengan bintang & thumbnail; efek pixel-grid/etch saat
  halaman dimuat (dihormati untuk `prefers-reduced-motion`).

## Animasi & mikro-interaksi

- Astro View Transitions (swap halaman tanpa reload), transisi hover
  singkat ±150 ms, `active:scale-[0.96]` pada tombol, fokus terlihat
  jelas (`focus-visible:outline-ring`) di semua elemen interaktif.

## Model konten & cara update

- Semua konten adalah file di repo Git: berita = Markdown di
  `content/news/<YYYY>/<MM>/<slug>.md` (frontmatter title/date/author/
  description), data katalog di-refresh bot tiap 6 jam lalu commit
  kembali. Push ke `master` → GitHub Actions membangun → GitHub Pages →
  Cloudflare. Tidak ada CMS/database. RSS digenerate saat build.

## Adaptasi untuk situs kita

- Diambil: SSG Astro + Tailwind, token tema semantik (versi sederhana:
  terang/gelap + satu aksen khas guru), section editorial ber-anchor,
  komponen interaktif sebagai islands, konten Markdown di Git, RSS
  ter-generate, bot refresh bila kelak ada data eksternal.
- Tidak disalin: logo/wordmark Omarchy, 22 nama+palet tema resminya,
  teks dan foto situsnya. Identitas visual situs guru dibangun sendiri
  di atas teknik yang sama.
