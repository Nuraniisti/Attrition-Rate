# Laporan Project Attrition Rate Jaya Jaya Maju
link dashboard (looker studio) : https://datastudio.google.com/reporting/e732cbcf-2ebc-4703-9636-380a32e41ceb

## Project Overview
Jaya Jaya Maju merupakan perusahaan multinasional di bidang edutech yang memiliki banyak karyawan tersebar di berbagai divisi dan peran pekerjaan. Salah satu tantangan utama dalam pengelolaan sumber daya manusia (Human Resources) adalah tingginya tingkat attrition (rasio karyawan yang keluar dibandingkan dengan total karyawan). Tingginya angka keluarnya karyawan dapat mengganggu keberlangsungan operasional, menurunkan produktivitas tim, serta meningkatkan biaya rekrutmen dan pelatihan karyawan baru.

Mengapa Masalah Ini Harus Diselesaikan?
Mengidentifikasi pola dan faktor yang mendorong terjadinya attrition sejak dini membantu manajemen dan tim HR merancang kebijakan retensi yang lebih tepat sasaran, seperti evaluasi beban kerja/lembur, pengembangan karier, serta perbaikan kebijakan kompensasi dan lingkungan kerja. Pendekatan berbasis data memungkinkan perusahaan mengambil keputusan yang lebih objektif dan terukur dibandingkan sekadar reaktif setelah karyawan mengundurkan diri.


## Business Understanding
Problem Statements
- Faktor apa saja yang memengaruhi terjadinya attrition pada karyawan Jaya Jaya Maju berdasarkan karakteristik pekerjaan, kondisi kerja, dan demografi?
- Bagaimana perbedaan tingkat attrition pada tiap kelompok karyawan (seperti OverTime, Department, Masa Kerja, Pendapatan, dan JobRole) dibandingkan rata-rata attrition perusahaan?
- Bagaimana menyusun alur analisis dan pemodelan klasifikasi pada data karyawan berlabel agar dapat mendukung deteksi dini risiko attrition?

Goals    
- Memahami struktur data karyawan, menangani anomali/kolom tidak informatif, serta menganalisis pola attrition melalui Exploratory Data Analysis (EDA) dan pengujian statistik.
- Mengidentifikasi segmen atau kategori karyawan dengan tingkat attrition yang tinggi sebagai dasar perumusan rekomendasi bisnis.
= Membangun dan mengevaluasi model klasifikasi (Logistic Regression dan Random Forest) untuk memprediksi risiko attrition secara terukur serta memberikan rekomendasi action items bagi perusahaan.

Solution Statements
- Menggunakan pendekatan analisis eksploratif dan uji statistik (chi2_contingency dan mannwhitneyu) untuk menguji signifikansi hubungan variabel dengan target Attrition pada data berlabel ($\alpha = 0,05$).
- Membangun dan membandingkan model klasifikasi Logistic Regression (sebagai model baseline yang mudah diinterpretasikan) dan Random Forest Classifier (sebagai model ensemble berbasis pohon keputusan untuk menangkap pola non-linear).
- Mengevaluasi model menggunakan metrik klasifikasi yang relevan (Accuracy, Precision, Recall, F1-Score, dan ROC-AUC) serta memanfaatkan feature importance untuk menyusun rekomendasi bisnis yang aplikatif.


## Data Understanding
Dataset yang digunakan adalah employee_data.csv yang memuat data kepegawaian Jaya Jaya Maju dengan total 1.470 baris dan 35 kolom.

| Jumlah baris     |  Jumlah kolom    |    
|------------------|------------------|        
|      1.470       |       35         | 


###TIPE DATA & MISSING VALUES###
                            Dtype  Non-Null  Missing  Missing (%)  \
EmployeeId                  int64      1470        0         0.00   
Age                         int64      1470        0         0.00   
Attrition                 float64      1058      412        28.03   
BusinessTravel             object      1470        0         0.00   
DailyRate                   int64      1470        0         0.00   
Department                 object      1470        0         0.00   
DistanceFromHome            int64      1470        0         0.00   
Education                   int64      1470        0         0.00   
EducationField             object      1470        0         0.00   
EmployeeCount               int64      1470        0         0.00   
EnvironmentSatisfaction     int64      1470        0         0.00   
Gender                     object      1470        0         0.00   
HourlyRate                  int64      1470        0         0.00   
JobInvolvement              int64      1470        0         0.00   
JobLevel                    int64      1470        0         0.00   
JobRole                    object      1470        0         0.00   
JobSatisfaction             int64      1470        0         0.00   
MaritalStatus              object      1470        0         0.00   
MonthlyIncome               int64      1470        0         0.00   
MonthlyRate                 int64      1470        0         0.00   
NumCompaniesWorked          int64      1470        0         0.00   
Over18                     object      1470        0         0.00   
OverTime                   object      1470        0         0.00   
PercentSalaryHike           int64      1470        0         0.00   
PerformanceRating           int64      1470        0         0.00   
RelationshipSatisfaction    int64      1470        0         0.00   
StandardHours               int64      1470        0         0.00   
StockOptionLevel            int64      1470        0         0.00   
TotalWorkingYears           int64      1470        0         0.00   
TrainingTimesLastYear       int64      1470        0         0.00   
WorkLifeBalance             int64      1470        0         0.00   
YearsAtCompany              int64      1470        0         0.00   
YearsInCurrentRole          int64      1470        0         0.00   
YearsSinceLastPromotion     int64      1470        0         0.00   
YearsWithCurrManager        int64      1470        0         0.00   


