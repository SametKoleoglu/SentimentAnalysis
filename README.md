# Metin Verileriyle Duygu Analizi (Sentiment Analysis)

Bu proje, çeşitli sosyal medya platformlarından ve metinlerden toplanan verileri kullanarak duygu analizi gerçekleştirmeyi amaçlamaktadır. Proje kapsamında, metin verileri temizlenmiş, işlenmiş ve ardından farklı makine öğrenmesi modelleri ile sınıflandırılarak en iyi performansı gösteren model eğitilmiştir.

## Projenin Amacı

Projenin temel amacı, verilen bir metnin "Pozitif", "Negatif" veya "Nötr" olarak hangi duygu kategorisine ait olduğunu tahmin eden bir makine öğrenmesi modeli geliştirmektir. Bu model, müşteri geri bildirimleri, sosyal medya yorumları veya ürün incelemeleri gibi metin tabanlı verilerin duygu tonunu otomatik olarak analiz etmek için kullanılabilir.

## Kullanılan Teknolojiler ve Kütüphaneler

Proje, Python programlama dili kullanılarak bir Jupyter Notebook ortamında geliştirilmiştir. Aşağıdaki kütüphanelerden yararlanılmıştır:

- **Veri Manipülasyonu ve Analizi:**
  - `pandas`: Veri setlerini yüklemek ve işlemek için.
  - `numpy`: Sayısal operasyonlar için.
- **Veri Görselleştirme:**
  - `matplotlib` & `seaborn`: Keşifsel Veri Analizi (EDA) aşamasında çeşitli grafikler oluşturmak için.
  - `wordcloud`: Metin verilerindeki en sık geçen kelimeleri görselleştirmek için.
- **Metin İşleme ve Özellik Çıkarımı:**
  - `nltk`: Stopwords (etkisiz kelimeler) gibi doğal dil işleme görevleri için.
  - `re`: Düzenli ifadeler (Regular Expressions) ile metin temizliği için.
  - `sklearn.feature_extraction.text`: `TfidfVectorizer` kullanarak metinleri sayısal vektörlere dönüştürmek için.
- **Makine Öğrenmesi:**
  - `sklearn.model_selection`: Veri setini eğitim ve test olarak ayırmak için.
  - `sklearn.linear_model.LogisticRegression`: Lojistik Regresyon modeli.
  - `sklearn.naive_bayes.MultinomialNB`: Multinomial Naive Bayes modeli.
  - `sklearn.svm.LinearSVC`: Lineer Destek Vektör Sınıflandırıcısı modeli.
  - `sklearn.ensemble.RandomForestClassifier`: Rastgele Orman Sınıflandırıcısı modeli.
- **Model Değerlendirme ve Kaydetme:**
  - `sklearn.metrics`: `accuracy_score`, `confusion_matrix`, `classification_report` gibi metriklerle model performansını ölçmek için.
  - `joblib`: Eğitilmiş modeli ve vektörleştiriciyi kaydetmek için.

## Proje Adımları

Proje aşağıdaki adımlardan oluşmaktadır:

### 1. Veri Yükleme ve Keşifsel Veri Analizi (EDA)

- `sentimentdataset.csv` adlı veri seti `pandas` ile yüklenir.
- Veri setinin genel yapısı, eksik veriler ve sütunların veri tipleri incelenir.
- Duygu (Sentiment), Platform, Ülke gibi kategorik verilerin dağılımı `seaborn` ve `matplotlib` kullanılarak görselleştirilir.
- Beğeni (Likes) ve Retweet sayıları arasındaki ilişki incelenir.
- Saatlere göre duygu trendleri analiz edilir.

### 2. Metin Ön İşleme (Text Preprocessing)

Tahminleme için kullanılacak olan metin verileri, modelin daha iyi öğrenebilmesi için bir temizleme sürecinden geçirilir. Bu süreçte aşağıdaki adımlar uygulanır:
- Tüm metinler küçük harfe çevrilir.
- URL adresleri, kullanıcı etiketleri (`@kullanici`) ve hashtag'ler (`#konu`) metinden kaldırılır.
- Noktalama işaretleri ve harf olmayan karakterler temizlenir.
- NLTK kütüphanesindeki İngilizce "stopwords" (etkisiz kelimeler) listesi kullanılarak metinden bu kelimeler çıkarılır.

### 3. Metin Analizi ve Kelime Bulutları

- Temizlenmiş metinler üzerinden her bir duygu kategorisi için en sık kullanılan kelimeler analiz edilir.
- `wordcloud` kütüphanesi kullanılarak her bir duygu (Pozitif, Negatif, Nötr vb.) için kelime bulutları oluşturulur. Bu, hangi kelimelerin hangi duygularla daha çok ilişkili olduğunu görsel olarak anlamamızı sağlar.

### 4. Özellik Çıkarımı (Feature Engineering)

- Makine öğrenmesi modellerinin metin verileriyle çalışabilmesi için metinler sayısal vektörlere dönüştürülür.
- Bu projede, kelimelerin bir belgedeki ve tüm belgelerdeki önemini tartan `TF-IDF (Term Frequency-Inverse Document Frequency)` tekniği kullanılmıştır. `TfidfVectorizer` ile temizlenmiş metinler TF-IDF matrisine dönüştürülür.

### 5. Model Eğitimi ve Değerlendirme

- Veri seti, eğitim ve test olmak üzere ikiye ayrılır (`%80 eğitim`, `%20 test`).
- Aşağıdaki dört farklı sınıflandırma modeli eğitilir ve performansları karşılaştırılır:
  1.  **Logistic Regression**
  2.  **Multinomial Naive Bayes**
  3.  **Linear SVC**
  4.  **Random Forest Classifier**
- Modellerin performansı, test verisi üzerindeki **doğruluk (accuracy)** skoruna göre değerlendirilir.

### 6. En İyi Modelin Kaydedilmesi

- Değerlendirme sonuçlarına göre en yüksek doğruluk skorunu veren **Linear SVC** modeli ve eğitimde kullanılan `TfidfVectorizer` nesnesi, daha sonra tekrar kullanılmak üzere `joblib` ile kaydedilir. Bu sayede, modelin yeniden eğitilmesine gerek kalmadan tahminleme işlemleri yapılabilir.

## Sonuçlar

En yüksek performansı gösteren **Linear SVC** modeli, projenin nihai modeli olarak seçilmiş ve kaydedilmiştir.

## Proje Nasıl Çalıştırılır?

1.  Bu repoyu klonlayın.
2.  Gerekli kütüphaneleri yükleyin:
    ```bash
    pip install pandas numpy matplotlib seaborn wordcloud scikit-learn nltk joblib
    ```
3.  `train.ipynb` dosyasını bir Jupyter Notebook ortamında açın.
4.  Gerekli veri setinin (`sentimentdataset.csv`) notebook ile aynı dizinde olduğundan emin olun.
5.  Hücreleri sırasıyla çalıştırarak projenin tüm adımlarını takip edebilirsiniz.