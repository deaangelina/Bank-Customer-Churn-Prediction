
# Bank Customer Churn Prediction

## Tentang Dataset

Dataset Bank Churners merupakan dataset yang berisi informasi demografis, karakteristik kepemilikan kartu kredit, serta aktivitas transaksi nasabah. Dataset ini digunakan untuk memprediksi apakah nasabah akan tetap menggunakan layanan bank (*Existing Customer*) atau berhenti menggunakan layanan bank (*Attrited Customer*). Dataset terdiri dari 10.127 data nasabah dengan 21 variabel yang mencakup informasi identitas, demografi, hubungan nasabah dengan bank, batas kredit, serta aktivitas transaksi. Dataset diperoleh dari Kaggle melalui tautan berikut: [Bank Churners Dataset](https://www.kaggle.com/datasets/rizkia14/bank-churners).

### Keterangan Variabel

- `Attrition_Flag`: Status nasabah, yaitu *Existing Customer* atau *Attrited Customer*.
- `CLIENTNUM`: Nomor identitas unik setiap nasabah.
- `Customer_Age`: Usia nasabah dalam tahun.
- `Gender`: Jenis kelamin nasabah.
- `Dependent_count`: Jumlah tanggungan nasabah.
- `Education_Level`: Tingkat pendidikan nasabah.
- `Marital_Status`: Status perkawinan nasabah.
- `Income_Category`: Kategori pendapatan tahunan nasabah.
- `Card_Category`: Kategori kartu kredit yang dimiliki nasabah.
- `Months_on_book`: Lama hubungan nasabah dengan bank dalam bulan.
- `Total_Relationship_Count`: Jumlah produk atau layanan bank yang dimiliki nasabah.
- `Months_Inactive_12_mon`: Jumlah bulan nasabah tidak aktif dalam 12 bulan terakhir.
- `Contacts_Count_12_mon`: Jumlah kontak atau interaksi nasabah dengan bank dalam 12 bulan terakhir.
- `Credit_Limit`: Batas kredit kartu yang diberikan kepada nasabah.
- `Total_Revolving_Bal`: Total saldo bergulir pada kartu kredit.
- `Avg_Open_To_Buy`: Rata-rata sisa batas kredit yang tersedia.
- `Total_Amt_Chng_Q4_Q1`: Perubahan jumlah transaksi antara kuartal keempat dan kuartal pertama.
- `Total_Trans_Amt`: Total nilai transaksi nasabah.
- `Total_Trans_Ct`: Total jumlah transaksi nasabah.
- `Total_Ct_Chng_Q4_Q1`: Perubahan jumlah transaksi antara kuartal keempat dan kuartal pertama.
- `Avg_Utilization_Ratio`: Rata-rata rasio penggunaan batas kredit.

## Kesimpulan

1. **Logistic Regression (LR)** memperoleh akurasi sebesar 86,28%, precision 54,62%, recall 85,54%, F1-score 66,67%, dan ROC AUC 93,62%. Model ini memiliki performa paling rendah dibandingkan dua model lainnya, terutama pada nilai precision dan F1-score.
2. **Random Forest (RF)** menunjukkan performa yang lebih baik dengan akurasi sebesar 96,15%, precision 86,65%, recall 89,85%, F1-score 88,22%, dan ROC AUC 98,77%. Hasil tersebut menunjukkan kemampuan yang kuat dalam mengklasifikasikan nasabah berdasarkan status churn.
3. **XGBoost** memberikan performa terbaik dengan akurasi sebesar 96,94%, precision 90,21%, recall 90,77%, F1-score 90,49%, dan ROC AUC 99,13%. Model ini memperoleh nilai tertinggi pada seluruh metrik evaluasi dibandingkan Logistic Regression dan Random Forest.

## Rekomendasi

Berdasarkan hasil evaluasi, **XGBoost direkomendasikan sebagai model utama** untuk prediksi churn nasabah karena menghasilkan performa terbaik pada seluruh metrik yang digunakan. Random Forest juga dapat dipertimbangkan sebagai alternatif karena memiliki performa klasifikasi yang tinggi. Sementara itu, Logistic Regression dapat digunakan sebagai model pembanding dasar. Untuk pengembangan selanjutnya, evaluasi model dapat dilakukan menggunakan data yang lebih baru serta pengujian tambahan guna memastikan kemampuan model dalam mengidentifikasi nasabah yang berpotensi berhenti menggunakan layanan bank.
