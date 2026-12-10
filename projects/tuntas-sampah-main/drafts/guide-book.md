# Buku Panduan Praktis Pengolahan Sampah (Draft)

**Bahasa:** Indonesia  
**Status:** Draft kerja (folder `drafts/`)  
**Catatan:** Foto/gambar dokumentasi lapangan disediakan oleh pengguna (slot gambar ditandai `![...]`). Jangan menghasilkan gambar otomatis.

**Prinsip:** less teori, more praktek; visual gambaran (diagram + slot foto) untuk memudahkan pemahaman.
**Prinsip tambahan:** langkah ramah pengguna (mudah diikuti), minim istilah asing yang tidak diketahui; gunakan bahasa sederhana.

**Uji coba draft:** cek setiap langkah bisa dipraktekan, Mermaid terbaca, checklist lengkap, troubleshooting sesuai kendala lapangan.

Panduan ini dirancang agar **mudah dipraktekan**: setiap metode memiliki langkah bernomor, diagram alur, checklist, troubleshooting, dan slot foto dokumentasi.

---

## 0. Cara Pakai Buku Ini

1. Tentukan **skala** (rumah tangga vs RW/petugas) dan **tujuan** (kompos, pakan ternak, pupuk cair).
2. Lihat **Peta Pilihan Metode** (Bagian 1).
3. Ikuti langkah metode terpilih; centang checklist.
4. Jika gagal, buka **Troubleshooting** metode tersebut.
5. Dokumentasikan setiap langkah dengan foto (slot gambar).

---

## 1. Peta Pilihan Metode

```mermaid
flowchart TD
    A["Mulai: Sampah Organik"] --> B{Skala?}
    B -->|Rumah Tangga| C{Tujuan?}
    B -->|RW/Petugas| D{Tujuan?}
    C -->|Kompos cepat & mudah| E["Kang Empos"]
    C -->|Kompos + Pupuk Cair| F["Ember Tumpuk"]
    C -->|Kompos ke tanah| G["Loseda"]
    C -->|Hanya pilah| H["Pemilahan SOD"]
    D -->|Kompos komunal| I["Bata Terawang / Drum / Buis Beton"]
    D -->|Pakan ternak & pupuk| J["Biokonversi Maggot BSF"]
    D -->|Pakan ternak simpan| K["Silase"]
```

![Foto: peta pilihan metode (dokumentasi lapangan)](images/peta-pilihan-metode.png)

---

## 2. Timeline Pengolahan (Estimasi Panen)

```mermaid
flowchart LR
    A["Kang Empos"] --> A1["±1 bulan"]
    B["Ember Tumpuk"] --> B1["±4 minggu"]
    C["Loseda"] --> C1["1-3 bulan"]
    D["Bata Terawang"] --> D1["5 minggu-3 bulan"]
    E["Drum Komposter"] --> E1["4-8 minggu"]
    F["Buis Beton"] --> F1["1-3 bulan"]
    G["Maggot BSF"] --> G1["7-14 hari"]
    H["Silase"] --> H1["7-21 hari"]
```

---

## 2. Pemilahan SOD di Sumber (Wajib Sebelum Mengolah)

**Tujuan:** memisahkan Sampah Organik Dapur (SOD) dari anorganik/residu sejak di rumah.

**Bahan/Alat:** 3 wadah berlabel (Organik, Anorganik Daur Ulang, Residu) + (opsional) wadah B3.

**Langkah:**
1. Siapkan 3 wadah di dapur/pekarangan.
2. Pilah: organik (sisa makanan, daun), anorganik (plastik, kertas, logam, kaca), residu (kain, pampers), B3 (baterai, lampu).
3. Organik → olah mandiri atau setor ke Gaslah; anorganik → bank sampah/pengepul.

```mermaid
flowchart LR
    A["Sampah rumah tangga"] --> B{Jenis?}
    B -->|Organik| C["SOD / olah mandiri"]
    B -->|Anorganik daur ulang| D["Bank sampah/pengepul"]
    B -->|Residu| E["TPA"]
    B -->|B3| F["Pengolahan khusus"]
```

**Catatan Kunci:**
- Wadah terpisah & berlabel
- Warga konsisten memilah
- Jadwal setor ke petugas jelas

**Kemungkinan Masalah:**
- Bau → tutup wadah organik rapat; kosongkan tiap hari.
- Campur → tempel stiker contoh di tiap wadah.

![Foto: pemilahan sampah di sumber](images/pemilahan-sod.png)

