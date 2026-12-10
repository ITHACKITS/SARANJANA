# Modul 03: Infrastruktur Dasar Smart City (Week 4)

> **Sumber:** `Week 4 - Teknologi Smart City: Infrastruktur Dasar Smart City` (37 slide, ET234504, ITS)

## 1. Fondasi & Arsitektur 5 Lapisan Infrastruktur

Smart City bekerja ketika **infrastruktur digital** memperkuat pengelolaan **infrastruktur fisik** kota yang sudah ada melalui **integrasi data** untuk memantau kondisi fisik dan meresponsnya.

- **Infrastruktur Fisik:** Jalan, drainase, jaringan listrik & air; gedung, ruang publik, fasilitas kesehatan; transportasi & fasilitas layanan kota.
- **Infrastruktur Digital:** Sensor, kamera, *smart meter*, perangkat lapangan; jaringan komunikasi, pusat data, platform; aplikasi, dashboard, sistem pemantauan.

### Arsitektur 5 Lapisan (Bawah ke Atas)

| Lapisan | Nama Lapisan | Komponen Utama | Peran |
| :-: | :--- | :--- | :--- |
| 5 | **Service & Action** | Keputusan, respons petugas, tindakan otomatis/SOP | Menghasilkan perubahan nyata di lapangan |
| 4 | **Application** | Dashboard, aplikasi petugas/warga, notifikasi | Menghubungkan informasi olahan ke pengguna |
| 3 | **Platform (& Komputasi)** | Edge, server, penyimpanan/database, middleware, AI | Memisahkan keragaman perangkat dari kebutuhan aplikasi; menyimpan & menganalisis data |
| 2 | **Connectivity** | Fiber optik, Ethernet, Wi-Fi, 4G/5G, LoRaWAN, Zigbee/BLE, Satelit | Mengirim data dari lapangan ke platform dan perintah kembali ke perangkat |
| 1 | **Perception** | Sensor, kamera, controller, aktuator | Bersentuhan langsung mengukur kondisi kota dan mengeksekusi aksi fisik |

---

## 2. Lapisan Perception: Sensor, Perangkat Lapangan & Tingkat Otomasi

### Kategori Sensor & Prinsip Pemilihan
Sensor dipilih berdasarkan **kondisi fisik yang perlu diketahui**, bukan banyaknya fitur perangkat.

- **Lingkungan:** Suhu, kelembapan, kualitas udara (gas/PM), kebisingan.
- **Air & Cuaca:** Tinggi air (*level*), curah hujan, debit (*flow*), kekeruhan (*water quality/turbidity*).
- **Mobilitas:** Posisi (GPS), kecepatan, keberadaan kendaraan (magnetik/proximity/accelerometer/gyroscope).
- **Utilitas:** Konsumsi air, konsumsi listrik, tekanan (*pressure*).
- **Visual:** Citra, video, kepadatan objek (kamera/image/optical/electro-optical).

### Studi Kasus Kalibrasi Pemilihan Sensor
1. **Ketinggian air tangki tanpa sentuh permukaan:** **Sensor Ultrasonik** (mengukur jarak sensor ke permukaan air).
2. **Deteksi kendaraan pada petak parkir ditanam di jalan, bebas pengaruh cahaya:** **Sensor Magnetik** (mendeteksi perubahan medan magnet akibat bodi logam kendaraan).
3. **Alarm penyusup manusia melintas, tidak terpicu cahaya/benda mati:** **Sensor PIR** (pasif mengukur perubahan radiasi inframerah dari tubuh manusia).
4. **Tombol pintu nirkontak jarak 5 cm untuk telapak tangan:** **Sensor IR** (memancarkan dan membaca pantulan sinar inframerah dari objek).

### Perbedaan Peran: Controller vs Gateway vs Edge Device
Satu perangkat fisik dapat menjalankan lebih dari satu fungsi, tetapi **perannya tetap harus dibedakan**:

