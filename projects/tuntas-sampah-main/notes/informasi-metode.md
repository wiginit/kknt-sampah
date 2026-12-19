# Informasi Detail Metode Pengolahan Sampah (Sumber: Internet)

Dokumen ini merangkum informasi detail (dari pencarian internet) terkait metode-metode pengolahan sampah yang disebut dalam [rangkuman-info.md](rangkuman-info.md), baik skala terpusat (RW/petugas) maupun skala rumah tangga (mandiri warga). Tiap metode mencakup deskripsi, bahan/alat, tahapan, keunggulan, catatan praktik, dan diagram alur (Mermaid).

---

## 0. Peta Klasifikasi Metode

```mermaid
flowchart TD
    A["Sampah Organik"] --> B{Skala Pengolahan?}
    B -->|Terpusat RW/Petugas| C1["Bata Terawang Rumah Daun"]
    B -->|Terpusat RW/Petugas| C2["Rumah Kompos & Drum Komposter"]
    B -->|Terpusat RW/Petugas| C3["Komposter Buis Beton Teba Modern"]
    B -->|Terpusat RW/Petugas| C4["Biokonversi Maggot BSF"]
    B -->|Terpusat RW/Petugas| C5["Fermentasi Pakan Ternak Silase"]
    B -->|Mandiri Rumah Tangga| D1["Pemilahan SOD di Sumber"]
    B -->|Mandiri Rumah Tangga| D2["Kang Empos"]
    B -->|Mandiri Rumah Tangga| D3["Ember Tumpuk"]
    B -->|Mandiri Rumah Tangga| D4["Loseda Lodong Sesa Dapur"]
```

---

## Perbandingan Singkat Metode

| Metode | Skala | Waktu Panen | Produk Utama | Kapasitas | Biaya Alat/Bahan/Pemeliharaan |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Bata Terawang | RW/Petugas | 5 minggu – 3 bulan | Kompos | ratusan kg/hari | Sedang–Tinggi (bata, seng, bioaktivator) |
| Rumah Kompos & Drum Komposter | RW/Rumah tangga | 4–8 minggu | Kompos (+POC) | drum 120 L | Sedang (drum, bor, kran, EM4, molase) |
| Komposter Buis Beton | RW/Komunal | 1–3 bulan | Kompos | 5–10 kg/titik/hari | Sedang–Tinggi (buis beton, gali, tutup) |
| Biokonversi Maggot (BSF) | RW/Rumah tangga | 7–14 hari | Maggot + Kasgot | 60–70% reduksi | Sedang (wadah, seng, pakan, saringan) |
| Silase | Peternakan/RW | 7–21 hari | Pakan ternak | drum/karung | Sedang (chopper, drum, terpal, EM4, molase) |
| Pemilahan SOD | Rumah tangga | — | Bahan baku | — | Rendah (wadah berlabel) |
| Kang Empos | Rumah tangga | ±1 bulan | Kompos | ember | Rendah (ember bekas, karung, gabah) |
| Ember Tumpuk | Rumah tangga | ±4 minggu | Kompos + POC | 2 ember 20 L | Rendah–Sedang (2 ember, bor, kran) |
| Loseda | Rumah tangga | 1–3 bulan | Kompos | ±3 kg/pipa | Rendah–Sedang (pipa PVC, bor, tutup) |

---

## A. Metode Pengolahan Terpusat (Skala RW / Petugas)

### 1. Bata Terawang (Rumah Daun)

- **Deskripsi:** Sarana pengomposan sampah organik menggunakan susunan bata merah berongga (kubus) agar oksigen masuk (proses aerob). Biasanya berukuran ±1 m³, dilengkapi pintu kecil di bagian bawah untuk panen kompos, dan ditutup (seng) agar tidak kena air hujan.
- **Bahan/Alat:** Bata merah, semen (opsional), penutup seng, sampah organik (daun kering sapuan petugas Gober + sisa makanan), larutan bioaktivator (air + bakteri pengurai), tanah.
- **Tahapan:**
  1. Bangun bak/kubus bata berongga ±1 m³ dengan pintu panen di bawah dan penutup.
  2. Masukkan sampah organik harian dari beberapa rumah tangga/RT.
  3. Siram dengan larutan bioaktivator (air + bakteri) setiap sore.
  4. Biarkan terurai; panen kompos setelah ±5 minggu (bisa 2–3 bulan tergantung volume).
  5. Kompos digunakan untuk media tanam kebun (Buruan Sae).