---

## 3. Metode Mandiri Rumah Tangga

### 3.1 Kang Empos (Karung Ember Pengomposan)

**Tujuan:** kompos sederhana di rumah.

**Bahan/Alat:** ember bekas cat + tutup, karung, gabah, kompos starter, sampah organik (dipotong), tanah.

**Langkah:**
1. Masukkan karung ke dalam ember.
2. Masukkan gabah + kompos starter.
3. Tambahkan sampah organik yang sudah dipotong-potong.
4. Tutup dengan tanah, lalu tutup ember rapat.
5. Diamkan ±1 bulan hingga menjadi kompos.

```mermaid
flowchart LR
    A["Karung dalam ember"] --> B["Gabah + kompos starter"]
    B --> C["Tambah sampah cincang"]
    C --> D["Tutup tanah & ember"]
    D --> E["Inkubasi ±1 bulan"]
    E --> F["Kompos siap pakai"]
```

**Catatan Kunci:**
- Sampah dicacah kecil
- Ember tertutup rapat
- Diamkan 1 bulan

**Kemungkinan Masalah:**
- Bau → tambah tanah/gabah; pastikan tertutup.
- Belum matang → perpanjang inkubasi 1–2 minggu.

![Foto: Kang Empos langkah 1–5](images/kang-empos.png)

### 3.2 Ember Tumpuk

**Tujuan:** menghasilkan kompos padat + pupuk cair (POC).

**Bahan/Alat:** 2 ember (20 L) + tutup, bor, kran (ember bawah), sampah organik (buah/sayur), (opsional) EM4 + molase, maggot BSF.

**Langkah:**
1. Lubangi dasar ember atas (ø 5–8 mm); pasang kran di ember bawah.
2. Susun ember atas di atas ember bawah.
3. Masukkan sampah organik (buah/sayur) ke ember atas; (opsional) siram EM4+molase.
4. Biarkan terurai dengan bantuan maggot BSF ±4 minggu.
5. Panen POC dari kran ember bawah; encerkan 5% + 1 L air.
6. Panen kompos padat dari ember atas berkala.

```mermaid
flowchart LR
    A["Ember atas dilubangi"] --> B["Masukkan sampah + EM4"]
    B --> C["Penguraian BSF ±4 minggu"]
    C --> D["Lindi -> ember bawah POC"]
    C --> E["Kompos padat"]
```

**Catatan Kunci:**
- Lubang pengatusan cukup
- Kran berfungsi
- Kelembaban terjaga (tidak terlalu kering)

**Kemungkinan Masalah:**
- Terlalu kering → tambah sampah basah/air.
- Tidak ada lindi → cek lubang; tambah sampah buah.

![Foto: Ember Tumpuk perakitan & panen](images/ember-tumpuk.png)

### 3.3 Loseda (Lodong Sesa Dapur)

**Tujuan:** kompos langsung ke tanah (pipa vertikal).

**Bahan/Alat:** pipa PVC/paralon, bor, tutup pipa, tanah/pot, sampah organik, aktivator (EM4+molase atau air cucian beras).

**Langkah:**
1. Potong pipa ±100–120 cm; bor lubang kecil di sepertiga bagian bawah (±30–40 cm).
2. Tanam pipa vertikal ke tanah sedalam 30–40 cm (atau di pot berisi tanah); bagian atas ±80 cm di atas permukaan.
3. Masukkan sampah organik sedikit demi sedikit; selingi daun kering; siram aktivator.
4. Tutup rapat; buka berkala agar gas keluar.
5. Diamkan 1–3 bulan; cabut pipa & panen kompos.
6. Pipa bisa diisi ulang.

```mermaid
flowchart LR
    A["Pipa berlubang"] --> B["Tanam vertikal"]
    B --> C["Masukkan sampah + aktivator"]
    C --> D["Tutup rapat"]
    D --> E["Inkubasi 1-3 bulan"]
    E --> F["Panen kompos"]
```

**Catatan Kunci:**
- Lubang sirkulasi cukup
- Kapasitas tidak overload (±3 kg)
- Gas dibuang berkala

**Kemungkinan Masalah:**
- Bau busuk → tambah daun kering (karbon); buka tutup gas.
- Pipa penuh cepat → kurangi volume harian; cacah lebih kecil.

![Foto: Loseda pemasangan & pengisian](images/loseda.png)

---

## 4. Metode Terpusat (Skala RW/Petugas)

