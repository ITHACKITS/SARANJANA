# Modul 04: Infrastruktur & Penerapan AI untuk Smart Environment (Pertemuan 6)

> **Sumber:** `Pertemuan 6 | Teknologi Smart City (ET234504): Infrastruktur dan Penerapan AI untuk Smart Environment` (37 slide, ITS - Tim Penyusun: Irzal Ahmad Sabilla, Gagatsatya Adiatmaja, Taufiq Choirul Amri)

## 1. Masalah Smart Environment & Pemetaan 5 Lapisan

### 4 Aspek Permasalahan Lingkungan dan Energi
| Aspek | Permasalahan Utama |
| :--- | :--- |
| **Polusi** | Udara, air, dan sampah |
| **Bencana** | Deteksi dini dan penanggulangan |
| **Ruang Hijau** | Vegetasi dan kondisi panas perkotaan (*urban heat*) |
| **Energi** | Ketersediaan dan konsumsi berlebih |

### Pemetaan 5 Lapisan untuk Smart Environment
1. **Perception:** Mengukur kondisi energi dan lingkungan.
   - Sensor PM2.5 -> Polusi udara
   - Sensor Turbidity -> Kekeruhan air
   - Sensor Ultrasonic -> Tinggi permukaan air
   - Kamera -> Citra (*image*)
   - Meter energi -> Daya dan energi
2. **Connectivity:** `Sensor -> Mikrokontroler/SBC -> Jaringan (Ethernet, Wi-Fi, 4G/5G, LoRaWAN) -> Platform`.
3. **Platform & Komputasi AI:** `Penerimaan data -> Pemeriksaan kualitas -> Database -> Komputasi & Analisis AI -> API untuk aplikasi`.
4. **Application:** `Hasil pengolahan platform -> Dashboard energi, Peta lingkungan, Notifikasi`.
5. **Service & Action:** Menjalankan respons lapangan yang memiliki **pelaksana, tujuan, dan hasil yang dapat diperiksa**.

---

## 2. Pipeline Komputasi AI (End-to-End)

```
Dataset & Preprocessing -> Training (Train + Val Loop) -> Testing & Evaluasi (Test Set)
```

### Tahap 1: Dataset & Preprocessing
- **Tipe Data & Keluaran:**
  - **Numerik:** *Forecasting* atau klasifikasi (contoh: prediksi konsumsi listrik mendatang).
  - **Image (Citra):** Klasifikasi atau deteksi objek (contoh: jenis material sampah).
- **Prinsip Kunci:** *Garbage In, Garbage Out.* Kualitas model AI sangat ditentukan oleh kebersihan data pada tahap preprocessing.
  - **Preprocessing Numerik:** Menghapus duplikasi, menangani data hilang (*missing values*), menangani *outlier*, penyeragaman standar satuan.
  - **Preprocessing Image:** *Resizing*, normalisasi pixel, *data augmentation*.
- **Dataset Splitting (3 Bagian Wajib):**
  - **Training set:** Melatih bobot model.
  - **Validation set:** Mengevaluasi model di setiap iterasi untuk menyetel bobot/hyperparameter (*tweaking weights*).
  - **Test set:** Evaluasi final pada data baru yang benar-benar belum pernah dilihat selama pelatihan.

### Tahap 2: Training, Parameter & Masalah Generalisasi
- **Mekanisme Training:** `Data -> Model -> Prediction Results` dibandingkan dengan `Labels` -> hitung **Loss** -> **Backpropagation** untuk memperbarui bobot model.
- **Perbedaan Parameter vs Hyperparameter:**
  - **Parameter (dipelajari otomatis oleh model):** *Weight* (bobot kekuatan koneksi antar neuron yang menentukan pengaruh input terhadap output).
  - **Hyperparameter (dikonfigurasi oleh engineer):**
    - *Learning Rate:* Ukuran langkah pembaruan bobot.
    - *Jumlah Layer:* Total lapisan dalam arsitektur.
    - *Jumlah Epoch:* Satu putaran penuh pemrosesan dataset training.
    - *Fungsi Aktivasi:* Menentukan apakah informasi diteruskan dan memungkinkan AI mempelajari pola non-linear/kompleks.
    - *Batch Size:* Jumlah sampel data yang diproses bersamaan dalam satu langkah pembaruan pada satu epoch.
- **Underfitting vs Overfitting:**
  - **Underfitting:** Error training **besar** dan error validasi **besar** (model terlalu sederhana untuk menangkap variasi data).
  - **Overfitting:** Error training **rendah**, tetapi error validasi **tinggi** (model menghafal data latih, buruk di data baru).
  - **Mitigasi:** Gunakan **Early Stopping** saat kurva *validation loss* mencapai titik terendah sebelum kembali naik.

---

## 3. Metrik Evaluasi Model (Dipilih Berdasarkan Konsekuensi Kesalahan)

### A. Metrik Regresi (Output Numerik)
Mengukur selisih prediksi numerik terhadap nilai aktual:

| Metrik | Pengertian Singkat | Kapan Digunakan |
| :--- | :--- | :--- |
| **MAE** | Rata-rata besar kesalahan prediksi absolut | Melihat rata-rata error secara umum |
| **RMSE** | Rata-rata kesalahan yang memberi hukuman berat (kuadrat) pada error besar | Saat error besar berdampak fatal (mis. lonjakan listrik, banjir) |
| **MAPE** | Rata-rata kesalahan dalam bentuk persentase | Menjelaskan performa model kepada pimpinan atau orang awam secara simpel |