```mermaid
flowchart LR
    A["Bangun bak bata berongga ±1 m3"] --> B["Masukkan sampah organik harian"]
    B --> C["Siram bioaktivator setiap sore"]
    C --> D["Inkubasi ±5 minggu"]
    D --> E["Panen kompos"]
    E --> F["Media tanam kebun Buruan Sae"]
```

- **Keunggulan:** semua jenis sampah organik bisa diolah; skala komunitas dengan kapasitas besar (hingga ratusan kg/hari); proses cepat karena aerasi baik; hasil kompos bagus; panen mudah; perawatan minimal; air hujan tidak masuk; tidak berbau busuk.
- **Catatan:** perlu penutup dan penyiraman bioaktivator agar tidak berbau; kapasitas besar (contoh RW 14 Bandung: 4 unit bata terawang).
- **Catatan (Buruan Sae):** Buruan Sae bukan metode pengolahan sampah, melainkan program pemanfaatan hasil (kebun produktif) yang memakai kompos/kasgot sebagai media tanam/pupuk (bagian integrasi Karaksa Sae).
- **Sumber:** DLH Kota Bandung (infografis Bata Terawang), Kompas advertorial "Sampah Organik Rumah Tangga Metode Bata Terawang dan Biokonversi Maggot BSF", Jurnal JERNIH Vol. 3 No. 2 (2025).

### 2. Rumah Kompos & Drum Komposter

- **Deskripsi:** Pengomposan terkontrol dengan wadah tertutup (drum/wadah) yang menghasilkan kompos padat (dan POC pada drum berventilasi/kran). Bahan organik dicacah 3–4 cm, disusun berlapis.
- **Bahan/Alat:** Drum/wadah (plastik/metal), bor (untuk lubang aerasi), kran (untuk POC), sampah organik (sisa sayur/buah, kulit buah, cangkang telur), bahan karbon (daun kering, kertas/egg tray), tanah/kompos jadi, bioaktivator (EM4), molase, kapur dolomit, air, pengaduk.
- **Tahapan:**
  1. Siapkan drum; buat lubang aerasi (dan kran di bagian bawah untuk POC).
  2. Kumpulkan & pilah sampah organik; cacah 3–4 cm.
  3. Susun berlapis di drum: unsur cokelat/karbon di dasar, unsur hijau/nitrogen di tengah, ditutup unsur cokelat/tanah.
  4. Aktifkan EM4 + molase minimal 1×24 jam, lalu semprotkan ke campuran (±250–500 ml).
  5. Jika berbau/asam/berbelatung, taburi kapur dolomit dan aduk.
  6. Tutup rapat; aduk 1×/minggu untuk aerasi.
  7. Panen kompos setelah 4–8 minggu (tanda: warna cokelat kehitaman, berbau tanah, berbutir halus).

```mermaid
flowchart LR
    A["Siapkan drum + aerasi/kran"] --> B["Pilah & cacah 3-4 cm"]
    B --> C["Susun berlapis C/N"]
    C --> D["Aktivasi EM4+molase 24 jam"]
    D --> E["Semprot & aduk"]
    E --> F["Tutup rapat"]
    F --> G["Panen 4-8 minggu"]
```

- **Keunggulan:** menghasilkan kompos padat (dan POC); cocok skala rumah tangga/komunal; mengurangi bau & hama karena tertutup; rasio C:N ideal 3:1 (cokelat:hijau).
- **Catatan:** EM4 harus diaktifkan dulu dengan molase 1×24 jam (bakteri "tidur" jika langsung); jangan terlalu kering/basah; sirkulasi udara harus dijaga.
- **Sumber:** Bantul (surat edaran pengolahan sampah organik di rumah), Politeknik Negeri Jember (drum komposter), Kementerian Kesehatan (kompos sederhana), BBPP Lembang, buku manual kompos.

### 3. Komposter Buis Beton (Teba Modern / Biopori Jumbo)

- **Deskripsi:** Penggalian tanah dan pemasangan buis beton (diameter ±80–100 cm, kedalaman ±100 cm) sebagai komposter komunal/TPS 3R atau "Teba modern". Target 3 lubang komposter per RW.
- **Bahan/Alat:** Buis beton, sekop, tanah, sampah organik, air, penutup.
- **Tahapan:**
  1. Gali lubang ± diameter buis, kedalaman ±100 cm.
  2. Pasang buis beton vertikal; buat tutup.
  3. Masukkan sampah organik sedikit demi sedikit.
  4. Biarkan terurai secara alami; panen kompos setelah 1–3 bulan.

