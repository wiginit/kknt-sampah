# Checkpoint log

> What are you changing in this commit? Write it under **Pending**, then save.
> The notes are attached to the checkpoint, added to the commit message, and
> moved into History. Use `node bin/checkpoint.js save "short label"`.

## Pending

<!-- Notes for the next checkpoint go here. -->

## History

### #41 · 2026-12-22 · refine dk5-KumpulRW2: drop Perlinsos/maggot demo lines, add section 6 plan

Refine `dk5-KumpulRW2.md`: hapus baris Perlinsos dan demonstrasi maggot, sederhanakan fokus pertemuan dan judul sesi praktik, serta tambahkan bagian 6 (Rencana Kegiatan KKNT Sampah Tuntas Mahasiswa) dengan tujuan, media edukasi (flyer + buku saku dari `tuntas-sampah-main`), peran mahasiswa, dan catatan/keterbatasan.

**Files**
- `projects/kegiatan-docs/notes/dk5-KumpulRW2.md` — 1,436 words (+219)

_52,118 words total (+219)_

---

### #40 · 2026-12-20 · fix generator ABOUT-PROJECTS: rewrite link relatif README ke path root

Perbaiki generator indeks proyek agar link relatif di README tidak rusak saat masuk ke `ABOUT-PROJECTS.md`.

- `lib/projects.js`: tambah `rewriteProjectLinks` yang menambahkan prefix `projects/<slug>/` pada link relatif di baris Status dan paragraf pertama What this is.
- Link absolut, anchor `#`, dan link yang sudah diawali `projects/` tidak diubah.
- Regenerate `ABOUT-PROJECTS.md` lewat `node bin/checkpoint.js about`; verifikasi semua link di file itu resolve (0 missing).

**Files**
- `projects/kegiatan-docs/drafts/main.md` — 77 words (0)
- `projects/kegiatan-docs/notes/dk2-diskusiInternalAwal.md` — 1,814 words (0)
- `projects/kegiatan-docs/notes/dk3-koordinasiAwal.md` — 2,676 words (0)
- `projects/kegiatan-docs/notes/dk4-koordinasiKedua.md` — 2,253 words (0)
- `projects/kegiatan-docs/notes/dk5-KumpulRW2.md` — 1,217 words (0)
- `projects/kegiatan-docs/notes/k3-koordinasiAwal.md` — 4,641 words (0)
- `projects/kegiatan-docs/notes/k4-koodinasiKedua.md` — 7,164 words (0)
- `projects/kegiatan-docs/notes/k5-KumpulRW2.md` — 1,948 words (0)
- `projects/kegiatan-docs/notes/notes.md` — 133 words (0)
- `projects/kegiatan-docs/outline.md` — 101 words (0)
- `projects/kegiatan-docs/README.md` — 127 words (0)
- `projects/log-docs/drafts/main.md` — 5 words (0)
- `projects/log-docs/notes/log-real.md` — 327 words (0)
- `projects/log-docs/notes/log-template.md` — 71 words (0)
- `projects/log-docs/notes/notes.md` — 24 words (0)
- `projects/log-docs/outline.md` — 92 words (0)
- `projects/log-docs/README.md` — 80 words (0)
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 3,983 words (0)
- `projects/tuntas-sampah-main/drafts/book-praktik.md` — 1,519 words (0)
- `projects/tuntas-sampah-main/drafts/guide-book.md` — 0 words (0)
- `projects/tuntas-sampah-main/drafts/main.md` — 6 words (0)
- `projects/tuntas-sampah-main/notes/compressed-mynotes.md` — 2,671 words (0)
- `projects/tuntas-sampah-main/notes/guide-ilmupratekbook.md` — 706 words (0)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 910 words (0)
- `projects/tuntas-sampah-main/notes/informasi-metode.md` — 2,305 words (0)
- `projects/tuntas-sampah-main/notes/mynotes.md` — 9,018 words (0)
- `projects/tuntas-sampah-main/notes/mynotes2.md` — 3,385 words (0)
- `projects/tuntas-sampah-main/notes/notes.md` — 1,261 words (0)
- `projects/tuntas-sampah-main/notes/Rangkuman Analisis dan Peluang Inovasi KKN Cipamokolan.md` — 0 words (0)
- `projects/tuntas-sampah-main/notes/rangkuman-info.md` — 2,308 words (0)
- `projects/tuntas-sampah-main/notes/reference.md` — 600 words (0)
- `projects/tuntas-sampah-main/outline.md` — 325 words (0)
- `projects/tuntas-sampah-main/README.md` — 152 words (0)

_51,899 words total (0)_

---

### #39 · 2026-12-20 · fix relative Markdown links di 6 file (notes + drafts)

Perbaiki 22 link Markdown rusak di 6 file. Semua link ditulis relatif ke root proyek, bukan relatif ke file yang memuatnya.

- `drafts/book-metode.md` dan `drafts/book-praktik.md`: link diri sendiri `drafts/...` → `./...`
- `notes/notes.md`, `notes/guide-metodebook.md`, `notes/guide-ilmupratekbook.md`, `notes/compressed-mynotes.md`: `drafts/...` → `../drafts/...`, `notes/...` → `./...`
- Placeholder gambar `images/*.png` belum diubah karena file gambarnya belum ada di repo.
- Link rusak di `ABOUT-PROJECTS.md` (hasil generate dari README) belum diubah; menunggu keputusan cara perbaikan.

