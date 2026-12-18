# Laporan Project Attrition Rate Jaya Jaya Maju

## Business Understanding
Jaya Jaya Maju merupakan salah satu perusahaan multinasional yang telah berdiri sejak tahun 2000 dan memiliki lebih dari 1.000 karyawan yang tersebar di seluruh penjuru negeri. Meskipun perusahaan berkembang pesat, departemen sumber daya manusia (HR) menghadapi tantangan serius terkait tingginya tingkat keluar-masuk karyawan (employee attrition rate), yang pada data berlabel tercatat mencapai 16,9%. Tingginya angka attrition ini berdampak langsung pada peningkatan biaya rekrutmen, hilangnya talenta berpengalaman, dan menurunnya produktivitas tim.

Permasalahan Bisnis   
1. Bagaimana cara mengidentifikasi faktor-faktor utama yang paling berpengaruh terhadap keputusan karyawan untuk keluar (attrition) di Jaya Jaya Maju?
2. Departemen, peran pekerjaan (JobRole), dan kondisi kerja mana yang memiliki tingkat attrition tertinggi sehingga perlu menjadi prioritas intervensi HR?
3. Bagaimana cara membangun model machine learning yang mampu memprediksi risiko attrition karyawan secara akurat agar tim HR dapat mengambil langkah pencegahan lebih awal?
4. Bagaimana cara menyajikan insight dan metrik attrition dalam sebuah business dashboard interaktif agar mudah dipantau dan dianalisis oleh pemangku kepentingan HR?

Cakupan Proyek
- Exploratory Data Analysis (EDA): Melakukan agregasi data terlebih dahulu sebelum visualisasi untuk menganalisis tingkat attrition berdasarkan variabel utama (OverTime, Department, MaritalStatus, BusinessTravel, dan JobRole).
- Data Preprocessing & Feature Engineering: Membersihkan kolom yang tidak relevan/konstan, menyimpan dataset bersih untuk kebutuhan dashboard (jaya_jaya_maju_clean_dashboard.csv), serta membagi data (train_test_split dengan stratify=y) di awal sebelum imputation, scaling, dan one-hot encoding menggunakan ColumnTransformer dan Pipeline guna mencegah data leakage.
- Modeling & Evaluation: Melatih dan membandingkan dua model klasifikasi, yaitu Logistic Regression (baseline yang mudah diinterpretasi) dan Random Forest Classifier (non-linear & ekstraksi feature importance), serta mengekspor 10 faktor pendorong utama (jaya_jaya_maju_top10_factors.csv).
- Business Dashboard: Membangun dashboard interaktif menggunakan Looker Studio yang menampilkan KPI utama, Top 10 Faktor Pendorong Attrition, dan Attrition Rate per JobRole dengan fitur cross-filtering.

## Persiapan
### Sumber Data
- Dataset karyawan Jaya Jaya Maju (employee_data.csv)

| Jumlah baris     |  Jumlah kolom    |    
|------------------|------------------|        
|      1.470       |       35         | 

