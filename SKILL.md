---
name: make-website-git
description: >
  Panduan membuat website statis (personal, landing page, portofolio, situs
  artikel pembelajaran) yang di-hosting di GitHub — repo publik,
  GitHub Actions membangun situsnya, GitHub Pages menyajikannya, konten
  berupa file Markdown di repo (pola omarchy.org). Default stack Astro +
  Tailwind CSS (SSG, islands seperlunya); HTML/CSS/JS murni bila situsnya
  sangat sederhana. Gunakan bila pengguna meminta: membuat website, website
  pribadi/blog guru, artikel pembelajaran yang dipublish online, landing
  page, "tirukan tampilan website X" (mis. omarchy.org), deploy ke GitHub
  Pages, atau posting artikel via file. Batas tegas: bila situs butuh
  login, database, komentar, presensi, atau CRUD multi-pengguna, arahkan ke
  skill laravel-webapp — jangan dibangun di skill ini. Triggers: buat
  website, bikin situs, website pribadi, blog statis, GitHub Pages,
  artikel pembelajaran online, tiru gaya omarchy.org, landing page.
---

# Skill: Make Website Git (Statis di GitHub)

Skill ini membuat pekerjaan "buat website statis apa saja, terbit di
GitHub" menjadi prosedur yang konsisten dan **bisa berkembang**: workflow
inti tetap di file ini, detail teknis per topik tinggal di `references/`,
dan setiap situs referensi baru cukup ditambah satu kartu gaya di
`references/styles/`.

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

- Default: **Astro + Tailwind CSS + TypeScript** di folder kerja
  pengguna (mis. `~/Work/<nama-situs>/` di mesin penulis; detail perintah & struktur di
  `references/stacks.md`). Interaktivitas seperlunya saja sebagai
  *islands* (tema, pencarian); sisanya HTML statis hasil build.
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
- Tulis halaman per section mengikuti peta section di kartu gaya.
- Artikel pembelajaran: ikuti skema frontmatter & struktur isi di
  `references/learning-articles.md`, sertakan atribusi sumber.
- Daftarkan artikel dari koleksi file secara otomatis (listing, arsip
  per kelas/tag, RSS) — jangan menulis daftar artikel secara manual di
  HTML.

### 6. Verifikasi lokal

Jalankan checklist `references/qa-checklist.md` bagian lokal: build dan
dev server sukses, periksa desktop & mobile, tautan & gambar, judul/meta,
kontras & fokus keyboard, kode contoh bisa dijalankan bila ada. Perbaiki
sampai bersih sebelum lanjut.

### 7. Publikasi ke GitHub

Ikuti `references/github-publishing.md`: buat repo (nama
`<username>.github.io` untuk situs pribadi di root domain, atau nama
bebas untuk situs proyek), pasang workflow GitHub Actions `pages.yml`
(bangun → upload artifact → deploy ke GitHub Pages), push branch utama,
aktifkan Pages dengan Source = GitHub Actions. Domain sendiri via
Cloudflare bersifat opsional (DNS → GitHub Pages).

### 8. Verifikasi live & serah terima

- Buka URL live, cocokkan dengan checklist `references/qa-checklist.md`
  bagian live.
- Laporkan ke pengguna: URL situs, isi repo, cara posting artikel baru
  (tambah satu file `.md` + push), dan cara rollback (revert commit).
- Catat pelajaran baru ke file referensi yang relevan + `CHANGELOG.md`
  pada sesi yang sama. Skill ini tumbuh lewat catatan, bukan ingatan
  agent.

## Pertumbuhan skill (sengaja dirancang sejak v1)

- **Gaya baru** = satu file `references/styles/<slug>.md` + satu baris di
  `references/styles/README.md` + entri `CHANGELOG.md`. Workflow inti
  tidak diubah.
- **Topik teknis baru** (mis. kuis interaktif statis, analitik,
  i18n) = satu file baru di `references/` + tautan dari `SKILL.md`.
- **Template starter** dan **script crawl otomatis** direncanakan
  sebagai fase 2 (lihat `CHANGELOG.md`); selama belum ada, agent memakai
  perintah scaffold resmi (`npm create astro@latest`, dst.) sesuai
  `references/stacks.md`.