| Peran | Fungsi Utama | Contoh Perangkat |
| :--- | :--- | :--- |
| **Controller** | Membaca sensor dan mengendalikan aktuator/perangkat | Mikrokontroler (ESP32, Arduino), PLC |
| **Gateway** | Menghubungkan jaringan perangkat (non-IP seperti Zigbee/LoRa) ke jaringan IP | LoRaWAN Gateway, Raspberry Pi |
| **Edge Device** | Memproses, menyaring, menganalisis, dan menyimpan data sementara dekat sumbernya | Komputer mini (Raspberry Pi), Industrial PC |

*Contoh integrasi (kasus pertanian/tanaman):* Sensor suhu & kelembapan terhubung ke **ESP32** (Controller: baca sensor & kendalikan kipas/pompa) -> kirim via Zigbee ke **Raspberry Pi** (merangkap **Gateway** Zigbee-ke-IP sekaligus **Edge** untuk analisis & buffer lokal) -> kirim ke cloud lewat router seluler.

### 3 Tingkat Tindakan Sistem & Profil Risiko

| Tingkat | Jenis Tindakan | Cara Kerja | Profil Risiko |
| :-: | :--- | :--- | :--- |
| 1 | **Monitoring** | Menampilkan kondisi lapangan kepada pengguna | **Risiko Rendah** |
| 2 | **Decision Support** | Memberikan peringatan (*alert*) atau rekomendasi keputusan | **Risiko Sedang** |
| 3 | **Automatic Control** | Mengendalikan aktuator secara langsung tanpa intervensi manual | **Risiko Tinggi** (wajib keandalan tinggi, fail-safe, & *manual override*) |

---

## 3. Lapisan Connectivity: Jaringan, 5G, dan LoRaWAN

Jaringan rumah tangga biasa tidak dirancang untuk menghubungkan ribuan sensor kota. Jaringan Smart City menuntut: cakupan luas hingga pinggiran kota, hemat daya (baterai bertahan bertahun-tahun), andal pada sinyal lemah, mudah ditambah perangkat (*scalable*), serta biaya modul dan langganan terjangkau.

### 8 Parameter Pemilihan Jaringan (Trade-Off Terpadu)
Peningkatan satu karakteristik biasanya memengaruhi daya, biaya, atau cakupan. Delapan parameter yang dinilai sebagai satu paket di sekeliling **Kebutuhan Layanan**:
1. **Volume data**
2. **Frekuensi pengiriman**
3. **Latensi**
4. **Cakupan (coverage)**
5. **Energi (konsumsi daya)**
6. **Mobilitas perangkat**
7. **Kapasitas (kepadatan perangkat)**
8. **Biaya**

### Peta 7 Teknologi Konektivitas

| Teknologi | Karakter Utama | Penggunaan Umum |
| :--- | :--- | :--- |
| **Fiber Optik** | Kapasitas sangat tinggi dan stabil | Backbone kota, pusat data, CCTV |
| **Ethernet** | Kabel andal untuk perangkat tetap | Gedung dan fasilitas publik |
| **Wi-Fi** | Area lokal dengan bandwidth cukup tinggi | Ruang publik dan dalam gedung |
| **4G / 5G** | Mobilitas tinggi dan cakupan operator luas | Kendaraan, kamera bergerak, petugas lapangan |
| **LoRaWAN** | Data kecil, jarak jauh, sangat hemat energi | Sensor tersebar (lingkungan, air, sampah) |
| **Zigbee / BLE** | Jarak dekat dan daya rendah | Jaringan lokal perangkat (PAN/gedung) |
| **Satelit** | Menjangkau lokasi sulit | Wilayah terpencil atau jalur cadangan (*backup*) |

### Deep Dive: 5G vs LoRaWAN (Saling Melengkapi, Bukan Menggantikan)

