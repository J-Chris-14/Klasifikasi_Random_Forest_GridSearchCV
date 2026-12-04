# Klasifikasi_Random_Forest_GridSearchCV
# Klasifikasi Cluster Layanan Kesehatan dengan Random Forest

Proyek *machine learning* berbasis Python (`Google Colab` / Jupyter Notebook) untuk mengklasifikasikan data rekam medis / klaim layanan kesehatan (`Dataset_RM_Balanced (1).xlsx`) ke dalam kategori cluster menggunakan **Random Forest Classifier** dan **GridSearchCV**.

## Ringkasan Proyek

Notebook ini melakukan alur kerja klasifikasi terawasi (*supervised classification*) pada dataset berukuran **4.995 baris** dengan fitur kategorikal yang telah di-encode dan label target `Cluster` / `cluster_encod` (3 kelas: `0`, `1`, `2`).

### Fitur Utama di Notebook
* **Pemuatan & Eksplorasi Dataset**: Membaca `Dataset_RM_Balanced (1).xlsx` menggunakan `pandas`.
* **Visualisasi Distribusi Cluster**: Menghitung jumlah data per `Cluster` dan menampilkannya dalam bentuk *bar chart* menggunakan `matplotlib`.
* **Label Encoding**: Mengonversi kolom kategorikal menjadi representasi numerik menggunakan `LabelEncoder` dari `scikit-learn`:
  * `Diagnosa Penyakit` → `diagnosa_encod` (1.266 nilai unik)
  * `Institusi` → `institusi_encod` (6 nilai unik)
  * `Area Kota` → `area_encod` (22 nilai unik)
  * `Tipe Dokter` → `tipe_encod` (24 nilai unik)
  * `Total Biaya Penggantian (Rp)` → `biaya_berobat_encod` (10 nilai unik)
  * `Cluster` → `cluster_encod` (3 kelas: `0`, `1`, `2`)
* **Pemangkasan Kolom & Pemisahan Data**: Menghapus 6 kolom pertama (`df.iloc[:, 6:]`), memisahkan fitur (`x`) dan target (`y`), lalu membagi data latih dan data uji (`80%` train / `20%` test dengan `random_state=42`, menghasilkan `3.996` data latih).
* **Hyperparameter Tuning & Evaluasi**: Melakukan pencarian parameter terbaik menggunakan `GridSearchCV` (`cv=5`) pada `RandomForestClassifier` dengan grid:
  * `n_estimators`: `[50, 100, 150]`
  * `max_depth`: `[5, 10, 15, 20, 25, 30]`
  * `min_samples_split`: `[2, 5, 10]`
  * `min_samples_leaf`: `[1, 2, 4]`