**Files**
- `projects/kegiatan-docs/drafts/main.md` — 77 words (0)
- `projects/kegiatan-docs/notes/dk2-diskusiInternalAwal.md` — 1,814 words (0)
- `projects/kegiatan-docs/notes/dk3-koordinasiAwal.md` — 2,676 words (0)
- `projects/kegiatan-docs/notes/dk4-koordinasiKedua.md` — 2,253 words (0)
- `projects/kegiatan-docs/notes/dk5-KumpulRW2.md` — 1,217 words (0)
- `projects/kegiatan-docs/notes/k3-koordinasiAwal.md` — 4,641 words (0)
- `projects/kegiatan-docs/notes/k4-koodinasiKedua.md` — 7,164 words (0)
- `projects/kegiatan-docs/notes/k5-KumpulRW2.md` — 1,948 words (0)
- `projects/kegiatan-docs/notes/notes.md` — 133 words (0)
- `projects/kegiatan-docs/outline.md` — 101 words (0)
- `projects/kegiatan-docs/README.md` — 127 words (0)
- `projects/log-docs/drafts/main.md` — 5 words (0)
- `projects/log-docs/notes/log-real.md` — 327 words (0)
- `projects/log-docs/notes/log-template.md` — 71 words (0)
- `projects/log-docs/notes/notes.md` — 24 words (0)
- `projects/log-docs/outline.md` — 92 words (0)
- `projects/log-docs/README.md` — 80 words (0)
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 3,983 words (0)
- `projects/tuntas-sampah-main/drafts/book-praktik.md` — 1,519 words (0)
- `projects/tuntas-sampah-main/drafts/guide-book.md` — 0 words (0)
- `projects/tuntas-sampah-main/drafts/main.md` — 6 words (0)
- `projects/tuntas-sampah-main/notes/compressed-mynotes.md` — 2,671 words (0)
- `projects/tuntas-sampah-main/notes/guide-ilmupratekbook.md` — 706 words (0)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 910 words (0)
- `projects/tuntas-sampah-main/notes/informasi-metode.md` — 2,305 words (0)
- `projects/tuntas-sampah-main/notes/mynotes.md` — 9,018 words (0)
- `projects/tuntas-sampah-main/notes/mynotes2.md` — 3,385 words (0)
- `projects/tuntas-sampah-main/notes/notes.md` — 1,261 words (0)
- `projects/tuntas-sampah-main/notes/Rangkuman Analisis dan Peluang Inovasi KKN Cipamokolan.md` — 0 words (0)
- `projects/tuntas-sampah-main/notes/rangkuman-info.md` — 2,308 words (0)
- `projects/tuntas-sampah-main/notes/reference.md` — 600 words (0)
- `projects/tuntas-sampah-main/outline.md` — 325 words (0)
- `projects/tuntas-sampah-main/README.md` — 152 words (0)

_51,899 words total (0)_

---

### #38 · 2026-12-19 · tambah ToC clickable di mynotes.md + mynotes2.md (kolom isi jadi link sub-bab)

**Files**
- `projects/tuntas-sampah-main/notes/mynotes.md` — 9,018 words (+127)
- `projects/tuntas-sampah-main/notes/mynotes2.md` — 3,385 words (+52)

_51,899 words total (+179)_

---

### #37 · 2026-12-19 · refine wording mynotes2.md + fix unclickable .md references di 5 file

**Files**
- `projects/kegiatan-docs/outline.md` — 101 words (-7)
- `projects/kegiatan-docs/README.md` — 127 words (-1)
- `projects/log-docs/outline.md` — 92 words (-2)
- `projects/log-docs/README.md` — 80 words (-2)
- `projects/tuntas-sampah-main/notes/mynotes2.md` — 3,333 words (+117)
- `projects/tuntas-sampah-main/notes/notes.md` — 1,261 words (-2)

_51,720 words total (+103)_

---

### #36 · 2026-12-19 · refine formatting + isi konten bagian proses aerob/anaerob dan re-engineering di mynotes2.md

**Files**
- `projects/tuntas-sampah-main/notes/mynotes2.md` — 3,216 words (+547)

_51,617 words total (+547)_

---

### #35 · 2026-12-19 · tambahkan tabel contoh IoT per metode di mynotes2.md

### mynotes2.md - Add IoT example table for each method

- Tambahkan tabel contoh implementasi IoT per metode komposting di mynotes2.md (bata terawang, buis beton, kang empos, drum komposter, loseda, ember tumpuk)
- Tabel menunjukkan apa yang bisa dimonitor, di mana sensor, dan catatan singkat per metode

### mynotes2.md - Refine formatting + fill section 3 content

- Perbaiki pemisah `---/---/---` jadi `---` saja (nantinya dikembalikan jadi 3 baris sesuai keinginan user)
- Isi ulang bagian "Proses Teknis: Aerob dan Anaerob" dengan penjelasan yang benar (bukan placeholder)
- Isi ulang bagian "Ide Re-engineering: Simplifikasi dengan Wadah Mini" dengan konsep wadah plastik bekas sebagai komposter mini
- Semua bahasa Indonesia, tidak ada English

### Link & formatting cleanup (multiple files)