```mermaid
flowchart LR
    A["Gali lubang ±100 cm"] --> B["Pasang buis beton vertikal"]
    B --> C["Masukkan sampah organik"]
    C --> D["Inkubasi 1-3 bulan"]
    D --> E["Panen kompos"]
```

- **Keunggulan:** tahan lama; kapasitas besar (5–10 kg sampah/titik/hari); mengurangi TPA; meningkatkan resapan air (biopori); cocok untuk kawasan padat.
- **Catatan:** keberhasilan tergantung kelembaban dan pengecekan rutin; panen pertama bisa belum optimal.
- **Sumber:** Hutama Karya & BUMN (biopori jumbo Cipinang Cempedak), Bali Bersih Sampah (Teba modern), Universitas Muhammadiyah Gorontalo (LRB/Teba modern), Jurnal Krepa (komposter beton Teba modern).

### 4. Biokonversi Maggot (BSF / Black Soldier Fly)

- **Deskripsi:** Menggunakan larva Black Soldier Fly (*Hermetia illucens*) untuk mengurai Sampah Organik Dapur (SOD) menjadi maggot (pakan ternak/ikan) dan kasgot (pupuk).
- **Bahan/Alat:** Wadah/kandang budidaya, Sampah Organik Dapur (dicincang), telur/prepupa BSF, saringan, air.
- **Tahapan:**
  1. Siapkan wadah budidaya (ember/kotak kayu/barang bekas).
  2. Tambahkan sampah organik (dicincang) sebagai media/pakan.
  3. Letakkan telur/prepupa BSF; tutup dengan seng bergelombang agar lalat bisa masuk/keluar.
  4. Maggot mengurai sampah 7–14 hari (sampah dikurangi 60–70%).
  5. Panen maggot (prepupa) setelah 14–24 hari; pisahkan dari kasgot dengan saringan.
  6. Maggot diolah menjadi pakan ternak/ikan (protein 37–50%); kasgot diolah menjadi pupuk organik.

```mermaid
flowchart LR
    A["Wadah budidaya"] --> B["Tambah sampah cincang"]
    B --> C["Letakkan telur BSF"]
    C --> D["Penguraian 7-14 hari"]
    D --> E["Panen maggot & kasgot"]
    E --> F["Maggot: pakan ternak/ikan"]
    E --> G["Kasgot: pupuk organik"]
```

- **Keunggulan:** cepat (7–14 hari vs kompos 1–3 bulan); mengurangi volume besar; menghasilkan produk bernilai ekonomi; teknologi sederhana.
- **Catatan:** perlu pengelolaan bau & hama; kualitas maggot/kasgot tergantung jenis sampah (campuran sampah menghasilkan protein & NPK lebih baik).
- **Sumber:** DRHPM Unpad (budidaya maggot), Politeknik Negeri Jember, Universitas Mataram (pemanenan maggot/kasgot), KKP (budidaya maggot), Unhas (biokonversi BSF), Springer (circular bioeconomy BSF).

### 5. Fermentasi Pakan Ternak (Silase)

- **Deskripsi:** Pengawetan hijauan pakan ternak (rumput, tebon jagung, sayuran sisa) melalui fermentasi anaerob (tanpa oksigen) agar tahan lama (musim kemarau). Dalam konteks sampah, sayuran sisa dicacah dan difermentasi.
- **Bahan/Alat:** Mesin chopper, drum plastik/karung/silo, terpal, sampah sayuran sisa, dedak/bekatul, maggot (opsional), molase (sari tebu), EM4 peternakan, air, pengaduk, timbangan.
- **Tahapan:**
  1. Cacah bahan (sayuran/rumput) 3–5 cm.
  2. Layukan hingga kadar air 40–50% (jika segar).
  3. Campur dedak (10–15%) dan maggot (opsional) secara merata.
  4. Buat larutan: molase (2–5%) + EM4 peternakan (±3 tutup botol) + air; aduk.
  5. Siram larutan ke campuran sambil diaduk hingga merata.
  6. Masukkan ke drum/karung, padatkan agar tidak ada rongga udara; tutup rapat.
  7. Fermentasi 7–21 hari di tempat teduh; cek kualitas (warna, aroma, tekstur, jamur).

