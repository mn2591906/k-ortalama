# Wholesale Customers - K-Means Müşteri Segmentasyonu

Bu proje, UCI Machine Learning Repository'deki Wholesale Customers veri setini kullanarak 440 müşterinin yıllık harcama davranışlarını K-Means kümeleme ile segmentlere ayırır.

## İçindekiler

- [Proje Amacı](#proje-amacı)
- [Veri Seti ve Kaynak](#veri-seti-ve-kaynak)
- [Yöntem](#yöntem)
- [Keşifçi Veri Analizi](#keşifçi-veri-analizi)
- [Model ve Sonuçlar](#model-ve-sonuçlar)
- [Veri Sızıntısı Kontrolleri](#veri-sızıntısı-kontrolleri)
- [Kurulum ve Çalıştırma](#kurulum-ve-çalıştırma)
- [GitHub Dosya Yapısı](#github-dosya-yapısı)
- [Sınırlamalar](#sınırlamalar)
- [Kaynaklar](#kaynaklar)

## Proje Amacı

Toptan müşterilerin Fresh, Milk, Grocery, Frozen, Detergents_Paper ve Delicassen kategorilerindeki yıllık harcamalarını benzerliklerine göre gruplamak ve sonuçları pazarlama veya stok planlaması açısından yorumlanabilir müşteri segmentleri olarak sunmak amaçlanmıştır.

Veri setinde gerçek küme/sınıf etiketi bulunmadığından bu bir gözetimsiz kümeleme problemidir. Accuracy/F1 yalnızca kümeleme etiketi kontrolü için ikinci aşamada kullanılmıştır; ana kümeleme başarısı Silhouette, Davies-Bouldin ve Calinski-Harabasz metrikleriyle değerlendirilmiştir.

## Veri Seti ve Kaynak

- **Kaynak:** [UCI Machine Learning Repository - Wholesale customers](https://archive.ics.uci.edu/dataset/292/wholesale+customers)
- **Ham veri:** [Wholesale customers data CSV](https://archive.ics.uci.edu/ml/machine-learning-databases/00292/Wholesale%20customers%20data.csv)
- **Boyut:** 440 satır, 8 sütun
- **Eksik değer:** Yok
- **Yinelenen satır:** Yok

| Sütun | Açıklama |
|---|---|
| Channel | Müşterinin kanalı (Horeca/Retail gösterge kodu) |
| Region | Müşterinin bölgesi |
| Fresh | Fresh ürünlere yıllık harcama |
| Milk | Milk ürünlerine yıllık harcama |
| Grocery | Grocery ürünlerine yıllık harcama |
| Frozen | Frozen ürünlere yıllık harcama |
| Detergents_Paper | Temizlik kağıt ürünlerine yıllık harcama |
| Delicassen | Delicassen ürünlerine yıllık harcama |

Channel ve Region kümeleme özelliklerinden çıkarılmış; altı harcama sütunu model girdisi olarak kullanılmıştır.

## Yöntem

1. Boyut, veri tipi, eksik değer ve özet istatistikler incelenmiştir.
2. Veriler kümeleme özelliklerine göre ayrılmış; 308 satırlık eğitim ve 132 satırlık holdout kümesi oluşturulmuştur.
3. Aykırı değer ve sağa çarpık dağılım etkisini azaltmak için `log1p` dönüşümü uygulanmıştır.
4. Ölçekleme eğitim kümesine fit edilmiştir.
5. `k=2..8` için K-Means (`k-means++`, `n_init=20`, `max_iter=300`) çalıştırılmıştır.
6. Küme sayısı Elbow ve Silhouette birlikte incelenerek seçilmiştir.
7. Nihai model eğitim ve holdout kümesi üzerinde değerlendirilmiştir.
8. Küme sonuçlarının gözetimli olarak yeniden tahmini için Logistic Regression ek kontrolü yapılmıştır.

## Keşifçi Veri Analizi

### Veri önizleme

![Veri seti önizleme](images/dataset_preview.png)

### Korelasyon ısı haritası

![Korelasyon ısı haritası](images/correlation_heatmap.png)

### Harcama dağılımları

![Harcama histogramları](images/histograms.png)

### Değişken ilişkileri

![Pairplot](images/pairplot.png)

### Log dönüşümlü kutu grafikleri

![Kutu grafikleri](images/boxplots.png)

Korelasyon ısı haritası Grocery ile Detergents_Paper arasında güçlü ilişki olabileceğini; histogramlar ve pairplot ise harcama dağılımlarının sağa çarpık olabildiğini ve aykırı büyük harcamalı müşteriler bulunduğunu göstermektedir.

## Model ve Sonuçlar

### Küme sayısı

![Elbow ve Silhouette](images/elbow_silhouette.png)

Eğitim kümesinde test edilen k değerleri için Silhouette skorları:

| k | Silhouette |
|---:|---:|
| 2 | 0.3008 |
| 3 | 0.2704 |
| 4 | 0.2057 |
| 5 | 0.2001 |
| 6 | 0.1967 |
| 7 | 0.1968 |
| 8 | 0.1858 |

Bu çalışmada otomatik seçim Silhouette açısından en yüksek değer olan **k=2** sonucunu vermiştir. Elbow eğrisindeki kırılma ve iş yorumlanabilirliği birlikte incelenmeli; bu notebook'taki otomatik seçim tek başına nihai iş kararı olarak kabul edilmemelidir.

### Küme görselleştirmesi

![PCA küme görselleştirmesi](images/cluster_visualization.png)

### Küme bazında harcama payları

![Küme harcama payları](images/cluster_spending_shares.png)

Detaylı küme merkezleri ve müşteri sayıları notebookta hesaplanmaktadır. Küme isimlendirmesi varsayımsal yapılmalı ve gerçek müşteri grupları olarak sunulmamalıdır.

### Kümeleme metrikleri

Notebookta eğitim ve holdout kümeleri için Silhouette, Davies-Bouldin ve Calinski-Harabasz raporlanır:

- **Silhouette:** yakın kümeler içi benzerlik ve kümeler arası ayrımı değerlendirir; daha yüksek iyidir.
- **Davies-Bouldin:** kümeler arası ayrımın tersine ve küme içi yayılmaya göre değerlendirme yapar; daha düşük iyidir.
- **Calinski-Harabasz:** küme içi yayılımın küme arası ayrımla oranı olarak yorumlanır; daha yüksek iyidir.

### Gözetimli kontrol aşaması

K-Means küme etiketleri Logistic Regression için hedef olarak kullanılmıştır.

- **Accuracy:** 0.9785
- **Weighted F1:** 0.9784

![Confusion Matrix](images/confusion_matrix.png)

Bu metrikler Kümeleme “doğruluğu” değildir; kümeleme tarafından üretilmiş etiketlerin ikinci model tarafından ne kadar yeniden öğrenildiğini ölçer.

## Veri Sızıntısı Kontrolleri

- Holdout kümesi ölçekleme/model seçiminden önce ayrılmıştır.
- `StandardScaler`, yalnızca eğitim kümesine fit edilmiştir.
- Küme sayısı yalnızca eğitim kümesi üzerinde seçilmiştir.
- Holdout kümesine nihai model değerlendirmesinde uygulanmıştır.
- Gözetimli kontrol aşamasında sınıf dağılımını koruyacak şekilde stratified train/test split kullanılmıştır.

## Kurulum ve Çalıştırma

Windows PowerShell örneği:

```powershell
cd C:\Users\EXCALIBUR\Desktop\k-ortalama
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m ipykernel install --user --name kortalama
jupyter notebook kmeans_customer_segmentation.ipynb
```

Notebook `Path.cwd()` ile proje klasöründen veri ve görselleri bulur; terminali proje klasöründe açarak çalıştırın.

## GitHub Dosya Yapısı

```text
k-ortalama/
├── data/
│   └── wholesale_customers.csv
├── images/
│   ├── dataset_preview.png
│   ├── correlation_heatmap.png
│   ├── histograms.png
│   ├── pairplot.png
│   ├── boxplots.png
│   ├── elbow_silhouette.png
│   ├── cluster_visualization.png
│   ├── cluster_spending_shares.png
│   └── confusion_matrix.png
├── kmeans_customer_segmentation.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## Sınırlamalar

- Veri setinde gerçek küme etiketi bulunmadığı için dış doğrulama mümkün değildir.
- Müşteri davranışı tek bir veri kesitiyle modellenmiştir.
- Küme merkezi adları iş varsayımlarına dayanmaktadır.
- Büyük harcamalı aykırı müşteriler ve lojistik/log dönüşümü sonuçları etkileyebilir.
- Channel ve Region kümeleme dışında tutulmuştur.

## Kaynaklar

- UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/292/wholesale+customers
- Scikit-learn K-Means: https://scikit-learn.org/stable/modules/clustering.html
- Scikit-learn clustering metrics: https://scikit-learn.org/stable/modules/clustering.html#clustering-performance-evaluation
- Pexels: https://www.pexels.com/
- Unsplash: https://unsplash.com/

Bu README'deki bilimsel görseller analizden üretilmiştir. Ticari lisanslı web görselleri kullanılmamıştır.