### Variabel
Pada tahap awal eksplorasi dan pemeriksaan kualitas data, beberapa kelompok kolom yang menjadi perhatian utama antara lain:

| KELOMPOK/KOLOM                           | Deskripsi                                |
|------------------------------------------|------------------------------------------|
| Attrition                                | Target klasifikasi status keluarnya karyawan (1 = keluar, 0 = bertahan; terdapat 412 nilai kosong pada dataset mentah)    |
| EmployeeId                               | Identitas unik setiap karyawan (tidak memiliki duplikasi)  |
| EmployeeCount, Over18, StandardHours     | Kolom dengan nilai konstan tunggal (1, Y, dan 80) sehingga tidak memberikan variasi informasi    |
| OverTime, Department, MaritalStatus, BusinessTravel, JobRole, JobSatisfaction, WorkLifeBalance   | Fitur kategorikal/ordinal terkait beban lembur, unit kerja, status pernikahan, perjalanan dinas, peran jabatan, dan kepuasan kerja    |
| MonthlyIncome, Age, YearsAtCompany, YearsSinceLastPromotion, DistanceFromHome, TotalWorkingYears, StockOptionLevel | Fitur numerik terkait kompensasi, usia, masa kerja, promosi, jarak ke kantor, dan kepemilikan opsi saham    |


## Exploratory Data Analysis (EDA)
###Ringkasan Awal Attrition
- Dari eksplorasi pada 1.058 baris yang memiliki label Attrition:
- Total karyawan berlabel: 1.058
- Jumlah keluar (1): 179 karyawan (16,92%)
- Jumlah bertahan (0): 879 karyawan (83,08%)
- Terlihat adanya ketidakseimbangan kelas (class imbalance) antara karyawan yang bertahan dan yang keluar.

###Uji Signifikansi Bivariat ($p < 0,05$)
Untuk memastikan faktor mana yang memiliki hubungan signifikan secara statistik terhadap Attrition, dilakukan uji Chi-Square (untuk variabel kategorikal/ordinal) dan Mann-Whitney U (untuk variabel numerik):

| No. | Uji Statistik | Fitur | p-value | Keterangan (α = 0,05) |
|:---:|---|---|:---:|---|
| 1 | Chi-Square | `OverTime` | 0,00000 | Signifikan |
| 2 | Chi-Square | `Department` | 0,09890 | Tidak Signifikan |
| 3 | Chi-Square | `JobRole` | 0,00000 | Signifikan |
| 4 | Chi-Square | `MaritalStatus` | 0,00000 | Signifikan |
| 5 | Chi-Square | `BusinessTravel` | 0,00123 | Signifikan |
| 6 | Chi-Square | `JobSatisfaction` | 0,00430 | Signifikan |
| 7 | Chi-Square | `WorkLifeBalance` | 0,00703 | Signifikan |
| 8 | Mann-Whitney | `MonthlyIncome` | 0,00000 | Signifikan |
| 9 | Mann-Whitney | `Age` | 0,00000 | Signifikan |
| 10 | Mann-Whitney | `YearsAtCompany` | 0,00000 | Signifikan |
| 11 | Mann-Whitney | `YearsSinceLastPromotion` | 0,08984 | Tidak Signifikan |
| 12 | Mann-Whitney | `DistanceFromHome` | 0,01345 | Signifikan |

###Insight Statistik:
- Faktor yang sangat signifikan memengaruhi attrition mencakup lembur (OverTime), peran pekerjaan (JobRole), status pernikahan (MaritalStatus), frekuensi perjalanan dinas (BusinessTravel), kepuasan kerja (JobSatisfaction), keseimbangan kerja-hidup (WorkLifeBalance), pendapatan bulanan (MonthlyIncome), usia (Age), masa kerja (YearsAtCompany), dan jarak rumah ke kantor (DistanceFromHome).
- Sebaliknya, Department ($p = 0,09890$) dan YearsSinceLastPromotion ($p = 0,08984$) tidak menunjukkan hubungan yang signifikan secara statistik pada tingkat kepercayaan 95%.

