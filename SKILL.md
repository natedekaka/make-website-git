---
name: make-website-git
description: >
  Buat website statis (personal/landing/portofolio/artikel pembelajaran) di-host di GitHub (repo publik, GitHub Actions build, GitHub Pages). Default: Astro (SSG, versi stabil) + Tailwind CSS v4; HTML/CSS/JS murni untuk situs sangat sederhana. Bukan untuk situs dengan login/database/komentar/CRUD dinamis (arahkan ke laravel-webapp). Trigger: buat website/situs/blog statis, GitHub Pages, artikel pembelajaran online, tiru gaya omarchy.org, landing page.

---

# Skill: Make Website Git (Statis di GitHub)

Skill ini membuat pekerjaan "buat website statis apa saja, terbit di
GitHub" menjadi prosedur yang konsisten dan **bisa berkembang**: workflow
inti tetap di file ini, detail teknis per topik tinggal di `references/`,
dan setiap situs referensi baru cukup ditambah satu kartu gaya di
`references/styles`.

Skill ini lahir dari kebutuhan guru Informatika SMA. Pemakai yang
berprofesi guru dapat memakai spesialisasi artikel pembelajaran
(kelas X–XII) di `references/learning-articles.md` — baca file itu bila
website-nya situs pembelajaran. Materi existing di mesin pengguna (bila
ada) adalah calon isi awal setelah dikonfirmasi pada intake; jangan
mengasumsikan path tertentu ada di mesin pengguna.

## Aturan keras

1. **Informasikan dulu, eksekusi kemudian.** Sebelum mengubah file apa
   pun untuk proyek website baru, sampaikan proposal singkat (tujuan,
   stack, struktur halaman, sumber konten) dan tunggu persetujuan atau
   koreksi pengguna. Pola "informasikan dulu jangan eksekusi" adalah
   preferensi tetap pemilik skill.
2. **Statis dulu.** Website di skill ini tidak punya backend runtime,
   database, atau CMS server. Konten = file di repo Git. Bila kebutuhan
   berubah menjadi dinamis (login/DB/komentar), berhenti dan arahkan ke
   skill `laravel-webapp`.
3. **Jangan menyalin merek/aset situs referensi mentah-mentah.** Tiru
   gaya, layout, dan tekniknya; logo, nama, teks, dan aset visual tetap
   milik pembuat aslinya.
4. **Bangun & verifikasi di laptop dulu**, baru push/deploy. Situs yang
   belum terverifikasi lokal tidak boleh langsung dipublikasikan.
5. **Bahasa tampilan situs = bahasa pengguna** (default Bahasa Indonesia
   untuk situs guru ini), kecuali diminta lain.

## Workflow wajib

### 1. Intake (bertanya sebelum coding)

Kumpulkan jawaban atas pertanyaan berikut; yang belum jelas, tanyakan —
jangan mengarang:

- Tujuan situs & siapa pengunjungnya (siswa, orang tua, publik umum)?
- Ada situs referensi gayanya? (URL / screenshot) — bila ada, baca
  `references/analyze-reference.md` dan kerjakan langkah 3.
- Topik/isi awalnya apa? Untuk situs pembelajaran: kelas & elemen
  kurikulum apa saja yang dicakup, kurikulum versi apa yang dipakai
  sekolah, materi existing apa yang bisa dipakai ulang (konversi, bukan
  tulis ulang dari nol)?
- Siapa yang akan menulis/menambah konten nantinya — pemilik saja
  (dibantu agent), atau orang lain juga? (Menentukan SOP posting di
  `references/learning-articles.md` dan `references/github-publishing.md`.)
- Nama situs, nama yang ditampilkan (pribadi/sekolah), username GitHub,
  nama repo, dan domain sendiri (opsional) atau cukup `*.github.io`?
- Bahasa situs dan bahasa konten.

### 2. Proposal & gerbang persetujuan

Sampaikan: pilihan stack (lihat `references/stacks.md`), daftar halaman/
section (pola section omarchy.org bisa dipinjam — lihat
`references/omarchy-style.md`), struktur folder konten, dan rencana
publishing GitHub (ringkas dari `references/github-publishing.md`).
Tunggu "eksekusi" dari pengguna sebelum membuat file proyek.

### 3. Analisis situs referensi (bila ada URL)

Ikuti `references/analyze-reference.md`: crawl HTML/CSS/font, deteksi
framework & cara kontennya diupdate, ekstrak design token (warna,
tipografi, spacing, radius), inventaris section & komponen, lalu tulis
hasilnya sebagai kartu gaya baru `references/styles/<slug>.md` memakai
format di `references/styles/README.md`, dan catat penambahannya di
`CHANGELOG.md` skill ini. Kartu gaya yang sudah ada: `omarchy.md`.

