# Panduan Cara Membuat Buku Panduan Informasi Metode Pengolahan Sampah

Dokumen ini adalah panduan (meta-guide) untuk menyusun **buku panduan (guide book)** tentang metode-metode pengolahan sampah, berbasis data yang sudah dirangkum di `informasi-metode.md` dan referensi di `reference.md`.

---

## 1. Tujuan & Ruang Lingkup

- **Tujuan:** menyediakan panduan praktis bagi warga, pengurus RW, petugas (Gaslah/Gober), dan mahasiswa KKN untuk memilih dan mempraktikkan metode pengolahan sampah yang sesuai.
- **Ruang lingkup:** metode terpusat (skala RW/petugas) dan mandiri (skala rumah tangga), plus pemilahan di sumber.
- **Luaran:** buku panduan (cetak/digital) dengan langkah-langkah, gambar/diagram, troubleshooting, dan sumber.

---

## 2. Target Pembaca

- Warga umum (pemula) — bahasa sederhana, langkah visual.
- Pengurus RW / kader Buruan Sae — fokus skala komunal.
- Petugas lapangan (Gaslah/Gober) — fokus SOP & kapasitas.
- Mahasiswa KKN — fokus edukasi & inovasi.

---

## 3. Struktur Buku (Outline)

1. **Kata Pengantar & Tujuan**
2. **Pengantar Pengelolaan Sampah Berbasis Sumber** (pemilahan, 3R, RW KBS)
3. **Peta Metode** (klasifikasi terpusat vs mandiri) + diagram
4. **Bagian A: Metode Terpusat (Skala RW/Petugas)**
   - Bata Terawang (Rumah Daun)
   - Rumah Kompos & Drum Komposter
   - Komposter Buis Beton (Teba Modern)
   - Biokonversi Maggot (BSF)
   - Silase (Fermentasi Pakan Ternak)
5. **Bagian B: Metode Mandiri (Skala Rumah Tangga)**
   - Pemilahan SOD di Sumber
   - Kang Empos
   - Ember Tumpuk
   - Loseda
6. **Perbandingan Metode** (tabel: skala, waktu panen, produk, kapasitas)
7. **Panduan Pemilihan Metode** (decision tree: ruang, waktu, tujuan)
8. **Troubleshooting / Kesalahan Umum & Solusi** (Benar vs Salah)
9. **Glosarium** (SOD, BSF, POC, kasgot, EM4, molase, RW KBS, Gaslah, Gober)
10. **Daftar Referensi** (dari `reference.md`)
11. **Lampiran** (template checklist, jadwal edukasi, format laporan)

---

## 4. Template Isi per Metode

Untuk setiap metode, gunakan struktur berikut:

- **Nama Metode** (+ alias)
- **Deskripsi singkat** (1–2 kalimat)
- **Bahan & Alat** (daftar)
- **Tahapan** (langkah bernomor)
- **Diagram alur** (Mermaid / gambar)
- **Keunggulan**
- **Catatan & Kesalahan Umum**
- **Waktu panen & produk**
- **Sumber referensi**

---

## 5. Visualisasi & Format

- Gunakan **Mermaid** untuk diagram alur (flowchart) agar mudah dipelihara.
- Gunakan **tabel** untuk perbandingan dan bahan/alat.
- Tambahkan **infografis Benar vs Salah** (foto nyata) untuk troubleshooting.
- Konsisten: satu `#` heading per file/bab, blank line sekitar heading/list/code block.
- Gunakan bahasa Indonesia yang sederhana; hindari jargon tanpa penjelasan.

---

## 6. Proses Penyusunan (Workflow)

1. **Kumpulkan data** dari `informasi-metode.md` dan `reference.md`.
2. **Draft per metode** di `drafts/` (satu file per bab/metode).
3. **Review teknis** dengan pendamping (Pak Aang) dan pengurus RW.
4. **Edit & format** (Mermaid, tabel, glosarium).
5. **Uji coba lapangan** (validasi langkah dengan warga).
6. **Finalisasi** ke `final/` setelah disetujui pengguna.
7. **Simpan checkpoint** via CLI setelah setiap bab selesai.

---

## 7. Checklist Kualitas

- [ ] Setiap metode punya deskripsi, bahan, tahapan, keunggulan, catatan.
- [ ] Diagram alur (Mermaid) valid dan terbaca.
- [ ] Tabel perbandingan konsisten.
- [ ] Glosarium mencakup semua singkatan.
- [ ] Sumber dicantumkan per metode.
- [ ] Tidak ada meta-komentar AI dalam teks final.
- [ ] Bahasa konsisten dengan voice penulis (lihat `README.md` & `outline.md`).

---

## 8. Catatan

- Word count berbasis `projects/**/*.md`; jangan menambah filler.
- Pindahkan ke `final/` hanya setelah pengguna menyetujui.
- Checkpoint hanya disimpan saat pengguna meminta ("save"/"checkpoint").