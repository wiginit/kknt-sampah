# Panduan Penyusunan Body Copy Buku Metode ([book-metode.md](drafts/book-metode.md))

Dokumen ini adalah **panduan (meta-guide)** untuk menyusun [drafts/book-metode.md](drafts/book-metode.md).  
**Sifat dokumen:** [book-metode.md](drafts/book-metode.md) **bukan buku jadi yang sudah di-layout penuh**, melainkan **naskah *body copy* dan kerangka struktur buku** yang menjadi bahan baku pengembangan buku aslinya (desain/layout).

---

## 0. Tujuan & Prinsip

Menyusun *body copy* dan struktur buku panduan metode pengolahan sampah yang:
- **Bukan buku formal & tanpa pembuka panjang:** tanpa bab *Pendahuluan*, tanpa *Peta Pilihan*, dan tanpa bab *Pemilahan* terpisah—langsung masuk ke metode yang dicari warga/petugas pendamping.
- **Alur *baca → paham → aksi*:** buku ini mendampingi petugas saat mengedukasi warga di lapangan, sehingga warga bisa langsung mencari metode yang diinginkan dan melihat cara membuat, mengisi, mengelola, hingga memanennya.
- **Fokus penuh pada *body copy*:** kalimat padat, jelas, langsung ke aksi, dan siap dipindahkan ke desain buku asli.
- **Tanpa Mermaid & tanpa Checklist:** tidak memakai diagram Mermaid dan tidak memakai daftar centang (`- [ ]`) di dalam buku; penanda foto/ilustrasi (`![...]`) cukup sebagai *placeholder* kebutuhan gambar untuk buku asli.
- **Tanpa istilah internal program:** hindari penyebutan istilah internal (seperti *Gober*, *Buruan Sae*, *Gaslah*); gunakan bahasa umum yang langsung dipahami warga (misalnya *petugas*, *media tanam kebun*).

**Prinsip penulisan:** *less teori, more praktek*; bahasa Indonesia sederhana, ramah warga, langsung ke aksi, dan minim istilah asing tanpa penjelasan.

---

## 1. Alur Pembuatan

```mermaid
flowchart TD
    A["a Tentukan scope & audience"] --> B["b Pangkas & pilah data dari notes/"]
    B --> C["c Susun struktur bab buku"]
    C --> D["d Tulis body copy per metode"]
    D --> E["e Tambah penanda slot foto & tabel ringkas"]
    E --> F["f Review teknis & uji coba"]
    F --> G["g Finalisasi & simpan checkpoint"]
```

---

## 2. Langkah Detail

### a) Tentukan *scope* & *audience*
- **Fokus:** *body copy* + struktur isi buku panduan metode pengolahan sampah (skala RW dan skala rumah tangga).
- **Audience:** warga, pengurus RW, petugas (Gober/Gaslah), mahasiswa KKN, serta tim desain/layout yang akan mengembangkan buku aslinya.
- **Output:** [drafts/book-metode.md](drafts/book-metode.md) (draft naskah & struktur) → nanti `final/`.

### b) Kumpulkan & pangkas data referensi
- Sumber data: [notes/informasi-metode.md](notes/informasi-metode.md) (detail metode), namun **pangkas dan sesuaikan cakupan metode berdasarkan prioritas di [notes/notes.md](notes/notes.md)**:
  - **Skala RW:** Bata Terawang (serta catatan variasi **rumah daun** yang terhubung langsung ke bedengan tanaman) dan Komposter Buis Beton (serta catatan variasi lebih sederhana berupa ***compost pit***, fokus kompos padat).
  - **Skala Rumah Tangga:** Drum Komposter (tersedia di sebagian besar RW; ada varian fokus kompos padat saja maupun yang menghasilkan POC), Loseda (ada variasi terintegrasi pot/lapisan tanah + keran bawah yang menghasilkan POC; mekanismenya perlu dicek lagi), dan Ember Tumpuk (menjadi alternatif utama pengganti **Kang Empos** karena tidak butuh kompos *starter* awal—cukup aktivator EM4 + molase). **Kang Empos** tidak lagi diprioritaskan berdasarkan temuan lapangan (`k5`) karena banyak unit rusak/dibuang serta kendala kesiapan teknis dan koordinasi. *(Tambahkan catatan proses lanjutan POC air lindi untuk Drum Komposter varian POC & Ember Tumpuk).*
  - *(Catatan lapangan baru `k5` untuk Drum Komposter—hanya mention, belum ubah langkah: proses pembuatan di RW 02 [sampah dicacah di atas terpal/kain, dicampur unsur coklat (menyeimbangkan nitrogen dan karbon) + bahan kering seperti serbuk gergaji (membentuk rongga udara), ditambah EM4 + molase, diaduk hingga merata, lalu terpal/kain diangkat untuk memasukkan campuran ke komposter] dan masalah lubang aerasi [pipa bagian dalam & koneksi udara luar pada dinding tong drum belum dilubangi dengan baik, sehingga udara untuk proses aerobik kurang masuk].)*
  - *(Tambahkan subsection **2.2.1 Drum Komposter — Varian Fokus Kompos Padat (Tanpa Pengambilan POC)**: proses sama dengan 2.2 tanpa kran/penampung POC; mekanisme detail (desain, ada/tidaknya saluran pembuangan, pengelolaan air lindi) masih perlu dipastikan.)*