- Perbaiki wording blockquote di mynotes2.md (terjemahan Indonesian, sebutkan 3 baris `---` berturut-turut)
- Ubah referensi `.md` yang tidak terklik (format ``(`file.md`)``) menjadi link Markdown di: notes.md, kegiatan-docs/outline.md, log-docs/outline.md, log-docs/README.md, kegiatan-docs/README.md
- Link mynotes2.md → mynotes.md diarahkan langsung ke sub-bagian "Perbedaan dekomposisi dan fermentasi POC" via anchor
- Cek semua link Markdown: tidak ada link yang mengarah ke file tidak ada (broken target)

### Tambah ToC clickable di mynotes.md dan mynotes2.md

- **mynotes.md:** tambah tabel ToC di bawah blockquote pembuka (tanpa heading `## Konten`, langsung tabel). 6 link ke heading `##` utama + deskripsi isi. Kolom "Isi" tetap deskriptif (bukan link).
- **mynotes2.md:** tambah tabel ToC serupa, plus ubah kolom "Isi" jadi clickable link ke setiap sub-bab (1–7 dari Pot Ember Vertikal, Auto Sprinkler, IoT untuk Komposting, Proses Aerob/Anaerob, Re-engineering). Hapus duplikat heading `## Pot Ember Vertikal Komposter` (sekarang hanya 1).

**Files**
- `projects/tuntas-sampah-main/notes/mynotes2.md` — 2,669 words (+160)

_51,070 words total (+160)_

---

### #34 · 2026-12-19 · refine mynotes2.md IoT section, move sensor soil question to reference implementation and add answer

### mynotes2.md - IoT section refinement

- Pindahkan placeholder pertanyaan "apakah sensor bisa pada tanah?" dari bagian IoT ke bagian [Reference Implementation] auto sprinkler
- Ganti placeholder dengan jawaban lengkap tentang sensor tanah (soil moisture, suhu, pH) dan cara pakainya
- Hapus jawaban dari bagian IoT karena pertanyaan sekarang ada di bagian sprinkler

**Files**
- `projects/tuntas-sampah-main/notes/mynotes2.md` — 2,509 words (+591)

_50,910 words total (+591)_

---

### #33 · 2026-12-19 · refine mynotes2.md to full Indonesian, add IoT planning section, fix links

- Ubah seluruh tulisan `mynotes2.md` ke Bahasa Indonesia (hapus teks Inggris: bagian 7 dan IoT planning).
- Update referensi `mynotes2.md` di `notes/notes.md` jadi link clickable.
- Refine formatting `mynotes2.md`: perbaiki numbered list, struktur heading lebih rapi, tambahkan penjelasan IoT yang sebelumnya kosong.
- Ganti semua "Tuntas Sampah" → "Sampah Tuntas" (case insensitive) di README.md, outline.md, notes.md, dan ABOUT-PROJECTS.md.
- Ubah semua referensi `.md` yang tidak clickable menjadi link di seluruh file proyek.

**Files**
- `projects/kegiatan-docs/README.md` — 128 words (-5)
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 3,983 words (-1)
- `projects/tuntas-sampah-main/drafts/book-praktik.md` — 1,519 words (-1)
- `projects/tuntas-sampah-main/notes/compressed-mynotes.md` — 2,671 words (+1)
- `projects/tuntas-sampah-main/notes/guide-ilmupratekbook.md` — 706 words (+6)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 910 words (+5)
- `projects/tuntas-sampah-main/notes/mynotes2.md` — 1,918 words (+1,918)
- `projects/tuntas-sampah-main/notes/notes.md` — 1,263 words (+26)
- `projects/tuntas-sampah-main/outline.md` — 325 words (+5)
- `projects/tuntas-sampah-main/README.md` — 152 words (-4)

_50,319 words total (+1,950)_

---

### #32 · 2026-12-16 · add 2.2.1 non-POC drum komposter variant and refine input method

- Tambahkan subsection baru `2.2.1 Drum Komposter — Varian Fokus Kompos Padat (Tanpa Pengambilan POC)` pada `drafts/book-metode.md` (proses sama dengan 2.2 tanpa kran/penampung POC; mekanisme detail masih perlu dipastikan per `k5`).
- Perbarui `notes/guide-metodebook.md` (struktur & catatan) agar mencakup varian non-POC Drum Komposter.
- Perbarui bagian "Cara Memasukkan Sampah Organik" pada `2.2.1` agar menggunakan proses RW 02: cacah di atas terpal/kain, campur unsur coklat + bahan kering, tambah EM4 + molase dan aduk (kompos belum jadi, teraktivasi), lalu masukkan ke drum (takaran tepat, proses lebih cepat).

**Files**
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 3,984 words (+458)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 905 words (+37)

_48,369 words total (+495)_

---

### #31 · 2026-12-16 · refine k5 RW 02 drum komposter wording across notes/guide/book

- Perbarui redaksi catatan lapangan `k5` pada `notes/notes.md` (proses pembuatan kompos di RW 02: cacah di atas terpal/kain, campur unsur coklat untuk menyeimbangkan nitrogen dan karbon, lalu bahan kering seperti serbuk gergaji untuk rongga udara, tambah EM4 + molase, aduk, lalu masukkan ke komposter) dan perbaiki typo "menambahkkan" → "menambahkan".
- Sinkronkan redaksi yang sama ke `notes/guide-metodebook.md` dan `drafts/book-metode.md` (mention info saja, langkah body copy belum diubah).