### 4. Scaffold proyek

- Default: **Astro (SSG, versi stabil) + Tailwind CSS v4 + TypeScript** di folder kerja
  pengguna (mis. `~/Work/<nama-situs>/` di mesin penulis; detail perintah &
  struktur di `references/stacks.md`). Interaktivitas seperlunya saja sebagai
  *islands* (tema, pencarian); sisanya HTML statis hasil build.
  *Baru*: gunakan **CSS nesting** dan (opsional) **container queries** di komponen
  Tailwind untuk layout yang lebih fleksibel tanpa framework tambahan.
- Pilihan ringan: **HTML/CSS/JS murni** (tanpa langkah build) bila isi
  situs sangat sederhana — tetap bisa di-deploy sebagai GitHub Pages
  dari folder.
- Buat folder konten sejak awal: `content/artikel/` untuk situs
  pembelajaran, `content/news/` untuk situs berita umum; aset di
  `public/`; file per artikel mengikuti template
  `templates/article-template.md`.

### 5. Bangun konten

- Terjemahkan kartu gaya terpilih menjadi token desain di CSS
  (variabel `--color-*`, skala tipografi, jarak/spacing halaman) —
  jangan mengarang warna di tengah jalan per komponen.
- Gunakan **CSS nesting** bawaan Astro/Tailwind v4 untuk hierarki selector
  yang lebih bersih — contoh: `.card { & .title { ... } }`.
- Tulis halaman per section mengikuti peta section di kartu gaya.
- Artikel pembelajaran: ikuti skema frontmatter & struktur isi di
  `references/learning-articles.md`, sertakan atribusi sumber.
- Pastikan setiap `image` di frontmatter menunjuk ke file yang benar-benar ada
  di `public/` (atau URL valid). Untuk SVG cover/diagram, validasi XML
  well-formed sebelum publish (contoh: `&` harus `&amp;`) — SVG bisa merespons
  200 tapi gagal dirender browser bila tidak valid.
- Daftarkan artikel dari koleksi file secara otomatis (listing, arsip
  per kelas/tag, RSS) — jangan menulis daftar artikel secara manual di
  HTML.
- **Fitur baru**: gunakan **native `aspect-ratio`** untuk gambar artikel
  dan **`object-fit: cover`** dalam CSS variabel, hindari CLS (Cumulative Layout Shift).
- **Fitur baru**: implementasikan **`prefers-reduced-motion`** sistemik di
  root `:root` untuk mematikan animasi yang tidak perlu di seluruh situs.

### 6. Verifikasi lokal

Jalankan checklist `references/qa-checklist.md` bagian lokal: build dan
dev server sukses, periksa desktop & mobile, tautan & gambar, judul/meta,
kontras & fokus keyboard, kode contoh bisa dijalankan bila ada. Perbaiki
sampai bersih sebelum lanjut.

Catatan praktis:
- Jika menambah konten/aset baru saat dev server jalan lalu tidak muncul,
  restart `npm run dev` dan hard refresh browser.
- Validasi SVG cover/diagram (XML well-formed) sebelum menganggap gambar "rusak
  di CSS"; server bisa mengirim `image/svg+xml` 200 tetapi browser menolak SVG
  yang tidak valid.

*Penambahan baru di checklist:* verifikasi **container queries** aktif jika
komponen menggunakan `container-type: inline-size`; cek **focus-visible**
styling di semua tautan dan tombol interaktif.

### 7. Publikasi ke GitHub

Ikuti `references/github-publishing.md`: buat repo (nama
`<username>.github.io` untuk situs pribadi di root domain, atau nama
bebas untuk situs proyek), pasang workflow GitHub Actions `pages.yml`
(bangun → upload artifact → deploy ke GitHub Pages), push branch utama,
aktifkan Pages dengan Source = GitHub Actions. Domain sendiri via
Cloudflare bersifat opsional (DNS → GitHub Pages).

*Catatan kompatibilitas*: workflow ini diuji di Node 24 (LTS modern) dan
deploy target `ubuntu-latest`. Hasil build HTML statis tidak bergantung
versi Node persis di production — cukup pastikan `package.json`
menggunakan caret range yang kompatibel.

### 8. Verifikasi live & serah terima

- Buka URL live, cocokkan dengan checklist `references/qa-checklist.md`
  bagian live.