### 4.1 Bata Terawang (Rumah Daun)

**Tujuan:** kompos komunal skala RW (kapasitas besar).

**Bahan/Alat:** bata merah, penutup seng, sampah organik, bioaktivator, tanah.

**Langkah:**
1. Bangun bak/kubus bata berongga ±1 m³ dengan pintu panen di bawah & penutup.
2. Masukkan sampah organik harian dari beberapa RT.
3. Siram bioaktivator setiap sore.
4. Inkubasi ±5 minggu (2–3 bulan); panen kompos.
5. Gunakan kompos untuk kebun (Buruan Sae).

```mermaid
flowchart LR
    A["Bangun bak bata berongga ±1 m3"] --> B["Masukkan sampah organik harian"]
    B --> C["Siram bioaktivator setiap sore"]
    C --> D["Inkubasi ±5 minggu"]
    D --> E["Panen kompos"]
    E --> F["Media tanam kebun"]
```

**Catatan Kunci:**
- Bak tertutup (seng)
- Penyiraman bioaktivator rutin
- Panen sesuai jadwal

**Kemungkinan Masalah:**
- Bau → pastikan penutup & penyiraman bioaktivator.
- Terlalu basah → kurangi siraman; tambah bahan kering.

![Foto: Bata Terawang konstruksi & panen](images/bata-terawang.png)

### 4.2 Rumah Kompos & Drum Komposter

**Tujuan:** kompos terkontrol (padat + POC).

**Bahan/Alat:** drum/wadah, bor, kran, sampah organik, bahan karbon (daun kering/egg tray), tanah/kompos jadi, EM4, molase, kapur dolomit, air.

**Langkah:**
1. Siapkan drum; buat lubang aerasi & kran bawah (untuk POC).
2. Pilah & cacah sampah 3–4 cm.
3. Susun berlapis: cokelat (dasar) → hijau (tengah) → cokelat (atas).
4. Aktifkan EM4+molase 1×24 jam; semprot 250–500 ml.
5. Jika berbau/asam/berbelatung → taburi kapur dolomit & aduk.
6. Tutup rapat; aduk 1×/minggu.
7. Panen 4–8 minggu (cokelat kehitaman, berbau tanah).

```mermaid
flowchart LR
    A["Siapkan drum + aerasi/kran"] --> B["Pilah & cacah 3-4 cm"]
    B --> C["Susun berlapis C/N"]
    C --> D["Aktivasi EM4+molase 24 jam"]
    D --> E["Semprot & aduk"]
    E --> F["Tutup rapat"]
    F --> G["Panen 4-8 minggu"]
```

**Catatan Kunci:**
- EM4 diaktifkan 24 jam
- Rasio C:N ≈ 3:1
- Sirkulasi udara terjaga

**Kemungkinan Masalah:**
- EM4 "tidur" → aktivasi dulu dengan molase 24 jam.
- Berbelatung → taburi kapur dolomit & aduk.

![Foto: Drum komposter perakitan & panen](images/drum-komposter.png)

### 4.3 Komposter Buis Beton (Teba Modern / Biopori Jumbo)

**Tujuan:** komposter komunal/TPS 3R & resapan air.

**Bahan/Alat:** buis beton, sekop, tanah, sampah organik, penutup.

**Langkah:**
1. Gali lubang ± diameter buis, kedalaman ±100 cm.
2. Pasang buis beton vertikal; buat tutup.
3. Masukkan sampah organik sedikit demi sedikit.
4. Inkubasi 1–3 bulan; panen kompos.

```mermaid
flowchart LR
    A["Gali lubang ±100 cm"] --> B["Pasang buis beton vertikal"]
    B --> C["Masukkan sampah organik"]
    C --> D["Inkubasi 1-3 bulan"]
    D --> E["Panen kompos"]
```

**Catatan Kunci:**
- Kedalaman sesuai
- Tutup terpasang
- Pengecekan kelembaban rutin

**Kemungkinan Masalah:**
- Panen pertama belum optimal → perpanjang inkubasi.
- Terlalu kering → siram air secukupnya.

![Foto: Buis beton pemasangan & pengisian](images/buis-beton.png)

### 4.4 Biokonversi Maggot (BSF)

**Tujuan:** pakan ternak/ikan + pupuk (kasgot) dari sampah.

**Bahan/Alat:** wadah budidaya, sampah organik (dicincang), telur/prepupa BSF, saringan.