- Sumber rujukan: [notes/reference.md](notes/reference.md) (buku/panduan) dan [notes/mynotes.md](notes/mynotes.md) (pemahaman praktik & detail teknis).
- Rangkum per metode menjadi *body copy* inti: tujuan/hasil, bahan, langkah praktis, catatan kunci, dan kendala lapangan.

### c) Susun struktur bagian buku (langsung ke metode)
Langsung mulai dari metode yang dicari warga/petugas tanpa pembuka formal:

1. **Praktik Skala RW** (Bata Terawang / Rumah Daun, Komposter Buis Beton / *Compost Pit*)
2. **Praktik Skala Rumah Tangga** (Drum Komposter + varian non-POC, Loseda, Ember Tumpuk — *catatan: Kang Empos ditangguhkan sesuai temuan `k5`*)
3. **Pemahaman Praktik Proses Kompos & Pengelolaan POC** (4 unsur penting, perawatan harian, pengelolaan lanjutan air lindi)
4. **Perbandingan Cepat, Atasi Masalah, & Istilah Ringkas**

### d) Tulis *body copy* per metode dengan template
Template *body copy* tiap metode:
1. **Tujuan & Hasil** (kompos padat atau kompos + POC) + **Estimasi Panen**
2. **Bahan/Alat**
3. **Pembuatan Media** (persiapan wadah/unit & susunan awal)
4. **Struktur Media** (susunan lapisan dari dasar ke atas dan fungsi tiap lapisan)
5. **Cara Memasukkan Sampah Organik** (aturan pengisian harian + penutup unsur coklat)
6. **Cara Pengelolaan & Panen** (perawatan berkala per X hari, tanda matang berdurasi X, dan cara mengambil hasil kompos/POC)
7. **Atasi Masalah** (*troubleshooting* ringkas)
8. **Penanda Slot Foto/Ilustrasi** `![...]` (catatan kebutuhan visual untuk buku asli)

### e) Penanda visual & tabel
- **Tanpa diagram Mermaid** di dalam [book-metode.md](drafts/book-metode.md).
- **Tabel:** dipakai hanya untuk ringkasan unsur, perbandingan metode, dan *Benar vs Salah*.
- **Slot foto:** `![Foto: ...](images/nama.png)` sebagai penanda aset visual yang disediakan pengguna. Jangan generate gambar otomatis.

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
    A["Tujuan & Bahan"] --> B["Pembuatan & Struktur Media"]
    B --> C["Cara Memasukkan Sampah"]
    C --> D["Pengelolaan & Panen"]
    D --> E["Atasi Masalah"]
    E --> F["Penanda Slot Foto"]
```

---

## 4. Catatan

- Konsisten: satu `#` heading per file; blank line sekitar heading/list/code block.
- Fokus pada kualitas *body copy* dan kejelasan struktur buku, bukan mengejar panjang teks.
- Bahasa Indonesia sederhana; hindari jargon tanpa penjelasan.
- Word count berbasis `projects/**/*.md`; jangan menambah filler.
- Gambar/foto adalah dokumentasi pengguna (bukan generate).
