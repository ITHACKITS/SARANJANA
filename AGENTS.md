# Konteks Proyek: Final Project Teknologi Smart City (ET234504 - ITS)

> Dokumen ini adalah titik masuk utama (**Agent Context Entrypoint**) bagi AI Agent yang membantu pengerjaan **Final Project / Tugas Besar** mata kuliah **Teknologi Smart City (ET234504)**, Institut Teknologi Sepuluh Nopember (ITS).

## 1. Identitas & Tujuan Proyek

- **Mata Kuliah:** Teknologi Smart City (`ET234504`), Institut Teknologi Sepuluh Nopember (ITS)
- **Tim Pengajar (dari slide materi):** Irzal Ahmad Sabilla, S.Kom., M.Kom.; Gagatsatya Adiatmaja, S.T., M.Kom.; Taufiq Choirul Amri, S.Tr.T., M.Kom.
- **Konsep Proyek Terpilih:** **Kota Saranjana** (Kota Baru Pesisir Cerdas & Pelabuhan Hijau di Koridor Pulau Laut Selatan - Mekar Putih, Kabupaten Kotabaru, Kalimantan Selatan, poros ALKI II).
- **Dokumen Induk (*Single Source of Truth*):** [KONSEP-KOTA-SARANJANA.md](KONSEP-KOTA-SARANJANA.md)
- **Parameter Kunci Terkunci (Wajib Seragam):** Luas inti **15.000 ha**, target penduduk matang **350.000 jiwa**, pelabuhan **5 juta TEU/thn**, EBT **1.450 MW (+1.200 MWh BESS)**, total investasi ekosistem **Rp 500 Triliun** (**SBN Negara Rp 200T [40%]** + **KPBU/Swasta Rp 300T [60%]**), Pilar Utama **Smart Economy** + Pilar Pendukung **Smart Environment, Smart Governance, Smart Living**, BEP Pokok **Tahun ke-15**, Lunas Penuh **Tahun ke-25** (Green/Blue Sukuk 6,50%, IRR 8,19%).
- **Teknologi Rujukan Terverifikasi (Anti-Overclaim):** Pelabuhan & Truk (**Tianjin Port Zero-Carbon / Huawei, Shanghai Yangshan IV, & Tukar Baterai Truk Berat CATL QIJI / SPIC Qiyuan**), Transportasi (**BYD SkyShuttle GoA4 & WeRide Robobus**; *menolak CRRC ART karena evaluasi gagal otonom di IKN 2024*), Pembayaran Inklusif (**QRIS Tap NFC BI + QRIS Soundbox + Asisten Suara AI** terinspirasi Juara II Hackathon BI 2024 Tim Fortune Avenue; *membatasi WeChat Palm Pay hanya opt-in demi UU PDP*), Air-Energi-Sampah (**Tuas Nexus & NEWater Singapura, Surya Apung Tengeh, ORCA-Tech USV, WeRide Robosweeper, Databeyond AI Sorting di hilir, PLTSa**; *menolak smart bin jalanan ala Xiaohuanggou*), Konstruksi & Digital (**PPVC Modular Singapura, 3D Digital Twin Virtual Singapore, Data Center Darat Tier-III EBT**; *menolak Underwater Data Center Hainan karena risiko thermal debt konservasi karang*). Seluruh 31 entri sitasi resmi (+ YouTube) tersedia di Bab 9 `KONSEP-KOTA-SARANJANA.md`.
- **Sumber Konteks:** 5 dek materi kuliah (Week 1, Week 3, Week 4, Pertemuan 6, Pertemuan 7), 1 dokumen brief Final Project (`docs/smart city fp.pdf`), dan 6 dokumen riset/briefing tim (`docs/konteks-dari-rekan-saya/`).
- **Tujuan AI Agent:** Membantu mahasiswa menyusun laporan, slide presentasi (`Kelompok 4.pptx`), dan simulasi tata kota **Kota Saranjana** secara konsisten, mudah dipahami orang awam, terukur, patuh regulasi, dan sesuai seluruh rubrik kuliah.

