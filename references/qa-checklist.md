# Checklist QA Website Statis

Dipakai pada langkah 6 (lokal) dan 8 (live) workflow `SKILL.md`. Semua
kotak relevan harus tercentang sebelum dilaporkan selesai; yang tidak
berlaku ditandai "tidak berlaku" dengan alasannya, bukan dibiarkan
kosong.

## A. Build & kode (lokal)

- [ ] `npm run build` sukses tanpa error (peringatan diperiksa satu
      per satu, bukan diabaikan).
- [ ] Perintah cek yang tersedia di proyek hijau: lint / typecheck /
      test bila proyek menyediakannya.
- [ ] `dist/` berisi `index.html`, halaman artikel, `rss.xml`,
      `sitemap.xml`, favicon, dan aset yang dirujuk tanpa 404.
- [ ] Tidak ada `draft: true` yang tertinggal di artikel yang dimaksudkan
      terbit; tidak ada file sampah/backup yang ikut ter-commit.
- [ ] `.gitignore` menutup `node_modules/`, folder hasil build, dan
      file rahasia apa pun; tidak ada secret/token di repo.

## B. Tampilan & pengalaman (lokal)

- [ ] Pratinjau desktop dan lebar ponsel (±390px): tidak ada overflow
      horizontal, menu mobile bekerja, teks artikel nyaman dibaca.
- [ ] Semua tautan internal & eksternal hidup; anchor section bekerja.
- [ ] Gambar tampil dengan dimensi benar (tidak meloncat), `alt`
      bermakna — diagram wajib punya penjelasan teks pendamping.
- [ ] Contoh kode dari artikel dijalankan dan hasilnya sesuai teks.
- [ ] Pencarian artikel (bila ada) menemukan artikel dari judul, tag,
      dan isi; hasil kosong menampilkan pesan yang membantu.
- [ ] Tema terang/gelap (bila ada): kontras teks ≥ ±4.5:1, pilihan
      bertahan setelah reload, `prefers-reduced-motion` dihormati.

## C. SEO & metadata

- [ ] `<title>` unik & deskriptif per halaman; meta description ada.
- [ ] Open Graph/Twitter card terisi (judul, deskripsi, gambar 1200×630).
- [ ] Satu `<h1>` per halaman; hierarki heading tidak meloncat.
- [ ] URL artikel stabil (slug tidak diganti seenaknya setelah terbit —
      bila terpaksa, sediakan pengalihan).

## D. After deploy (live)

- [ ] URL live membuka, halaman utama & artikel terbaru tampil benar.
- [ ] Ikon situs, RSS, dan sitemap terakses di URL publiknya.
- [ ] Di ponsel sungguhan (atau mode perangkat browser): terbaca baik
      dan tidak ada elemen tertutup header sticky.
- [ ] Tab Actions GitHub: run terakhir sukses; environment
      `github-pages` menunjuk URL yang benar.
- [ ] Domain kustom (bila ada): HTTPS valid, tanpa pengalihan ganda.

## E. Serah terima

- [ ] Laporan ke pengguna berisi: URL live, nama repo & branch,
      cara posting artikel baru (1 file + push), cara rollback
      (revert), dan hal yang sengaja belum dikerjakan.
- [ ] Pelajaran sesi ini dicatat ke `references/` terkait +
      `CHANGELOG.md` skill pada sesi yang sama.
