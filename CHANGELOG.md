# Changelog — skill make-website-git

## v1.2 — 2026-12-09 — Universalisasi untuk pengguna lain

- Konteks khusus mesin penulis digeneralisasi menjadi kondisional/contoh:
  path materi existing (`~/Work/bahan-belajar-informatika-xi/`),
  folder kerja proyek (dulu `~/Work/...` sebagai default), nama server
  lokal (dulu "debian6"), dan versi Node mesin penulis (dulu "v26
  terverifikasi") kini ditulis sebagai contoh atau diganti instruksi
  periksa (`node -v`, tanyakan pada intake).
- `README.md`: tambah alternatif pemasangan via symlink untuk pengguna
  OpenCode di `~/.config/opencode/skills/`.
- Spesialisasi `learning-articles.md` ditegaskan opsional: pemakai
  non-guru boleh mengadaptasi taksonomi/template-nya atau mengabaikannya.
- Entri CHANGELOG lama tetap apa adanya sebagai catatan historis.

## v1.1 — 2026-12-09 — Rename

- ID/nama skill diganti dari `make-website` menjadi `make-website-git`
  sesuai permintaan pemilik skill. Isi dan workflow tidak berubah;
  folder skill kini `~/.agents/skills/make-website-git/`.

## v1 — 2026-12-09 — Skill dibuat

Isi awal:

- `SKILL.md` — workflow inti (intake → proposal → analisis referensi →
  scaffold → konten → verifikasi → publikasi GitHub → serah terima),
  aturan "informasikan dulu" dan batas tegas statis vs Laravel.
- `references/omarchy-style.md` — anatomi omarchy.org hasil verifikasi
  langsung dari repo publiknya `omacom/omarchy-site` (Astro + Tailwind,
  islands, GitHub Actions → GitHub Pages → Cloudflare, konten Markdown,
  bot refresh terjadwal).
- `references/analyze-reference.md` — SOP membedah situs referensi apa
  pun menjadi kartu gaya.
- `references/styles/README.md` + `references/styles/omarchy.md` —
  format kartu gaya & kartu gaya pertama (omarchy.org).
- `references/stacks.md` — matriks pilihan stack (default Astro +
  Tailwind; HTML murni untuk situs sangat sederhana; Next.js dan Laravel
  sebagai pengecualian berbatas jelas).
- `references/learning-articles.md` — spesialisasi pemilik skill:
  website artikel pembelajaran Informatika SMA (skema frontmatter,
  template isi, taksonomi kelas × topik, SOP posting, calon isi awal
  dari `~/Work/bahan-belajar-informatika-xi/`).
- `references/github-publishing.md` — repo, workflow `pages.yml`,
  GitHub Pages, domain kustom opsional, rollback.
- `references/qa-checklist.md` — checklist verifikasi lokal & live.
- `templates/article-template.md` — kerangka satu artikel pembelajaran.

Keputusan pendamping v1 (dari persetujuan pemilik skill):

- Lokasi: `~/.agents/skills/make-website-git/` (global, terbaca semua agent).
- Bahasa skill: Bahasa Indonesia.
- Kedalaman v1: dokumen referensi; template starter Astro dan script
  crawl otomatis menyusul sebagai fase 2.

## Rencana fase 2 (belum dikerjakan)

- Template starter Astro minimal di `templates/starter/` (situs artikel
  pembelajaran siap pakai) setelah website pertama terbukti bentuknya.
- Script bantu crawl situs referensi di `scripts/` (ambil HTML, CSS,
  font, deteksi framework) agar analisis gaya lebih cepat dan konsisten.
- Kartu gaya baru setiap kali pemilik skill menyukai tampilan situs
  lain — tambahkan lewat SOP di `references/analyze-reference.md`.
- Evaluasi CMS berbasis Git (Decap/Sveltia) hanya bila kelak ada
  penulis non-teknis yang harus posting tanpa bantuan agent.
