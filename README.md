# IMPLEMENTASI DIGITAL SIGNAL PROCESSING UNTUK ANALISIS DAN IDENTIFIKASI KONDISI KERUSAKAN BEARING BERDASARKAN SINYAL GETARAN

## Deskripsi Proyek

Proyek ini bertujuan untuk menganalisis dan mengidentifikasi kondisi kerusakan bearing berdasarkan sinyal getaran menggunakan pendekatan Digital Signal Processing (DSP) dan Machine Learning.

Bearing merupakan salah satu komponen penting dalam mesin berputar. Kerusakan pada komponen bearing dapat menghasilkan pola getaran tertentu yang menunjukkan perubahan kondisi operasional. Oleh karena itu, analisis sinyal getaran dapat dimanfaatkan untuk membantu mengidentifikasi kondisi bearing.

Penelitian ini menggunakan dataset dari Case Western Reserve University (CWRU) Bearing Data Center untuk menganalisis karakteristik sinyal getaran pada berbagai kondisi bearing serta mengembangkan model klasifikasi berbasis Machine Learning.

## Tujuan Penelitian

Tujuan dari penelitian ini adalah:

- Menganalisis karakteristik sinyal getaran bearing menggunakan metode Digital Signal Processing.
- Mengidentifikasi perbedaan karakteristik getaran pada setiap kondisi bearing.
- Melakukan ekstraksi fitur dari domain waktu dan domain frekuensi.
- Mengembangkan model Machine Learning untuk mengklasifikasikan kondisi bearing.
- Mengevaluasi performa model dalam mengidentifikasi kondisi kerusakan bearing.

## Dataset

Dataset yang digunakan berasal dari Case Western Reserve University (CWRU) Bearing Data Center.

Penelitian ini menganalisis empat kategori kondisi bearing, yaitu:

1. Normal
2. Ball Fault (Kerusakan Bola Bearing)
3. Inner Race Fault (Kerusakan Jalur Dalam)
4. Outer Race Fault (Kerusakan Jalur Luar)

## Metodologi Penelitian

Penelitian dilakukan melalui beberapa tahapan berikut.

### 1. Akuisisi dan Validasi Data

Mengumpulkan serta melakukan validasi terhadap data sinyal getaran bearing yang diperoleh dari dataset CWRU.

### 2. Digital Signal Processing (DSP)

Melakukan pemrosesan dan analisis sinyal getaran menggunakan beberapa metode:

- **Time Domain Analysis:** Menganalisis karakteristik amplitudo sinyal terhadap waktu.
- **Fast Fourier Transform (FFT):** Mengidentifikasi komponen frekuensi pada sinyal getaran.
- **Welch Power Spectral Density (PSD):** Menganalisis distribusi daya sinyal terhadap frekuensi.
- **Envelope Analysis:** Mengidentifikasi pola impuls berulang yang berkaitan dengan karakteristik kerusakan bearing.

### 3. Ekstraksi Fitur dan Preprocessing

Melakukan segmentasi sinyal getaran dan ekstraksi fitur statistik serta fitur domain frekuensi untuk memperoleh representasi karakteristik setiap kondisi bearing.

### 4. Klasifikasi Machine Learning

Mengembangkan dan membandingkan tiga algoritma klasifikasi:

- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

### 5. Evaluasi Model

Melakukan evaluasi performa model menggunakan beberapa metrik:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

Selain itu, dilakukan analisis Feature Importance untuk mengetahui fitur yang memiliki kontribusi dalam proses klasifikasi.

## Hasil dan Pembahasan

Hasil penelitian meliputi:

- Analisis karakteristik getaran pada empat kondisi bearing.
- Perbandingan nilai RMS, Standard Deviation, Crest Factor, dan Kurtosis.
- Analisis spektrum frekuensi menggunakan FFT.
- Analisis Power Spectral Density (PSD).
- Analisis Envelope untuk mengidentifikasi karakteristik kerusakan.
- Hasil ekstraksi fitur sinyal getaran.
- Perbandingan performa model Machine Learning.
- Evaluasi klasifikasi menggunakan Confusion Matrix.
- Analisis fitur yang berpengaruh menggunakan Feature Importance.

Hasil pengujian menunjukkan bahwa ketiga model klasifikasi, yaitu Decision Tree, Random Forest, dan SVM, memperoleh nilai Accuracy sebesar 100% pada data pengujian.

Namun, pengujian menggunakan rekaman getaran independen masih diperlukan untuk mengetahui kemampuan generalisasi model pada kondisi operasional yang berbeda.

## Struktur Repository

```text
Bearing-Vibration-Analysis/
│
├── BVA_v1.ipynb
├── hasil_validasi_dataset.csv
│
├── tahap 3/
├── dataset/
│
├── hasil_analisis_bearing/
│   ├── Analisis FFT
│   ├── Analisis PSD
│   ├── Analisis Envelope
│   └── Perbandingan Karakteristik Getaran
│
├── hasil_machine_learning/
│   ├── Evaluasi Model
│   ├── Confusion Matrix
│   ├── Feature Importance
│   └── Hasil Prediksi
│
└── hasil_pengujian/
```

## Tools dan Teknologi

Beberapa tools dan library yang digunakan dalam penelitian ini:

- Python
- Jupyter Notebook
- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn

## Kode Program

Implementasi lengkap penelitian tersedia dalam notebook:

**`BVA_v1.ipynb`**

Notebook tersebut mencakup proses akuisisi data, pemrosesan sinyal, analisis DSP, ekstraksi fitur, klasifikasi Machine Learning, hingga evaluasi hasil model.

## Kesimpulan

Integrasi Digital Signal Processing dan Machine Learning dapat digunakan sebagai pendekatan untuk menganalisis karakteristik sinyal getaran dan mengidentifikasi kondisi bearing.

Metode DSP berperan dalam mengolah serta mengekstraksi karakteristik sinyal getaran, sedangkan Machine Learning digunakan untuk mengklasifikasikan kondisi bearing berdasarkan fitur yang diperoleh.

Penelitian ini menunjukkan potensi pemanfaatan analisis sinyal getaran sebagai pendekatan identifikasi kondisi kerusakan bearing.

## Informasi Proyek

| Keterangan | Detail |
|---|---|
| Judul | Implementasi Digital Signal Processing untuk Analisis dan Identifikasi Kondisi Kerusakan Bearing Berdasarkan Sinyal Getaran |
| Bidang | Sains Data |
| Jenis Proyek | Proyek Ujian Akhir Semester (UAS) |
| Institusi | Universitas Negeri Surabaya (UNESA) |
| Dataset | CWRU Bearing Data Center |

---

**Repository ini berisi kode program, dataset pendukung, hasil analisis, visualisasi, dan dokumentasi penelitian Bearing Vibration Analysis.**