**Files**
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 3,526 words (+134)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 868 words (+78)
- `projects/tuntas-sampah-main/notes/notes.md` — 1,237 words (+129)

_47,874 words total (+341)_

---

### #30 · 2026-12-15 · sync k5 field updates across tuntas-sampah-main

- Perbarui dan rapikan catatan lapangan `k5` pada `projects/tuntas-sampah-main/notes/notes.md` (variasi rumah daun, *compost pit*, penangguhan Kang Empos, drum komposter non-POC, variasi Loseda pot berkeran POC, serta naiknya prioritas Ember Tumpuk).
- Sinkronkan pembaruan `k5` ke `projects/tuntas-sampah-main/notes/guide-metodebook.md`, `outline.md`, dan `README.md`, serta tambahkan kotak catatan pembaruan (`> **Catatan Pembaruan (\`k5\`):**`) di `projects/tuntas-sampah-main/drafts/book-metode.md`.

**Files**
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 3,392 words (+219)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 790 words (+99)
- `projects/tuntas-sampah-main/notes/notes.md` — 1,108 words (+289)
- `projects/tuntas-sampah-main/outline.md` — 320 words (+41)
- `projects/tuntas-sampah-main/README.md` — 156 words (+11)

_47,533 words total (+659)_

---

### #29 · 2026-12-15 · fix date on log kegiatan ke-4

- Perbarui tanggal `# log kegiatan ke-4` pada `projects/log-docs/notes/log-real.md` dari `11/12/2026` menjadi `10/12/2026`.

**Files**
- `projects/kegiatan-docs/drafts/main.md` — 77 words (0)
- `projects/kegiatan-docs/notes/dk2-diskusiInternalAwal.md` — 1,814 words (0)
- `projects/kegiatan-docs/notes/dk3-koordinasiAwal.md` — 2,676 words (0)
- `projects/kegiatan-docs/notes/dk4-koordinasiKedua.md` — 2,253 words (0)
- `projects/kegiatan-docs/notes/dk5-KumpulRW2.md` — 1,217 words (0)
- `projects/kegiatan-docs/notes/k3-koordinasiAwal.md` — 4,641 words (0)
- `projects/kegiatan-docs/notes/k4-koodinasiKedua.md` — 7,164 words (0)
- `projects/kegiatan-docs/notes/k5-KumpulRW2.md` — 1,948 words (0)
- `projects/kegiatan-docs/notes/notes.md` — 133 words (0)
- `projects/kegiatan-docs/outline.md` — 108 words (0)
- `projects/kegiatan-docs/README.md` — 133 words (0)
- `projects/log-docs/drafts/main.md` — 5 words (0)
- `projects/log-docs/notes/log-real.md` — 327 words (0)
- `projects/log-docs/notes/log-template.md` — 71 words (0)
- `projects/log-docs/notes/notes.md` — 24 words (0)
- `projects/log-docs/outline.md` — 94 words (0)
- `projects/log-docs/README.md` — 82 words (0)
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 3,173 words (0)
- `projects/tuntas-sampah-main/drafts/book-praktik.md` — 1,520 words (0)
- `projects/tuntas-sampah-main/drafts/guide-book.md` — 0 words (0)
- `projects/tuntas-sampah-main/drafts/main.md` — 6 words (0)
- `projects/tuntas-sampah-main/notes/compressed-mynotes.md` — 2,670 words (0)
- `projects/tuntas-sampah-main/notes/guide-ilmupratekbook.md` — 700 words (0)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 691 words (0)
- `projects/tuntas-sampah-main/notes/informasi-metode.md` — 2,305 words (0)
- `projects/tuntas-sampah-main/notes/mynotes.md` — 8,891 words (0)
- `projects/tuntas-sampah-main/notes/notes.md` — 819 words (0)
- `projects/tuntas-sampah-main/notes/Rangkuman Analisis dan Peluang Inovasi KKN Cipamokolan.md` — 0 words (0)
- `projects/tuntas-sampah-main/notes/rangkuman-info.md` — 2,308 words (0)
- `projects/tuntas-sampah-main/notes/reference.md` — 600 words (0)
- `projects/tuntas-sampah-main/outline.md` — 279 words (0)
- `projects/tuntas-sampah-main/README.md` — 145 words (0)

_46,874 words total (0)_

---

### #28 · 2026-12-15 · add k5/dk5 RW 02 docs and log kegiatan ke-5

- Tambahkan transkrip pertemuan RW 02 pada `projects/kegiatan-docs/notes/k5-KumpulRW2.md` dan rangkuman terstruktur `projects/kegiatan-docs/notes/dk5-KumpulRW2.md`, serta perbarui `projects/kegiatan-docs/README.md` dan `outline.md`.
- Tambahkan entri `# log kegiatan ke-5` (`Observasi`, 15/12/2026) pada `projects/log-docs/notes/log-real.md` dan perbarui `projects/log-docs/outline.md`.

**Files**
- `projects/kegiatan-docs/notes/dk5-KumpulRW2.md` — 1,217 words (+1,217)
- `projects/kegiatan-docs/notes/k5-KumpulRW2.md` — 1,948 words (+1,948)
- `projects/kegiatan-docs/outline.md` — 108 words (+12)
- `projects/kegiatan-docs/README.md` — 133 words (+11)
- `projects/log-docs/notes/log-real.md` — 327 words (+93)
- `projects/log-docs/outline.md` — 94 words (+13)