### TIPE DATA & MISSING VALUES###
| No. | Variabel | Tipe Data | Non-Null | Missing | Missing (%) |
|:---:|---|:---:|---:|---:|---:|
| 1 | EmployeeId | int64 | 1.470 | 0 | 0,00 |
| 2 | Age | int64 | 1.470 | 0 | 0,00 |
| 3 | Attrition | float64 | 1.058 | 412 | 28,03 |
| 4 | BusinessTravel | object | 1.470 | 0 | 0,00 |
| 5 | DailyRate | int64 | 1.470 | 0 | 0,00 |
| 6 | Department | object | 1.470 | 0 | 0,00 |
| 7 | DistanceFromHome | int64 | 1.470 | 0 | 0,00 |
| 8 | Education | int64 | 1.470 | 0 | 0,00 |
| 9 | EducationField | object | 1.470 | 0 | 0,00 |
| 10 | EmployeeCount | int64 | 1.470 | 0 | 0,00 |
| 11 | EnvironmentSatisfaction | int64 | 1.470 | 0 | 0,00 |
| 12 | Gender | object | 1.470 | 0 | 0,00 |
| 13 | HourlyRate | int64 | 1.470 | 0 | 0,00 |
| 14 | JobInvolvement | int64 | 1.470 | 0 | 0,00 |
| 15 | JobLevel | int64 | 1.470 | 0 | 0,00 |
| 16 | JobRole | object | 1.470 | 0 | 0,00 |
| 17 | JobSatisfaction | int64 | 1.470 | 0 | 0,00 |
| 18 | MaritalStatus | object | 1.470 | 0 | 0,00 |
| 19 | MonthlyIncome | int64 | 1.470 | 0 | 0,00 |
| 20 | MonthlyRate | int64 | 1.470 | 0 | 0,00 |
| 21 | NumCompaniesWorked | int64 | 1.470 | 0 | 0,00 |
| 22 | Over18 | object | 1.470 | 0 | 0,00 |
| 23 | OverTime | object | 1.470 | 0 | 0,00 |
| 24 | PercentSalaryHike | int64 | 1.470 | 0 | 0,00 |
| 25 | PerformanceRating | int64 | 1.470 | 0 | 0,00 |
| 26 | RelationshipSatisfaction | int64 | 1.470 | 0 | 0,00 |
| 27 | StandardHours | int64 | 1.470 | 0 | 0,00 |
| 28 | StockOptionLevel | int64 | 1.470 | 0 | 0,00 |
| 29 | TotalWorkingYears | int64 | 1.470 | 0 | 0,00 |
| 30 | TrainingTimesLastYear | int64 | 1.470 | 0 | 0,00 |
| 31 | WorkLifeBalance | int64 | 1.470 | 0 | 0,00 |
| 32 | YearsAtCompany | int64 | 1.470 | 0 | 0,00 |
| 33 | YearsInCurrentRole | int64 | 1.470 | 0 | 0,00 |
| 34 | YearsSinceLastPromotion | int64 | 1.470 | 0 | 0,00 |
| 35 | YearsWithCurrManager | int64 | 1.470 | 0 | 0,00 |

- Dataset turunan hasil preprocessing untuk kebutuhan dashboard:
  - jaya_jaya_maju_clean_dashboard.csv (data karyawan bersih tanpa encoding/scaling, dilengkapi kolom Status_Karyawan untuk filter dan agregasi interaktif di Looker Studio).
  - jaya_jaya_maju_top10_factors.csv (peringkat 10 fitur paling berpengaruh berdasarkan feature importance model Random Forest).

## Setuo Environment
Proyek ini dikembangkan menggunakan Google Colab (Python 3). Untuk menjalankan notebook secara lokal, menggunakan perintah berikut:

## Buat virtual environment (opsional)
### python -m venv venv
### source venv/bin/activate  (macOS/Linux)
### venv\Scripts\activate   (Windows)

## Install library yang dibutuhkan
### pip install pandas numpy matplotlib seaborn scikit-learn

Jalankan notebook dari awal hingga akhir (urutan: Load Data → EDA Berbasis Agregasi → Preprocessing & Pipeline → Modeling & Evaluasi → Ekspor CSV untuk Looker Studio).

## Business Dashboard

Business dashboard interaktif dibangun menggunakan Looker Studio agar tim HR dapat memantau kondisi attrition secara mandiri tanpa harus membaca kode.

Link Dashboard: https://datastudio.google.com/reporting/e732cbcf-2ebc-4703-9636-380a32e41ceb

## Komponen Utama Dashboard
- KPI Scorecards: Menampilkan Total Karyawan, Total Karyawan Keluar (Attrition = 1), Attrition Rate (%), serta rata-rata metrik kunci seperti pendapatan bulanan/masa kerja.
- Attrition Rate per JobRole (Interaktif): Grafik batang horizontal dari jaya_jaya_maju_clean_dashboard.csv dengan fitur cross-filtering dan drill-down.
- Top 10 Faktor Pendorong Attrition: Grafik batang horizontal dari jaya_jaya_maju_top10_factors.csv yang menunjukkan persentase kontribusi relatif tiap fitur berdasarkan model Random Forest.