- **Contoh Perhitungan (Energi Listrik per Jam, satuan kWh):**
  Besar kesalahan pada 3 jam = `2`, `6`, dan `4` kWh.
  - `MAE = (2 + 6 + 4) / 3 = 4 kWh`
  - `RMSE = sqrt((2^2 + 6^2 + 4^2) / 3) = sqrt(56 / 3) ≈ 4,32 kWh`

### B. Metrik Klasifikasi (Output Kategori)
Berbasis **Confusion Matrix** (`TP` True Positive, `FN` False Negative, `FP` False Positive, `TN` True Negative):

| Metrik | Pengertian Singkat | Kapan Digunakan |
| :--- | :--- | :--- |
| **Precision** | Persentase TP dari total prediksi Positif model | Saat salah tuduh (*false alarm*) berdampak rugi/buruk |
| **Recall** | Seberapa banyak aktual positif yang berhasil ditebak | Saat meleset (*missed detection*) berdampak fatal |
| **F1-Score** | Keseimbangan (*harmonic mean*) dari Precision dan Recall | Saat butuh keseimbangan ketepatan dan kelengkapan deteksi |

---

## 4. Model AI yang Umum Digunakan di Smart Environment

### Data Numerik / Tabular & Deret Waktu
1. **Random Forest (Ensemble Paralel):**
   - Banyak pohon keputusan (*decision tree*) mempelajari variasi sampel & fitur secara paralel, lalu menggabungkan hasil (rata-rata untuk regresi).
   - *Contoh Energi Gedung:* Input suhu 32°C, okupansi 40 orang, pukul 10.00, energi sebelumnya 48 kWh -> Pohon 1 (50 kWh), Pohon 2 (56 kWh), Pohon 3 (59 kWh) -> Prediksi gabungan = `(50 + 56 + 59) / 3 = 55 kWh`.
2. **Gradient Boosting (Ensemble Sekuensial):**
   - Model dibangun berurutan: output/kesalahan model awal menjadi masukan koreksi model berikutnya hingga menghasilkan prediksi gabungan.
   - Implementasi paling umum: **XGBoost**.
3. **LSTM (Long Short-Term Memory) & GRU (Gated Recurrent Unit) untuk Time-Series:**
   - Cocok untuk data berurutan waktu: konsumsi listrik, konsentrasi polutan, tinggi muka air, produksi PLTS.
   - **4 Langkah Kerja:** (1) *Input Awal* (mis. jam ke-1) -> (2) *Pembaruan Memori* (informasi usang dibuang, informasi baru penting disimpan) -> (3) *Iterasi* seluruh jendela riwayat (mis. 24 jam) -> (4) *Prediksi* masa depan (mis. jam ke-25).
   - *Contoh Multivariat:* Riwayat energi + Suhu + Okupansi -> LSTM/GRU -> Prediksi energi 1 jam berikutnya.

### Data Citra (Computer Vision)
4. **CNN (Convolutional Neural Network):**
   - **Feature Extraction:**
     1. *Convolution Layer + ReLU:* Menggeser *filter/kernel* pada matriks input untuk mengekstrak fitur lokal (mis. dot product 3x3 menghasilkan nilai feature map).
     2. *Pooling Layer:* Memperkecil dimensi spasial (mis. *Max Pooling* atau *Average Pooling* 2x2).
   - **Classification:**
     3. *Flatten Layer:* Mengubah *pooled feature map* 2D menjadi vektor 1D.
     4. *Fully Connected Layer + SoftMax:* Menghasilkan distribusi probabilitas kelas output.
- **Transfer Learning & Fine-Tuning:**
  - Memanfaatkan *pre-trained model* yang sudah dilatih pada dataset raksasa (contoh: **ResNet, VGG16, YOLO**).
  - Langkah: Ambil *pre-trained model* -> bekukan (*freeze*) layer awal -> latih ulang (*fine-tune*) layer terakhir dengan dataset proyek -> hasilkan model baru.
- **2 Jenis Keluaran Pengolahan Citra:**
  - **Klasifikasi:** Menentukan kategori keseluruhan gambar (contoh: jenis material pada foto satu objek sampah).
  - **Deteksi Objek:** Menentukan kategori **dan lokasi** setiap objek (contoh: deteksi lokasi tumpukan sampah di sungai).

---

## 5. Lokasi Komputasi & Operasional Respons Lapangan

### Penempatan Komputasi (Training vs Inference)
- **Training:** Mempelajari parameter model (biasanya di server/cloud berdaya komputasi besar).
- **Inference:** Menggunakan model terlatih untuk menghasilkan prediksi.
- **3 Pilihan Lokasi:**
  - **Edge:** Dekat sensor atau kamera (latensi rendah, hemat bandwidth).
  - **Server Lokal:** Melayani satu fasilitas/gedung.
  - **Cloud:** Mengoordinasikan banyak lokasi berskala kota.
- **Aturan Keselamatan AI:** Wajib memantau kualitas input (*data drift*) dan kinerja model. Kondisi di luar batas penggunaan normal memerlukan **verifikasi manusia atau mekanisme cadangan (*fallback*)**.

### Pemetaan Kondisi -> Service & Action di Lapangan
Respons dapat berupa **kerja petugas, perubahan layanan, komunikasi publik, atau kendali aktuator**:

| Temuan / Kondisi dari AI & Sensor | Respons di Lapangan (Service & Action) |
| :--- | :--- |
| Anomali pemakaian energi | Inspeksi teknis dan penyesuaian operasi |
| Tanah terlalu kering | Penyiraman sesuai kebutuhan |
| Risiko kualitas udara meningkat | Peninjauan/pembatasan aktivitas luar ruang |
| Tinggi muka air meningkat | Verifikasi lapangan dan aktivasi SOP penanganan banjir |
