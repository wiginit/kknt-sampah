# Buku Panduan Praktis Metode Pengolahan Sampah Organik (`book-metode.md`)

**Status:** Draft *body copy* & kerangka struktur buku (`drafts/`)  
**Target Pembaca:** Warga, pengurus RW, serta petugas lapangan (Gober/Gaslah)  
**Alur Baca:** **Baca → Paham → Langsung Praktik** *(tanpa teori berat, langsung ke aksi)*  
**Catatan Visual:** Diagram **Mermaid** dipakai untuk membantu alur baca saat pengembangan; penanda `![...]` adalah slot foto/ilustrasi untuk buku asli.

---

## 1. Peta Pilihan Cepat & Pemilahan Wajib

### 1.1 Pilih Metode Sesuai Skala & Kebutuhan

```mermaid
flowchart TD
    A["Mulai: Sampah Organik"] --> B{"Skala Pengolahan?"}
    B -->|"Skala RW / Petugas"| C["Fokus Kompos Padat"]
    B -->|"Skala Rumah Tangga"| D["Pilih Sesuai Lahan & Alat"]

    C --> C1["Bata Terawang (Rumah Daun)"]
    C --> C2["Komposter Buis Beton (3 Lubang/RW)"]

    D --> D1["Kang Empos (Paling mudah & minim alat)"]
    D --> D2["Drum Komposter (Kapasitas sedang + POC)"]
    D --> D3["Loseda (Lahan/pot sempit, ±3 kg/pipa)"]
    D --> D4["Ember Tumpuk (Panen kompos + POC rutin)"]
```

![Ilustrasi: peta pilihan cepat metode skala RW dan rumah tangga](images/peta-pilihan-cepat.png)

### 1.2 Pemilahan Sampah di Sumber (Wajib Sebelum Mengolah)

**Tujuan:** Memisahkan Sampah Organik Dapur (SOD) dari plastik/residu sejak dari dapur agar kompos tidak tercemar dan mudah diolah.

**Bahan/Alat:** 3 wadah terpisah berlabel (**Organik**, **Anorganik Daur Ulang**, **Residu**) + wadah khusus B3 bila ada.

**Langkah Praktik:**
1. Siapkan 3 wadah berlabel di dapur atau pekarangan rumah.
2. Pilah sampah setiap hari langsung saat membuang:
   - **Organik:** sisa sayur, kulit buah, sisa makanan, daun kering.
   - **Anorganik Daur Ulang:** botol plastik, kardus bersih, kaleng, kaca.
   - **Residu & B3:** popok sekali pakai, tisu kotor, pembalut, baterai, lampu.
3. Olah sampah organik secara mandiri di rumah atau setorkan ke petugas **Gaslah** / komposter RW.

```mermaid
flowchart LR
    A["Sampah Rumah Tangga"] --> B{"Pilah di Dapur"}
    B -->|"Organik (SOD & Daun)"| C["Komposter Rumah / RW"]
    B -->|"Anorganik Daur Ulang"| D["Bank Sampah / Pengepul"]
    B -->|"Residu"| E["Angkut ke TPA"]
```

**Poin Kunci:**
- Tempel stiker/gambar contoh di tiap wadah agar seluruh anggota keluarga tidak salah buang.
- Tutup rapat wadah sampah organik dan kosongkan rutin setiap hari agar tidak bau.

![Foto: tiga wadah pemilahan sampah di rumah tangga](images/pemilahan-sod.png)

---

## 2. Praktik Skala RW (Fokus Kompos Padat)

> **Catatan Hasil:** Kedua metode skala RW di bawah ini difokuskan untuk menghasilkan **kompos padat** yang langsung menyuburkan tanah dan media tanam (tidak perlu diperumit menjadi pupuk cair).

### 2.1 Bata Terawang (Rumah Daun)