## Evaluasi Model
Dua model dilatih menggunakan Pipeline bebas data leakage (dengan class_weight="balanced" untuk menangani ketidakseimbangan kelas attrition) dan dievaluasi pada data uji:

| Model  |Accuracy  | Precision  | Recall  | F1-Score  | ROC-AUC  |
| Logistic Regression  | 0.7358  | 0.3649  | 0.7500  | 0.4909  | 0.8127   |
| Random Forest  | 0.8679  | 0.7857  | 0.3056  | 0.4400  | 0.7972  |

### Insight
- Logistic Regression unggul dalam mendeteksi karyawan yang benar-benar berisiko keluar (Recall 0.7500), serta memiliki F1-Score (0.4909) dan ROC-AUC (0.8127) tertinggi. Model ini cocok untuk skenario early warning HR di mana biaya melewatkan karyawan yang akan resign (false negative) lebih tinggi daripada menindaklanjuti peringatan keliru (false positive).
- Random Forest unggul pada Accuracy (0.8679) dan Precision (0.7857) sehingga prediksi positifnya sangat tajam, tetapi Recall-nya rendah (0.3056). Model ini tetap sangat berguna untuk melihat kontribusi non-linear (feature importance).

## Conclusion
- Tingkat Attrition Peran Pekerjaan: Berdasarkan agregasi EDA terhadap rata-rata attrition perusahaan (16,9%), peran pekerjaan dengan tingkat attrition tertinggi adalah Sales Representative (43,1%), diikuti oleh Laboratory Technician (26,1%), dan Human Resources (20,0%). Sebaliknya, level pimpinan seperti Research Director (3,2%), Manager (6,3%), dan Manufacturing Director (6,5%) memiliki tingkat retensi yang sangat baik.
- Pendekatan Bebas Data Leakage: Pemisahan train-test split sebelum imputation, scaling, dan encoding di dalam Pipeline menghasilkan evaluasi model yang valid dan realistis untuk implementasi bisnis.
- Model Terbaik untuk Retensi HR: Untuk tujuan deteksi dini karyawan berisiko resign, Logistic Regression lebih direkomendasikan karena mampu menangkap 75% kasus attrition (Recall = 0.7500, ROC-AUC = 0.8127), sementara Random Forest melengkapi analisis dengan daftar Top 10 fitur paling berpengaruh untuk visualisasi di dashboard.


## Rekomendasi Action Items
Untuk menekan angka attrition dari 16,92% ke level yang lebih sehat, berikut beberapa action items berbasis data yang dapat diterapkan oleh Jaya Jaya Maju:

### Pengendalian Beban Lembur (OverTime) & Peningkatan Work-Life Balance
- Lakukan audit beban kerja pada tim atau JobRole dengan jam lembur tertinggi.
- Terapkan batas maksimal lembur bulanan, redistribusi tugas antar anggota tim, atau penambahan tenaga kerja pada divisi yang mengalami bottleneck.
- Sediakan opsi kompensasi waktu istirahat (time-off in lieu) bagi karyawan yang terpaksa lembur pada proyek kritis.

### Evaluasi Struktur Kompensasi & Insentif (MonthlyIncome & StockOptionLevel)
- Lakukan benchmarking gaji secara berkala terhadap standar pasar industri edutech, terutama bagi peran dengan tingkat attrition tinggi dan karyawan berkinerja baik.
- Pertimbangkan perluasan skema insentif jangka panjang seperti StockOptionLevel, bonus retensi, atau peninjauan kenaikan gaji bertahap bagi karyawan potensial agar lebih kompetitif.

### Program Retensi untuk Karyawan Muda & Masa Kerja Awal (Age, TotalWorkingYears, YearsAtCompany)
- Perkuat program onboarding, mentoring, dan jalur karier (career pathing) yang jelas bagi karyawan usia muda dan karyawan dengan masa kerja awal (1–3 tahun pertama).
- Lakukan stay interview rutin setiap 6 bulan untuk mendeteksi ketidakpuasan terkait JobSatisfaction sebelum berujung pada pengunduran diri.

