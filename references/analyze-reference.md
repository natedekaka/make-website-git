# SOP Membedah Situs Referensi

Digunakan pada langkah 3 workflow `SKILL.md`: crawl HTML/CSS/font,
deteksi framework & cara kontennya diupdate, ekstrak design token (warna,
tipografi, spacing, radius), inventaris section & komponen, lalu tulis
hasilnya sebagai kartu gaya baru `references/styles/<slug>.md` memakai
format di `references/styles/README.md`, dan catat penambahannya di
`CHANGELOG.md` skill ini.

## Langkah-langkah Analisis

### 1. Crawl & Hasil Awal

- Buka URL situs referensi di browser.
- Tekan `Ctrl+U` (atau `View Source`) untuk mengambil HTML mentah.
- Buka DevTools → `Computed` tab untuk melihat nilai akhir CSS (variabel,
  warna hitung, efek setelah transpile).
- Catat framework terdeteksi dari:
  - Tag `<html>` atau atribut `data-framework` (jika ada).
  - Struktur folder asset (`/dist/`, `/assets/`, dll).
  - File konfigurasi terlihat (`tailwind.config.js`, `astro.config.mjs`, dst.).

### 2. Ekstrak Design Token

**Warna:**
- Temukan variabel CSS root di `<style>` global atau `src/styles/`. Catat nama
  variabelnya (mis. `--color-bg`, `--color-text`, `--color-primary`).
- Jika situs gunakan warna hex mentah, catat warna dominan: bg, text, border,
  accent.
- **Catatan v2:** Jika situs menggunakan CSS nesting atau container queries,
  catat pola selector bersarang yang digunakan.

**Tipografi:**
- Font keluarga (serif/sans/mono), ukuran, garis tinggi (line-height).
- Catat apakah font di-preload, self-host, atau dari CDN (Google Fonts, etc.).
- Catat skala huruf jika ada (`h1`, `h2`, `body`, `code`).

**Spacing & Radius:**
- Padding, margin umum di container utama.
- Border radius pada kartu, tombol, input.

### 3. Inventaris Section & Komponen

-Scroll halaman dan catat setiap section utama (header, hero, cards, footer,
  dll).
- Catat nama kelas utilitas penting yang digunakan berulang-alur (mis.
  `max-w-6xl`, `bg-surface`, `text-text-secondary`, `border-border-subtle`).
- Identifikasi komponen interaktif: tombol, form, pemilih tema, search,
  islands.
- Catat apakah ada `prefers-reduced-motion` dalam CSS dan bagaimana diterapkan.

### 4. Buat Kartu Gaya Baru

Ikuti format di `references/styles/README.md`. Contoh struktur:

```markdown
# Kartu Gaya: <Nama> (<slug>)

- Situs: <URL>
- Tanggal bedah: <YYYY-MM-DD>, dibedah dari: <HTML live / repo publik>
- Stack terdeteksi: <framework, CSS, hosting — bukti singkat>

## Palet & token
- Warna latar/teks/aksen utama: <nilai atau nama variabel CSS>
- Mode gelap/terang & cara berganti: <...>

## Tipografi
- Font judul/isi/kode: <...> (dimuat bagaimana: preload/self-host/CDN)

## Layout & pola section
- Lebar konten maksimum, ritme section, anchor: <...>
- Urutan section beranda: <...>

## Komponen khas
- <header, kartu, tombol, pencarian, pemutar, ... — perilaku interaksinya>

## Animasi & mikro-interaksi
- <transisi halaman, hover, reduced-motion, ...>

## Model konten & cara update
- Sumber konten: <file Markdown di Git / CMS / database>
- Cara posting & deploy: <...>

## Adaptasi untuk situs kita
- Yang diambil: <teknik/pola>
- Yang tidak disalin: <merek/aset/teks milik situs asal>
```

### 5. Catat di CHANGELOG.md

Tambahkan entri singkat seperti:
`- Tambah kartu gaya: <nama> (<slug>) — deskripsi singkat inti gaya yang diambil.`

## Batasannya

- Ambil teknik, layout, pola interaksinya.
- **Tidak boleh** disalin merek/aset situs referensi mentah-mentah:
  logo, nama, teks artikel, foto orang, palet tema resmi.
- Fokus pada yang bisa diterjemahkan ke variabel CSS token dan struktur
  HTML yang akan dibilahkan di proyek baru.