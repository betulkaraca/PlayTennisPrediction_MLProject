# 🎾 PlayTennisPrediction_MLProject

## 🇹🇷 Proje Açıklaması

Bu proje, ID3 algoritmasını kullanarak bir karar ağacı (decision tree) oluşturur ve hava durumu verilerine göre "Play Tennis" (tenis oynanır mı?) sorusuna yanıt vermeyi amaçlar.

### 📂 Kullanılan Veriler
Veri seti `PlayTennis.csv` dosyasında yer alır ve aşağıdaki sütunları içerir:
- `Outlook` (Hava durumu)
- `Temperature` (Sıcaklık)
- `Humidity` (Nem)
- `Wind` (Rüzgar)
- `Play Tennis` (Hedef etiket - Evet/Hayır)

### ⚙️ Kullanılan Yöntem
- ID3 (Iterative Dichotomiser 3) algoritması
- Entropy ve Information Gain hesaplamaları
- Karar ağacı oluşturma (recursive)
- Test verileriyle doğruluk (accuracy) ölçümü

### 🚀 Nasıl Kullanılır
1. Gerekli paketleri yükleyin:
    ```bash
    pip install pandas numpy
    ```
2. `PlayTennis.csv` ve Python dosyasını aynı klasöre yerleştirin.
3. Kodu çalıştırın. Otomatik olarak karar ağacını oluşturur ve test seti ile başarı oranını hesaplar.

---

## EN Project Description

This project builds a decision tree using the ID3 algorithm to predict whether to "Play Tennis" based on weather conditions.

### 📂 Dataset
The dataset is stored in `PlayTennis.csv` and contains:
- `Outlook`
- `Temperature`
- `Humidity`
- `Wind`
- `Play Tennis` (Target label - Yes/No)

### ⚙️ Methodology
- ID3 algorithm implementation
- Entropy & Information Gain calculations
- Recursive tree building
- Accuracy evaluation using test data

### 🚀 How to Run
1. Install dependencies:
    ```bash
    pip install pandas numpy
    ```
2. Place the dataset and Python script in the same directory.
3. Run the script. It will build the tree and print the accuracy on test data.

---

## 🧠 Notlar / Notes

- Kod Python 3 ile uyumludur.
- Eğitim ve test veri dosyaları `.csv` formatındadır.
- Geliştirmeye açıktır: ağaç görselleştirme, pruning, GUI gibi.
