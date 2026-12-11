# Laporan Hasil Koordinasi I: Pemetaan Awal Sistem Pengelolaan Sampah Kelurahan Cipamokolan

| Atribut | Keterangan |
|---|---|
| **Kegiatan** | Koordinasi Awal & Penggalian Informasi KKNT |
| **Lokasi** | Kantor Kelurahan Cipamokolan, Kecamatan Rancasari, Kota Bandung |
| **Narasumber Utama** | Ibu Winda (Kepala Seksi Ekonomi dan Pembangunan / Kasi Ekbang) |
| **Status Dokumen** | Temuan awal hasil wawancara/koordinasi; **belum diverifikasi lapangan** |
| **Tindak Lanjut Terdekat** | Koordinasi teknis & pengambilan data harian bersama Pak Aang (DLHK) |

---

## 1. Ringkasan Eksekutif

1. **Sistem berbasis komunitas tingkat RW:** Pengelolaan sampah di Kelurahan Cipamokolan berjalan secara *hybrid* melalui partisipasi warga di hulu, petugas **Gaslah**, **Bank Sampah/Posyandu**, **Rumah Maggot**, **Buruan Sae**, dan pengepul di tingkat RW, sementara residu dikirim ke TPA Sarimukti.
2. **Arah kebijakan "habis di wilayah":** TPA Sarimukti (milik Provinsi Jawa Barat) sudah melebihi kapasitas dan terancam tutup/perbaikan, sehingga kelurahan didorong menyelesaikan sampah sebanyak mungkin di lingkup wilayah sendiri.
3. **Kinerja antar-RW belum merata:** Pemilahan sudah berjalan di hampir seluruh **12 RW**, namun kualitasnya bervariasi. Simpul unggulan tercatat di **RW 2, RW 8, dan RW 12** (Buruan Sae), **RW 7** (Bank Sampah), serta **2 RW** pemilik Rumah Maggot (salah satunya RW 2).
4. **Titik kritis dan keterbatasan infrastruktur:** TPS hanya tersedia di **3 dari 12 RW**. **RW 2** menjadi titik paling krusial karena berada di pinggir jalan dan menerima kiriman sampah liar dari luar, meski sebelumnya sempat menekan ritase dari 12 rit/hari menjadi 1 rit/hari berkat budidaya maggot.
5. **Tantangan utama non-teknis:** Partisipasi rumah tangga belum konsisten, masih ada mentalitas *"sudah bayar retribusi"*, pergeseran peran Gaslah dari edukator menjadi pekerja pemilah, serta ketergantungan kuat pada tokoh lokal.
6. **Peluang masuk KKNT:** Mahasiswa diarahkan **menumpang pada sistem yang sudah berjalan** (bersama DLHK, Gaslah, PKK, dan Karang Taruna) dengan fokus pada **validasi & penyempurnaan alur data** (digitalisasi Bank Sampah dan arsip dokumentasi Gaslah), **penguatan kelembagaan & sosialisasi berbasis peluang ekonomi** (kaderisasi pemuda, materi edukasi berbantuan AI, dan penanganan titik kritis RW 2), serta **pengembangan produk bernilai jual** (pupuk kemasan kompos/maggot, olahan ampas kopi, dan olahan minyak jelantah).

---

## 2. Profil Sistem Pengelolaan Sampah Eksisting

### 2.1 Arsitektur dan Alur Pengelolaan

Pengelolaan sampah Kelurahan Cipamokolan terbagi menjadi tiga lapis utama serta jalur penanganan khusus:

* **Hulu (Rumah Tangga):** Pemilahan dilakukan sejak dari dapur (aktor utama ibu rumah tangga). Sampah organik dipisah menjadi **organik halus** dan **organik kasar**, sedangkan anorganik dikumpulkan untuk disetor/dijual.
* **Tengah (Tingkat RW):** Petugas **Gaslah** menyisir dan memilah sampah per RW. Organik halus diarahkan ke **Rumah Maggot**, organik kasar ke **komposter/Buruan Sae**, dan anorganik ke **Bank Sampah** (terintegrasi Posyandu) atau **pengepul**.
* **Hilir (TPS–TPA):** Residu yang tidak terolah dikumpulkan di TPS RW (tersedia di 3 RW) untuk diangkut ke **TPA Sarimukti**.
* **Jalur Khusus:** Sampah B3 dan sampah berukuran besar ditangani **DLH**, sedangkan limbah medis rumah tangga ditangani perawat/rumah sakit menuju **Dinas Kesehatan**.