```mermaid
flowchart LR
    A["Cacah 3-5 cm"] --> B["Layukan 40-50% air"]
    B --> C["Campur dedak+maggot"]
    C --> D["Larutan molase+EM4"]
    D --> E["Padatkan & tutup rapat"]
    E --> F["Fermentasi 7-21 hari"]
```

- **Keunggulan:** menyimpan pakan musim kemarau; mengurangi limbah sayur; meningkatkan nilai nutrisi; tahan hingga 6 bulan jika disimpan rapat.
- **Catatan:** pastikan wadah tertutup rapat (anaerob); hindari kontaminasi; rasio bahan sesuai resep.
- **Sumber:** BBPKH Cinagara (silase pakan lengkap), UMMI (cara mudah membuat silase), Jurnal Sains Peternakan (silase rumput odot), Dinas Peternakan Lampung, Jurnal Hilirisasi IPTEKS (silase batang pisang).

---

## B. Metode Pengolahan Mandiri (Skala Rumah Tangga)

### 1. Pemilahan SOD di Sumber

- **Deskripsi:** Memisahkan Sampah Organik Dapur (SOD) dari anorganik/residu sejak di rumah, sebelum diambil petugas Gaslah atau diolah mandiri.
- **Bahan/Alat:** Minimal 3 wadah terpisah berlabel (organik, anorganik daur ulang, residu); (opsional) wadah B3.
- **Tahapan:**
  1. Sediakan wadah terpisah di dapur/pekarangan.
  2. Pilah: organik (sisa makanan, daun), anorganik daur ulang (plastik, kertas, logam, kaca), residu (kain, pampers), B3 (baterai, lampu).
  3. Setorkan organik ke petugas Gaslah atau olah mandiri; anorganik ke bank sampah/pengepul.

```mermaid
flowchart LR
    A["Sampah rumah tangga"] --> B{Jenis?}
    B -->|Organik| C["SOD / olah mandiri"]
    B -->|Anorganik daur ulang| D["Bank sampah/pengepul"]
    B -->|Residu| E["TPA"]
    B -->|B3| F["Pengolahan khusus"]
```

- **Keunggulan:** memudahkan pengolahan; mengurangi TPA; syarat minimal 30% rumah memilah untuk sertifikasi RW KBS; dasar pengelolaan berbasis sumber.
- **Catatan:** konsistensi warga; edukasi berkelanjutan; data pemilahan memengaruhi metrik Monev.
- **Sumber:** DLH Ponorogo (tips memilah sampah), Perwal Kota Depok (pedoman teknis pengelolaan sampah), DLH Buleleng (pengelolaan sampah berbasis sumber).

### 2. Kang Empos (Karung Ember Pengomposan)

- **Deskripsi:** Teknik pengomposan sederhana menggunakan karung yang dimasukkan ke dalam ember bekas cat.
- **Bahan/Alat:** Ember bekas cat + tutup, karung, gabah, kompos starter, sampah organik (dipotong-potong), tanah, (opsional) bioaktivator.
- **Tahapan:**
  1. Masukkan karung ke dalam ember.
  2. Masukkan gabah dan kompos starter.
  3. Tambahkan sampah organik yang sudah dipotong-potong.
  4. Tutup dengan tanah, lalu tutup ember.
  5. Diamkan ±1 bulan hingga menjadi kompos.

```mermaid
flowchart LR
    A["Karung dalam ember"] --> B["Gabah + kompos starter"]
    B --> C["Tambah sampah cincang"]
    C --> D["Tutup tanah & ember"]
    D --> E["Inkubasi ±1 bulan"]
    E --> F["Kompos"]
```

- **Keunggulan:** praktis; tidak makan tempat; tidak berbau; bisa dilakukan di mana saja; cocok untuk pemula.
- **Catatan:** perlu dicacah kecil; jaga kelembaban; tidak menimbulkan bau jika ditutup rapat.
- **Sumber:** Citarum Harum (Kang Empos), Bandung Bergerak, Tempo (sosialisasi Kang Empos), Madifa Less Waste Store.

### 3. Ember Tumpuk

