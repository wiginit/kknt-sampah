# Panduan Penyusunan Body Copy Buku Pemahaman Praktik ([guide-ilmupratekbook.md](notes/guide-ilmupratekbook.md))

Dokumen ini adalah **panduan (meta-guide)** untuk menyusun [drafts/book-praktik.md](drafts/book-praktik.md).  
**Sifat dokumen:** [book-praktik.md](drafts/book-praktik.md) **bukan buku jadi yang sudah di-layout penuh**, melainkan **naskah *body copy* dan kerangka struktur buku** yang menjadi bahan baku pengembangan buku aslinya (desain/layout).

---

## 0. Tujuan & Prinsip

Menyusun *body copy* dan struktur buku panduan **pemahaman praktk pengomposan** yang:

- **Bukan buku formal & tanpa pembuka panjang:** tanpa bab *Pendahuluan* panjang, langsung ke aturan main dan pemahaman praktis agar warga dan petugas bisa langsung menerapkannya di lapangan.
- **Alur *baca → paham → aksi*:** buku ini mendampingi petugas saat mengedukasi warga, sehingga pembaca langsung mencari pemahaman yang dibutuhkan (unsur, perawatan, proses, pengelolaan POC) dan langsung mempraktikkannya.
- **Fokus penuh pada *body copy*:** kalimat padat, jelas, langsung ke aksi, dan siap dipindahkan ke desain buku asli.
- **Tanpa Mermaid & tanpa Checklist:** tidak memakai diagram Mermaid dan tidak memakai daftar centang (`- [ ]`) di dalam buku; penanda foto/ilustrasi (`![...]`) cukup sebagai *placeholder* kebutuhan gambar untuk buku asli.
- **Tanpa istilah internal program:** hindari penyebutan istilah internal (seperti *Gober*, *Buruan Sae*, *Gaslah*); gunakan bahasa umum yang langsung dipahami warga (misalnya *petugas*, *media tanam kebun*).

**Prinsip penulisan:** *less teori, more praktek*; bahasa Indonesia sederhana, ramah warga, langsung ke aksi, dan minim istilah asing tanpa penjelasan.

---

## 1. Alur Pembuatan

1. Tentukan *scope* & *audience*.
2. Pangkas & pilah data dari `notes/` (terutama [mynotes.md](notes/mynotes.md), [compressed-mynotes.md](notes/compressed-mynotes.md), [informasi-metode.md](notes/informasi-metode.md)).
3. Susun struktur bab buku.
4. Tulis *body copy* per topik.
5. Tambah penanda slot foto & tabel ringkas.
6. Review teknis & uji coba lapangan.
7. Finalisasi & simpan checkpoint.

---

## 2. Langkah Detail

### a) Tentukan *scope* & *audience*

- **Fokus:** *body copy* + struktur isi buku **pemahaman praktik pengomposan** (unsur, perawatan, proses dekomposisi vs fermentasi POC, pengelolaan lanjutan POC, atasi masalah, istilah ringkas).
- **Audience:** warga, pengurus RW, petugas lapangan, mahasiswa KKN, serta tim desain/layout yang akan mengembangkan buku aslinya.
- **Output:** [drafts/book-praktik.md](drafts/book-praktik.md) (draft naskah & struktur) → nanti `final/`.

### b) Kumpulkan & pangkas data referensi

- Sumber utama: [notes/mynotes.md](notes/mynotes.md) dan [notes/compressed-mynotes.md](notes/compressed-mynotes.md) (pendalaman materi: unsur pengomposan, air lindi/POC, perbandingan metode, teori pendukung).
- Sumber pendukung: [notes/informasi-metode.md](notes/informasi-metode.md) (detail metode) dan [notes/notes.md](notes/notes.md) (arah proyek & prioritas).
- Rangkum menjadi *body copy* inti per topik: aturan pakai, langkah praktis, catatan kunci, dan kendala lapangan.

### c) Susun struktur bagian buku (langsung ke pemahaman)

Langsung masuk ke pemahaman praktis tanpa pembuka formal:

1. **Empat Unsur Penting Pengomposan** (bahan hijau, bahan coklat, aktivator EM4+molase, kapur dolomit)
2. **Merawat Media Kompos Sehari-hari** (kelembapan, udara & suhu, tanda matang)
3. **Proses Dekomposisi vs Fermentasi POC** (perbedaan & perawatan)
4. **Pengelolaan Lanjutan Air Lindi / POC** (fotolisis, buka tutup, pengenceran)
5. **Atasi Masalah Cepat** (Benar vs Salah di lapangan)
6. **Istilah Ringkas**

### d) Tulis *body copy* per topik dengan template

Template *body copy* tiap topik:

1. **Tujuan & Hasil** (apa yang dipahami/dicapai) + **Estimasi/Kapan**
2. **Bahan/Alat** (jika ada)
3. **Aturan Pakai / Langkah Praktis**
4. **Catatan Kunci** (hal yang wajib diingat)
5. **Atasi Masalah** (*troubleshooting* ringkas)
6. **Penanda Slot Foto/Ilustrasi** `![...]` (catatan kebutuhan visual untuk buku asli)

### e) Penanda visual & tabel

- **Tanpa diagram Mermaid** di dalam [book-praktik.md](drafts/book-praktik.md).
- **Tabel:** dipakai untuk ringkasan unsur, perbandingan Benar vs Salah, dan istilah ringkas.
- **Slot foto:** `![Foto: ...](images/nama.png)` sebagai penanda aset visual yang disediakan pengguna. Jangan generate gambar otomatis.

### f) Review teknis & uji coba

- Review dengan pendamping (Pak Aang) & pengurus RW.
- Cek apakah *body copy* mudah dipahami tanpa penjelasan lisan dan sesuai alur buku.
- Uji coba langkah di lapangan; catat dan perbaiki kendala.

### g) Finalisasi & checkpoint

- Pindahkan ke `final/` setelah disetujui pengguna (atau serahkan *body copy* final ke tahap desain buku).
- Simpan checkpoint via CLI saat pengguna meminta ("save"/"checkpoint").

---

## 3. Contoh Template *Body Copy* Topik (Alur)

Tujuan & Bahan → Aturan Pakai / Langkah Praktis → Catatan Kunci → Atasi Masalah → Penanda Slot Foto

---

## 4. Catatan

- Konsisten: satu `#` heading per file; blank line sekitar heading/list/code block.
- Fokus pada kualitas *body copy* dan kejelasan struktur buku, bukan mengejar panjang teks.
- Bahasa Indonesia sederhana; hindari jargon tanpa penjelasan.
- Word count berbasis `projects/**/*.md`; jangan menambah filler.
- Gambar/foto adalah dokumentasi pengguna (bukan generate).
- **Draft book terkait:** [drafts/book-praktik.md](drafts/book-praktik.md) (nama dipilih untuk sejajar dengan [drafts/book-metode.md](drafts/book-metode.md)).