```mermaid
flowchart TD
    S["Sumber: Rumah Tangga / Dapur / Warung / Jalan"]

    S --> OH["Organik Halus (sisa makanan lunak, daging ikan)"]
    S --> OK["Organik Kasar (tulang, duri, kepala ikan, daun/bumbu, sayur)"]
    S --> AN["Anorganik (plastik, galon bekas, botol, dll.)"]
    S --> RE["Residu (ampas kopi, sisa tak terolah)"]

    OH -->|Dekat Rumah Maggot| RM["Rumah Maggot"] --> BM["Budidaya Maggot"]
    OH -->|Jauh dari Maggot| KM["Komposter / Lubang Kompos (paralon / pot)"]
    OK --> KM --> PP["Pupuk (±6 bulan)"] --> BS["Buruan Sae / Dijual"]

    AN --> BSR["Bank Sampah RW (via Posyandu) / Sedekah Sampah"]
    AN --> PG["Pengepul (kawasan Komplek Aria Graha)"]

    RE --> TPS["TPS RW (hanya 3 RW)"] --> TPA["TPA Sarimukti"]

    subgraph NT["Jalur Terpisah (Non-Reguler)"]
        direction LR
        B3["B3 (Bahan Berbahaya & Beracun)"] -->|Laporan RW didampingi Pak Aang| DLH["DLH"]
        LK["Limbah Kesehatan Rumah Tangga (infus, pampers pasien)"] -->|Perawat / RS| DK["Dinas Kesehatan"]
        SB["Sampah Besar (kasur, mebel)"] --> TK["Ditumpuk di Tanah Kosong"] -->|Lapor| DLH
    end
```

### 2.2 Mekanisme Operasional Harian

| Mekanisme | Cara Kerja di Lapangan |
|---|---|
| **Operasional Gaslah** | Satu unit petugas per RW yang bertugas membersihkan, menyisir, dan memilah sampah. Awalnya dirancang sebagai edukator (*"hayu kita pilah"*), tetapi di lapangan sering bergeser menjadi petugas yang memilah sendiri. |
| **Penjemputan *Door-to-Door*** | Gaslah mendatangi rumah warga; karena tidak semua warga kooperatif, pendampingan langsung dinilai sangat dibutuhkan. |
| **Pelaporan Harian** | Jumlah sampah organik (kg), pasokan maggot, dan dokumentasi foto kegiatan Gaslah per RW dilaporkan setiap hari hingga ke tingkat Wali Kota. |
| **Pengawasan Lapangan** | Koordinator kawasan bebas sampah dari DLHK (Pak Aang) berkeliling setiap pagi memantau kinerja Gaslah. |
| **Integrasi Bank Sampah + Posyandu** | Ibu-ibu peserta penimbangan balita diwajibkan membawa setoran sampah anorganik sebagai syarat/insentif layanan. |
| **Edukasi Dapur** | Sosialisasi pemilahan organik halus vs kasar digerakkan melalui kader PKK dengan menyasar ibu rumah tangga. |
| **Penertiban Drainase** | Lemak/minyak yang bercampur sabun sering mengeras (*"ngebatu"*) di selokan; bak kontrol dibuka dan dikuras secara berkala. |
| **Penegakan Usaha Baru** | Pelaku usaha baru diwajibkan melampirkan bukti NIB/surat keterangan berusaha sebelum diizinkan beroperasi. |

---

## 3. Pemetaan Wilayah, Aktor, dan Fasilitas

### 3.1 Pemangku Kepentingan dan Peran

