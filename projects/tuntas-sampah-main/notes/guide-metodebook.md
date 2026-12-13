# Panduan Penyusunan Body Copy Buku Metode (`book-metode.md`)

Dokumen ini adalah **panduan (meta-guide)** untuk menyusun `drafts/book-metode.md`.  
**Sifat dokumen:** `book-metode.md` **bukan buku jadi yang sudah di-layout penuh**, melainkan **naskah *body copy* dan kerangka struktur buku** yang menjadi bahan baku pengembangan buku aslinya (desain/layout).

---

## 0. Tujuan & Prinsip

Menyusun *body copy* dan struktur buku panduan metode pengolahan sampah yang:
- **Bukan buku formal:** tanpa bab *Pendahuluan* panjang atau basa-basi akademik—langsung masuk ke poin praktik.
- **Alur *baca → paham → aksi*:** ditujukan untuk warga dan petugas praktisi langsung di lapangan; bukan sekadar membaca teori, melainkan membaca untuk langsung mengerti apa yang harus dilakukan dan langsung mempraktikkannya.
- **Fokus pada *body copy*:** kalimat padat, jelas, langsung ke aksi (langkah bernomor), dan siap dipindahkan ke desain buku asli.
- **Struktur ringkas & jelas:** alur bagian mengikuti prioritas lapangan di `notes/notes.md`.
- **Visual secukupnya untuk pengembangan:** diagram **Mermaid** dipakai untuk membantu keterbacaan (*readability*) saat penyusunan dan review konten sebelum masuk ke desain visual asli; penanda foto/ilustrasi (`![...]`) cukup sebagai *placeholder* kebutuhan gambar.

**Prinsip penulisan:** *less teori, more praktek*; bahasa Indonesia sederhana, ramah warga, langsung ke aksi, dan minim istilah asing tanpa penjelasan.

---

## 1. Alur Pembuatan

```mermaid
flowchart TD
    A["a Tentukan scope & audience"] --> B["b Pangkas & pilah data dari notes/"]
    B --> C["c Susun struktur bab buku"]
    C --> D["d Tulis body copy per metode"]
    D --> E["e Tambah Mermaid (bantu baca dev) & penanda foto"]
    E --> F["f Review teknis & uji coba"]
    F --> G["g Finalisasi & simpan checkpoint"]
```

---

## 2. Langkah Detail

### a) Tentukan *scope* & *audience*
- **Fokus:** *body copy* + struktur isi buku panduan metode pengolahan sampah (skala RW dan skala rumah tangga).
- **Audience:** warga, pengurus RW, petugas (Gober/Gaslah), mahasiswa KKN, serta tim desain/layout yang akan mengembangkan buku aslinya.
- **Output:** `drafts/book-metode.md` (draft naskah & struktur) → nanti `final/`.

### b) Kumpulkan & pangkas data referensi
- Sumber data: `notes/informasi-metode.md` (detail metode), namun **pangkas dan sesuaikan cakupan metode berdasarkan prioritas di `notes/notes.md`**:
  - **Skala RW:** Bata Terawang dan Komposter Buis Beton (fokus kompos padat).
  - **Skala Rumah Tangga:** Kang Empos, Drum Komposter, Loseda, dan Ember Tumpuk (tambahkan catatan proses lanjutan POC air lindi untuk Drum Komposter & Ember Tumpuk).
- Sumber rujukan: `notes/reference.md` (buku/panduan) dan `notes/mynotes.md` (pemahaman praktik & detail teknis).
- Rangkum per metode menjadi *body copy* inti: tujuan/hasil, bahan, langkah praktis, catatan kunci, dan kendala lapangan.

### c) Susun struktur bagian buku (langsung ke praktik)
Hindari bab pembuka formal; langsung mulai dari peta pilihan cepat & aksi praktik:

```mermaid
flowchart LR
    A["Peta Pilihan Cepat"] --> B["Pemilahan SOD"]
    B --> C["Praktik Skala RW"]
    C --> D["Praktik Skala Rumah Tangga"]
    D --> E["Pemahaman Praktik & Atasi Masalah"]
    E --> F["Perbandingan & Istilah Ringkas"]
```

### d) Tulis *body copy* per metode dengan template
Template *body copy* tiap metode:
1. **Tujuan & Hasil Akhir** (kompos padat atau kompos + POC)
2. **Bahan & Alat**
3. **Langkah Praktis** (*body copy* bernomor, singkat, dan jelas)
4. **Diagram Alur (Mermaid)** — opsional sebagai alat bantu keterbacaan saat pengembangan
5. **Checklist / Poin Kunci**
6. **Kendala Lapangan (*Troubleshooting*)**
7. **Penanda Slot Foto/Ilustrasi** `![...]` (catatan kebutuhan visual untuk buku asli)

### e) Peran visualisasi saat pengembangan
- **Mermaid:** dipakai untuk mempermudah penulis dan tim membaca alur proses/struktur selama tahap *drafting*, bukan sebagai hasil cetak akhir.
- **Tabel:** dipakai untuk perbandingan ringkas metode atau takaran.
- **Slot foto:** `![Ilustrasi ...](images/nama.png)` sebagai penanda aset visual yang disediakan pengguna. Jangan generate gambar otomatis.

### f) Review teknis & uji coba
- Review dengan pendamping (Pak Aang) & pengurus RW.
- Cek apakah *body copy* mudah dipahami tanpa penjelasan lisan dan sesuai alur buku.
- Uji coba langkah di lapangan; catat dan perbaiki kendala.

### g) Finalisasi & checkpoint
- Pindahkan ke `final/` setelah disetujui pengguna (atau serahkan *body copy* final ke tahap desain buku).
- Simpan checkpoint via CLI saat pengguna meminta ("save"/"checkpoint").

---

## 3. Contoh Template *Body Copy* Metode (Alur)

```mermaid
flowchart LR
    A["Tujuan & Hasil"] --> B["Bahan/Alat"]
    B --> C["Body Copy Langkah 1..n"]
    C --> D["Mermaid (Bantu Baca Dev)"]
    D --> E["Checklist & Troubleshooting"]
    E --> F["Penanda Slot Foto"]
```

---

## 4. Catatan

- Konsisten: satu `#` heading per file; blank line sekitar heading/list/code block.
- Fokus pada kualitas *body copy* dan kejelasan struktur buku, bukan mengejar panjang teks.
- Bahasa Indonesia sederhana; hindari jargon tanpa penjelasan.
- Word count berbasis `projects/**/*.md`; jangan menambah filler.
- Gambar/foto adalah dokumentasi pengguna (bukan generate).