---

## 2. Aturan Wajib Final Project (Tugas Besar)

Berdasarkan `docs/smart city fp.pdf` (halaman 15), setiap rancangan Final Project **wajib** memenuhi 4 pilar tugas berikut:

1. **Minimal 3 Pilar Smart City:** Merancang konsep Smart City terintegrasi yang mencakup minimal **3 pilar** (dengan penetapan jelas mana **pilar utama** dan mana **pilar pendukung**, serta keterkaitan antar-pilar).
2. **Kalkulasi Finansial Menyeluruh & Timeline Realisasi:**
   - Rincian kebutuhan dana total (CAPEX, OPEX, pemeliharaan siklus hidup, dan komponen pembiayaan).
   - Analisis **balik modal (Break-Even Point / Payback Period)** dan proyeksi pendapatan/penghematan.
   - **Timeline realisasi proyek** (dari fase survei, desain, pengadaan, pemasangan, pengujian, hingga operasi).
   - **Pagu Modal Awal:** Konsep awal diberikan pembiayaan **SBN (Surat Berharga Negara) senilai Rp 200 Triliun**. Perhitungan wajib memperhitungkan kewajiban negara membayar **imbal hasil (kupon) berkala** dan **pengembalian pokok investasi saat jatuh tempo**.
3. **Analisis AMDAL Dual-Skenario:**
   - Dampak lingkungan (fisik, biologi, kesehatan masyarakat, sosial-ekonomi, iklim/keamanan) **apabila proyek berhasil**.
   - **Dampak terburuk (worst-case scenario) apabila proyek gagal**, beserta rencana mitigasi dan upaya pengelolaan lingkungan.
4. **Landasan Hukum & Regulasi Pendukung:**
   - Daftar Undang-Undang (UU), Peraturan Presiden (Perpres), dan aturan sektoral/daerah Indonesia yang menjadi dasar hukum, standar data, kewenangan instansi, serta tata kelola operasional proyek.

---

## 3. Prinsip Inti Mata Kuliah (Guardrails untuk AI Agent)

Setiap kali AI Agent mengusulkan ide, arsitektur, analisis, atau narasi proyek, terapkan 6 aturan penyaring berikut:

1. **Rumus 5 Unsur Klaim Smart City (Week 1):**
   `Masalah Kota -> Manusia -> Tata Kelola -> Teknologi -> Dampak`
   - Jangan pernah memulai solusi dari teknologi ("ikut tren AI/IoT"). Mulai selalu dari **masalah kota nyata** dan **kebutuhan manusia**.
   - **ICT adalah alat (enabler), bukan tujuan akhir.** IoT hanya mampu *sensing, identification, connectivity, monitoring, actuation*; tanpa proses instansi, keputusan, koordinasi, dan tindakan lapangan, solusi tidak otomatis menjadi Smart City.
   - Konteks lokal membungkus seluruh alur: solusi kota lain tidak bisa langsung di-copy-paste tanpa adaptasi lokal.
2. **Penentuan Pilar yang Jujur (Week 3):**
   - Tentukan pilar utama lewat 3 pertanyaan: *(1) Masalah utama apa yang diselesaikan? (2) Perubahan utama apa yang dihasilkan? (3) Indikator utama apa yang digunakan?*
   - Proyek tidak harus memaksakan keenam pilar; cukup fokus pada pilar utama dan pilar pendukung yang nyata (minimal 3 pilar untuk Tugas Besar).