| Aktor / Instansi | Peran dalam Sistem Pengelolaan Sampah |
|---|---|
| **Kelurahan Cipamokolan (Kasi Ekbang — Ibu Winda)** | Membidangi kebersihan drainase, persampahan, pembangunan sarana-prasarana, serta pemberdayaan ekonomi/UMKM. Mengoordinasikan program di tingkat kelurahan dengan dukungan staf administrasi yang sangat terbatas (1 orang). |
| **DLHK Kota Bandung (Pak Aang)** | Koordinator kawasan bebas sampah; pendamping lapangan harian, koordinator Gaslah, pengumpul data foto/tonase harian, serta pencetus inisiatif maggot di RW 2. |
| **DLH (Dinas Lingkungan Hidup)** | Menangani pengangkutan sampah B3 dan sampah berukuran besar (kasur/mebel). *(Catatan: penyebutan DLH dan DLHK di lapangan kerap bergantian; perlu dikonfirmasi struktur unitnya).* |
| **Dinas Kesehatan / Rumah Sakit** | Menangani limbah medis dari pasien rawat rumah melalui perawat pendamping. |
| **Pemerintah Kota Bandung** | Pengirim pasukan Gaslah (program diluncurkan 26 Januari 2026) dengan prinsip *"sampahmu masalahmu, sampahku masalahku"*. |
| **Pemerintah Provinsi Jawa Barat** | Pemilik lahan dan pengelola kebijakan buka-tutup **TPA Sarimukti**. |
| **PKK, Posyandu & Pengurus RW/RT** | Penggerak sosialisasi dapur, pengelola Bank Sampah berbasis Posyandu, serta mitra langsung Gaslah di 12 RW. |
| **Pengepul & Pelaku Usaha** | Pembeli sampah anorganik skala warga/Bank Sampah (terpusat di sekitar Komplek Aria Graha). |
| **Kelurahan — Administrasi** | Pengelola administrasi dan arsip dokumen kelurahan (surat tugas, berita acara, dsb.). |
| **Tim KKNT (DPL & Mahasiswa)** | Mitra pengabdian untuk pendataan dasar, inovasi teknologi tepat guna, dan pendampingan warga. |

### 3.2 Kondisi dan Kinerja Tingkat RW

Dari total **12 RW** di Kelurahan Cipamokolan, hampir seluruhnya sudah memulai pemilahan, namun capaiannya tidak seragam:

| Wilayah | Kondisi & Praktik yang Tercatat | Catatan Status |
|---|---|---|
| **RW 2** | Memiliki TPS dan **Rumah Maggot** (di atas tanah BBWS) beserta jejaring pegiat **PPM BSF** (Paguyuban Pegiat Maggot Nusantara) dan siklus tertutup ayam–maggot. Lokasi TPS di pinggir jalan memicu masuknya sampah liar. Ritase pernah turun drastis dari **12 rit/hari menjadi 1 rit/hari** saat maggot optimal, lalu naik kembali setelah pergantian tokoh/ketua RW (Pak Aang). | **Titik kritis sekaligus model praktik baik** |
| **RW 7** | Pengelolaan Bank Sampah berjalan paling baik dan konsisten. | **Unggulan anorganik** |
| **RW 8 & RW 12** | Program Buruan Sae berjalan maksimal dan aktif menyerap hasil olahan organik. | **Unggulan organik / Buruan Sae** |
| **RW Lainnya** | TPS hanya ada di 3 RW; Rumah Maggot baru ada di 2 RW (satu RW lainnya belum teridentifikasi namanya). Tidak semua RW memiliki Bank Sampah atau Buruan Sae yang aktif. | **Perlu pendataan dasar** |

### 3.3 Fasilitas, Lokasi, dan Tautan Peta

