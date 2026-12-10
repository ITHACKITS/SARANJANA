# Modul 05: Regulasi, Tata Kelola, dan Data Smart City (Pertemuan 7)

> **Sumber:** `Pertemuan 7 | Teknologi Smart City (ET234504): Regulasi, Tata Kelola, dan Data Smart City` (16 slide, ITS - Tim Penyusun: Irzal Ahmad Sabilla, Gagatsatya Adiatmaja, Taufiq Choirul Amri)

## 1. Regulasi, Kebijakan, dan Tata Kelola

Ketiga konsep ini membentuk rantai dari aturan hukum hingga eksekusi lapangan:

| Lapisan | Definisi | Contoh |
| :--- | :--- | :--- |
| **Regulasi** | Aturan hukum yang mengikat untuk menjalankan layanan | Aturan pelindungan data pribadi (UU PDP) |
| **Kebijakan** | Arah dan prioritas program pemerintah | Kebijakan integrasi tiket angkutan umum |
| **Tata Kelola** | Peran, kewenangan, dan proses pelaksanaan layanan | Penunjukan operator, penyusunan SOP, dan audit |

### Pembagian Peran Pemerintah Pusat, Daerah, dan Warga/Mitra
- **Pemerintah Pusat:** Menyusun kerangka nasional, standar lintas instansi, dan koordinasi kebijakan.
- **Pemerintah Daerah:** Menetapkan prioritas masalah lokal, menyelenggarakan layanan & SOP, mengelola anggaran serta evaluasi.
- **Warga & Mitra (Swasta/Akademisi/Komunitas):** Memberikan masukan, terlibat dalam pelaksanaan, dan melakukan pengawasan.

### Kerangka Kebijakan Nasional Indonesia untuk Smart City
1. **SPBE (Perpres No. 95 Tahun 2018):** Mengatur Sistem Pemerintahan Berbasis Elektronik (sistem elektronik dan proses kerja terpadu instansi pemerintah).
2. **Satu Data Indonesia / SDI (Perpres No. 39 Tahun 2019):** Mengatur standar data, metadata, dan interoperabilitas data lintas instansi pemerintah.
3. **Aturan Sektoral dan Daerah:** Kewenangan tiap dinas/kementerian serta kondisi lokal menentukan rincian penerapan dan SOP operasional.

---

## 2. Tata Kelola, Operasional & Matriks RACI

- **Tata Kelola (Governance):** Fokus pada tujuan, kewenangan, penanggung jawab, dan evaluasi.
- **Operasional (Operations):** Fokus pada pengoperasian sistem harian, pemeriksaan kualitas data, dan tindak lanjut kasus lapangan.

### Matriks RACI (Metode Pembagian Peran Proyek Smart City)

| Kode | Kepanjangan | Peran | Contoh Aktor |
| :-: | :--- | :--- | :--- |
| **R** | **Responsible** | Pelaksana langsung pekerjaan | Teknisi, tim pengembang, petugas lapangan |
| **A** | **Accountable** | Penanggung jawab akhir atas keputusan/hasil | Koordinator, manajer proyek, kepala dinas |
| **C** | **Consulted** | Pemberi masukan dan pertimbangan teknis/domain | Operator, pakar, akademisi |
| **I** | **Informed** | Penerima informasi perkembangan atau peringatan | Warga, dinas terkait |

---

## 3. Referensi Penerapan Undang-Undang & Tata Kelola (3 Studi Kasus)

Daftar undang-undang resmi dari materi kuliah berikut wajib dijadikan acuan dasar saat menyusun bab regulasi Final Project (dan diperluas sesuai sektor proyek yang dipilih):

### Kasus 1: CCTV & AI Deteksi Kendaraan Berhenti, Genangan, dan Kerusakan Jalan
- **UU No. 22 Tahun 2009 tentang Lalu Lintas dan Angkutan Jalan (LLAJ) - Pasal 24:**
  Operator memverifikasi kerusakan jalan; penyelenggara jalan wajib memberi tanda/rambu bila perbaikan belum dapat segera dilakukan, lalu mencatat penyelesaian perbaikan.
- **UU No. 27 Tahun 2022 tentang Pelindungan Data Pribadi (PDP) - Pasal 17:**
  Pengelola wajib menetapkan tujuan pemantauan secara jelas, memberikan informasi/pemberitahuan di area kamera pengawas, serta membatasi identifikasi personal sesuai ketentuan hukum.