- **Teknologi 5G (Target IMT-2020 ITU; nilai lapangan lebih rendah bergantung frekuensi/operator/kepadatan):**
  - Spesifikasi target: Kecepatan puncak **20 Gbps**, latensi **1 ms**, kepadatan **1 juta perangkat/km²**.
  - Penerapan tepat: Kendaraan otonom (V2X), kamera pengawas *real-time* resolusi tinggi, layanan darurat responsif (**network slicing** untuk jalur prioritas ambulans/petugas saat jaringan padat).
  - *Anti-pattern:* Berlebihan (*overkill*) untuk sensor yang hanya mengirim beberapa angka per jam.
- **Teknologi LoRaWAN:**
  - *LoRa* = teknik modulasi radio jarak jauh berdaya rendah; *LoRaWAN* = protokol/aturan jaringan berbagi gateway bagi ribuan sensor.
  - Spesifikasi umum: Jangkauan **2-15 km** per gateway (lebih pendek di kota padat, lebih jauh di area terbuka), umur baterai **bertahun-tahun**, laju data **0,3-50 kbps** (khusus data sensor, bukan video), pita frekuensi Indonesia **920-923 MHz** (tanpa lisensi / ISM, bisa dibangun sendiri).
  - Penerapan tepat: Pemantauan kualitas udara, level tempat sampah, meteran air pintar.

| Aspek | 5G | LoRaWAN |
| :--- | :--- | :--- |
| Ukuran data | Sedang hingga sangat besar | Kecil |
| Kecepatan | Tinggi | Rendah |
| Latensi | Dapat sangat rendah | Bukan fokus utama |
| Daya perangkat | Relatif lebih tinggi | Rendah |
| Mobilitas | Baik | Terbatas menurut desain |
| Streaming video | Sesuai | Tidak sesuai |
| Contoh ideal | Kamera bergerak / darurat | Sensor tinggi air |

### Studi Kasus Kalibrasi Pemilihan Jaringan
1. **Komunikasi darurat pasca gempa (seluler & internet mati):** Ponsel korban kirim GPS & pesan singkat ke tiang PJU terdekat lalu diteruskan antartiang ke pos komando -> **LoRa** (antartiang, jarak jauh untuk data kecil, dapat menyediakan rute alternatif bila satu node rusak).
2. **CCTV persimpangan ke edge lalu metadata ke server pusat:** **Ethernet atau fiber optik** (kamera ke komputer edge) -> **Fiber atau jaringan IP pemerintah** (edge ke server pusat) -> **4G/5G** sebagai jalur cadangan (*redundancy*).

---

## 4. Lapisan Platform, Komputasi, Pusat Data & Command Center

### Edge Computing
Pemrosesan data dekat sumber mengurangi ketergantungan koneksi dan mencegah pengiriman seluruh data mentah (*raw data*) ke server.
- **Alur:** `Sensor -> EDGE -> Cloud atau Pusat Data`
- **4 Fungsi Utama Edge:** (1) **Filter data**, (2) **Aturan lokal**, (3) **Buffer lokal**, (4) **Perubahan format**.
- *Contoh:* Membaca sensor setiap detik, tetapi hanya mengirim ringkasan atau anomali/perubahan penting ke pusat.

### Pusat Data vs Command Center
- **Pusat Data (Data Center):** Menjalankan sistem digital (server & penyimpanan, jaringan & aplikasi, operasi sistem, ketersediaan layanan digital).
- **Command Center:** Memakai informasi untuk operasi kota (visualisasi kondisi kota, pemantauan kejadian, koordinasi antarunit, dukungan keputusan operasional).
  - *Syarat wajib Command Center:* Data terbaru, prosedur respons (SOP), dan penanggung jawab yang jelas.

---

## 5. Kualitas, Siklus Hidup & Skalabilitas Infrastruktur

### 6 Karakteristik Kualitas Infrastruktur

