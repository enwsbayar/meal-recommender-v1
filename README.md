# 🍽️ Meal Recommender System

Bu proje, kullanıcıların geçmişteki yemek puanlamalarına göre yeni yemekler öneren bir sistemdir. **User-Based Collaborative Filtering** (Kullanıcı Tabanlı İşbirlikçi Filtreleme) algoritması kullanılarak geliştirilmiştir. Veri kaynağı olarak bir Excel dosyası kullanılmaktadır.

## 🚀 Özellikler

- Kullanıcıların geçmiş puanlamalarına göre öneri
- Excel'den veri okuma
- Flask ile basit bir web arayüzü
- Pandas, NumPy ve scikit-learn ile veri işleme

## 🖼️ Örnek Veri Formatı

| user_id | meal_id | rating |
| ------- | ------- | ------ |
| 1       |1        | 5      |
| 2       |2        | 4      |
| 1       |3        | 3      |

## 🛠️ Kurulum

### 1. Repositoyu Klonlayın

```bash
git clone https://github.com/kullaniciadi/meal-recommender.git---
-
cd meal-recommender
```

### 2. Sanal Ortam (İsteğe Bağlı)

```bash
python -m venv venv
source venv/bin/activate  # (Linux/macOS)
venv\Scripts\activate     # (Windows)
```

### 3. Uygulamayı Başlatın

```bash
python foodRecommender.ipynb
```

Tarayıcıda aç: [http://127.0.0.1:5000](http://127.0.0.1:5000)

## 📂 Proje Yapısı

```
meal-recommender/
├── mealRecommender.zip
│  ├── foodRecommender.ipynb
│  └── excelConverter.ipynb
└──── Data/
│     ├── raw_data.csv
│     └── data.xlsx
└──── templates/
│     ├── form.html
│     ├── recommend.html
│     └── result.html
└──── static/
│     ├── style.css
│     ├── result.css
│     └── recommend.css
└── README.md
```