**Tujuan & Hasil:** Mengolah daun kering sapuan petugas (Gober) dan sampah organik warga dalam jumlah besar menjadi **kompos padat** untuk media tanam kebun (seperti bedengan sayuran di Buruan Sae).  
**Estimasi Panen:** 5 minggu – 3 bulan.

**Bahan/Alat:**
- Bak susunan bata merah berongga (±1 m³) dengan pintu panen kecil di bawah
- Atap penutup seng/asbes agar air hujan tidak masuk
- Daun kering dan sampah organik harian
- Larutan bioaktivator (EM4 + molase yang sudah diaktifkan 1×24 jam)

**Langkah Praktik:**
1. Pastikan bak bata berongga memiliki atap penutup agar tumpukan tidak tergenang hujan.
2. Masukkan daun kering hasil sapuan dan sampah organik warga setiap hari ke dalam bak.
3. Siramkan atau semprotkan larutan bioaktivator secara merata setiap sore agar penguraian cepat berjalan.
4. Jaga kelembapan tumpukan (lembap seperti spons diperas, tidak becek).
5. Panen kompos matang melalui pintu bawah setelah ±5 minggu (atau 2–3 bulan bila volume penuh).

```mermaid
flowchart LR
    A["Siapkan bak bata berongga + atap"] --> B["Masukkan daun kering & organik harian"]
    B --> C["Siram bioaktivator tiap sore"]
    C --> D["Panen lewat pintu bawah (5 minggu–3 bulan)"]
```

**Checklist:**
- [ ] Rongga antar bata tidak tertutup rapat (oksigen masuk lancar)
- [ ] Atap penutup terpasang baik saat hujan
- [ ] Penyiraman aktivator rutin dilakukan

**Atasi Masalah:**
- **Tumpukan terlalu kering & lambat lapuk** → siram air + aktivator lebih merata.
- **Muncul bau busuk** → cek apakah ada sampah basah menumpuk tanpa daun kering; tambah lapisan daun kering dan kurangi siraman air.

![Foto: unit Bata Terawang dan proses pengisian daun kering](images/bata-terawang.png)

---

### 2.2 Komposter Buis Beton (3 Lubang per RW / Teba Modern)

**Tujuan & Hasil:** Mengolah sampah organik skala komunal RW (5–10 kg/titik/hari) langsung di dalam tanah menjadi **kompos padat** sekaligus membantu resapan air hujan.  
**Estimasi Panen:** 1 – 3 bulan.

**Bahan/Alat:**
- Buis beton (diameter ±80–100 cm, kedalaman ±100 cm) + tutup kuat
- Sampah organik warga (sayur, buah, daun kering)
- Air dan aktivator (EM4 + molase atau kompos starter bila tersedia)

**Langkah Praktik:**
1. Gali lubang tanah sesuai ukuran buis beton (kedalaman ±100 cm) di titik yang tidak tergenang banjir.
2. Pasang buis beton secara vertikal dan siapkan tutup rapat agar aman dari hujan dan hewan liar.
3. Masukkan sampah organik warga secara bertahap; selingi sampah dapur basah dengan daun kering/bahan coklat.
4. Siram sedikit aktivator bila perlu, jaga kondisi tetap lembap (tidak menggenang), dan tutup kembali.
5. Setelah 1–3 bulan (saat bagian bawah menghitam dan remah seperti tanah), panen kompos dari dalam lubang.

```mermaid
flowchart LR
    A["Gali & pasang buis beton ±100 cm"] --> B["Isi sampah organik + daun kering bertahap"]
    B --> C["Tutup rapat & cek kelembapan rutin"]
    C --> D["Panen kompos padat (1–3 bulan)"]
```

**Checklist:**
- [ ] Lokasi lubang tidak tergenang air saat hujan deras
- [ ] Tutup lubang terpasang aman dan rapat
- [ ] Sampah basah selalu diimbangi daun kering