**Langkah:**
1. Siapkan wadah (ember/kotak kayu).
2. Tambahkan sampah organik (dicincang) sebagai pakan.
3. Letakkan telur/prepupa BSF; tutup seng bergelombang.
4. Maggot mengurai sampah 7–14 hari (reduksi 60–70%).
5. Panen maggot (prepupa) 14–24 hari; pisahkan kasgot.
6. Maggot → pakan ternak/ikan; kasgot → pupuk.

```mermaid
flowchart LR
    A["Wadah budidaya"] --> B["Tambah sampah cincang"]
    B --> C["Letakkan telur BSF"]
    C --> D["Penguraian 7-14 hari"]
    D --> E["Panen maggot & kasgot"]
    E --> F["Maggot: pakan ternak/ikan"]
    E --> G["Kasgot: pupuk organik"]
```

**Catatan Kunci:**
- Sampah dicincang
- Seng bergelombang (aerasi)
- Panen sesuai fase (prepupa)

**Kemungkinan Masalah:**
- Bau → fermentasi sampah dulu secara anaerob.
- Maggot mati → cek kelembaban & suhu.

![Foto: Maggot BSF budidaya & panen](images/maggot-bsf.png)

### 4.5 Silase (Fermentasi Pakan Ternak)

**Tujuan:** menyimpan pakan ternak (sayuran sisa) jangka panjang.

**Bahan/Alat:** chopper, drum/karung, terpal, sayuran sisa, dedak, maggot (opsional), molase, EM4 peternakan, air.

**Langkah:**
1. Cacah 3–5 cm.
2. Layukan hingga kadar air 40–50%.
3. Campur dedak (10–15%) + maggot.
4. Buat larutan: molase (2–5%) + EM4 (±3 tutup) + air.
5. Siram & aduk hingga merata.
6. Padatkan dalam drum/karung; tutup rapat (anaerob).
7. Fermentasi 7–21 hari; cek kualitas.

```mermaid
flowchart LR
    A["Cacah 3-5 cm"] --> B["Layukan 40-50% air"]
    B --> C["Campur dedak+maggot"]
    C --> D["Larutan molase+EM4"]
    D --> E["Padatkan & tutup rapat"]
    E --> F["Fermentasi 7-21 hari"]
```

**Catatan Kunci:**
- Wadah tertutup rapat (anaerob)
- Tidak ada rongga udara
- Fermentasi minimal 7 hari

**Kemungkinan Masalah:**
- Jamur → kontaminasi; buang bagian rusak; perbaiki seal.
- Bau busuk → pastikan anaerob & rasio bahan.

![Foto: Silase pembuatan & fermentasi](images/silase.png)

---

## 5. Perbandingan Metode

| Metode | Skala | Waktu Panen | Produk | Kapasitas |
| :---- | :---- | :---- | :---- | :---- |
| Pemilahan SOD | Rumah tangga | — | Bahan baku | — |
| Kang Empos | Rumah tangga | ±1 bulan | Kompos | ember |
| Ember Tumpuk | Rumah tangga | ±4 minggu | Kompos + POC | 2 ember 20 L |
| Loseda | Rumah tangga | 1–3 bulan | Kompos | ±3 kg/pipa |
| Bata Terawang | RW/Petugas | 5 minggu – 3 bulan | Kompos | ratusan kg/hari |
| Drum Komposter | RW/Rumah tangga | 4–8 minggu | Kompos (+POC) | drum 120 L |
| Buis Beton | RW/Komunal | 1–3 bulan | Kompos | 5–10 kg/titik/hari |
| Maggot BSF | RW/Rumah tangga | 7–14 hari | Maggot + Kasgot | 60–70% reduksi |
| Silase | Peternakan/RW | 7–21 hari | Pakan ternak | drum/karung |

---

## 6. Glosarium

- **SOD** = Sampah Organik Dapur.
- **BSF** = Black Soldier Fly (*Hermetia illucens*).
- **POC** = Pupuk Organik Cair (lindi).
- **Kasgot** = Bekas makanan maggot (pupuk organik).
- **EM4** = Bioaktivator pengomposan/fermentasi.
- **Molase** = Tetes tebu (sumber energi mikroba).
- **Kapur dolomit** = Penetral pH/bau.
- **RW KBS** = RW Kawasan Bebas Sampah.
- **Gaslah** = Petugas pemilah sampah organik.
- **Gober** = Petugas sapu.

---

## 7. Referensi

Lihat `notes/reference.md` untuk daftar buku, panduan, dan jurnal terkait.