###Visualisasi EDA
- eda_utama_jaya_jaya_maju.png: Membandingkan tingkat attrition berdasarkan OverTime, Department, MaritalStatus, dan BusinessTravel terhadap garis rata-rata attrition sebesar 16,9%.
- eda_jobrole_jaya_jaya_maju.png: Membandingkan tingkat attrition di setiap JobRole.

## Data Preparation

Tahapan persiapan data yang dilakukan dalam proyek ini meliputi:
- Pemisahan data berlabel: Menggunakan 1.058 baris yang memiliki label Attrition untuk analisis eksploratif, pengujian statistik, serta pelatihan dan pengujian model, sementara 412 baris dengan Attrition kosong (NaN) dipisahkan agar tidak mencemari proses training.
- Penghapusan fitur tidak informatif: Menyisihkan kolom identitas (EmployeeId) serta kolom bernilai konstan (EmployeeCount, Over18, StandardHours) karena tidak memberikan variasi informasi prediktif.
- Preprocessing & Pembagian Data: Melakukan encoding pada variabel kategorikal, scaling pada fitur numerik menggunakan StandardScaler, serta membagi dataset menjadi data latih dan data uji (212 sampel data uji) dengan train_test_split.

## Modeling & Evaluation
Dua algoritma klasifikasi dibandingkan pada data uji (212 sampel: 176 bertahan, 36 keluar), yaitu Logistic Regression dan Random Forest.

###Perbandingan Metrik Evaluasi pada Data Uji
 Model  Accuracy  Precision  Recall  F1-Score  ROC-AUC
Logistic Regression    0.7406     0.3733  0.7778    0.5045   0.8038
      Random Forest    0.8632     0.7692  0.2778    0.4082   0.7950

###Classification Report (Random Forest)
precision    recall  f1-score   support

Bertahan (0)       0.87      0.98      0.92       176
  Keluar (1)       0.77      0.28      0.41        36

    accuracy                           0.86       212
   macro avg       0.82      0.63      0.67       212
weighted avg       0.85      0.86      0.84       212

##Analisis Hasil Model

- Logistic Regression unggul pada metrik Recall (0,7778), F1-Score (0,5045), dan ROC-AUC (0,8038). Dalam konteks bisnis HR untuk mendeteksi dini karyawan yang berisiko resign, recall yang tinggi sangat penting karena meminimalkan false negative (karyawan yang sebenarnya akan keluar tetapi gagal terdeteksi oleh sistem).
- Random Forest unggul pada Accuracy (0,8632) dan Precision (0,7692), namun memiliki recall kelas keluar yang rendah (0,2778 — hanya mendeteksi sekitar 28% karyawan yang benar-benar keluar). Model ini cenderung konservatif sehingga cocok digunakan jika perusahaan hanya ingin melakukan intervensi pada kandidat dengan keyakinan tinggi.

###Top 10 Faktor Paling Berpengaruh terhadap Attrition

Berdasarkan nilai feature importance dari model Random Forest: 
![Attrition-Rate](./Attrition-Rate/feature_importance_top10/png)

Faktor teratas yang konsisten muncul baik di uji statistik bivariat maupun feature importance adalah OverTime, MonthlyIncome, Age, DistanceFromHome, dan YearsAtCompany.

##Rekomendasi Action Items

Untuk menekan angka attrition dari 16,92% ke level yang lebih sehat, berikut beberapa action items berbasis data yang dapat diterapkan oleh Jaya Jaya Maju:
###Pengendalian Beban Lembur (OverTime) & Peningkatan Work-Life Balance
- Lakukan audit beban kerja pada tim atau JobRole dengan jam lembur tertinggi.
- Terapkan batas maksimal lembur bulanan, redistribusi tugas antar anggota tim, atau penambahan tenaga kerja pada divisi yang mengalami bottleneck.
- Sediakan opsi kompensasi waktu istirahat (time-off in lieu) bagi karyawan yang terpaksa lembur pada proyek kritis.

###Evaluasi Struktur Kompensasi & Insentif (MonthlyIncome & StockOptionLevel)
- Lakukan benchmarking gaji secara berkala terhadap standar pasar industri edutech, terutama bagi peran dengan tingkat attrition tinggi dan karyawan berkinerja baik.
- Pertimbangkan perluasan skema insentif jangka panjang seperti StockOptionLevel, bonus retensi, atau peninjauan kenaikan gaji bertahap bagi karyawan potensial agar lebih kompetitif.

###Program Retensi untuk Karyawan Muda & Masa Kerja Awal (Age, TotalWorkingYears, YearsAtCompany)
- Perkuat program onboarding, mentoring, dan jalur karier (career pathing) yang jelas bagi karyawan usia muda dan karyawan dengan masa kerja awal (1–3 tahun pertama).
- Lakukan stay interview rutin setiap 6 bulan untuk mendeteksi ketidakpuasan terkait JobSatisfaction sebelum berujung pada pengunduran diri.