- Laporkan ke pengguna: URL situs, isi repo, cara posting artikel baru
  (tambah satu file `.md` + push), dan cara rollback (revert commit).
- Catat pelajaran baru ke file referensi yang relevan + `CHANGELOG.md`
  skill pada sesi yang sama. Skill ini tumbuh lewat catatan, bukan ingatan
  agent.

## Fitur Unggulan (Ditambahkan pada v2)

### CSS Modern: Nesting & Container Queries

- **CSS Nesting** (sekarang baku di Tailwind CSS v4 dan Astro): komponen
  boleh menulis selector bersarang seperti `.card { & img { ... } }`.
  Hasil build akan di-transpile ke CSS umum yang kompatibel browser.
- **Container Queries**: tambahkan `container-type: inline-size` di root
  dan gunakan `@container` di komponen untuk tata letak yang responsif
  berdasarkan lebar komponen, bukan viewport penuh. *Catatan:* container
  queries membutuhkan pengaturan `Astro --experimental-flag` atau
  konfigurasi/tooling tertentu; dalam praktiknya
  disarankan untuk design yang mobile-first sederhana jika container
  queries belum aktif di environment build.

### Layout & Tampilan Tema

- **Sub-grid**: gunakan `grid: subgrid` pada child container untuk melanjutkan
  tata letak induk tanpa membuat gap berbelok. *Digunakan pada section
  grid di halaman beranda situs pembelajaran.*
- **Aspect-ratio nativa**: gambar artikel gunakan `aspect-ratio: 16 / 9` di
  variabel CSS, ditambah `object-fit: cover` untuk crop yang konsisten.
  Hindari library berat untuk hitungan proporsi gambar.
- **Sistem tema dinamis**: selain mode terang/gelap berdasarkan
  `prefers-color-scheme`, tambahkan tombol/manual toggle yang menyimpan
  pilihan ke `localStorage` kunci `site-theme` dan menerapkan melalui
  variabel CSS `--color-bg`, `--color-text` di seluruh komponen. *Ini
  menggantikan pendekatan statis 22 tema tetap dari omarchy.org ke
  sistem toggle yang lebih fleksibel.*

### Kode & Performansi

- **Native import map**: proyek Astro modern dapat menambahkan `<script type="importmap">`
  di `head` untuk manajemen modulen JS yang lebih jelas tanpa bundler
  kompleks.
- **Core Web Vitals monitoring**: build menghasilkan `performance.json`
  ringkasan (LCP, CLS, FID) via Astro analytics bawaan — periksa output
  build lalu tuangkan laporan ke `references/qa-checklist.md` bagian SEO.
- **Gambar WebP/AVIF**: Astro otomatis mengubah `<img>` ke format modern
  dengan fallback ke JPEG/PNG untuk browser lama; gunakan `placeholder`
  dan `loading="lazy"` bawaan Astro.

## Pertumbuhan skill (sengaja dirancang sejak v1, diperbarui v2)

- **Gaya baru** = satu file `references/styles/<slug>.md` + satu baris di
  `references/styles/README.md` + entri `CHANGELOG.md`. Workflow inti
  tidak diubah.
- **Topik teknis baru** (mis. kuis interaktif statis, i18n dasar, container
  queries) = satu file baru di `references/` + tautan dari `SKILL.md`.
- **Template starter** dan **script crawl otomatis** direncanakan
  sebagai fase 2; selama belum ada, agent memakai perintah scaffold resmi
  (`npm create astro@latest`, dst.) sesuai `references/stacks.md`.
- **Fitur unggulan v2** (CSS nesting, container queries, tema toggle,
  aspect-ratio native, import map) hanya diaktifkan bila stack dipilih
  Astro + Tailwind v4; mode HTML murni tetap menggunakan CSS standar tanpa
  fitur bersarang modern.

## Referensi Lain

- `references/stacks.md` — matriks pilihan stack & panduan Astro+Tailwind terbaru
- `references/omarchy-style.md` — anatomy omarchy.org dari repo publiknya
- `references/analyze-reference.md` — SOP membedah situs referensi apa pun
- `references/styles/` — kartu gaya per situs referensi (format baku + kartu `omarchy`)
- `references/learning-articles.md` — skema artikel pembelajaran, taksonomi kelas × topik, SOP posting
- `references/github-publishing.md` — repo, workflow `pages.yml`, GitHub Pages, domain opsional, rollback
- `references/qa-checklist.md` — checklist verifikasi lokal & live (terbaru v2)
- `templates/article-template.md` — kerangka satu artikel pembelajaran
- `CHANGELOG.md` — catatan versi & rencana masa depan