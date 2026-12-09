# SOP Membelah Situs Referensi Apa Pun

Dipakai pada langkah 3 workflow `SKILL.md` setiap kali pemilik skill
menunjukkan situs yang gayanya disukai (URL atau screenshot). Hasil
akhirnya **selalu** satu kartu gaya baru di `references/styles/<slug>.md`
(format di `references/styles/README.md`) — bukan halaman HTML hasil
jiplakan.

## 1. Kumpulkan bukti (read-only)

Dari URL situs, ambil dan amati:

- **Respons & hosting**: header (`server:`, CDN, cache) untuk tahu
  platform di depannya (Cloudflare, Vercel, GitHub Pages, dst.).
- **HTML**: penanda framework (`data-astro-*`, `/_next/`, `__nuxt`,
  `data-reactroot`, generator meta), daftar aset JS/CSS/font yang
  dimuat, meta SEO/RSS/hreflang, daftar section & anchor beranda.
- **CSS utama**: variabel warna (`--color-*`, dst.), nama font,
  kelas utilitas yang dominan (penanda Tailwind atau CSS manual),
  breakpoint, radius & bayangan.
- **Pola konten**: struktur URL artikel (`/blog/2026/…`, `/post/<slug>`),
  adanya `sitemap.xml`, `rss.xml`, halaman arsip per kategori/tag —
  pola ini menunjukkan model kontennya (file Markdown, CMS, database).
- **Interaksi**: saat dibuka di browser — pemilih tema, pencarian,
  animasi scroll, transisi halaman, musik/video tersemat. Catat mana
  yang client-side (tersimpan di localStorage) dan mana yang memanggil
  server (network tab; situs statis biasanya tidak memanggil apa-apa).

Bila repo sumber situs ternyata publik (seperti omarchy.org), bedah
repo-nya langsung: itu bukti terkuat — struktur folder konten, file
workflow CI/CD, dan format frontmatter artikelnya.

## 2. Tulis kartu gaya

Isi format baku di `references/styles/README.md`. Aturan:

- Setiap klaim harus punya bukti (nama file CSS, atribut HTML, header);
  hal yang tidak terbukti ditulis "tidak teramati".
- Bedakan dengan tegas **teknik yang diambil** vs **milik situs asal
  yang tidak disalin** (logo, nama, teks, foto, aset brand).
- Catat model update konten secara eksplisit — itu menentukan apakah
  pola situs referensi ini bisa dipakai untuk situs kita yang statis.

## 3. Daftarkan & tutup

- Tambahkan baris kartu ini ke tabel indeks `references/styles/README.md`.
- Tambahkan entri singkat di `CHANGELOG.md` skill (tanggal + slug).
- Laporkan ringkas ke pengguna: gaya inti situs itu dalam 3–5 kalimat
  dan bagian mana yang kita adopsi. Jangan langsung membangun situs
  sebelum proposal pada langkah 2 workflow disetujui.

## Anti-pola

- Jangan menjiplak HTML/CSS situs referensi menjadi proyek kita.
- Jangan menebak framework dari kesan visual semata.
- Jangan mengabaikan cara kontennya diupdate — situs cantik dengan
  CMS/database tidak otomatis cocok menjadi situs statis GitHub.
