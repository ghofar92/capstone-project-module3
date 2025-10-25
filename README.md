## Project Overview
Proyek ini bertujuan untuk memprediksi apakah pemesanan hotel akan **dibatalkan (1)** atau **tidak (0)** menggunakan model *machine learning*.  
Permasalahan ini penting karena pembatalan pemesanan berdampak langsung pada **pendapatan hotel** dan **alokasi kamar**.  
Dengan model prediktif ini, hotel dapat mengantisipasi potensi pembatalan dan menerapkan strategi retensi pelanggan yang lebih efektif.

---

## Business Objective
- Mengidentifikasi faktor-faktor utama yang memengaruhi pembatalan pemesanan.  
- Membangun model prediksi untuk mendeteksi potensi pembatalan sebelum terjadi.  
- Membantu tim hotel mengoptimalkan kebijakan deposit dan strategi penawaran.

---

## Dataset
Dataset yang digunakan berasal dari **Hotel Booking Demand Dataset** (publik, sering digunakan untuk studi akademik).  
Terdiri dari 83.573 baris dan 11 fitur utama, di antaranya:
- `country` – Negara asal tamu
- `market_segment` – Sumber pemesanan (Online TA, Corporate, dll)
- `deposit_type` – Jenis deposit (No Deposit, Non Refund, Refundable)
- `previous_cancellations` – Jumlah pembatalan sebelumnya
- `booking_changes` – Jumlah perubahan pemesanan
- `days_in_waiting_list` – Lama waktu di daftar tunggu
- `is_canceled` – Target: 1 = Dibatalkan, 0 = Tidak

---

## Data Preprocessing
- Mengisi missing value menggunakan **modus** untuk kolom kategorikal.  
- Melakukan **Label Encoding** untuk variabel kategorikal.  
- Menangani ketidakseimbangan kelas dengan **Random Oversampling**.  
- Melakukan **scaling** hanya pada fitur numerik menggunakan `StandardScaler`.

---

## Model Development
Beberapa algoritma diuji dan dibandingkan:
- Logistic Regression  
- Random Forest  
- XGBoost (final model)

Model dievaluasi menggunakan metrik:
- **Accuracy**
- **Precision**
- **Recall**
- **F1-Score**
- **ROC AUC**
- **PR AUC**

---

##  Evaluation Results
| Model | Accuracy | Precision | Recall | F1 | ROC AUC | PR AUC |
|--------|-----------|------------|--------|------|----------|----------|
| XGBoost | 0.796 | 0.699 | 0.785 | **0.739** | **0.893** | **0.851** |
| Random Forest | 0.791 | 0.689 | 0.792 | 0.737 | 0.889 | 0.845 |
| Logistic Regression | 0.762 | 0.672 | 0.692 | 0.682 | 0.832 | 0.781 |

**Model terbaik:** XGBoost  
Karena memberikan keseimbangan terbaik antara *precision* dan *recall* pada data tidak seimbang.

---

## Feature Importance (XGBoost)
Fitur paling berpengaruh terhadap pembatalan:
1. `deposit_type`
2. `required_car_parking_spaces`
3. `previous_cancellations`
4. `market_segment`
5. `total_of_special_requests`

---

## SHAP Value Analysis
Visualisasi SHAP digunakan untuk memahami kontribusi tiap fitur terhadap prediksi model.  
Fitur `deposit_type` memiliki dampak paling besar terhadap keputusan pembatalan,  
menunjukkan bahwa tamu dengan tipe deposit tertentu (misalnya *Non Refund*) cenderung **lebih kecil kemungkinan membatalkan**.

---

## Business Impact
Berdasarkan hasil model:
- Jika hotel menerapkan kebijakan deposit yang lebih ketat pada pelanggan dengan risiko tinggi,  
  maka potensi pembatalan bisa dikurangi hingga **15–20%**.
- Berdasarkan referensi harga rata-rata kamar dari [MySantika.com](https://www.mysantika.com/),  
  tarif kamar rata-rata adalah **Rp 700.000/malam**.  
  Jika model dapat mencegah 3 pembatalan per minggu, maka potensi **penghematan pendapatan mencapai Rp 8,4 juta per bulan**.

---

## Model Reliability
Model ini dapat digunakan selama pola pelanggan dan kebijakan hotel relatif stabil (6–12 bulan).  
Model perlu **dilatih ulang setiap 3–6 bulan** untuk menjaga akurasi.  
Hasil prediksi juga sebaiknya dievaluasi ulang dengan data terbaru agar tetap relevan.