_46,874 words total (+3,294)_

---

### #27 · 2026-12-13 · add practice-understanding book draft and guide

- Buat `projects/tuntas-sampah-main/notes/guide-ilmupratekbook.md`: meta-guide penyusunan `drafts/book-praktik.md` (pemahaman praktik pengomposan), sejajar dengan `guide-metodebook.md`.
- Buat `projects/tuntas-sampah-main/drafts/book-praktik.md`: *body copy* buku pemahaman praktik (empat unsur, perawatan harian, dekomposisi vs fermentasi POC, pengelolaan lanjutan POC, atasi masalah, istilah ringkas).
- Perbarui `notes/notes.md` (rencana output) dan `outline.md` (bagian 3) agar mencakup buku pemahaman praktik.

**Files**
- `projects/tuntas-sampah-main/drafts/book-praktik.md` — 1,520 words (+1,520)
- `projects/tuntas-sampah-main/notes/guide-ilmupratekbook.md` — 700 words (+700)
- `projects/tuntas-sampah-main/notes/notes.md` — 819 words (+28)
- `projects/tuntas-sampah-main/outline.md` — 279 words (+71)

_43,580 words total (+2,319)_

---

### #26 · 2026-12-13 · refactor book-metode.md and update guide/notes/outline structure

- Refaktor `projects/tuntas-sampah-main/drafts/book-metode.md` sesuai arahan terbaru: hapus *Peta Pilihan & Pemilahan Wajib*, seluruh diagram Mermaid, seluruh checklist (`- [ ]`), serta istilah internal (*Gober*, *Buruan Sae*, *Gaslah*); seragamkan struktur tiap metode (*Pembuatan Media → Struktur Media → Cara Memasukkan Sampah → Cara Pengelolaan & Panen → Atasi Masalah*).
- Perbarui `notes/guide-metodebook.md`, `notes/notes.md`, dan `outline.md` agar selaras dengan gaya dan struktur buku terbaru.

**Files**
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 3,173 words (+463)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 691 words (+89)
- `projects/tuntas-sampah-main/notes/notes.md` — 791 words (+79)
- `projects/tuntas-sampah-main/outline.md` — 208 words (-11)

_41,261 words total (+620)_

---

### #25 · 2026-12-13 · draft book-metode.md body copy following notes.md priorities

- Susun draft *body copy* dan kerangka struktur buku panduan metode di `projects/tuntas-sampah-main/drafts/book-metode.md` mengikuti `notes/notes.md` dan `notes/guide-metodebook.md` (format non-formal langsung ke poin praktik *baca → paham → aksi*, prioritas skala RW & rumah tangga, pemahaman praktik kompos + pengelolaan lanjutan POC, perbandingan cepat, *troubleshooting*, dan istilah ringkas).

**Files**
- `projects/tuntas-sampah-main/drafts/book-metode.md` — 2,710 words (+2,710)

_40,641 words total (+2,710)_

---

### #24 · 2026-12-13 · refactor tuntas-sampah-main direction, priorities, and body-copy guide

- Refaktor arah dan struktur proyek `projects/tuntas-sampah-main`:
  - Rename `drafts/guide-book.md` → `drafts/book-metode.md` dan pisahkan meta-panduan ke `notes/guide-metodebook.md` (fokus pada *body copy* + struktur buku, dengan Mermaid seperlunya untuk keterbacaan saat pengembangan).
  - Refine `notes/notes.md` sebagai perancangan prioritas edukasi (Skala RW: Bata Terawang & Buis Beton; Skala Rumah Tangga: Kang Empos, Drum Komposter, Loseda, Ember Tumpuk + lanjutan POC; serta Pemahaman Praktik Proses Kompos).
  - Perbarui `README.md`, `outline.md`, dan `ABOUT-PROJECTS.md` agar selaras dengan arah proyek terbaru.
  - Tegaskan format buku non-formal (tanpa bab *Pendahuluan* panjang, langsung ke poin praktik: *baca → paham → aksi* untuk warga/petugas praktisi) di `notes/notes.md`, `notes/guide-metodebook.md`, dan `outline.md`.

**Files**
- `projects/tuntas-sampah-main/drafts/guide-book.md` — 0 words (-1,383)
- `projects/tuntas-sampah-main/notes/guide-metodebook.md` — 602 words (+602)
- `projects/tuntas-sampah-main/notes/notes.md` — 712 words (+420)
- `projects/tuntas-sampah-main/outline.md` — 219 words (+79)
- `projects/tuntas-sampah-main/README.md` — 145 words (+35)

_37,931 words total (-247)_

---

### #23 · 2026-12-13 · expand mynotes methods, elements, and add compressed-mynotes