3. **Arsitektur 5 Lapisan Infrastruktur (Week 4):**
   Setiap komponen teknis wajib dipetakan jelas ke 5 lapisan:
   `1. Perception -> 2. Connectivity -> 3. Platform & Komputasi -> 4. Application -> 5. Service & Action`
   - Pisahkan peran **Controller** (mikrokontroler/PLC), **Gateway** (jembatan ke IP), dan **Edge Device** (pemrosesan lokal).
   - Sesuaikan tingkat otomasi dengan risiko: **Monitoring** (risiko rendah), **Decision Support** (risiko sedang), **Automatic Control** (risiko tinggi, wajib fail-safe & *manual override*).
   - Pilih jaringan sesuai *trade-off* 8 parameter (volume data, frekuensi, latensi, cakupan, energi, mobilitas, kapasitas, biaya). Jangan memakai 5G untuk sensor angka kecil berkala; jangan memakai LoRaWAN untuk streaming video.
4. **Disiplin Rekayasa AI & Evaluasi (Pertemuan 6):**
   - Bedakan tipe data (numerik vs citra) dan tugas AI (forecasting, klasifikasi, deteksi objek).
   - Terapkan prinsip *Garbage In, Garbage Out* (preprocessing + split Train/Val/Test + mitigasi underfitting/overfitting).
   - Pilih metrik sesuai konsekuensi kesalahan: **RMSE** untuk error besar yang fatal (banjir/lonjakan listrik), **MAE** untuk rata-rata error, **MAPE** untuk komunikasi ke pimpinan; **Precision** bila *false alarm* merugikan, **Recall** bila *missed detection* fatal, **F1-Score** untuk keseimbangan.
5. **Kepatuhan Regulasi, RACI & Tata Kelola Data (Pertemuan 7):**
   - Selaraskan dengan kerangka **SPBE (Perpres 95/2018)** dan **Satu Data Indonesia (Perpres 39/2019)**.
   - Definisikan pembagian peran antar-pemangku kepentingan menggunakan **Matriks RACI** (Responsible, Accountable, Consulted, Informed) serta batas kewenangan manusia (*human-in-the-loop* / *manual override*).
   - Pastikan sistem data mematuhi **metadata pengukuran** (ID sensor, satuan, waktu, lokasi), **5 dimensi kualitas data**, **Big Data 5V**, dan jenjang analitik (*Deskriptif -> Diagnostik -> Prediktif -> Preskriptif*).
6. **Keberlanjutan & Siklus Hidup:**
   - Perhitungkan seluruh **9 tahap siklus hidup infrastruktur** (Kebutuhan hingga Penggantian) beserta biaya pemeliharaan preventif (kalibrasi, pembersihan, daya, uji koneksi) karena fase operasi jauh lebih panjang dari fase konstruksi.

---

## 4. Peta Modul Referensi (`docs/`)

Baca modul spesifik berikut sesuai kebutuhan saat mengerjakan bagian proyek:

