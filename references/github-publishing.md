# Publikasi ke GitHub (Pages, Actions, Domain)

Dipakai pada langkah 7–8 workflow. Pola dasar meniru omarchy.org
(`omacom/omarchy-site`, workflow `pages.yml`): push → GitHub Actions
membangun → artifact di-deploy ke GitHub Pages → (opsional) Cloudflare
di depan untuk domain sendiri. Versi di file ini adalah versi sederhana
satu situs, bukan mesin multi-bahasa milik omarchy.org.

## 1. Nama repo

| Jenis | Nama repo | URL hasil |
|---|---|---|
| Situs pribadi pemilik (satu orang) | `<username>.github.io` | `https://<username>.github.io/` |
| Situs proyek/terpisah | nama bebas, mis. `website-informatika` | `https://<username>.github.io/<repo>/` |

Untuk situs pribadi perorangan, pilihan naturalnya repo
`<username>.github.io` — satu repo pribadi untuk semua artikelnya.
Username GitHub pengguna **wajib ditanyakan** pada intake; jangan
mengarang.

## 2. Isi repo minimal

```
.github/workflows/pages.yml
.gitignore            node_modules/, dist/, .astro/
content/  src/  public/  astro.config.*  package.json  README.md
```

`README.md` repo: judul situs, cara menjalankan lokal
(`npm install; npm run dev`), cara posting artikel (tautkan SOP), dan
URL live. Repo publik adalah prasyarat GitHub Pages gratis.

## 3. Workflow `pages.yml` (mode Astro)

Simpanan siap salin yang diadaptasi dari pola omarchy.org (disederhanakan
: satu bahasa, tanpa langkah Ruby/paritas):

```yaml
name: Check and deploy site

on:
  push:
    branches: [master]
  pull_request:
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: pages-${{ github.ref }}
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run build
      - uses: actions/upload-pages-artifact@v5
        if: github.event_name != 'pull_request'
        with:
          path: dist
          include-hidden-files: true

  deploy:
    if: github.event_name != 'pull_request'
    needs: build
    runs-on: ubuntu-latest
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - id: deployment
        uses: actions/deploy-pages@v5
```

Sesuaikan folder hasil build dengan konfigurasi Astro proyek (`dist/`
default), dan bila repo memakai branch `main`, ubah daftar trigger
push-nya. PR hanya menjalankan build (cek), tidak men-deploy.

## 4. Mode tanpa build (HTML murni)

Pages ← Settings → Source: **Deploy from a branch**, pilih branch dan
folder (`/ (root)` atau `/docs`). Tidak ada workflow; push langsung
tayang. Hanya untuk mode HTML murni di `stacks.md`.

## 5. Mengaktifkan Pages

Settings → Pages → Build and deployment → Source: **GitHub Actions**
(mode Astro). Deploy pertama berjalan saat push pertama ke branch
utama; alamat live muncul di tab environment `github-pages` dan di
Settings → Pages. HTTPS dipaksakan GitHub (Enforce HTTPS) — jangan
dimatikan.

## 6. Domain sendiri via Cloudflare (opsional)

Hanya bila pemilik punya domain:

1. Di repo: Settings → Pages → Custom domain: isi domain, simpan,
   tunggu verifikasi DNS.
2. Di Cloudflare (DNS): buat record `CNAME` dari `@`/subdomain ke
   `<username>.github.io`, proxy **dimatikan (DNS only, awan abu-abu)**
   agar sertifikat & routing Pages bekerja apa adanya — persis pola
   omarchy.org yang menaruh Cloudflare di depan GitHub Pages.
   (Bila proxy dinyalakan kelak, SSL mode Cloudflare wajib Full/Strict
   dan sertifikat Pages tetap yang dipakai di origin.)
3. Verifikasi URL domain live sebelum menyatakan selesai.

## 7. Operasional harian & rollback

- **Posting**: tambah/ubah file di `content/…` → commit → push →
  Actions otomatis membangun & men-deploy (beberapa menit). Tidak ada
  yang perlu diklik manusia di GitHub setelah pengaturan awal.
- **Rollback**: `git revert <commit-bermasalah>` lalu push — build
  sebelumnya tergantikan oleh build yang benar; histori Git adalah
  arsipnya.
- **Bila build gagal**: baca log job terakhir di tab Actions; kegagalan
  umum = dependensi belum ter-commit rapi (jalankan `npm install`
  lokal, commit `package-lock.json`) atau error di file artikel baru
  (judul ganda, frontmatter rusak). Situs live tidak berubah selama
  build gagal — itu keuntungan model ini.
- **Data segar otomatis** (fase lanjut): bila kelak ada data eksternal
  (mis. daftar LKPD dari repo lain), tiru pola `refresh-content.yml`
  omarchy: workflow terjadwal mengambil data, commit hasilnya, lalu
  memicu deploy secara eksplisit (commit dari token workflow tidak
  memicu workflow lain).