| Fasilitas / Lokasi | Fungsi & Kondisi Saat Ini | Tautan / Catatan Verifikasi |
|---|---|---|
| **Rumah Maggot RW 2 (PPM BSF)** | Mengolah organik halus menjadi maggot; berdiri di atas tanah **BBWS** dengan kandang ayam di bagian atasnya. | [Google Maps](https://www.google.com/maps/place/PPM+BSF+RW+2+CIPAMOKOLAN/@-6.940626,107.6742596,674a,90y,236.01h,78.28t/data=!3m10!1e1!3m8!1sHYEjDTNRkJ8NswVH4mgvRA!2e0!6shttps:%2F%2Fstreetviewpixels-pa.clients6.google.com%2Fv1%2Fthumbnail%3Fcb_client%3Dmaps_sv.tactile%26w%3D900%26h%3D600%26pitch%3D11.721301821588824%26panoid%3DHYEjDTNRkJ8NswVH4mgvRA%26yaw%3D236.01083722217896!7i16384!8i8192!9m2!1b1!2i34!4m10!1m2!2m1!1scipamokolan+rw+2!3m6!1s0x2e68c335271f8acd:0x941117b0096a9cfe!8m2!3d-6.9403653!4d107.6739873!15sChBjaXBhbW9rb2xhbiBydyAykgEQY29ycG9yYXRlX29mZmljZeABAA!16s%2Fg%2F11hzy6ypt0?entry=ttu&g_ep=EgoyMDI2MTEzMC4wIKXMDSoASAFQAw%3D%3D) |
| **TPS RW (3 Titik)** | Titik kumpul residu sebelum diangkut ke TPA; baru ada di 3 RW termasuk RW 2. | Dua lokasi TPS lainnya perlu dipetakan. |
| **Buruan Sae** | Lahan/pot tanaman pangan warga (memanfaatkan kompos dan galon/pot bekas); maksimal di RW 2, 8, 12. | Program urban farming DKPP Kota Bandung. |
| **Bank Sampah** | Penampung anorganik per RW yang terhubung dengan layanan Posyandu (unggulan di RW 7). | Keaktifan di 11 RW lain perlu didata. |
| **TPA Sarimukti** | TPA regional tujuan akhir residu; kondisi sudah membludak dan akan ditutup/diperbaiki. | Lahan milik Provinsi Jawa Barat. |
| **TPST Saringit (Derwati) / Rancabolang** | Alternatif fasilitas pengolahan terpadu yang masih dalam tahap pembangunan (pemilahan sampah layak bakar). | [Google Maps (TPST Rancabolang)](https://www.google.com/maps/place/TPST+Rancabolang/@-6.9661603,107.6879365,15.73z/data=!4m15!1m8!3m7!1s0x2e68c33869074729:0xb406c00e86d526df!2sTPST+Rancabolang!8m2!3d-6.9674529!4d107.6865835!10e5!16s%2Fg%2F11rq3qg8x8!3m5!1s0x2e68c33869074729:0xb406c00e86d526df!8m2!3d-6.9674529!4d107.6865835!16s%2Fg%2F11rq3qg8x8?entry=ttu&g_ep=EgoyMDI2MTEzMC4wIKXMDSoASAFQAw%3D%3D) |
| **TPA Legok Nangka** | Alternatif pembuangan yang sudah memiliki kerja sama, namun akses jalan sempit menyulitkan truk besar. | [Google Maps](https://www.google.com/maps/place/TPA+Legok+Nangka/@-6.9677278,107.8027644,12.27z/data=!4m10!1m2!2m1!1sTPA+Legok+Nangka,+Sumedang!3m6!1s0x2e68c91fd0097dc1:0x8d86cde3884a3238!8m2!3d-7.0215238!4d107.9036627!15sChpUUEEgTGVnb2sgTmFuZ2thLCBTdW1lZGFuZ5IBGmdhcmJhZ2VfY29sbGVjdGlvbl9zZXJ2aWNl4AEA!16s%2Fg%2F11hcjs_jck?entry=ttu&g_ep=EgoyMDI2MTEzMC4wIKXMDSoASAFQAw%3D%3D) — *Perlu verifikasi batas wilayah administratif.* |
| **Komplek Aria Graha** | Kawasan pengepul sampah anorganik dari warga. | *Ejaan (Aria/Arya Graha) perlu dikonfirmasi.* |

---

## 4. Praktik Baik dan Permasalahan Utama

### 4.1 Praktik Baik yang Sudah Berjalan

| Bidang | Praktik Baik | Bentuk Pelaksanaan & Dampak |
|---|---|---|
| **Organik & Maggot** | Pemilahan organik halus vs kasar | Sisa makanan lunak/daging ikan dialirkan ke maggot, sedangkan tulang, duri, kepala ikan, dan daun/bumbu masuk ke komposter. |
| | Siklus tertutup ayam–maggot (RW 2) | Kotoran ayam dimanfaatkan sebagai pakan maggot, lalu maggot digunakan kembali sebagai pakan ayam. |
| | Pemanfaatan maggot berlapis | Maggot kering diolah menjadi pupuk, air rendamannya sebagai pengendali hama, dan maggot basah (dicampur telur asin) untuk umpan pancing. |
| | Bukti pengurangan ritase (RW 2) | Optimalisasi budidaya maggot pernah menekan ritase angkutan sampah dari **12 rit/hari menjadi 1 rit/hari**. |
| **Kompos & *Urban Farming*** | Komposter paralon dalam pot | Pipa paralon berlubang diisi sampah sayuran dan tanah berlapis; dalam **±6 bulan** menjadi pupuk siap pakai atau dijual sekitar **Rp3.000-an**. |
| | Buruan Sae adaptif lahan sempit | Warga memanfaatkan pot dan galon bekas di teras rumah tanpa harus menunggu ketersediaan lahan kosong. |
| **Anorganik & Partisipasi** | Integrasi Posyandu–Bank Sampah | Ibu-ibu peserta penimbangan balita diwajibkan membawa setoran anorganik sehingga menjaga konsistensi pasokan Bank Sampah. |
| **Operasional & Drainase** | Pelaporan harian terstruktur | Data tonase (kg) dan foto kegiatan Gaslah per RW dilaporkan setiap hari hingga terpantau Wali Kota. |
| | Pengurasan berkala bak kontrol | Bak kontrol drainase dibuka dan dibersihkan rutin untuk mencegah sumbatan lemak/minyak yang mengeras (*"ngebatu"*). |

### 4.2 Permasalahan yang Ditemukan

| Kategori | Permasalahan | Dampak & Akar Persoalan |
|---|---|---|
| **Infrastruktur & Hilir** | Ketergantungan pada TPA Sarimukti | Sarimukti akan ditutup/diperbaiki sementara TPST alternatif belum siap beroperasi penuh. |
| | Keterbatasan TPS (hanya 3 dari 12 RW) | Beban pengumpulan menumpuk di RW tertentu; **RW 2** dibanjiri sampah liar karena berada di pinggir jalan. |
| | Residu tak bernilai & sampah besar lambat | Ampas kopi belum memiliki olahan berkelanjutan; kasur/mebel menumpuk di tanah kosong menunggu armada DLH. |
| **Perilaku & Partisipasi** | Partisipasi warga tidak merata | Alasan kesibukan membuat pemilahan hanya dilakukan oleh kelompok warga tertentu. |
| | Mentalitas *"sudah bayar"* | Warga menganggap pembayaran retribusi membebaskan mereka dari kewajiban memilah. |
| **Kelembagaan & SDM** | Pergeseran fungsi Gaslah | Petugas lapangan berubah dari edukator menjadi pekerja pemilah/pelapor akibat resistensi warga. |
| | Ketergantungan pada tokoh lokal | Program RW melemah ketika tokoh penggerak berganti atau tidak ada kader penerus (terjadi di RW 2). |
| | Keterbatasan personel kelurahan | Kasi Ekbang hanya dibantu satu staf administrasi sehingga pendampingan langsung sangat terbatas. |
| **Drainase & Limbah Khusus** | Drainase tersumbat lemak (*"ngebatu"*) | Minyak jelantah dan sabun mengeras di saluran air dan memicu genangan/banjir. |
| | Risiko limbah B3 & medis rumah tangga | Penanganan masih reaktif menunggu DLH/perawat; berisiko tercampur ke sampah biasa atau dibakar. |

---

## 5. Rencana Tindak Lanjut & Rekomendasi Program KKN

### 5.1 Langkah Terdekat & Koordinasi Awal

* **Koordinasi & Izin Awal:** Menjadwalkan pertemuan lanjutan serta akses data harian bersama Ibu Winda (Kasi Ekbang), Pak Aang (DLHK), dan bagian administrasi kelurahan.
* **Permintaan Data Dokumentasi Gaslah:** Mengajukan permintaan informasi dan arsip dokumentasi sampah harian yang dicatat oleh petugas Gaslah untuk keperluan penyusunan laporan mahasiswa.

### 5.2 Data Dasar yang Perlu Dilengkapi di Lapangan

* Total timbulan sampah kelurahan per hari (kg atau m³) beserta persentase komposisi (organik halus/kasar, anorganik, residu, B3).
* Ritase harian, kapasitas angkut, dan lokasi pasti **3 TPS RW**.
* Jumlah KK/jiwa serta persentase rumah tangga yang aktif memilah di masing-masing **12 RW**.
* Kapasitas produksi **2 Rumah Maggot**, jumlah **Bank Sampah** & nasabah aktif, serta cakupan **Gaslah** dan **Buruan Sae** per RW.
* Harga beli material di tingkat pengepul serta kejelasan status/kapasitas **TPST Saringit/Rancabolang** dan **TPA Legok Nangka**.

### 5.3 Prinsip Dasar Intervensi & Batasan Lapangan

* **Menumpang pada ekosistem eksisting:** Seluruh kegiatan KKNT harus terintegrasi dengan jalur **DLHK (Pak Aang)**, **Gaslah**, **PKK/Posyandu**, **Rumah Maggot**, dan **Buruan Sae** — bukan membuat program atau lembaga tandingan.
* **Berbasis data & teknologi tepat guna:** Mahasiswa Prodi Teknologi Rekayasa diarahkan menghadirkan alat/metode sederhana yang mudah dirawat warga serta mengolah data harian menjadi dasar keputusan.

> **Hal yang Harus Dihindari:** Jangan membakar sampah (termasuk B3), jangan membangun TPS atau Bank Sampah tandingan tanpa izin/lahan, jangan membuat aplikasi rumit yang gagal dioperasikan kader, dan jangan melakukan kunjungan warga tanpa didampingi petugas setempat.

---

## 6. Gambaran Ide Program Mahasiswa

Berikut adalah rangkuman peluang ide yang dapat dipilih dan disesuaikan oleh mahasiswa KKNT sesuai kapasitas tim serta kesepakatan dengan pihak kelurahan dan DLHK:

### 6.1 Bank Sampah dan Data
1. **Digitalisasi Bank Sampah:** Mengembangkan sistem pencatatan tabungan sampah dan skema poin nasabah berbasis formulir/lembar kerja sederhana agar rekap bulanan lebih cepat, meminimalkan selisih hitungan, dan tetap mudah dioperasikan kader (mengacu pada praktik terbaik di RW 7).
   * *Contoh rencana:* Membuat templat buku tabungan digital berbasis *spreadsheet* atau formulir daring sederhana beserta kartu/kode nasabah, lalu melakukan uji coba pendampingan pencatatan di satu RW percontohan (seperti RW 7) sebelum ditawarkan ke RW lain.
2. **Penyempurnaan Alur Data Eksisting:** Memperbaiki tata cara pengumpulan dan rekapitulasi data harian Gaslah yang sudah berjalan agar lebih mudah dibaca sebagai bahan evaluasi. Implementasinya dirancang bertahap tanpa membebani petugas, dengan mempertimbangkan kendala adaptasi kebiasaan lama serta keterbatasan literasi digital (*gaptek*) di lapangan.
   * *Contoh rencana:* Mengamati pola pelaporan foto/tonase Gaslah saat ini, menyusun format input seragam yang paling minim langkah, serta mendampingi petugas dalam masa transisi agar terbiasa sebelum diterapkan penuh.

### 6.2 Edukasi dan Kelembagaan
1. **Kaderisasi Pemuda dan Dukungan AI:** Melibatkan Karang Taruna atau kader muda RW sebagai operator penerus agar program tidak bergantung pada satu tokoh saja, sekaligus membekali kader untuk menyusun materi sosialisasi warga secara mandiri menggunakan AI dan teknologi sederhana.
   * *Contoh rencana:* Mengadakan sesi pengenalan dan praktik singkat bersama perwakilan Karang Taruna/kader RW untuk membuat poster, skrip edukasi, atau konten informasi warga berbasis AI, sekaligus memetakan peran kader muda dalam mendampingi unit operasional RW.
2. **Penanganan Titik Kritis RW 2:** Melakukan pendampingan khusus di sekitar TPS RW 2 untuk memetakan sumber sampah liar pinggir jalan, memasang media imbauan yang efektif, dan memperkuat koordinasi pengawasan bersama petugas Gaslah serta kelurahan.
   * *Contoh rencana:* Melakukan observasi lapangan di titik rawan pembuangan liar RW 2, menyusun peta sumber masalah, lalu berkoordinasi dengan pengurus RW dan Gaslah untuk pemasangan papan imbauan dan pola pengawasan bersama.

### 6.3 Produk dan Nilai Tambah
1. **Sosialisasi Berbasis Peluang Ekonomi:** Menggeser pendekatan edukasi warga bersama PKK dan Gaslah dari sekadar ajakan memilah menjadi pengenalan peluang nilai jual sampah—mengingat ibu rumah tangga umumnya sudah memahami pemilahan dasar, sementara bapak-bapak cenderung sibuk sehingga membutuhkan insentif manfaat ekonomi yang lebih konkret.
   * *Contoh rencana:* Menyusun materi edukasi singkat yang menonjolkan hitungan nilai ekonomi sampah terpilah dan produk turunannya untuk dibagikan pada forum warga, PKK, atau kunjungan lapangan bersama Gaslah.
2. **Pengembangan Objek Sampah Bernilai Jual:**
   1. **Pupuk Kemasan dari Kompos dan Maggot:** Mengolah lanjutan hasil komposter dan budidaya maggot menjadi pupuk padat maupun pupuk cair yang dikemas serta diberi identitas/merek khas kelurahan untuk meningkatkan nilai jual, sekaligus diujicobakan pada tanaman Buruan Sae.
      * *Contoh rencana:* Membuat beberapa sampel kemasan pupuk padat/cair skala kecil, menguji dosis pakainya di kebun Buruan Sae, serta merancang label kemasan dan estimasi harga pokoknya.
   2. **Olahan Residu Ampas Kopi:** Mengeksplorasi pemanfaatan residu ampas kopi (yang selama ini berakhir menjadi residu tak bernilai) menjadi produk bernilai ekonomi paling realistis untuk diproduksi, seperti briket, media tanam, atau *scrub*.
      * *Contoh rencana:* Mengumpulkan sampel ampas kopi dari warga atau kedai sekitar, menguji 1–2 bentuk olahan paling sederhana, lalu menilai kelayakan biaya produksi dan minat pasarnya.
   3. **Olahan Minyak Jelantah:** Mengolah minyak jelantah rumah tangga—yang selama ini dibuang ke saluran air dan menyebabkan penyumbatan—menjadi produk rumah tangga bernilai guna atau jual (seperti sabun cuci atau lilin) melalui kolaborasi bersama PKK dan UMKM kelurahan.
      * *Contoh rencana:* Menginisiasi pengumpulan jelantah rumah tangga di RW terpilih, menggelar pelatihan pembuatan sabun cuci/lilin skala uji coba bersama kader PKK atau UMKM, dan merancang skema kemasan dasarnya.

---

## Lampiran: Ringkasan Program & Glosarium Lapangan

| Istilah / Program | Penjelasan Ringkas |
|---|---|
| **Gaslah** | *Petugas Pemilah dan Pengolah Sampah* (program Pemkot Bandung diluncurkan 26 Januari 2026; skema 1 petugas per RW dari total 1.596 petugas, target olah organik minimal 25 kg/RW/hari). |
| **Buruan SAE** | Program *urban farming* (*Sehat, Alami, Ekonomis*) dari DKPP/Dispangtan Kota Bandung yang memadukan pertanian lahan sempit/pot, peternakan/perikanan, dan pemanfaatan kompos organik. |
| **PPM BSF** | *Paguyuban Pegiat Maggot Nusantara*; jejaring komunitas pegiat budidaya maggot *Black Soldier Fly* (*Hermetia illucens*) yang aktif di RW 2 untuk pengolahan organik, edukasi, dan advokasi. |
| **Kasi Ekbang** | Kepala Seksi Ekonomi dan Pembangunan kelurahan yang membidangi perencanaan/Musrenbang, infrastruktur & kebersihan lingkungan, pemberdayaan UMKM/ketahanan pangan, serta pelaporan wilayah. |
| **Organik Halus / Kasar** | **Halus:** sisa makanan lunak/daging ikan untuk pakan maggot. **Kasar:** tulang, duri, kepala ikan, daun/bumbu untuk komposter. |
| **Komposter Paralon** | Wadah pengomposan sederhana dari pipa paralon berlubang di dalam pot berisi lapisan sampah sayur dan tanah (±6 bulan menjadi pupuk). |
| **Rit** | Satuan satu kali perjalanan armada pengangkut sampah (dipakai mengukur beban harian TPS RW 2). |
| **Bak Kontrol** | Bak penangkap lemak/minyak pada saluran drainase yang perlu dikuras berkala agar tidak mengeras (*"ngebatu"*). |
| **Sedekah Sampah** | Skema penyerahan sampah anorganik oleh warga tanpa imbalan tunai (mekanisme rinci di tiap RW perlu didata). |
| **B3 & NIB** | **B3:** Bahan Berbahaya dan Beracun (ditangani DLH). **NIB:** Nomor Induk Berusaha yang disyaratkan bagi pembukaan usaha baru di kelurahan. |
