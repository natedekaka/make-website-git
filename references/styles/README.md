# Kartu Gaya — indeks & format baku

Setiap situs referensi yang disukai pemilik skill dibedah **sekali**
(memakai SOP `../analyze-reference.md`) lalu hasilnya disimpan sebagai
satu file di folder ini: `references/styles/<slug>.md`. Workflow inti di
`SKILL.md` tidak berubah ketika kartu gaya baru datang — kartu gaya
hanya menambah kosakata visual yang bisa dipilih saat intake.

## Indeks kartu gaya

| Slug | Situs | Tanggal bedah | Inti gaya |
|---|---|---|---|
| `omarchy` | https://omarchy.org/ | 2026-12-09 | Editorial gelap-terang bertema token, pixel/retro, islands |

## Format baku satu kartu gaya

Salin kerangka ini untuk kartu berikutnya. Isi hanya yang terbukti dari
hasil bedah; tulis "tidak teramati" daripada mengarang.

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

Selesai menambah kartu: perbarui tabel indeks di file ini dan tambahkan
entri di `CHANGELOG.md` skill.
