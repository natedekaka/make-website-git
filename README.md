# make-website-git

Skill agent (OpenCode/Claude-compatible, format `SKILL.md`) untuk membuat
**website statis yang di-hosting di GitHub** — repo publik, GitHub
Actions membangun situsnya, GitHub Pages menyajikannya, konten berupa
file Markdown di repo (pola omarchy.org). Default stack: **Astro (SSG, versi stabil) +
Tailwind CSS v4** (SSG, islands seperlunya); HTML/CSS/JS murni bila
situsnya sangat sederhana. Spesialisasi utamanya: situs artikel pembelajaran Informatika SMA.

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
| `references/stacks.md` | Matriks pilihan stack & panduan Astro+Tailwind terbaru (v2) |
| `references/learning-articles.md` | Skema artikel pembelajaran, taksonomi kelas × topik, SOP posting (v2 fitur: nesting, tema toggle, aspect-ratio) |
| `references/github-publishing.md` | Repo, workflow `pages.yml`, GitHub Pages, domain opsional, rollback |
| `references/qa-checklist.md` | Checklist verifikasi lokal & live (v2 ditambaskan CSS nesting, aspect ratio, tema toggle, prefers-reduced-motion) |
| `templates/article-template.md` | Kerangka satu artikel pembelajaran |
| `CHANGELOG.md` | Catatan versi & rencana masa depan |

## Cara skill berkembang

Situs referensi baru cukup ditambahkan sebagai satu kartu gaya di
`references/styles/<slug>.md`; topik teknis baru sebagai satu berkas di
`references/`. Workflow inti di `SKILL.md` tidak berubah. Setiap
penambahan dicatat di `CHANGELOG.md`.

**Fitur unggulan v2 (ditafsel di SKILL.md dan referensinya):**

- **CSS nesting**: selector bersarang `.card { & .title { ... } }` otomatis di-transpile ke CSS umum saat build (Tailwind CSS v4 + Astro modern).
- **Validasi aset SVG**: pastikan SVG cover/diagram XML well-formed (mis. `&` jadi `&amp;`) dan path `image` frontmatter ada di `public/`.
- **Container queries (opsional)**: `container-type: inline-size` di root `:root` + `@container` di stylesheet untuk layout responsif berdasarkan lebar komponen.
- **Sistem tema toggle**: tombol/manual toggle menyimpan pilihan ke `localStorage` kunci `site-theme` dan menerapkan melalui variabel CSS `--color-bg`, `--color-text` di seluruh halaman.
- **`aspect-ratio` native**: tiap `<img>` gunakan `aspect-ratio: 16 / 9` di variabel CSS + `object-fit: cover` untuk crops konsistent; hindari CLS (Cumulative Layout Shift).
- **`prefers-reduced-motion` sistemik**: root `:root { -- ReducedMotion: reduce; }` lalu `@media (prefers-reduced-motion: reduce) { ... }` mematikan animasi non-essential di seluruh situs.
- **Import map bawaan Astro modern**: `<script type="importmap">` di `head` untuk manajemen modulen JS yang lebih jelas.
- **Core Web Vitals monitoring**: build menghasilkan `performance.json` ringkasan (LCP, CLS, FID) — periksa output lalu catat ke checklist QA.
- **Gambar WebP/AVIF otomatis**: Astro mengubah `<img>` ke format modern dengan fallback JPEG/PNG; gunakan `placeholder` dan `loading="lazy"` bawaan.

Setiap fitur v2 tersebut tercatat di `references/qa-checklist.md`, `references/stacks.md`, dan `references/learning-articles.md` untuk referensi verifikasi lokal dan live.