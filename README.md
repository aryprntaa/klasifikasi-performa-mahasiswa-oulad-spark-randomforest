# Klasifikasi Dini Performa Akademik Mahasiswa pada Data Learning Analytics OULAD Menggunakan Apache Spark dan Random Forest

![Apache Spark](https://shields.io)
![Python](https://shields.io)
![Jupyter Notebook](https://shields.io)
![Machine Learning](https://shields.io)

## 📌 Deskripsi Proyek
Proyek *Big Data* & *Learning Analytics* ini bertujuan untuk membangun model klasifikasi dini (*early prediction*) guna memprediksi performa akademik mahasiswa (apakah mahasiswa akan lulus, gagal, atau mengundurkan diri) berdasarkan aktivitas belajar mereka di Virtual Learning Environment (VLE). 

Pemrosesan data berskala besar dan pelatihan model dilakukan secara terdistribusi menggunakan ekosistem **Apache Spark (PySpark)** dengan algoritma klasifikasi **Random Forest**.

---

## 📊 Dataset
Proyek ini menggunakan **Open University Learning Analytics Dataset (OULAD)** yang berisi data interaksi mahasiswa dengan sistem pembelajaran daring, hasil penilaian tugas (*assessments*), serta informasi demografis mahasiswa.

Beberapa tabel utama OULAD yang digunakan:
* `studentInfo.csv` — Informasi demografis dan hasil akhir (*final_result*) mahasiswa.
* `studentVle.csv` — Log interaksi klik mahasiswa pada materi di lingkungan belajar virtual (VLE).
* `studentAssessment.csv` — Nilai dan tanggal pengumpulan tugas mahasiswa.
* `assessments.csv` & `vle.csv` — Metadata terkait jenis penilaian dan jenis aktivitas materi.

---

## 🛠️ Teknologi yang Digunakan
* **Bahasa Pemrograman:** Python 3
* **Framework Big Data:** Apache Spark (`pyspark.sql`, `pyspark.ml`)
* **Algoritma Machine Learning:** Random Forest Classifier (`RandomForestClassifier`)
* **Lingkungan Pengembangan:** Jupyter Notebook / Google Colab

---

## ⚙️ Alur Pengerjaan (*Workflow*)
1. **Inisialisasi Spark Session & Load Data:** Memuat berbagai tabel OULAD ke dalam Spark DataFrame.
2. **Data Cleaning & Preprocessing:** 
   * Menangani nilai kosong (*missing values*) dan duplikasi data.
   * Melakukan penggabungan (*join*) antar tabel berdasarkan `id_student`, `code_module`, dan `code_presentation`.
   * *Filtering* data berdasarkan rentang waktu awal perkuliahan untuk skenario **klasifikasi dini** *(sesuaikan jumlah hari/minggu awal di sini)*.
3. **Feature Engineering:** 
   * Agregasi total interaksi klik VLE dan rata-rata skor tugas awal.
   * Encoding fitur kategorikal menggunakan `StringIndexer` dan penggabungan fitur menggunakan `VectorAssembler`.
4. **Model Training:** Melatih model `RandomForestClassifier` menggunakan `pyspark.ml`.
5. **Evaluasi Model:** Mengukur performa model menggunakan metrik **Accuracy**, **Precision**, **Recall**, **F1-Score**, serta **Confusion Matrix**.

---

## 📁 Struktur Repositori
```text
klasifikasi-performa-mahasiswa-oulad-spark-randomforest/
├── Proyek_Big_Data_OULAD_Spark_RF.ipynb   # Notebook utama berisi kode pemrosesan Spark & pemodelan
└── README.md                              # Dokumentasi proyek
```

---

## 🚀 Cara Menjalankan Proyek
1. **Clone repositori ini:**
   ```bash
   git clone https://github.com/aryprntaa/klasifikasi-performa-mahasiswa-oulad-spark-randomforest.git
   cd klasifikasi-performa-mahasiswa-oulad-spark-randomforest
   ```
2. **Siapkan Dataset:**
   Unduh dataset OULAD melalui [UCI Machine Learning Repository](https://uci.edu) atau [Kaggle OULAD](https://kaggle.com), lalu sesuaikan *path* direktori dataset di dalam notebook.
3. **Jalankan Notebook:**
   Buka `Proyek_Big_Data_OULAD_Spark_RF.ipynb` menggunakan **Google Colab** atau **Jupyter Notebook** lokal yang sudah terpasang `pyspark`, lalu jalankan seluruh sel secara berurutan.

---

## 📈 Hasil Evaluasi *(Opsional - Sesuaikan dengan Output Anda)*

| Metrik | Nilai |
| :--- | :---: |
| **Accuracy** | `XX.XX%` |
| **F1-Score** | `0.XX` |
| **Precision** | `0.XX` |
| **Recall** | `0.XX` |

---

## 👤 Penulis
* **aryprntaa** — [GitHub Profile](https://github.com/aryprntaa)