| File | Cakupan Materi | Kapan AI Agent Harus Membacanya |
| :--- | :--- | :--- |
| [KONSEP-KOTA-SARANJANA.md](KONSEP-KOTA-SARANJANA.md) | **Dokumen Master Final Project (Single Source of Truth):** Filosofi Kota Saranjana, 4 Sabuk Pesisir, Pilar Utama & Pendukung, Arsitektur TI 5 Lapisan & 4 Model AI, EBT 1.450 MW, Finansial SBN Rp 200T + KPBU Rp 300T terkalibrasi, Timeline 15 Thn, AMDAL Dual-Skenario, UU/Perpres & Matriks RACI | **Selalu baca pertama kali** saat membuat slide presentasi, makalah, simulasi kota, atau menjawab pertanyaan tentang Kota Saranjana |
| [docs/00-final-project-brief.md](docs/00-final-project-brief.md) | Brief Tugas Besar (`docs/smart city fp.pdf`): 6 Pilar Citiasia, 8 Sumber Energi & AMDAL, Mekanisme SBN Rp 200T, Rubrik 4 Syarat Wajib | Saat memverifikasi kelengkapan terhadap rubrik resmi dosen |
| [docs/01-pengantar-smart-city.md](docs/01-pengantar-smart-city.md) | Week 1: CPMK, Definisi ASCIMER, 5 Unsur Klaim, 6 Karakteristik, Quadruple Helix, IoT vs Smart City, Studi Kasus (Singapura, Seoul, Barcelona, Jakarta, Surabaya) | Saat menyusun latar belakang, perumusan masalah, justifikasi klaim Smart City, dan pembandingan studi kasus |
| [docs/02-enam-pilar-smart-city.md](docs/02-enam-pilar-smart-city.md) | Week 3: Detail 6 Pilar Kominfo & Citiasia, Tujuan/Masalah/Aktor/Alur/Indikator/Contoh, Keterkaitan Antar-Pilar, 8 Contoh Pemetaan Pilar | Saat memilih minimal 3 pilar proyek, membedakan pilar utama vs pendukung, dan menyusun KPI keberhasilan |
| [docs/03-infrastruktur-dasar-smart-city.md](docs/03-infrastruktur-dasar-smart-city.md) | Week 4: 5 Lapisan Infrastruktur, Sensor, Controller/Gateway/Edge, 5G vs LoRaWAN, Edge/Cloud/Command Center, 6 Kualitas, 9 Siklus Hidup, 4 Studi Kasus | Saat merancang arsitektur teknis end-to-end, memilih sensor/jaringan, merancang skalabilitas, dan OPEX perawatan |
| [docs/04-ai-smart-environment.md](docs/04-ai-smart-environment.md) | Pertemuan 6: Pipeline AI (Dataset, Preprocessing, Split, Training, Hyperparameter), Metrik (MAE/RMSE/MAPE, Precision/Recall/F1), Model (RF, XGBoost, LSTM/GRU, CNN, Transfer Learning), Edge vs Cloud | Saat merancang subsistem AI/ML, menentukan arsitektur model, strategi evaluasi, dan alur respons lapangan |
| [docs/05-regulasi-tata-kelola-data.md](docs/05-regulasi-tata-kelola-data.md) | Pertemuan 7: Regulasi/Kebijakan/Tata Kelola, SPBE, Satu Data Indonesia, Matriks RACI, UU Sektor (LLAJ, PDP, Penanggulangan Bencana, SDA), Kualitas Data, Big Data 5V, 4 Level Analitik | Saat menyusun bab regulasi/UU pendukung, struktur RACI lintas instansi, SOP, privasi data, dan arsitektur data |

---

## 5. Checklist Kelengkapan Sebelum Final Project Dianggap Selesai

- [ ] **Konsep & Masalah:** Masalah kota terdefinisi spesifik beserta konteks lokal, aktor Quadruple Helix, dan bukti alur 5 unsur Smart City.
- [ ] **Pilar:** Minimal 3 pilar terintegrasi dengan penetapan 1 pilar utama + pilar pendukung beserta indikator keberhasilan (KPI) terukur.
- [ ] **Teknologi & Infrastruktur:** Seluruh komponen dipetakan ke 5 lapisan (Perception, Connectivity, Platform & Komputasi AI, Application, Service & Action), termasuk pilihan sensor, jaringan, model AI, metrik evaluasi, dan fail-safe/manual override.
- [ ] **Energi & Keberlanjutan:** Kebutuhan daya dan sumber energi (EBT/transisi) selaras dengan target keberlanjutan kota.
- [ ] **Finansial SBN Rp 200T:** Alokasi modal SBN Rp 200 Triliun, rincian CAPEX & OPEX siklus hidup, jadwal pembayaran kupon & pokok SBN, proyeksi arus kas, titik balik modal (BEP/Payback Period), dan timeline realisasi realistis.
- [ ] **AMDAL Dual-Skenario:** Analisis AMDAL menyeluruh untuk kondisi **proyek berhasil** dan **dampak seburuk-buruknya jika proyek gagal**, lengkap dengan rencana pengelolaan lingkungan dan mitigasi.
- [ ] **Regulasi & Tata Kelola:** Daftar UU/Perpres pendukung (termasuk SPBE, SDI, UU PDP, dan UU sektoral terkait), pembagian peran pemerintah pusat/daerah/mitra/warga, serta Matriks RACI operasional.