| Karakteristik | Makna | Pertanyaan Uji Utama |
| :--- | :--- | :--- |
| **Reliability** | Menghasilkan fungsi yang benar | Apakah data dan tindakan dapat dipercaya? |
| **Availability** | Tersedia saat dibutuhkan | Apa yang terjadi saat komponen mati? |
| **Latency** | Waktu dari kejadian sampai respons | Seberapa cepat informasi harus sampai? |
| **Scalability** | Menangani pertumbuhan sistem | Apakah 100 perangkat dapat berkembang menjadi 10.000? |
| **Maintainability** | Mudah dirawat dan diperbaiki | Bisakah teknisi menemukan dan memperbaiki masalah? |
| **Resilience** | Tetap berfungsi atau pulih dari gangguan | Bagaimana sistem bertahan ketika koneksi gagal? |

### 9 Tahap Siklus Hidup Infrastruktur
`1. Kebutuhan -> 2. Survei -> 3. Desain -> 4. Pengadaan -> 5. Pemasangan -> 6. Pengujian -> 7. Operasi -> 8. Perawatan -> 9. Penggantian`

- **Prinsip Biaya Siklus Hidup:** Fase operasi berlangsung jauh lebih lama dibanding pemasangan. Oleh karena itu, **pemeliharaan dan biaya siklus hidup** wajib direncanakan sejak awal dalam kalkulasi proyek.
- **Pemeliharaan Preventif:** Kalibrasi sensor, pembersihan fisik, pemeriksaan daya/baterai, dan pengujian koneksi secara berkala.

### 4 Prinsip Skalabilitas Infrastruktur Kota
Agar pertumbuhan dari ratusan -> ribuan -> puluhan ribu sensor tidak membongkar ulang sistem:
1. **Arsitektur modular:** Tambah komponen baru tanpa membongkar bagian lain.
2. **Kapasitas pusat data bertahap (cloud):** Ekspansi komputasi/storage sesuai pertumbuhan.
3. **Standar terbuka (*open standards*):** Perangkat vendor baru langsung kompatibel.
4. **Dokumentasi rapi:** Memastikan sistem dapat dilanjutkan lintas tim.

---

## 6. Referensi 4 Studi Kasus Pemetaan 5 Lapisan Infrastruktur

| Studi Kasus | 1. Perception | 2. Connectivity | 3. Platform & Komputasi | 4. Application | 5. Service & Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Sungai, Sampah & Risiko Banjir** | Sensor tinggi air, flow meter, turbiditas, kamera, ESP32, Raspberry Pi, conveyor, pompa, pintu air | LoRaWAN (sensor) + Internet 5G/fiber optik (kamera) | Server, Database, Computer Vision, AI Decision Engine | Dashboard operator, sistem peringatan, info kondisi banjir | Peringatan banjir, prioritas penanganan, aktifkan conveyor/pompa, atur pintu air, koordinasi petugas |
| **2. Risiko Kebakaran Panel Listrik Toko** | Sensor arus, tegangan, suhu, relay, ESP32 | Wi-Fi | TinyML pada ESP32, cloud, database | Aplikasi monitoring pemilik toko & dashboard pemerintah | Peringatan dini, pemutusan listrik via relay, inspeksi teknisi, prioritas pemeriksaan pemda |
| **3. Pemantauan Jalan & Saluran Air CCTV** | CCTV jalan & kamera rumah pompa | Internet (Ethernet / fiber optik / Wi-Fi) | Server pusat, pemrosesan computer vision, database | Dashboard operator & warga | Peringatan dan penugasan petugas |
| **4. Prediksi Kemacetan & Digital Twin Lalu Lintas** | Kamera lalu lintas & perangkat GPS kendaraan | Internet (Ethernet / fiber optik / Wi-Fi) | Server pusat & database, model prediksi kemacetan, simulasi *digital twin* | Dashboard Dishub & aplikasi warga | Penilaian rekomendasi oleh operator, info rute warga, keputusan pengaturan lalu lintas |
