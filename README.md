# Prediksi Penjualan Berdasarkan Biaya Iklan
**Advertising Sales Prediction menggunakan Machine Learning**

## Deskripsi Proyek
Proyek ini bertujuan untuk memprediksi penjualan produk berdasarkan biaya iklan yang dikeluarkan melalui beberapa media, yaitu TV, Radio, dan Newspaper.

Proyek ini menggunakan pendekatan Machine Learning dengan algoritma regresi untuk mempelajari hubungan antara biaya iklan dan penjualan produk, sehingga model dapat memperkirakan penjualan berdasarkan data iklan.

Data yang dipakai didapat dari website open source kaggle dengan sumber : https://www.kaggle.com/datasets/bumba5341/advertisingcsv

Kode yang dipakai didapat dari website yang sama dengan sumber : https://www.kaggle.com/code/virkhakumari/advertising-sales-prediction

## Dataset
Dataset yang digunakan adalah Advertising.csv yang berisi data biaya iklan dan penjualan produk.

Variabel yang digunakan:
- **TV**: Biaya iklan melalui televisi.
- **Radio**: Biaya iklan melalui radio.
- **Newspaper**: Biaya iklan melalui surat kabar.
- **Total_advertising**: Total biaya iklan dari ketiga media.
- **Sales**: Jumlah penjualan produk sebagai variabel target prediksi.

## Tahapan Proyek
1. Memuat dan memahami dataset.
2. Melakukan eksplorasi data (Exploratory Data Analysis).
3. Menganalisis hubungan dan korelasi antara biaya iklan dengan penjualan.
4. Melakukan rekayasa fitur dengan menambahkan variabel Total_advertising.
5. Membagi dataset menjadi data pelatihan dan pengujian.
6. Melakukan standardisasi fitur.
7. Melatih model Machine Learning.
8. Mengevaluasi performa model.
9. Membandingkan hasil prediksi dengan nilai penjualan sebenarnya.

## Algoritma yang Digunakan
Proyek ini membandingkan tiga algoritma regresi:

- Linear Regression
- Random Forest Regressor
- Gradient Boosting Regressor

## Evaluasi Model
Performa model dievaluasi menggunakan dua metrik:

- **Mean Squared Error (MSE)**: Mengukur rata-rata kuadrat selisih antara nilai aktual dan hasil prediksi. Semakin kecil nilainya, semakin baik prediksi model.
- **R² Score**: Mengukur kemampuan model dalam menjelaskan variasi data target. Nilai yang semakin mendekati 1 menunjukkan kemampuan prediksi yang semakin baik.

## Teknologi yang Digunakan
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Cara Menjalankan Proyek

### 1. Clone repository
```bash
git clone https://github.com/aditiafari/Advertising-Sales-Prediction.git
```

### 2. Masuk ke direktori proyek
```bash
cd Advertising-Sales-Prediction
```

### 3. Instal dependensi
```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

### 4. Jalankan Jupyter Notebook
```bash
jupyter notebook
```

### 5. Buka notebook
Buka file `Advertising_Sales_Prediction.ipynb`, kemudian jalankan setiap sel secara berurutan.

Pastikan file `Advertising.csv` berada di direktori yang sama dengan notebook.

## Tujuan
Proyek ini dibuat untuk memenuhi tugas proyek akhir Aljabar Linear (penerapan regresi linear dan ilmu aljabar linear untuk mengolah data) serta mempelajari penerapan Machine Learning dalam prediksi penjualan, serta memahami tahapan pengolahan data, pelatihan model, dan evaluasi hasil prediksi.