### Kasus 2: Sensor Sungai, Peringatan Warga, dan Kontrol Pintu Air Banjir
- **UU No. 24 Tahun 2007 tentang Penanggulangan Bencana - Pasal 46:**
  Operator memantau dan menganalisis kondisi; pihak berwenang menetapkan status peringatan dini; BPBD mengoordinasikan respons darurat bersama instansi terkait.
- **UU No. 17 Tahun 2019 tentang Sumber Daya Air:**
  Rancangan kontrol pintu/gerbang air harus mengikuti kewenangan pengelola sumber daya air dan SOP operasi, dengan memperhitungkan dampak kondisi hulu ke hilir.

### Kasus 3: Prediksi Kemacetan, Pengaturan Lampu Lalu Lintas & Prioritas Kendaraan Darurat
- **UU No. 22 Tahun 2009 tentang LLAJ - Pasal 93 dan Pasal 96:**
  Operator memeriksa rekomendasi AI sebelum eksekusi; pengelola berwenang menetapkan pengaturan lalu lintas; tim teknis memelihara sistem dan mencatat log perubahan (*audit trail*).
- **UU No. 22 Tahun 2009 tentang LLAJ - Pasal 134 dan Pasal 135:**
  Kategori kendaraan dan status tugas darurat harus diverifikasi; penerapan hak prioritas di jalan dikoordinasikan dengan kepolisian sesuai ketentuan hukum.

> **Pola Penting bagi AI Agent:** Dalam seluruh kasus berbasis AI/otomatisasi di layanan publik, regulasi Indonesia menuntut **kejelasan otoritas manusia** (verifikasi operator, penetapan oleh instansi berwenang, pencatatan log/audit, dan perlindungan privasi warga).

---

## 4. Data pada Smart City

### Hirarki Nilai Data Menuju Keputusan
```
Data       -> Tinggi air 120 cm
Informasi  -> Naik 20 cm dalam 30 menit
Analisis   -> Bandingkan dengan kondisi/ambang batas setempat
Keputusan  -> Tindakan operasional sesuai kewenangan dan SOP
```

### Metadata Pengukuran & 5 Dimensi Kualitas Data
Setiap rekaman data sensor wajib dilengkapi **Metadata Pengukuran** (selaras dengan Satu Data Indonesia):
- **ID Sensor** (contoh: `S-01`)
- **Satuan** (contoh: `cm`)
- **Waktu** (*timestamp*)
- **Lokasi** (koordinat / nama titik)

**5 Dimensi Kualitas Data:**
1. **Akurasi:** Sesuai dengan kondisi nyata di lapangan.
2. **Lengkap:** Seluruh unsur atribut yang diperlukan tersedia.
3. **Tepat Waktu:** Tersedia tepat saat dibutuhkan untuk pengambilan keputusan.
4. **Konsisten:** Tidak saling bertentangan antar-sumber atau antar-catatan.
5. **Valid:** Memenuhi aturan format, rentang nilai, dan standar yang ditetapkan.

### Big Data & Karakteristik 5V dalam Smart City

| Dimensi 5V | Makna | Konteks Smart City |
| :--- | :--- | :--- |
| **Volume** | Jumlah data | Rekaman sangat besar dari ribuan sensor dan transaksi layanan |
| **Velocity** | Kecepatan | Arus data masuk dan kebutuhan respons secara *real-time* |
| **Variety** | Keragaman | Format beragam: angka numerik, teks aduan, foto, video, koordinat lokasi |
| **Veracity** | Keandalan | Risiko data hilang, *noise* sensor, atau laporan warga yang ganda |
| **Value** | Manfaat | Nilai publik nyata (contoh: data berhasil mengurangi waktu tunggu layanan) |

### 4 Tingkatan Analisis & Pemanfaatan Data

| Tingkat Analitik | Fokus Pertanyaan | Contoh Penerapan Smart City |
| :-: | :--- | :--- |
| 1. **Deskriptif** | Apa yang terjadi? | Rekapitulasi konsumsi listrik bulanan/harian |
| 2. **Diagnostik** | Mengapa hal tersebut terjadi? | Analisis faktor penyebab perubahan konsumsi |
| 3. **Prediktif** | Apa yang kemungkinan akan terjadi? | Peramalan (*forecasting*) kebutuhan energi mendatang |
| 4. **Preskriptif** | Tindakan apa yang sebaiknya diambil? | Rekomendasi jadwal operasi optimal berbasis hasil prediksi |
