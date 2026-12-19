# Notes2 — Sampah Tuntas

> Dokumen ini merupakan bagian dari proyek **Sampah Tuntas**. Lihat [README.md](../README.md) untuk gambaran keseluruhan proyek.

| Bagian | Sub-bagian | Isi |
| :--- | :--- | :--- |
| [Pot Ember Vertikal Komposter](#pot-ember-vertikal-komposter) | 7 sub-bab (1–7) | [1. Cara kerja](#1-apa-itu-dan-bagaimana-cara-kerjanya) · [2. Cara masuk sampah](#2-cara-memasukkan-sampah-organik) · [3. Hasil kompos](#3-ke-mana-hasil-komposnya-dan-jadi-apa) · [4. Visualisasi potongan](#4-visualisasi-potongan-melintang-dari-atas-ke-bawah) · [5. Lubang](#5-di-mana-saja-lubangnya-bolongnya) · [6. Koneksi](#6-apa-terhubung-ke-apa-dan-oleh-apa) · [7. Penjelasan POC](#7-mengapa-cairan-poc-masih-bertumpuk-di-ember-bawah-yang-kosong) |
| [Terkait IoT Work System Planning](#terkait-iot-work-system-planning) | 2 sub-bab | [Reference Implementation] [Auto Sprinkler](#reference-implementation-bagaimana-dan-di-mana-sistem-penyiraman-otomatis-untuk-pertanian-auto-sprinkler-bekerja) · [Real Planning] [IoT untuk Komposting](#real-planning-perencanaan-sistem-iot-untuk-komposting-di-mana-bagaimana-dan-apakah-aman) |
| [Terkait Proses Aerob dan Anaerob serta Ide Re-engineering](#terkait-proses-aerob-dan-anaerob-serta-ide-re-engineering) | 2 sub-bab | [Proses Teknis: Aerob dan Anaerob](#proses-teknis-aerob-dan-anaerob) · [Ide Re-engineering: Simplifikasi dengan Wadah Mini](#ide-re-engineering-simplifikasi-dengan-wadah-mini) |

---

## Pot Ember Vertikal Komposter

### 1. Apa itu dan Bagaimana Cara Kerjanya?

Alat ini terdiri dari ember bekas cat yang disusun bertumpuk dengan pipa PVC berlubang di tengah yang menembus dari atas hingga dasar. Di sekeliling pipa diisi media tanam (tanah dan sekam padi).

Prinsip kerjanya sangat sederhana dan alami:

- **Proses Pengomposan:** Sampah organik yang masuk ke dalam pipa PVC akan terurai oleh mikroorganisme (bakteri/jamur) dan terkadang dibantu oleh cacing tanah atau larva lalat Black Soldier Fly (maggot) yang masuk melalui lubang-lubang pipa.

- **Sirkulasi Nutrisi Alami:** Saat sampah membusuk di dalam pipa, cairan nutrisi (air lindi) dan unsur hara akan merembes keluar melalui lubang-lubang pada pipa PVC dan langsung diserap oleh media tanam serta akar tanaman yang tumbuh di sekeliling ember.

- **Drainase Bawah:** Sisa cairan yang tidak terserap oleh tanah akan terus turun mengikuti gravitasi hingga terkumpul di ember paling bawah (penampung).

### 2. Cara Memasukkan Sampah Organik

Pengisian sampah dilakukan secara bertahap dan rutin:

1. Buka tutup pipa PVC yang berada di bagian paling atas.
2. Masukkan sampah organik dapur yang sudah dicacah kecil-kecil agar lebih cepat terurai (misalnya: sisa sayuran, kulit buah, ampas kopi/teh, atau kulit telur yang dihancurkan).
3. Lapisi dengan bahan coklat/kering (seperti daun kering, serbuk gergaji, atau sobekan kardus tanpa tinta) setiap kali selesai memasukkan sampah basah. Tujuannya agar kompos tidak terlalu basah, tidak bau, dan sirkulasi udara tetap baik.
4. Tutup kembali pipa PVC dengan rapat untuk mencegah lalat rumah masuk dan bertelur.

**Penyiraman:** Siram tanaman di sekeliling ember dan sesekali percikkan air (atau cairan bioaktivator seperti EM4) ke dalam pipa tengah jika sampah terlihat terlalu kering.

### 3. Ke Mana Hasil Komposnya dan Jadi Apa?

Dari proses penguraian di dalam alat ini, dihasilkan tiga manfaat/produk sekaligus:

- **Nutrisi Langsung untuk Tanaman Vertikultur:** Sebagian besar nutrisi dari sampah yang membusuk langsung dimanfaatkan oleh tanaman yang ditanam di lubang samping ember (seperti daun bawang, seledri, atau selada pada foto tersebut). Anda tidak perlu sering-sering memberi pupuk tambahan.

- **Pupuk Organik Cair (POC):** Cairan hasil pembusukan (air lindi) akan menetes ke dasar ember paling bawah. Anda bisa memanennya melalui keran kecil di bagian bawah setiap beberapa hari atau seminggu sekali. Sebelum disiramkan ke tanaman lain, POC ini wajib diencerkan dengan air bersih (perbandingan umumnya 1:10 atau 1:20).

- **Kompos Padat (Humus):** Setelah pipa penuh dan sampah bagian bawah berubah warna menjadi cokelat kehitaman, gembur, dan tidak berbau (biasanya memakan waktu 1–2 bulan), kompos padat ini bisa dipanen dari pipa bawah atau bagian dalam pipa besar untuk dijadikan campuran media tanam pot lain di rumah.

### 4. Visualisasi Potongan Melintang (Dari Atas ke Bawah)

Jika ember-ember di foto tersebut dibelah menjadi dua secara vertikal, struktur di dalamnya terlihat seperti ini:

**Tutup Pipa PVC Atas** (bisa dibuka-tutup untuk memasukkan sampah).

**Ember 3 (Paling Atas):**

- Sisi luar: Kantong/lubang tanam miring berisi tanah & sekam (tempat daun bawang).
- Sisi tengah: Pipa PVC yang dindingnya dibolongi kecil-kecil (berisi sampah organik).
- Dasar ember: Dibolongi agar air bisa menetes ke Ember 2.

**Ember 2 (Tengah):**

- Sisi luar: Lubang tanam miring berisi tanah & sekam.
- Sisi tengah: Lanjutan pipa PVC yang dindingnya juga dibolongi kecil-kecil.
- Dasar ember: Dibolongi (atau diberi saringan) agar air sisa menetes ke Ember 1.

**Ember 1 (Paling Bawah / Penampung):**

- Tidak ada tanah di dalamnya (ruang kosong untuk menampung cairan).
- Sisi samping atas: Ada pipa pendek ke samping (biasanya untuk sirkulasi udara atau akses memantau/mengambil kompos padat yang jatuh).
- Sisi samping bawah: Ada keran kecil untuk memanen Pupuk Organik Cair (POC).

### 5. Di Mana Saja Lubangnya (Bolongnya)?

Ada 4 titik lubang utama agar sistem ini bisa bekerja dengan baik:

**Lubang Dinding Ember Atas & Tengah (Bentuk Miring/Kantong):**

- Cara buat: Dinding ember disayat setengah lingkaran lalu ditekan masuk dan sedikit ditarik keluar menggunakan pemanas (pemanas panas / api kecil) sehingga membentuk seperti "kantong".
- Fungsi: Tempat menaruh bibit tanaman agar tidak tumpah.

**Lubang pada Dinding Pipa PVC (Kecil-kecil):**

- Lokasi: Di sepanjang pipa PVC yang terkubur di dalam tanah (di Ember 2 dan Ember 3). Bagian pipa yang menonjol di atas tutup tidak perlu dibolongi.
- Fungsi: Jalan keluarnya cairan nutrisi (air lindi) dan cacing/mikroba dari sampah organik menuju ke tanah tempat akar tanaman berada.

**Lubang di Dasar Ember 3 dan Ember 2:**

- Lokasi: Di bagian bawah/lantai ember (di sekeliling pipa PVC). Dibor kecil-kecil seperti saringan.
- Fungsi: Jalur drainase air siraman agar tanah tidak tergenang (mencegah akar busuk) dan mengalirkan kelebihan air nutrisi turun ke ember paling bawah.

**Lubang Samping Ember 1 (Paling Bawah):**

- Lokasi: Dekat dasar ember.
- Fungsi: Dipasang keran air untuk mengeluarkan cairan pupuk yang terkumpul.

### 6. Apa Terhubung ke Apa, dan Oleh Apa?

Agar tidak bingung, berikut adalah peta koneksi antar komponennya:

**Sambungan Ember 3 ke Ember 2, dan Ember 2 ke Ember 1:**

- Dihubungkan oleh: Tumpukan fisik (sistem knockdown). Pantat Ember 3 langsung diletakkan masuk ke atas mulut/bibir tutup Ember 2 (yang tengahnya sudah dilubangi besar sesuai ukuran pantat ember). Biasanya tidak dilem permanen agar mudah dibongkar saat panen atau perawatan.

**Sambungan Pipa PVC Tengah:**

- Dihubungkan oleh: Pipa PVC panjang yang utuh menembus lurus dari atas (Ember 3) melewati lubang tengah di dasar Ember 3 dan Ember 2, hingga berakhir menggantung sedikit atau bertumpu pada saringan di mulut Ember 1.
- Catatan: Di bagian dalam pipa PVC paling bawah (perbatasan Ember 2 ke Ember 1), biasanya diberi saringan / kawat kasa supaya sampah padat tidak langsung jatuh nyemplung ke dalam air di Ember 1, melainkan hanya airnya saja yang menetes turun.

**Hubungan Sampah dengan Tanaman:**

- Dihubungkan oleh: Media tanam (tanah + sekam) dan lubang pipa PVC. Akar tanaman merambat di dalam tanah menuju ke lubang-lubang pipa PVC untuk "minum" nutrisi dari sampah yang sedang membusuk di dalam pipa.

### 7. Mengapa Cairan (POC) Masih Bertumpuk di Ember Bawah yang Kosong?

Bayangkan tanah di Ember 2 dan Ember 3 seperti spons basah, bukan tembok batu bata padat:

- **Sebagian cairan diserap:** Saat sampah makanan membusuk di dalam pipa, cairan (air lindi) keluar. Sebagian merembes ke samping melalui lubang-lubang PVC ke tanah dan memberi nutrisi pada tanaman.

- **Gravitasi menarik sisanya ke bawah:** Tanah hanya bisa menahan sejumlah air tertentu. Antara kelebihan cairan kompos dan air rutin yang dituangkan dari atas, kelembapan berlebih mengalir lurus ke bawah melalui tanah (seperti air yang menetes dari pot bunga yang sudah jenuh).

- **Air menetes melalui lubang dasar:** Dasar Ember 2 memiliki lubang-lubang drainase kecil di sekitar pipa, ditambah dasar pipa yang sudah diberi saringan. Keduanya menetes ke Ember 1 yang kosong di bawahnya.

- **Hasil:** Sampah padat tetap terjebak di atas saringan, tanah tetap ada di Ember 2 dan 3, dan hanya cairan gelap kaya nutrisi (POC) yang menetes ke ember bawah kosong untuk dikumpulkan lewat keran.

**Pengecekan visual cepat bagian bawah:**

- **Ember 2 (Tengah):** Penuh tanah di sekitar pipa. Dasarnya berongga lubang-lubang drainase kecil.
- **Ujung pipa PVC:** Berhenti tepat di dasar Ember 2, menumpu pada/menutupi saringan kawat agar sampah padat tidak jatuh ke luar.
- **Ember 1 (Bawah):** Sepenuhnya kosong (tidak ada tanah di dalamnya)—hanya udara dan cairan (POC) yang menetes dari atas, siap dialirkan melalui keran.

---
---
---

## Terkait IoT Work System Planning

### [Reference Implementation] Bagaimana dan Di Mana Sistem Penyiraman Otomatis untuk Pertanian (Auto Sprinkler) Bekerja?

**Apa itu sistem penyiraman otomatis untuk farmer?**

Ini adalah sistem yang digunakan petani untuk menyiram tanaman di kebun/lahan pertanian secara otomatis - tanpa harus ke kebun setiap hari untuk menyiram manual. Sistem ini memudahkan petani mengontrol pertumbuhan tanaman karena tanaman dapat air secara rutin dan sesuai kebutuhan.

**Di mana sistem ini ditempatkan?**

- **Sumber air:** Biasanya dari tangki penyimpanan, sumur, atau koneksi ke air utama. Air disimpan di tempat yang dekat dengan area kebun.
- **Area distribusi:** Air dialirkan melalui selang atau pipa ke seluruh area tanaman. Untuk lahan lebih luas, bisa menggunakan beberapa zona penyiraman.
- **Perangkat kontrol:** Timer, sensor, atau mikrokontroler dipasang di tempat yang mudah dijangkau untuk perawatan, biasanya di dekat sumber air atau di tiang/stand kecil.

    > Jawaban: Ya, sensor bisa dipasang di tanah.

Sensor yang bisa dipasang di tanah antara lain:
- **Sensor kelembapan tanah** (soil moisture sensor) - contoh: YL-69, sensor kapasitif, atau sensor resistif. Mengukur seberapa basah tanah.
- **Sensor suhu tanah** - bisa pakai sensor suhu umum seperti DS18B20 yang dibungkus seal agar air tidak masuk.
- **Sensor pH tanah** (opsional) - untuk mengukur keasaman tanah.

Cara pakai:
- Sensor ditancapkan ke tanah di area yang ingin dimonitor.
- Probe sensor masuk ke tanah, bagian elektroniknya tetap di luar.
- Hasil pembacaan bisa diproses oleh mikrokontroler (Arduino/ESP32) untuk notifikasi atau tindakan.

Catatan:
- Sensor tanah harus tahan air karena dipasang di area lembap.
- Kalau untuk kompos, sensor sebaiknya dipasang di luar wadah kompos (bukan di dalam air lindi).
- Pilih sensor yang sesuai dengan parameter yang ingin kamu pantau (kelembapan saja, atau suhu juga).

**Bagaimana cara kerjanya?**

1. **Air mengalir dari sumber:** Air dari tangki/sumur/air utama dialirkan melalui pompa atau gravitasi (jika tangki lebih tinggi).
2. **Distribusi ke tanaman:**
   - **Sprinkler:** Menyemprotkan air seperti hujan ringan ke area luas - cocok untuk area yang luas atau tanaman yang butuh kelembapan umum.
   - **Irigrasi tetes (drip):** Menggunakan selang kecil dengan emitter yang mengalirkan air langsung ke area akar - lebih efisien, air tidak terbuang banyak.
3. **Kontrol penyiraman:**
   - **Timer sederhana:** Penyiraman berjalan sesuai jadwal yang ditentukan (misalnya 2 kali sehari, pukul 07.00 dan 16.00, selama 10 menit setiap kali).
   - **Sensor kelembapan tanah:** Sistem lebih pintar - penyiraman hanya jalan saat tanah terasa kering, berhenti saat tanah sudah cukup basah. Sensor YL-69 adalah contoh yang umum digunakan.
   - **IoT dengan monitoring jarak jauh:** Jika diinginkan, petani bisa menerima notifikasi di ponsel tentang kondisi tanah atau status sistem.

**Contoh penggunaan di lapangan:**

- Di lahan pertanian kecil di Indonesia, petani menggunakan sistem Arduino-based untuk menyiram tanaman kangkung 2 kali sehari dengan sensor kelembapan tanah yang menentukan durasi.
- Untuk lahan lebih luas (misalnya 0,225 hektar), pompa dari reservoir mengalirkan air ke seluruh lahan dengan sensor yang memantau kebutuhan air aktual tanaman.
- Pada budidaya bawang (shallot), sistem otomatis membantu mencegah kelebihan air yang bisa menyebabkan busuk - hasilnya yield lebih tinggi dan lebih sedikit tanaman rusak.

**Komponen utama sistem:**

1. **Sumber air:** Tangki, sumur, atau air utama.
2. **Pompa (jika perlu):** Untuk mengangkat air dari sumber ke area penyiraman.
3. **Distribusi:** Selang, pipa, sprinkler heads atau drip emitters.
4. **Pengontrol:** Timer, sensor kelembapan, mikrokontroler (Arduino/ESP32), atau kombinasi.
5. **Katup solenoid (opsional):** Untuk membuka/menutup aliran air secara otomatis.

**Keamanan dan perawatan:**

- **Pengendalian aliran:** Gunakan katup atau pengatur tekanan agar air tidak meluber atau menggenang di area tanam.
- **Drainase:** Pastikan area sekitar memiliki drainase cukup agar air berlebih tidak menimbulkan genangan yang merusak akar.
- **Material tahan air:** Gunakan selang tahan UV, sambungan rapat, komponen yang tidak cepat rusak karena paparan air terus-menerus.
- **Pemantauan:** Sensor kelembapan tanah atau timer bisa disetel sehingga penyiraman hanya terjadi saat tanah benar-benar kering, mencegah penyiraman berlebih.

**Catatan:** Sistem IoT (sensor + mikrokontroler + koneksi) masih bersifat eksplorasi untuk banyak petani. Jika ingin mencoba, mulai dengan sistem sederhana dulu (timer mekanis atau timer digital colokan) sebelum masuk ke sensor dan perangkat lunak yang lebih kompleks.


### [Real Planning] Perencanaan Sistem IoT untuk Komposting: Di Mana, Bagaimana, dan Apakah Aman?

**Pendahuluan - ini tentang apa?**

Bagian ini adalah catatan exploratory tentang kemungkinan menambahkan sistem IoT atau teknologi otomatis ke area komposting. Ini bukan bagian inti dari metode komposting. Ini adalah ide tambahan: bagaimana teknologi bisa membantu memantau kondisi kompos (suhu, kelembapan, gas) atau mengontrol hal lain yang berkaitan dengan area kompos.

**Mengapa pertimbangkan sistem IoT untuk komposting?**

- **Pemantauan suhu:** Suhu kompos adalah indikator penting apakah proses penguraian berjalan baik. Sensor suhu bisa membantu memantau tanpa harus membuka wadah berkali-kali.
- **Pemantauan kelembapan:** Kelembapan berlebih atau terlalu kering bisa mempengaruhi proses. Sensor bisa memberi informasi tentang kondisi ini.
- **Deteksi dini masalah:** Misalnya jika suhu tidak naik setelah beberapa hari (mungkin ada masalah dengan mix atau aerasi), atau jika ada kondisi yang berisiko (kelembapan terlalu tinggi yang berpotensi bau).
- **Notifikasi remote:** Jika diinginkan, sistem bisa mengirim notifikasi ke ponsel tentang kondisi kompos.

**Di mana perangkat IoT sebaiknya ditempatkan?**

- **Di luar wadah kompos:** Sensor sebaiknya tidak dimasukkan ke dalam wadah yang lembap atau berisi air lindi. Pasang di luar, dengan probe sensor menuju ke area yang ingin dimonitor.
- **Daya rendah dan terlindung:** Perangkat elektronik (mikrokontroler, baterai, koneksi) harus ditempatkan di tempat yang terlindung dari air, sinar matahari langsung, dan kondisi ekstrem.
- **Aksesibel untuk perawatan:** Tempat yang cukup mudah untuk memeriksa, mengganti baterai, atau melakukan maintenance.
- **Posisi yang stabil:** Tidak mudah terganggu oleh aktivitas sehari-hari atau hewan.

**Bagaimana sistem bekerja?**

1. **Sensor mendeteksi kondisi:** Sensor suhu, kelembapan, atau parameter lain membaca kondisi di area kompos.
2. **Data diproses oleh mikrokontroler:** Data dari sensor diproses oleh mikrokontroler (misalnya Arduino, ESP32).
3. **Tindakan atau notifikasi:**
   - Jika kondisi abnormal, sistem bisa mengirim notifikasi ke ponsel.
   - Jika dikombinasikan dengan aktuator, sistem bisa melakukan tindakan tertentu (misalnya mengaktifkan pengaduk, menyalakan pompa aerasi, dll).
4. **Monitoring jarak jauh (opsional):** Dengan koneksi WiFi/LoRa, data bisa diakses dari jarak jauh.

**Komponen umum untuk sistem IoT komposting:**

1. **Sensor:**
   - Sensor suhu (termometer digital / DS18B20).
   - Sensor kelembapan tanah atau udara (soil moisture sensor).
   - Sensor gas (opsional, untuk mendeteksi ammonia atau gas lain).
2. **Mikrokontroler:** Arduino, ESP32, ESP8266, atau yang setara.
3. **Koneksi (opsional):** WiFi, LoRa, atau Bluetooth untuk komunikasi data.
4. **Power supply:** Baterai, solar panel, atau koneksi listrik (tergantung kebutuhan dan lokasi).
5. **Enclosure:** Kotak kedap air (IP65 atau lebih tinggi) untuk melindungi perangkat dari kelembapan dan kondisi luar.

**Risiko yang perlu diwaspadai:**

- **Air dan kelembapan tinggi:** Risiko terbesar untuk elektronik di area kompos. Harus terlindung dengan enclosure yang tepat.
- **Suhu ekstrem:** Kompos bisa menghasilkan panas; pastikan sensor dan perangkat bisa bertahan atau dipasang di luar area panas.
- **Gangguan fisik:** Aktivitas sehari-hari atau hewan bisa menyentuh perangkat. Pasang di tempat yang aman.
- **Koneksi dan daya:** Pastikan sumber daya stabil dan terlindung.
- **Biaya vs manfaat:** Pertimbangkan apakah sistem IoT layak untuk skala proyek Anda. Untuk komposting skala rumah tangga, mungkin timer sederhana atau monitoring manual sudah cukup.

**Contoh IoT untuk setiap metode (singkat):**

| Metode | Apa yang bisa dimonitor | Di mana sensor/perangkat | Catatan |
| :--- | :--- | :--- | :--- |
| **Bata Terawang / Buis Beton** | Suhu tumpukan, kelembapan media | Di luar bak/lubang, probe masuk ke media | Perawatan rutin masih manual; IoT hanya untuk monitoring |
| **Kang Empos** | Kelembapan karung/ember | Di luar ember; probe ke dalam karung (opsional) | Metode sederhana; IoT tidak perlu. Cukup cek manual |
| **Drum Komposter** | Suhu drum, kapan perlu aduk, kadar air lindi (opsional) | Sensor suhu di luar drum; sensor kelembapan di dalam | IoT bisa mengingatkan jadwal aduk 1×/minggu |
| **Loseda (Pipa PVC)** | Suhu pipa, kadar air yang menetes | Sensor di luar pipa atau di area penampung | Mirip drum; monitor suhu proses, air lindi opsional |
| **Ember Tumpuk** | Suhu ember atas, kadar air lindi di ember bawah | Sensor suhu di luar ember atas; sensor level/air di ember bawah | IoT bisa notifikasi saat air lindi penuh untuk panen |

> Catatan: Ini adalah contoh eksploratif. IoT bukan bagian wajib dari metode komposting. Pilih sesuai kebutuhan.

**Perencanaan sistem IoT untuk komposting (langkah sederhana):**

1. **Tentukan apa yang ingin dimonitor:** Suhu saja? Kelembapan? Keduanya?
2. **Pilih sensor yang sesuai:** Sesuaikan dengan parameter yang ingin dipantau.
3. **Tentukan lokasi pemasangan:** Di luar wadah kompos, dengan akses yang tepat.
4. **Uji sistem secara terpisah:** Coba sensor dan mikrokontroler dulu sebelum memasang di area kompos.
5. **Evaluasi dan tingkatkan bertahap:** Jika sistem dasar sudah berfungsi, baru tambahkan koneksi IoT atau fitur lain.

**Catatan akhir:**

- Sistem IoT atau teknologi otomatis adalah alat bantu tambahan, bukan pengganti perawatan kompos atau tanaman. Petani/pencampur kompos tetap perlu memeriksa kondisi, memantau kesehatan, dan melakukan pemeliharaan dasar.
- Untuk lahan kecil atau proyek rumahan, sistem timer sederhana mungkin sudah cukup. IoT dan sensor lebih berguna jika area lebih luas atau butuh monitoring jarak jauh.
- Jika akan menerapkan sistem IoT, mulai dari yang sederhana dan teruji dulu sebelum menambahkan kompleksitas (sensor, koneksi remote, aplikasi). Teknologi harus melayani kebutuhan, bukan sebaliknya.

---
---
---

## Terkait Proses Aerob dan Anaerob serta Ide Re-engineering

### Proses Teknis: Aerob dan Anaerob

> Rujukan: Penjelasan proses sebelumnya ada di [mynotes.md](./mynotes.md#perbedaan-dekomposisi-dan-fermentasi-poc) — sub-bagian "Perbedaan dekomposisi dan fermentasi POC". Bagian ini melengkapi dengan penjelasan yang lebih tepat.

**Komposting aerob** adalah proses penguraian sampah organik oleh mikroorganisme yang membutuhkan oksigen. Dalam kondisi aerob, sirkulasi udara lancar dan suhu bisa naik saat proses aktif (sensasi panas di dalam tumpukan kompos). Hasilnya: kompos berbau tanah, tidak bau busuk menyengat, dan relatif cepat. Contoh metode aerob di lapangan: Bata Terawang, Drum Komposter (dengan aduk rutin), dan Loseda.

**Komposting anaerob** terjadi tanpa atau dengan sangat sedikit oksigen. Ada dua bentuk yang sering muncul:

1. **Anaerob dengan bantuan tanah/organisme tanah:** Seperti pada Buis Beton yang ditanam di dalam tanah, mikroba tanah dan organisme tanah lokal ikut membantu penguraian. Media tanah berperan sebagai sumber mikroba dan penahan kelembapan.
2. **Anaerob murni (wadah tertutup tidak berlubang):** Sampah dibiarkan terurai dalam wadah tertutup rapat tanpa sirkulasi udara — misalnya drum yang tidak dilubangi. Proses ini sangat bergantung pada unsur-unsur yang dimasukkan, dan sering menghasilkan bau asam atau menyengat, serta butuh waktu lebih lama. Bisa juga memanfaatkan aktivator seperti EM4 + molase di awal untuk membantu proses.

Perbedaan utama keduanya bukan pada media tanah, melainkan pada **ketersediaan oksigen**. Semua metode kompos — baik yang kelihatan "tanah" maupun yang wadah tertutup — tetap butuh keseimbangan bahan hijau dan coklat. Komposting aerob lebih disukai karena lebih cepat, lebih sedikit bau, dan lebih terkontrol. Kondisi anaerob kadang muncul secara tidak sengaja (wadah tidak dilubangi, sampah terlalu padat dan lembap) dan biasanya menjadi masalah.

**Catatan:** Bahkan pada sistem yang sengaja dibuat anaerob, mikroba aerob tetap ada di lapisan permukaan atau saat tutup dibuka. Yang berubah adalah dominasi prosesnya — apakah aerob atau anaerob yang menguasai.

### Ide Re-engineering: Simplifikasi dengan Wadah Mini

**Mengapa menginginkan versi mini?**

- Banyak warga memiliki ruang terbatas (hanya jendela, teras sempit, atau lantai kosong).
- Personel sering bertanya: "Apakah harus pakai drum besar / bak bata?" — versi mini bisa jadi pintu masuk edukasi yang lebih rendah hambatannya.
- Wadah plastik bekas (tupperware, tempat sampah kecil, container bekas) mudah didapat dan umumnya gratis.

**Konsep wadah mini sederhana:**

1. **Tupperware / container tertutup dengan lubang kecil:**
   - Wadah plastik tertutup (misal 1–5 liter) bisa dijadikan komposter mini jika diberi lubang udara kecil di dinding dan tutup.
   - Tidak harus dibolongi sepenuhnya — yang penting adalah sirkulasi udara minimal.
   - Cocok untuk jumlah sampah sangat kecil (sisa sayur harian 1–2 keluarga kecil).
2. **Versi container dinding/rak:**
   - Wadah kecil digantung atau diletakkan di rak dinding, dengan lubang-lubang kecil untuk mikroba dan aerasi.
   - Bisa jadi edisi edukasi visual: "Lihat sampah diubah jadi kompos dalam wadah kecil".
3. **Wadah dalam staging / perbandingan:**
   - Satu wadah mini sebagai contoh perbandingan: yang satu diberi aktivator EM4+molase, satu lagi tanpa.
   - Tunjukkan proses dalam waktu singkat sebagai demonstrasi edukasi.

**Pertanyaan desain: apakah harus dibolongi?**

- Tidak selalu. Yang utama adalah:
  - **Sirkulasi udara** (lubang kecil di dinding atau tutup).
  - **Resapan cairan** (jika ingin POC, perlu penampung atau lubang dasar).
  - **Perawatan** (container kecil lebih mudah dibuka dan diaduk, lebih sering butuh perhatian).
- Wadah tanpa lubang sama sekali akan menjadi anaerob — bisa jadi bau dan lebih lambat, kecuali diinginkan untuk keperluan spesifik.

**Minat warga dan faktor adopsi:**

- Alat yang terlihat mudah dan murah lebih cepat diadopsi.
- Versi mini bisa menjadi pengalaman pertama yang menarik sebelum warga beralih ke metode lebih besar.
- Risiko: container sangat kecil mudah kering atau terlalu basah karena kapasitas kecil — butuh perawatan lebih sering (cek kelembapan).

**Catatan implementasi:**

- Gunakan wadah yang bersih dan tidak berbahaya (bekas makanan sudah dicuci).
- Hindari wadah yang dipanaskan berlebihan saat pembentukan lubang (plastik bisa meleleh atau beracun).
- Jelaskan ke warga bahwa ini adalah **pendekatan edukasi/eksperimen**, bukan pengganti metode utama.