- **Deskripsi:** Dua ember bertingkat: ember atas (dilubangi dasarnya) menampung sampah; ember bawah menampung lindi (POC). Penguraian dibantu maggot BSF.
- **Bahan/Alat:** 2 ember (20 L) + tutup, bor, kran (ember bawah), sampah organik (buah/sayur), (opsional) EM4 + molase, maggot BSF.
- **Tahapan:**
  1. Lubangi dasar ember atas (diameter 5–8 mm) untuk pengatusan; pasang kran di ember bawah.
  2. Susun ember atas di atas ember bawah (tutup bawah dilubangi sebagai penyangga).
  3. Masukkan sampah organik (buah/sayur) ke ember atas; bisa disiram EM4+molase.
  4. Biarkan terurai dengan bantuan maggot BSF ±4 minggu.
  5. Panen POC (lindi) dari kran ember bawah; encerkan 5% + 1 liter air untuk pupuk cair.
  6. Panen kompos padat dari ember atas secara berkala.

```mermaid
flowchart LR
    A["Ember atas dilubangi"] --> B["Masukkan sampah + EM4"]
    B --> C["Penguraian BSF ±4 minggu"]
    C --> D["Lindi -> ember bawah POC"]
    C --> E["Kompos padat"]
```

- **Keunggulan:** menghasilkan dua produk (kompos padat + POC); skala rumah tangga; memanfaatkan BSF; mengurangi bau.
- **Catatan:** jaga kelembaban (tidak terlalu kering); cek rutin; keberhasilan bergantung pada kondisi sampah.
- **Sumber:** DLH Gunungkidul (sosialisasi ember tumpuk), Kompas (cara membuat kompos sistem ember tumpuk), UGM (metode ember tumpuk), Jurnal UPNYK (dinamika unsur hara ember tumpuk), Abdimasku (komposter tumpuk).

### 4. Loseda (Lodong Sesa Dapur)

- **Deskripsi:** Pipa PVC/paralon berlubang (±100–120 cm, diameter 4–6/10 inci) ditanam vertikal ke tanah; sampah dapur dimasukkan sedikit demi sedikit dan terurai menjadi kompos/pupuk.
- **Bahan/Alat:** Pipa PVC/paralon, bor, tutup pipa, tanah/pot, sampah organik (sisa makanan, sayur, buah, daun), aktivator (EM4 + molase atau air cucian beras).
- **Tahapan:**
  1. Potong pipa ±100–120 cm; bor lubang-lubang kecil di sepertiga bagian bawah (±30–40 cm) untuk sirkulasi.
  2. Tanam pipa vertikal ke tanah sedalam 30–40 cm (atau di pot/ember berisi tanah); bagian atas ±80 cm di atas permukaan.
  3. Masukkan sampah organik sedikit demi sedikit; selingi dengan daun kering (bahan karbon); siram aktivator (EM4+molase atau air cucian beras).
  4. Tutup rapat; buka tutupnya berkala agar gas keluar.
  5. Diamkan 1–3 bulan (±2 bulan) hingga kompos matang; cabut pipa dan panen kompos.
  6. Pipa bisa diisi ulang.

```mermaid
flowchart LR
    A["Pipa berlubang"] --> B["Tanam vertikal"]
    B --> C["Masukkan sampah + aktivator"]
    C --> D["Tutup rapat"]
    D --> E["Inkubasi 1-3 bulan"]
    E --> F["Panen kompos"]
```

- **Keunggulan:** bentuk tertutup mencegah bau & hama (lalat/tikus); mengembalikan unsur hara ke tanah; mengurangi TPA; murah & mudah.
- **Catatan:** kapasitas ±3 kg; jangan overload (panen butuh 1–2 bulan); cacah sampah agar cepat terurai; gas harus dibuang berkala.
- **Sumber:** Jurnal JERNIH (tinjauan metode pengolahan sampah organik skala rumah tangga), KEMANTREN KRATON (pelatihan LOSIDA), UAD (losida solusi sampah organik), Bantul (edaran pengolahan sampah organik di rumah), Cianjur (gerakan loseda), DLH Jogja (e-book pengolahan sampah organik).

---

## Glosarium Singkat