- Buat `projects/tuntas-sampah-main/notes/compressed-mynotes.md`: versi ringkas (TL;DR) dari `mynotes.md` yang menggabungkan inti pembelajaran (EM4, dekomposisi vs fermentasi POC, air lindi/POC, fotolisis, kelembapan, rasio C:N, bahan coklat, molase, kapur dolomit, EM4 jenis, maggot vs belatung liar, gas botol, pH/TDS, aerob vs anaerob, pengaruh jenis bahan, sains cepat, pertanyaan terbuka singkat, dan catatan penting), plus cheat sheet pilih metode dan cara pakai air lindi aman.
- Tambahkan kolom **Tipe Proses** (`Aerob`, `Anaerob`, atau `Kombinasi`) pada tabel metode terpusat (`a`) dan metode mandiri (`b`) di `projects/tuntas-sampah-main/notes/mynotes.md`.
- Lengkapi bagian **d. Proses Dekomposisi vs Fermentasi per Metode (*What / Where / When*)** pada poin *1* di `projects/tuntas-sampah-main/notes/mynotes.md`.
- Lanjutkan bagian **3. Unsur-unsur penting pengomposan** (`a–f`: unsur hijau, unsur coklat, mikroorganisme, tanah, oksigen, dan air/kelembapan) di `projects/tuntas-sampah-main/notes/mynotes.md`.
- Tambahkan catatan soal **molase** dan **limbah cair dapur (air leri & air kelapa)** beserta cara fermentasi MOL/POC di bawah poin *3.c. Mikroorganisme* pada `projects/tuntas-sampah-main/notes/mynotes.md`.
- Tambahkan tautan silang antar-bagian terkait di `projects/tuntas-sampah-main/notes/mynotes.md`.

**Files**
- `projects/tuntas-sampah-main/notes/compressed-mynotes.md` — 2,670 words (+2,670)
- `projects/tuntas-sampah-main/notes/mynotes.md` — 8,891 words (+1,445)

_38,178 words total (+4,115)_

---

### #22 · 2026-12-13 · add kapur dolomit and EM4 notes to mynotes.md

- Tambahkan poin **2. Kapur dolomit** (fungsi penetral asam/bau, pemakaian kondisional, hal yang dihindari, serta alasan & cara kerja mengatasi belatung liar) dan **3. EM4 (Effective Microorganism 4)** (jenis pertanian vs peternakan, aktivasi 1×24 jam dengan molase, kesalahan umum, dan alternatif sederhana) setelah poin 1 di bagian *Hal yang perlu dicari tahu kembali* pada `projects/tuntas-sampah-main/notes/mynotes.md`, serta sesuaikan penomoran poin berikutnya (`4–7`).

**Files**
- `projects/tuntas-sampah-main/notes/mynotes.md` — 7,446 words (+635)

_34,063 words total (+635)_

---

### #21 · 2026-12-13 · add gas release, non-BSF compost, wild maggot vs BSF, and method/material details