**Atasi Masalah:**
- **Lubang bau & becek** → taburkan daun kering/sekam atau kapur dolomit tipis-tipis, lalu aduk bagian atasnya.
- **Panen pertama terasa belum merata** → wajar pada siklus awal; sisakan sedikit kompos di dasar sebagai starter untuk pengisian berikutnya.

![Foto: komposter buis beton 3 lubang di tingkat RW](images/buis-beton.png)

---

## 3. Praktik Skala Rumah Tangga (Sesuai Prioritas Lapangan)

> **Catatan Lanjutan POC:** Metode **Kang Empos** dan **Loseda** fokus menghasilkan **kompos padat**. Khusus metode **Drum Komposter** dan **Ember Tumpuk**, selain kompos padat juga menghasilkan **air lindi (POC)** sehingga perlu proses lanjutan pada **Bagian 4.3** sebelum disiram ke tanaman.

### 3.1 Kang Empos (Karung Ember Pengomposan)

**Tujuan & Hasil:** Cara paling mudah dan murah mengolah sampah dapur harian di rumah menjadi **kompos padat**.  
**Estimasi Panen:** ±1 bulan.

**Bahan/Alat:**
- Ember bekas cat + tutupnya
- 1 buah karung (berpori agar udara masuk dan air berlebih meresap)
- Gabah/sekam (atau daun kering)
- Kompos starter / sedikit tanah subur
- Sampah organik dapur (dicacah kecil)

**Langkah Praktik:**
1. Masukkan karung ke dalam ember bekas cat sebagai wadah dalam.
2. Isi dasar karung dengan lapisan gabah/daun kering dan kompos starter atau sedikit tanah.
3. Masukkan sampah organik dapur yang sudah dicacah kecil agar cepat terurai.
4. Taburi kembali sedikit tanah/bahan kering di atas sampah, lalu tutup ember dengan rapat.
5. Ulangi pengisian secara berlapis setiap ada sampah dapur; setelah penuh, diamkan ±1 bulan hingga menghitam dan berbau tanah.

```mermaid
flowchart LR
    A["Karung dalam ember"] --> B["Alas gabah/daun kering + starter"]
    B --> C["Sampah dapur cacah + tutup tanah"]
    C --> D["Tutup ember rapat (±1 bulan)"]
    D --> E["Panen kompos padat"]
```

**Checklist:**
- [ ] Sampah dapur sudah dicacah kecil (tidak dimasukkan utuh besar-besar)
- [ ] Selalu ada lapisan bahan kering/tanah agar tidak becek
- [ ] Tutup ember rapat agar lalat tidak masuk

**Atasi Masalah:**
- **Becek, bau busuk, atau muncul belatung liar** → terlalu banyak sampah basah tanpa bahan kering; tambahkan gabah/daun kering lalu tutup rapat.
- **Kompos terlalu kering & tidak hancur** → percikkan sedikit air atau larutan EM4+molase aktif.

![Foto: susunan karung, gabah, dan sampah pada Kang Empos](images/kang-empos.png)

---

### 3.2 Drum Komposter *(+ Menghasilkan POC Air Lindi)*

**Tujuan & Hasil:** Mengolah sampah organik skala rumah tangga besar/kelompok dalam wadah tertutup untuk menghasilkan **kompos padat** (utama) serta **POC air lindi**.  
**Estimasi Panen:** 4 – 8 minggu.