- **SOD** = Sampah Organik Dapur (sisa makanan, sayur, buah, daun dari dapur rumah tangga).
- **BSF** = Black Soldier Fly (*Hermetia illucens*), lalat tentara hitam yang larvanya (maggot) mengurai sampah organik.
- **POC** = Pupuk Organik Cair (lindi hasil pengomposan).
- **Kasgot** = Bekas makanan maggot (residu BSF) yang menjadi pupuk organik.
- **EM4** = Bioaktivator (Effective Microorganism 4) untuk mempercepat pengomposan/fermentasi.
- **Molase** = Tetes tebu (sari tebu) sebagai sumber energi bagi mikroba aktivator.
- **Kapur dolomit** = Penetral pH/bau saat pengomposan.
- **RW KBS** = RW Kawasan Bebas Sampah (sertifikasi kelurahan).
- **Gaslah** = Petugas pemilah sampah organik (dinas).
- **Gober** = Petugas sapu (dinas).

## Catatan Umum

- Angka waktu panen (minggu/bulan) bervariasi tergantung volume, kelembaban, aktivator, dan jenis sampah.
- Metode terpusat (bata terawang, drum komposter, buis beton, maggot, silase) cocok skala RW/petugas; metode mandiri (pemilahan, Kang Empos, ember tumpuk, loseda) cocok skala rumah tangga.
- Keberhasilan pengolahan sangat dipengaruhi pemilahan di sumber, pencacahan, rasio C:N, kelembaban, aerasi, dan konsistensi warga/petugas.

---

## Perbandingan dengan Metode Populer Lain (di luar daftar utama)

Metode-metode berikut populer dalam pengelolaan sampah, tetapi **mirip/tumpang tindih** dengan metode yang sudah dicatat di dokumen ini. Tabel ini memetakan kemiripan dan perbedaannya.

| Metode Populer Lain | Mirip dengan (di dokumen ini) | Penjelasan Singkat Perbedaan |
| :---- | :---- | :---- |
| **Takakura** | Rumah Kompos & Drum Komposter | Sama-sama pengomposan dalam wadah aerob; Takakura lebih sederhana (keranjang berlubang, tanpa pembalikan, sampah ditambah tiap hari). |
| **Biopori / Lubang Resapan Biopori** | Komposter Buis Beton (Teba Modern/Biopori Jumbo) | Sama konsep lubang tanah + buis beton; biopori skala kecil/rumah tangga (fokus resapan air). |
| **Teba / Teba Modern (Bali)** | Komposter Buis Beton (Teba Modern/Biopori Jumbo) | **Alias/duplikat** — sama persis (lubang resapan organik diperkuat buis beton). |
| **Komposter Bag / Compost Bag** | Kang Empos & Drum Komposter | Pengomposan dalam wadah tertutup; bag lebih cepat (14–21 hari) dan minim bau. |
| **d'Wijaya** | Bata Terawang (Rumah Daun) | Keduanya komunal, sampah daun kering, inkubasi panjang, minim pembalikan; d'Wijaya memakai kantong volume besar + EM4. |
| **Open Windrow** | Bata Terawang (Rumah Daun) | Skala besar/komunal aerob; open windrow berbentuk tumpukan trapesium yang dibalik berkala. |
| **Vermikompos (Kascing)** | Biokonversi Maggot (BSF) | Keduanya biokonversi dengan organisme; beda organisme (cacing vs larva BSF) dan produk (kascing vs maggot/kasgot). |
| **Eco Enzyme** | Silase (Fermentasi Pakan Ternak) | Keduanya fermentasi anaerob; Eco Enzyme: sampah dapur + gula + air → cairan pembersih/pupuk; Silase: hijauan → pakan ternak. |
| **Biodigester / Biogas** | Silase (Fermentasi Pakan Ternak) | Fermentasi anaerob; biogas menghasilkan gas metana + digestat, silase menghasilkan pakan. |
| **Bank Sampah** | Pemilahan SOD di Sumber | Keduanya pemilahan di sumber; Bank Sampah fokus anorganik bernilai ekonomi (bukan pengolahan organik). |
| **TPS 3R** | Drum Komposter / Komposter Buis Beton | Sistem payung pengolahan komunal terpadu (bisa mencakup kedua metode). |
| **Insinerator / PLTSa / RDF** | — (tidak mirip) | Perlakuan termal untuk residu/anorganik; bukan pengolahan organik kompos. |

**Kesimpulan:** Beberapa metode populer adalah **varian/alias** (Teba Modern = Buis Beton) atau **varian skala** (Biopori = Buis Beton versi kecil; Takakura = Drum Komposter versi sederhana). Metode yang benar-benar berbeda prosesnya adalah Vermikompos (organisme berbeda), Eco Enzyme/Biogas (fermentasi anaerob produk cair/gas), dan Insinerator (termal).