- Lanjutkan `projects/tuntas-sampah-main/notes/mynotes.md`:
  - Tambahkan poin **2d** (pembuatan kompos padat biasa tanpa maggot BSF: perlu tidaknya tanah, material seimbang C:N, dan perbedaannya dengan kasgot) serta poin **3d** (kapan & cara melepas gas botol air lindi/POC agar tidak meledak).
  - Tambahkan poin **6. Perbedaan Maggot BSF vs Belatung Liar (Lalat Rumah / Lalat Hijau)** beserta link anchor internal dari bagian variasi ember tumpuk.
  - Refine dan lengkapi bagian **Detail teknis metode dan material pengomposan** (tabel pengelolaan seluruh metode dari `informasi-metode.md`, perbedaan fungsi mengaduk vs pembuangan gas wadah cairan, alasan ilmiah unsur C & N, serta cek fakta kulit jeruk/*limonene*).

**Files**
- `projects/tuntas-sampah-main/notes/mynotes.md` — 6,811 words (+1,775)

_33,428 words total (+1,775)_

---

### #20 · 2026-12-12 · add pH meter uses, nutrient lockout, and limits to mynotes.md

- Tambahkan poin **5. Kegunaan, cara pakai, dan batasan pH meter (serta bedanya dengan TDS meter)** pada bagian *Hal teori lebih lanjut* di `projects/tuntas-sampah-main/notes/mynotes.md`.

**Files**
- `projects/tuntas-sampah-main/notes/mynotes.md` — 5,036 words (+453)

_31,653 words total (+453)_

---

### #19 · 2026-12-12 · standardize lindi, add ember tumpuk variations and advanced theory notes

- Perbaiki dan seragamkan kata `lidi` menjadi `lindi` di seluruh `projects/tuntas-sampah-main/notes/mynotes.md`.
- Tambahkan poin **5. Variasi Ember Tumpuk (tanpa EM4/BSF & hanya sampah organik)** beserta **Penjelasan AI** (`a, b, c`) mengenai hasil pupuk padat + POC, penggunaan tanpa maggot BSF/EM4, peran sedikit unsur coklat, risiko jika hanya berisi sampah organik, dan solusi minimal rumah tangga.
- Refine dan jelaskan bagian **Hal teori lebih lanjut** (poin `1–4` dengan penjelasan sains sederhana: proses kimia/biologi air lindi & fotolisis, kelembapan spons diperas & pembuatan kasgot tanpa wajib tanah, aerob vs anaerob, serta pentingnya takaran rasio C:N, aktivator, dan pengenceran).

**Files**
- `projects/tuntas-sampah-main/notes/mynotes.md` — 4,583 words (+1,532)

_31,200 words total (+1,532)_

---

### #18 · 2026-12-12 · expand mynotes.md with molase, brown material, leachate, and comparisons

- Lanjutkan `projects/tuntas-sampah-main/notes/mynotes.md` bagian *Hal yang perlu dicari tahu kembali* dengan penjelasan AI format poin `a, b, c`:
  1. **Molase:** pengertian, asal, contoh/alternatif gula merah, cara pakai pada ember tumpuk, dan peluang edukasi.
  2. **Bahan coklat (unsur karbon):** perbedaan dengan molase, contoh bahan kering, peran sebagai alas/penutup ember atas, serta cek kelembapan & temperatur kompos.
  3. **Air lidi (lindi / POC):** pengenceran vs fotolisis, estimasi waktu, pengaruh jenis bahan organik, dan kecukupan tes pH vs TDS/fisik.
  4. **Perbandingan metode mirip** (berdasarkan `informasi-metode.md`): tabel dan penjelasan Loseda vs Biopori serta Drum Komposter vs Ember Tumpuk.

**Files**
- `projects/tuntas-sampah-main/notes/mynotes.md` — 3,051 words (+1,725)

_29,668 words total (+1,725)_

---

### #17 · 2026-12-12 · refine mynotes.md as bullet learnings and pH/POC details

- Refine `projects/tuntas-sampah-main/notes/mynotes.md`: ubah catatan campuran menjadi poin-poin "yang saya pelajari" dalam Bahasa Indonesia dengan redaksi yang lebih rapi; pertanyaan terbuka dipisahkan sebagai hal yang perlu dilanjutkan.
- Melanjutkan pembelajaran: tambahkan penjelasan dekomposisi vs fermentasi POC (tabel), EM4, pH & ppm (pengukuran dan penafsiran sederhana), serta fotolisis air lidi dan dampaknya pada tanaman.

**Files**
- `projects/tuntas-sampah-main/notes/mynotes.md` — 1,326 words (+1,198)

_27,943 words total (+1,198)_

---

### #16 · 2026-12-12 · rough draft apa yang aku pelajari

- rough draft in mynotes.md project tuntas-sampah-main, untuk menuliskan apa yang saya dapat dari belajar terkait pengelolaan sampah metode dan proses cara buatnya.

**Files**
- `projects/tuntas-sampah-main/notes/mynotes.md` — 128 words (+128)

_26,745 words total (+128)_

---

### #15 · 2026-12-11 · refine project README/outline and ABOUT-PROJECTS connections

- Refine placeholder README dan outline pada semua proyek: kegiatan-docs, log-docs, dan tuntas-sampah-main.
- Tambahkan catatan koneksi kegiatan-docs ↔ log-docs dan kegiatan-docs → tuntas-sampah-main di ABOUT-PROJECTS.md.
- Tambahkan subsection per proyek pada bagian ## Projects di ABOUT-PROJECTS.md.
- Perbarui ABOUT-PROJECTS.md (project index otomatis).

**Files**
- `projects/log-docs/outline.md` — 81 words (+71)
- `projects/log-docs/README.md` — 82 words (+56)

_26,617 words total (+127)_

---

### #14 · 2026-12-11 · refine kegiatan-docs placeholder files

- Refine berkas placeholder proyek kegiatan-docs: README, outline, notes/notes.md, dan drafts/main.md.
- Tambahkan deskripsi singkat pada log-docs/notes/notes.md.
- Tidak mengubah berkas k*.md dan dk*.md (dokumentasi kegiatan tetap verbatim).

**Files**
- `projects/kegiatan-docs/drafts/main.md` — 77 words (+72)
- `projects/kegiatan-docs/notes/notes.md` — 133 words (+37)
- `projects/kegiatan-docs/outline.md` — 96 words (+86)
- `projects/kegiatan-docs/README.md` — 122 words (+96)
- `projects/log-docs/notes/notes.md` — 24 words (+15)

_26,490 words total (+306)_

---

### #13 · 2026-12-11 · draft awal project baru kegiatan-docs and its files rough draft

- buat structur projects/kegiatan-docs baru awal.
- isi file dari projects/kegiatan-docs masih rough, nanti next checkpoint refine.
- sedikit fix terkait log-docs, karena terkait dengan project baru tsb.

**Files**
- `projects/kegiatan-docs/drafts/main.md` — 5 words (+5)
- `projects/kegiatan-docs/notes/dk2-diskusiInternalAwal.md` — 1,814 words (+1,814)
- `projects/kegiatan-docs/notes/dk3-koordinasiAwal.md` — 2,676 words (+2,676)
- `projects/kegiatan-docs/notes/dk4-koordinasiKedua.md` — 2,253 words (+2,253)
- `projects/kegiatan-docs/notes/k3-koordinasiAwal.md` — 4,641 words (+4,641)
- `projects/kegiatan-docs/notes/k4-koodinasiKedua.md` — 7,164 words (+7,164)
- `projects/kegiatan-docs/notes/notes.md` — 96 words (+96)
- `projects/kegiatan-docs/outline.md` — 10 words (+10)
- `projects/kegiatan-docs/README.md` — 26 words (+26)
- `projects/log-docs/notes/log-real.md` — 234 words (+15)

_26,184 words total (+18,700)_

---

### #12 · 2026-12-11 · init log-docs and add 11/12 log entry

- Inisialisasi proyek `log-docs` dan lengkapi entri log tanggal 11/12/2026 di `notes/log-real.md` (koordinasi awal dengan Petugas DLH Kecamatan/Kelurahan).

**Files**
- `projects/log-docs/drafts/main.md` — 5 words (+5)
- `projects/log-docs/notes/log-real.md` — 219 words (+219)
- `projects/log-docs/notes/log-template.md` — 71 words (+71)
- `projects/log-docs/notes/notes.md` — 9 words (+9)
- `projects/log-docs/outline.md` — 10 words (+10)
- `projects/log-docs/README.md` — 26 words (+26)

_7,484 words total (+340)_

---

### #11 · 2026-12-10 · add cost column and user-friendly principle

- Tambah kolom biaya alat/bahan/pemeliharaan pada tabel perbandingan di informasi-metode.md; tambah prinsip langkah ramah pengguna & minim istilah asing di notes.md dan guide-book.md.

**Files**
- `projects/tuntas-sampah-main/drafts/guide-book.md` — 1,383 words (+16)
- `projects/tuntas-sampah-main/notes/informasi-metode.md` — 2,305 words (+47)
- `projects/tuntas-sampah-main/notes/notes.md` — 292 words (+16)

_7,144 words total (+79)_

---

### #10 · 2026-12-10 · adjust guide-book terms and add timeline

- Ubah checklist menjadi catatan kunci, tambah timeline pengolahan, ganti troubleshooting menjadi kemungkinan masalah di guide-book.md; sesuaikan istilah di notes.md.

**Files**
- `projects/tuntas-sampah-main/notes/notes.md` — 276 words (+16)

_7,065 words total (+16)_

---

### #9 · 2026-12-10 · clarify Buruan Sae is utilization not processing method

- Added note in `informasi-metode.md` clarifying Buruan Sae is a utilization program, not a processing method.

**Files**
- `projects/tuntas-sampah-main/notes/informasi-metode.md` — 2,258 words (+360)

_7,049 words total (+360)_

---

### #8 · 2026-12-10 · update README and outline for guide-book project

- Updated `README.md` and `outline.md` to describe the actual guide-book project (goals, status, outline).

**Files**
- `projects/tuntas-sampah-main/outline.md` — 140 words (+129)
- `projects/tuntas-sampah-main/README.md` — 110 words (+83)

_6,689 words total (+212)_

---

### #7 · 2026-12-10 · rewrite notes.md as visual meta-guide for guide-book

- Rewrote `notes/notes.md` as a visual meta-guide for creating `guide-book.md` (steps a–g, Mermaid diagrams, template, image slots).

**Files**
- `projects/tuntas-sampah-main/drafts/guide-book.md` — 1,367 words (+1,367)
- `projects/tuntas-sampah-main/notes/notes.md` — 260 words (-263)

_6,477 words total (+1,104)_

---

### #6 · 2026-12-10 · add reference.md and rewrite notes.md as guide-book meta-guide

- Added `notes/reference.md` (reference list of books/guides) and rewrote `notes/notes.md` as a meta-guide for creating a waste-processing guide book.

**Files**
- `projects/tuntas-sampah-main/notes/informasi-metode.md` — 1,898 words (+226)
- `projects/tuntas-sampah-main/notes/notes.md` — 523 words (+513)
- `projects/tuntas-sampah-main/notes/reference.md` — 600 words (+600)

_5,373 words total (+1,339)_

---

### #5 · 2026-12-10 · add informasi-metode.md with detailed method info

- Added `informasi-metode.md` with detailed internet-sourced info for all waste processing methods mentioned.

**Files**
- `projects/tuntas-sampah-main/notes/informasi-metode.md` — 1,672 words (+1,672)

_4,034 words total (+1,672)_

---

### #4 · 2026-12-10 · rename notes file to rangkuman-info.md

- Renamed the long-named notes file to `rangkuman-info.md`.

**Files**
- `projects/tuntas-sampah-main/notes/Rangkuman Analisis dan Peluang Inovasi KKN Cipamokolan.md` — 0 words (-2,308)
- `projects/tuntas-sampah-main/notes/rangkuman-info.md` — 2,308 words (+2,308)

_2,362 words total (0)_

---

### #3 · 2026-12-10 · reformat section B table and add related-method column to section C

- Reformatted section B (Metode Pengolahan Mandiri oleh Warga) into a table matching section A's columns.
- Added "Metode Pengolahan Terkait" column to section C (Kesalahan Teknis Warga) mapping each practice error to its related processing method.

**Files**
- `projects/tuntas-sampah-main/notes/Rangkuman Analisis dan Peluang Inovasi KKN Cipamokolan.md` — 2,308 words (+58)

_2,362 words total (+58)_

---

### #2 · 2026-12-10 · first inisialisasi project main

**Files**
- `projects/tuntas-sampah-main/drafts/main.md` — 6 words (+6)
- `projects/tuntas-sampah-main/notes/notes.md` — 10 words (+10)
- `projects/tuntas-sampah-main/notes/Rangkuman Analisis dan Peluang Inovasi KKN Cipamokolan.md` — 2,250 words (+2,250)
- `projects/tuntas-sampah-main/outline.md` — 11 words (+11)
- `projects/tuntas-sampah-main/README.md` — 27 words (+27)

_2,304 words total (+2,304)_

---

### #1 · 2026-12-10 · start my writing repo

_No project files yet._

_0 words total (0)_

---
