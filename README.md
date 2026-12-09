# make-website-git

Skill agent (OpenCode/Claude-compatible, format `SKILL.md`) untuk membuat
**website statis yang di-hosting di GitHub** — repo publik, GitHub
Actions membangun situsnya, GitHub Pages menyajikannya, konten berupa
file Markdown di repo (pola omarchy.org). Default stack: Astro +
Tailwind CSS (SSG); HTML/CSS/JS murni bila situsnya sangat sederhana.
Spesialisasi utamanya: situs artikel pembelajaran Informatika SMA.

Skill ini **bukan** untuk aplikasi dinamis (login, database, komentar,
presensi, CRUD) — kebutuhan itu memakai skill `laravel-webapp`.

## Memasang skill

Skill termuat bila foldernya berada di salah satu lokasi yang dicari
agent, misalnya global `~/.agents/skills/`:

```bash
mkdir -p ~/.agents/skills
git clone https://github.com/natedekaka/make-website-git.git ~/.agents/skills/make-website-git
```

Lalu mulai sesi agent baru dan minta, misalnya: *"buat website pribadi
di GitHub untuk artikel pembelajaran"* — agent akan memuat skill ini
dari deskripsi & triggers di `SKILL.md`.

Pengguna OpenCode yang tidak memakai `~/.agents/skills` dapat
menautkan folder hasil clone dari
`~/.config/opencode/skills/make-website-git` ke folder skill ini
(symlink) sebagai alternatif lokasi global OpenCode.

## Isi repo

| Berkas | Fungsi |
|---|---|
| `SKILL.md` | Workflow inti: intake → proposal (informasikan dulu) → analisis referensi → scaffold → konten → verifikasi → publikasi GitHub → serah terima |
| `references/omarchy-style.md` | Anatomi omarchy.org dari repo publiknya (Astro, Tailwind, GitHub Pages, bot refresh) |
| `references/analyze-reference.md` | SOP membedah situs referensi apa pun menjadi kartu gaya |
| `references/styles/` | Kartu gaya per situs referensi (format baku + kartu `omarchy`) |
| `references/stacks.md` | Matriks pilihan stack & panduan Astro+Tailwind |
| `references/learning-articles.md` | Skema artikel pembelajaran, taksonomi kelas × topik, SOP posting |
| `references/github-publishing.md` | Repo, workflow `pages.yml`, GitHub Pages, domain opsional, rollback |
| `references/qa-checklist.md` | Checklist verifikasi lokal & live |
| `templates/article-template.md` | Kerangka satu artikel pembelajaran |
| `CHANGELOG.md` | Catatan versi & rencana fase 2 |

## Cara skill berkembang

Situs referensi baru cukup ditambahkan sebagai satu kartu gaya di
`references/styles/<slug>.md`; topik teknis baru sebagai satu berkas di
`references/`. Workflow inti di `SKILL.md` tidak berubah. Setiap
penambahan dicatat di `CHANGELOG.md`.
