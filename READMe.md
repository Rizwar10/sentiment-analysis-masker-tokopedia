# 🧬 Analisis Sentimen Ulasan Masker Kesehatan di Tokopedia
Analisis sentimen ulasan produk masker kesehatan menggunakan metode Naive Bayes untuk membantu pemahaman perilaku konsumen dan peningkatan kualitas produk.

## 📊 Konten Analisis
Proyek ini mencakup:
- EDA (Exploratory Data Analysis) untuk memahami distribusi sentimen
- Visualisasi wordcloud untuk identifikasi tema ulasan
- Implementasi model Naive Bayes dengan hyperparameter tuning
- Evaluasi performa model dan interpretasi hasil

## 🛠️ Teknologi yang Digunakan
- Python 3.11.2
- Pandas untuk manipulasi data
- Scikit-learn untuk modeling (Naive Bayes, TF-IDF)
- Matplotlib & Seaborn untuk visualisasi
- WordCloud untuk analisis teks

## 📂 Struktur Proyek
```
project/
├── data/
│ └── tokped_text.xlsx # Dataset ulasan (tersedia di Kaggle)
├── notebooks/
│ └── sentiment_analysis_masker.ipynb # Notebook utama
├── README.md # Dokumentasi proyek
└── .gitignore # File ignore Git
```

## 🔧 Persyaratan Sistem
- Python 3.7+
- Library utama:
```
pandas>=1.0.0
numpy>=1.18.0
matplotlib>=3.2.0
seaborn>=0.10.0
scikit-learn>=0.24.0
wordcloud>=1.8.1
```

## 🚀 Cara Penggunaan
1. Siapkan environment Python
2. Install dependensi: `pip install -r requirements.txt`
3. Jalankan notebook: `jupyter notebook notebooks/sentiment_analysis_masker.ipynb`

## 📈 Hasil Utama
- Model Naive Bayes mencapai akurasi 86%
- Temuan utama: mayoritas ulasan positif, dengan fokus pada kualitas produk dan pengiriman
- Rekomendasi: Perbaikan desain masker dan kemasan untuk meningkatkan kepuasan pelanggan

---
*Catatan: Dataset ulasan masker kesehatan di Tokopedia diambil dari Kaggle dan hanya untuk keperluan analisis.*