# Situs Artikel Pembelajaran Informatika SMA

Spesialisasi skill ini untuk pemiliknya: guru Informatika SMA yang situs
pribadinya (di GitHub) berisi **artikel pembelajaran** — bukan berita
umum dan bukan sistem sekolah. Konteks ini diputuskan pemilik skill pada
9 Desember 2026 dan tercatat di sini agar tidak ditanya ulang setiap
proyek, kecuali bila pemiliknya berubah pikiran.

## Model konten: satu artikel = satu file Markdown

- Lokasi: `content/artikel/<YYYY>/<MM>/<slug>.md`. Gambar/diagram
  artikel berdampingan di folder bulan yang sama atau subfolder slug.
- Listing beranda, arsip per kelas, arsip per topik/tag, artikel
  terkait, dan `rss.xml` digenerate otomatis dari koleksi ini — tidak
  ada daftar artikel yang dirawat manual di HTML.

### Skema frontmatter baku

```yaml
---
title: "Algoritma dan Pseudocode: Dari Masalah ke Langkah Penyelesaian"
date: 2026-12-10
updated: 2026-12-10
author: "<Nama Guru>"
description: "Satu kalimat manfaat artikel untuk siswa."
kelas: XI              # X | XI | XII (sesuai yang diajar)
topik: "Algoritma Pemrograman"
tags: [algoritma, pseudocode, berpikir-komputasional]
level: dasar           # dasar | menengah | lanjut
estimasi: "15 menit baca + 20 menit latihan"
draft: false           # true = tidak terbit (pratinjau lokal saja)
---
```

Kerangka isi lengkapnya ada di `../templates/article-template.md`
(Tujuan Pembelajaran → Prasyarat → Materi → Contoh → Latihan →
Rangkuman → Referensi). Setiap artikel wajib memuat atribusi sumber bila
mengambil bahan dari buku/web lain.

## Taksonomi awal (konfirmasikan ke kurikulum sekolah saat intake)

Elemen Capaian Pembelajaran Informatika yang lazim dipakai sebagai
payung topik (Kurikulum Merdeka ± Fase E untuk kelas X, Fase F untuk
kelas XI–XII) — **daftar ini contoh awal, bukan keputusan final**:
dokumen kurikulum sekolah yang dipakai adalah sumber kebenarannya dan
wajib ditanyakan pada intake langkah 1.

- Kelas X (Fase E): Berpikir Komputasional, Teknologi Informasi dan
  Komunikasi, Sistem Komputer.
- Kelas XI–XII (Fase F): Algoritma dan Pemrograman, Jaringan Komputer
  dan Internet, Analisis Data, Dampak Sosial Informatika, Sistem
  Komputer (lanjutan), Praktika Lintas Bidang.

Struktur folder situs mengikuti `kelas` pada frontmatter, bukan nama
elemen — elemen cukup menjadi nilai `topik`.

## Calon isi pertama (aset existing pemilik skill)

`~/Work/bahan-belajar-informatika-xi/` berisi materi kelas XI yang
sudah tersegmentasi: `src/part1.md`, `src/part2.md`, `src/part3.md`
(+ hasil `bahan-belajar-informatika-xi.html`/`.pdf` dari `build.py`).
Rencana migrasi bila disetujui pada tahap pembuatan website (bukan
bagian dari pembuatan skill ini):

1. Baca ketiga file sumber, pecah per subtopik menjadi artikel-artikel
   `content/artikel/<bulan>/`, lengkapi frontmatter-nya.
2. Pertahankan PDF utuh sebagai bahan unduhan (LKPD/pegangan) —
   tautkan dari artikel terkait, jangan diduplikasi isinya ke HTML.
3. Artikel lama hasil konversi ditandai `level` & `estimasi` dari
   bahan aslinya; jangan menulis ulang isi materi dari nol.

## Peta halaman beranda (pola omarchy.org → versi guru)

| Pola omarchy.org | Versi situs pembelajaran |
|---|---|
| Hero + propaganda singkat | Nama guru + mapel + kelas yang diajar; CTA "Artikel terbaru", "Jelajahi materi" |
| Section per fitur (plugins/themes/agents) | Jelajahi per kelas (X/XI/XII) lalu per topik |
| Berita terbaru | Artikel terbaru (dari koleksi, terurut tanggal) |
| Manual | Panduan belajar / aturan & cara memakai situs |
| Unduhan ISO | Unduhan LKPD & bahan PDF |
| Angka statistik | Jumlah artikel per kelas/topik (digenerate) |
| Testimoni/tim/patron | Opsional: kutipan siswa, tentang guru — hanya bila isinya nyata |

Fitur v1 yang dianjurkan: pencarian artikel client-side (Pagefind),
daftar isi otomatis per artikel, artikel terkait se-tag, RSS, dan
tampilan mobile nyaman untuk dibaca siswa dari ponsel.

## SOP posting artikel baru

1. Guru memberi agent: topik + bahan mentah (draf sendiri, catatan, atau
   materi existing), atau cukup topik dan meminta draf disusun agent.
2. Agent membuat file `content/artikel/<YYYY>/<MM>/<slug>.md` mengikuti
   template & skema di atas, menjalankan contoh kode di dalamnya bila
   ada, lalu menampilkan pratinjau lokal ke guru.
3. Guru mereview; revisi cukup pada file Markdown-nya.
4. Commit + push (oleh guru atau agent atas persetujuan) → GitHub
   Actions membangun → GitHub Pages men-deploy → artikel tayang,
   listing & RSS ikut terbarui otomatis. (Mekanisme GitHub-nya:
   `github-publishing.md`.)
5. Perbaikan isi kemudian hari: edit file yang sama, naikkan `updated` —
   histori Git berfungsi sebagai arsip revisi.

## Batas jujur model statis untuk kebutuhan guru

- Langsung cocok: membaca & mencari artikel, mengunduh LKPD, pengumuman
  lewat artikel baru, RSS untuk siswa.
- Bisa menyusul tanpa backend: kuis latihan interaktif di browser
  (data soal di file terpisah) sebagai island.
- Di luar skill ini (ke `laravel-webapp`): komentar siswa, login,
  presensi, penilaian/tugas tersimpan, rekap per siswa.
