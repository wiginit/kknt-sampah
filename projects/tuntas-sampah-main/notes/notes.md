# Panduan Cara Membuat Buku Panduan (guide-book.md)

Dokumen ini adalah **panduan (meta-guide)** untuk menyusun `drafts/guide-book.md`.  
Fokus: langkah praktis a), b), c) + visualisasi agar proses pembuatan mudah dipahami.

---

## 0. Tujuan

Menyusun buku panduan pengolahan sampah yang:
- mudah dipraktekan (langkah bernomor),
- banyak visualisasi (diagram + slot foto),
- detail dan konsisten.

**Prinsip:** less teori, more praktek; visual gambaran (diagram & slot foto) untuk memudahkan pemahaman.
**Prinsip tambahan:** langkah ramah pengguna (mudah diikuti), minim istilah asing yang tidak diketahui; gunakan bahasa sederhana.

---

## 1. Alur Pembuatan (Visual)

```mermaid
flowchart TD
    A["a Tentukan tujuan & audience"] --> B["b Kumpulkan data & referensi"]
    B --> C["c Susun struktur bab"]
    C --> D["d Tulis per metode template"]
    D --> E["e Tambah visualisasi Mermaid + slot foto"]
    E --> F["f Review teknis & uji coba"]
    F --> G["g Finalisasi & simpan checkpoint"]
```

---

## 2. Langkah Detail

### a) Tentukan tujuan & audience
- Tujuan: panduan praktis pengolahan sampah (rumah tangga & RW).
- Audience: warga, pengurus RW, petugas, mahasiswa KKN.
- Output: `drafts/guide-book.md` (draft) → nanti `final/`.

### b) Kumpulkan data & referensi
- Sumber data: `notes/informasi-metode.md` (detail metode).
- Sumber rujukan: `notes/reference.md` (buku/panduan).
- Rangkum per metode: deskripsi, bahan, tahapan, keunggulan, kemungkinan masalah.

### c) Susun struktur bab
Gunakan struktur berikut (visual):

```mermaid
flowchart LR
    A["Pendahuluan"] --> B["Peta Pilihan Metode"]
    B --> C["Pemilahan SOD"]
    C --> D["Metode Mandiri"]
    D --> E["Metode Terpusat"]
    E --> F["Perbandingan"]
    F --> G["Glosarium"]
    G --> H["Referensi"]
```

### d) Tulis per metode dengan template
Template tiap metode:
1. **Tujuan**
2. **Bahan/Alat**
3. **Langkah** (bernomor)
4. **Diagram alur** (Mermaid)
5. **Checklist**
6. **Troubleshooting**
7. **Slot foto** `![...]`

### e) Tambah visualisasi
- Mermaid: flowchart langkah (mudah dibaca).
- Tabel: perbandingan metode.
- Slot foto: `![Ilustrasi ...](images/nama.png)` (foto disediakan pengguna).
- Jangan generate gambar otomatis.

### f) Review teknis & uji coba
- Review dengan pendamping (Pak Aang) & pengurus RW.
- Uji coba langkah di lapangan; catat kendala.
- Perbaiki kemungkinan masalah.

### g) Finalisasi & checkpoint
- Pindahkan ke `final/` setelah disetujui pengguna.
- Simpan checkpoint via CLI saat pengguna meminta ("save"/"checkpoint").

---

## 3. Contoh Template Metode (Visual)

```mermaid
flowchart LR
    A["Tujuan"] --> B["Bahan/Alat"]
    B --> C["Langkah 1..n"]
    C --> D["Diagram Alur"]
    D --> E["Checklist"]
    E --> F["Troubleshooting"]
    F --> G["Slot Foto"]
```

---

## 4. Catatan

- Konsisten: satu `#` heading per file; blank line sekitar heading/list/code block.
- Bahasa Indonesia sederhana; hindari jargon tanpa penjelasan.
- Word count berbasis `projects/**/*.md`; jangan menambah filler.
- Gambar/foto adalah dokumentasi pengguna (bukan generate).