**Bahan/Alat:**
- 1 drum plastik/logam (misalnya ±120 L) dengan lubang aerasi dan kran di bagian bawah
- Sampah organik dapur (dicacah 3–4 cm) + bahan coklat (daun kering, sobekan kardus/*egg tray*)
- Tanah/kompos jadi, EM4 + molase, dan kapur dolomit (disiapkan untuk berjaga-jaga)

**Langkah Praktik:**
1. Siapkan drum berlubang aerasi dan pasang kran di bagian bawah untuk menampung air lindi.
2. Aktifkan larutan **EM4 + molase + air selama 1×24 jam** sebelum dipakai.
3. Cacah sampah dapur ukuran 3–4 cm, lalu susun berlapis: **bahan coklat di dasar → sampah dapur (hijau) di tengah → tutup kembali dengan bahan coklat/tanah** (perbandingan volume coklat : hijau sekitar 3:1).
4. Semprotkan larutan EM4+molase yang sudah aktif (±250–500 ml) secara merata, lalu tutup drum.
5. **Aduk isi drum 1× seminggu** agar oksigen masuk merata (mencegah pembusukan bau).
6. Panen kompos padat setelah 4–8 minggu; tampung air lindi dari kran bawah lalu matangkan sesuai panduan **Bagian 4.3**.

```mermaid
flowchart LR
    A["Aktifkan EM4+molase 24 jam"] --> B["Cacah 3–4 cm & susun lapis C:N (3:1)"]
    B --> C["Semprot aktivator & tutup drum"]
    C --> D["Aduk 1x/minggu (4–8 minggu)"]
    D --> E["Kompos Padat & Air Lindi (POC)"]
```

**Checklist:**
- [ ] EM4 sudah diaktifkan dengan molase minimal 1×24 jam (tidak langsung tuang dari botol)
- [ ] Sampah sudah dicacah dan diimbangi bahan coklat
- [ ] Drum rutin diaduk seminggu sekali

**Atasi Masalah:**
- **Drum berbau asam/busuk atau muncul belatung liar** → taburkan **kapur dolomit** secukupnya + bahan kering, lalu aduk merata dan tutup rapat.
- **Proses lambat & dingin** → cek apakah bahan terlalu kering (percikkan air) atau lupa aktivasi EM4+molase.

![Foto: drum komposter dengan kran bawah dan pengadukan mingguan](images/drum-komposter.png)

---

### 3.3 Loseda (Lodong Sesa Dapur)

**Tujuan & Hasil:** Mengolah sampah dapur di lahan atau halaman sempit (bahkan di dalam pot) langsung menyatu menjadi **kompos padat**.  
**Estimasi Panen:** 1 – 3 bulan (±2 bulan).  
**Catatan:** Kapasitas tiap pipa kecil (±3 kg); disarankan menyiramkan EM4 agar penguraian lebih cepat.

**Bahan/Alat:**
- Pipa PVC/paralon (Ø 4–6/10 inci, panjang ±100–120 cm) + tutup pipa
- Bor untuk melubangi sepertiga bagian bawah pipa (±30–40 cm)
- Sampah organik dapur (dicacah) + daun kering
- Aktivator (EM4 + molase aktif 1×24 jam, atau air cucian beras)

**Langkah Praktik:**
1. Potong pipa ±100–120 cm dan buat lubang-lubang kecil di sepertiga bagian bawah pipa (±30–40 cm).
2. Tanam bagian berlubang ke dalam tanah (atau pot besar berisi tanah) sedalam 30–40 cm sehingga sisa ±80 cm berdiri di atas permukaan.
3. Masukkan sampah dapur cacah sedikit demi sedikit; selingi dengan daun kering dan siram aktivator EM4 agar cepat terurai.
4. Tutup rapat bagian atas pipa; **buka tutupnya secara berkala** agar gas hasil penguraian bisa keluar.
5. Setelah 1–3 bulan (saat isi menyusut dan menghitam), cabut pipa untuk memanen komposnya, lalu pipa bisa ditanam ulang.

```mermaid
flowchart LR
    A["Lubangi 1/3 bawah pipa"] --> B["Tanam vertikal 30–40 cm"]
    B --> C["Isi sampah + daun kering + EM4"]
    C --> D["Tutup rapat & buka berkala buang gas"]
    D --> E["Panen kompos (1–3 bulan)"]
```

**Checklist:**
- [ ] Tidak mengisi melebihi kapasitas (±3 kg/pipa)
- [ ] Sampah sudah dicacah sebelum masuk pipa
- [ ] Tutup pipa dibuka berkala untuk melepas gas

**Atasi Masalah:**
- **Pipa penuh tapi belum hancur** → jangan dipaksakan terus diisi (*overload*); buat 1–2 pipa cadangan untuk rotasi harian.
- **Muncul bau menyengat** → tambahkan daun kering dari atas dan siram sedikit EM4 aktif.

![Foto: pemasangan pipa Loseda di halaman rumah/pot](images/loseda.png)

---

### 3.4 Ember Tumpuk *(+ Menghasilkan POC Air Lindi)*

**Tujuan & Hasil:** Mengolah sampah buah/sayur dapur secara harian untuk memanen **2 produk sekaligus**: **kompos padat/kasgot** (ember atas) dan **POC air lindi** (ember bawah).  
**Estimasi Panen:** ±4 minggu.  
**Catatan:** Membutuhkan lebih banyak komponen dibanding Kang Empos dan perlu ketelatenan menjaga kelembapan serta merawat air lindi.

**Bahan/Alat:**
- 2 buah ember ukuran 20 L + tutup rapat
- Bor (melubangi dasar ember atas Ø 5–8 mm dan tutup ember bawah sebagai penyangga)
- 1 buah kran untuk dipasang di ember bawah
- Sampah organik dapur (dominan sisa sayur dan buah)
- Bibit maggot BSF (opsional, mempercepat penguraian) + EM4 & molase (opsional)
- Sedikit bahan kering (daun kering/sekam/sobekan kardus) untuk alas/penyeimbang basah

**Langkah Praktik:**
1. Lubangi dasar ember atas (diameter 5–8 mm) untuk jalan keluar air lindi; pasang kran di bagian bawah ember kedua, lalu tumpuk keduanya dengan rapat.
2. Taruh lapisan tipis bahan kering (daun kering/sekam) di dasar ember atas agar lubang tidak cepat tersumbat bubur sampah.
3. Masukkan sampah sayur/buah harian ke ember atas (bisa ditambah maggot BSF agar cepat terurai, atau disemprot sedikit EM4+molase bila tidak memakai maggot).
4. Jika tumpukan terlihat terlalu becek/berair, taburkan sedikit bahan kering di permukaan.
5. Panen **air lindi (POC)** secara berkala lewat kran ember bawah dan matangkan sesuai **Bagian 4.3**; panen **kompos padat/kasgot** dari ember atas setelah ±4 minggu.

```mermaid
flowchart LR
    A["Ember atas (berlubang) + alas tipis kering"] --> B["Isi sampah sayur/buah (+ BSF / EM4)"]
    B --> C["Penguraian ±4 minggu"]
    C --> D["Ember atas: Kompos Padat / Kasgot"]
    C --> E["Ember bawah (kran): Air Lindi → proses POC"]
```

**Checklist:**
- [ ] Lubang dasar ember atas tidak tersumbat lumpur sampah
- [ ] Tutup ember rapat agar lalat rumah/lalat hijau tidak bertelur
- [ ] Air lindi rutin dipanen dari kran agar tidak menggenangi ember atas

**Atasi Masalah:**
- **Muncul belatung kecil putih & bau busuk menyengat** → itu **belatung liar** (bukan maggot BSF) akibat terlalu becek dan tutup kurang rapat; tambahkan bahan kering/daun kering, rapatkan tutup (lapisi lubang udara dengan kasa halus), dan hindari sisa daging/minyak.
- **Tidak ada air lindi menetes** → cek apakah lubang dasar tersumbat, atau sampah terlalu kering (tambahkan sisa buah berair).

![Foto: susunan ember tumpuk dan kran panen air lindi](images/ember-tumpuk.png)

---

## 4. Pemahaman Praktik Proses Kompos & Pengelolaan POC

> Bagian ini bukan teori berat, melainkan **aturan main di lapangan** agar media kompos tidak bau, cepat jadi, dan aman bagi tanaman.

### 4.1 Empat Unsur Penting Pengomposan

| Unsur | Contoh Mudah | Peran Praktis di Komposter | Aturan Pakai |
| :--- | :--- | :--- | :--- |
| **Bahan Hijau (Nitrogen / Basah)** | Sisa sayur, kulit buah, sisa makanan | Sumber nutrisi utama & memperbanyak mikroba | Cacah kecil (3–4 cm); hindari minyak & tulang keras |
| **Bahan Coklat (Karbon / Kering)** | Daun kering, sekam/gabah, sobekan kardus/*egg tray* polos | Menyerap air berlebih & memberi rongga udara agar tidak bau | Selalu selingi/tutupi sampah dapur yang basah |
| **Aktivator (EM4 + Molase)** | EM4 pertanian (botol kuning) + molase (tetes tebu / gula merah) | Mempercepat penguraian & menekan bau busuk | **Wajib aktifkan dulu:** campur EM4 + molase + air, diamkan **1×24 jam** sebelum disiram |
| **Kapur Dolomit** | Bubuk kapur dolomit (toko pertanian) | Menetralkan asam, menghilangkan bau busuk, & menekan belatung liar | **Hanya saat ada masalah** (bau/asam/belatung liar); tabur tipis lalu aduk. Jangan tabur langsung ke maggot BSF |

### 4.2 Merawat Media Kompos Sehari-hari

1. **Cek Kelembapan ("Spons Basah Diperas"):**
   - Saat digenggam, media terasa lembap tetapi **tidak meneteskan air/menggenang**.
   - Terlalu becek → tambah **bahan coklat kering** dan aduk. Terlalu kering → percikkan air secukupnya.
2. **Cek Udara & Suhu (Tanda Proses Sehat):**
   - Selama penguraian berjalan aktif, bagian tengah tumpukan kompos padat akan terasa **hangat** dan berbau ringan (tidak busuk menyengat).
   - **Tanda kompos matang siap pakai:** suhu kembali **dingin (suhu ruang)**, warna **coklat kehitaman**, tekstur **remah seperti tanah**, dan baunya seperti **tanah hutan**.

### 4.3 Pengelolaan Lanjutan Air Lindi / POC *(Khusus Drum Komposter & Ember Tumpuk)*

Air lindi yang baru keluar dari kran masih bersifat **"mentah"** (mengandung gas fermentasi, amonia tinggi, dan asam belum stabil). Jika langsung disiramkan, akar tanaman bisa layu atau "terbakar".

**Langkah Wajib Sebelum Disiram ke Tanaman:**
1. **Matangkan dengan Fotolisis (±1 Bulan):**
   - Tampung air lindi ke dalam **botol plastik transparan** (sisakan **20–30% ruang kosong** di atas, jangan diisi penuh).
   - Jemur di bawah sinar matahari selama **±1 bulan** sampai bau busuk hilang dan warna berubah menjadi kehitaman tenang.
   - **PENTING — Buka Tutup Berkala Agar Tidak Meledak:** selama 1–2 minggu awal (dan saat dijemur), mikroba masih menghasilkan gas ($CO_2$/$CH_4$). **Buka tutup botol perlahan setiap 1–2 hari sekali** (sampai terdengar bunyi *"cess"*) untuk membuang tekanan gas agar botol tidak menggembung atau pecah.
2. **Encerkan Sebelum Disiram (Wajib):**
   - Campurkan **1 bagian air lindi matang : 10 bagian air bersih** (1:10), atau **1:20** untuk tanaman muda/sensitif.
   - Siramkan ke tanah di sekitar tanaman (pagi atau sore hari, ±2× seminggu).

```mermaid
flowchart LR
    A["Panen air lindi dari kran"] --> B["Isi 70% ke botol transparan"]
    B --> C["Jemur (fotolisis) ±1 bulan + buang gas tiap 1–2 hari"]
    C --> D["Encerkan 1:10 atau 1:20 dengan air"]
    D --> E["Siram ke tanaman (pagi/sore)"]
```

![Foto: botol transparan proses fotolisis air lindi dan takaran pengenceran](images/fotolisis-poc.png)

---

## 5. Perbandingan Cepat & Atasi Masalah Umum

### 5.1 Tabel Perbandingan 6 Metode Prioritas

| Metode | Skala | Waktu Panen | Produk Utama | Keunggulan & Catatan Lapangan |
| :--- | :--- | :--- | :--- | :--- |
| **Bata Terawang** | RW / Petugas | 5 minggu – 3 bulan | Kompos padat | Cocok olah daun kering sapuan Gober + organik dalam jumlah besar |
| **Buis Beton** | RW / Komunal | 1 – 3 bulan | Kompos padat | Daya tampung besar (5–10 kg/titik/hari) + bantu resapan air |
| **Kang Empos** | Rumah tangga | ±1 bulan | Kompos padat | Paling mudah & murah; kunci suksesnya cacah kecil + jangan becek |
| **Drum Komposter** | Rumah tangga / RW | 4 – 8 minggu | Kompos padat + POC | Tertutup & rapi; perlu aduk 1×/minggu + proses lanjutan POC |
| **Loseda** | Rumah tangga | 1 – 3 bulan | Kompos padat | Hemat tempat (bisa di pot); kapasitas kecil (±3 kg/pipa), disarankan pakai EM4 |
| **Ember Tumpuk** | Rumah tangga | ±4 minggu | Kompos/kasgot + POC | Panen 2 produk rutin; perlu jaga kelembapan & proses lanjutan POC |

### 5.2 Benar vs Salah di Lapangan (*Troubleshooting* Cepat)

| Kebiasaan Salah ❌ | Akibatnya | Aksi yang Benar ✅ |
| :--- | :--- | :--- |
| Menuang EM4 langsung dari botol ke sampah | Bakteri masih "tidur"; sampah lambat lapuk & bau | Campur EM4 + molase (atau gula merah) + air, diamkan **1×24 jam** dulu |
| Membuang sampah sayur/buah basah tanpa bahan kering | Tumpukan becek, bau busuk, mengundang belatung liar | Selalu selingi/tutupi dengan **daun kering, sekam, atau sobekan kardus** |
| Menutup botol air lindi rapat-rapat tanpa dibuka | Tekanan gas menumpuk; botol menggembung atau pecah/meledak | Sisakan 20–30% ruang kosong dan **buka tutup perlahan tiap 1–2 hari** |
| Menyiram air lindi mentah langsung tanpa diencerkan | Amonia tinggi & terlalu pekat; akar tanaman layu/"terbakar" | Matangkan (**fotolisis** ±1 bulan) lalu **encerkan 1:10 atau 1:20** |

### 5.3 Istilah Ringkas

- **SOD:** Sampah Organik Dapur (sisa sayur, buah, makanan).
- **EM4:** Cairan berisi bakteri pengurai baik untuk mempercepat pengomposan.
- **Molase:** Tetes tebu (pakan/energi untuk membangunkan bakteri EM4; bisa diganti larutan gula merah).
- **Kapur Dolomit:** Bubuk penetral asam untuk menghilangkan bau busuk & belatung liar di komposter.
- **Air Lindi / POC:** Cairan nutrisi hasil pengomposan yang diolah menjadi Pupuk Organik Cair.
- **Fotolisis:** Penjemuran air lindi dalam botol transparan ±1 bulan agar gas keluar, bau hilang, dan nutrisi stabil.
- **Kasgot:** Pupuk padat bekas makanan maggot BSF.
- **Maggot BSF:** Larva lalat tentara hitam pengurai sampah organik cepat (berbeda dengan belatung liar lalat rumah).
