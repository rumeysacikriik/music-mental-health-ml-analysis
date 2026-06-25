# music_mental_health_ml_analysis

Bireylerin müzik dinleme alışkanlıkları ile ruh sağlığı parametreleri (anksiyete, depresyon, uykusuzluk ve stres seviyeleri) arasındaki ilişkileri veri madenciliği ve makine öğrenmesi teknikleriyle inceleyen bir Veri Bilimi projesidir.

## Projenin Amacı ve Konusu
Bu projede, "Music & Mental Health Survey" veri seti üzerinde çalışılarak müzik türleri, dinleme sıklıkları ve enstrüman çalma gibi alışkanlıkların bireylerin psikolojik durumları üzerindeki etkileri analiz edilmiştir. Proje; karmaşık veri kümelerinden anlamlı içgörüler çıkarmak, korelasyonları tespit etmek ve makine öğrenmesi modelleriyle stres/ruh hali tahmini yürütmek amacıyla kurgulanmıştır.

---

## Teknik Altyapı & Veri Bilimi İş Akışı
Proje, Python ekosistemindeki güçlü veri bilimi kütüphaneleri (Pandas, NumPy, Scikit-Learn, Seaborn ve Matplotlib) kullanılarak Google Colab ortamında geliştirilmiştir:

* **Keşifçi Veri Analizi (EDA):** Veri setindeki demografik dağılımlar, müzik dinleme süreleri ve ruh sağlığı skorları arasındaki ilişkiler istatistiksel yöntemlerle incelenmiştir.
* **Veri Temizleme & Önişleme (Data Preprocessing):** Eksik verilerin (Missing Values) analizi yapılmış, kategorik değişkenler makine öğrenmesi modellerinin işleyebileceği formata (Label Encoding / One-Hot Encoding) dönüştürülmüştür.
* **Özellik Mühendisliği (Feature Engineering):** Dinlenen müzik türlerinin ağırlıkları ve bireylerin bildirdiği anksiyete, depresyon, uykusuzluk ve OCD (Obsesif Kompulsif Bozukluk) seviyeleri arasındaki korelasyon matrisleri çıkarılmıştır.
* **Veri Görselleştirme:** Elde edilen istatistiksel çıktılar, müzik türlerinin stres üzerindeki etkisini ve dağılımlarını açıkça ortaya koyan heatmap (korelasyon matrisi), barplot ve dağılım grafikleriyle görselleştirilmiştir.
* **Modelleme & Sınıflandırma:** Bireylerin alışkanlıklarına göre stres veya ruh hali durumlarını tahmin etmek amacıyla denetimli öğrenme (Supervised Learning) algoritmaları uygulanmış ve model performansları metriklerle (Accuracy, F1-Score) değerlendirilmiştir.

---

## Analiz Çıktıları & Öne Çıkan Bulgular
* Belirli müzik türlerinin (Örn: Klasik müzik, Lo-Fi) anksiyete ve stres seviyelerini düşürme yönünde pozitif korelasyona sahip olduğu gözlemlenmiştir.
* Günlük müzik dinleme süresi ile uykusuzluk/stres seviyeleri arasındaki doğrusal ve döngüsel ilişkiler grafiklerle raporlanmıştır.
