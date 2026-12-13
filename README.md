# BMM4111 Makine Öğrenmesi — Dönem Ödevi

**Bir Veri Kümesi, Üç Problem: Sınıflandırma, Regresyon ve Kümeleme**
Balıkesir Üniversitesi, Bilgisayar Mühendisliği Bölümü

[![Colab'da aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Emir785/Makine-renmesi-D-nem-devi/blob/main/diamonds_ml.ipynb)

## Veri kümesi

**Diamonds:** 53.940 yuvarlak kesimli elmasın fiyatı ve fiziksel özellikleri (10 sütun).

- Kaynak (kullanılan dosya): https://github.com/mwaskom/seaborn-data/blob/master/diamonds.csv
- Kaggle kopyası: https://www.kaggle.com/datasets/shivam2503/diamonds
- Depodaki kopya: [`data/diamonds.csv`](data/diamonds.csv)

| Sütun | Anlamı | Tür |
|---|---|---|
| carat | Ağırlık (1 karat = 0,2 g) | sayısal |
| cut | Kesim kalitesi (Fair < Good < Very Good < Premium < Ideal) | kategorik |
| color | Renk (J en kötü … D en iyi) | kategorik |
| clarity | Berraklık (I1 en kötü … IF en iyi) | kategorik |
| depth | Toplam derinlik yüzdesi | sayısal |
| table | Üst yüzey genişlik oranı (%) | sayısal |
| x, y, z | Uzunluk, genişlik, derinlik (mm) | sayısal |
| price | Fiyat (USD) | sayısal |

## Üç problem

| Görev | Hedef | Modeller | Birincil ölçüt |
|---|---|---|---|
| Sınıflandırma | `cut` (5 sınıf) | Baseline (en sık sınıf), Lojistik Regresyon, Random Forest, ANN (MLP) | macro F1 |
| Regresyon | `price` (USD) | Baseline (ortalama), Ridge, Random Forest, ANN (MLP) | RMSE |
| Kümeleme | — (gözetimsiz) | K-Means, k dirsek ve silhouette ile seçildi | silhouette |

Bir görevin hedefi diğer görevlerde özellik olarak kullanılmaz: sınıflandırmada `price`, regresyonda `cut`,
kümelemede ikisi de çıkarılmıştır.

## Deney tasarımı (özet)

- Veri temizliği yalnızca sabit kurallarla yapıldı (boyutu 0 veya > 20 mm olan satırlar ve tekrar eden satırlar silindi).
- Tek bir stratified %80 / %20 eğitim/test bölmesi; sınıflandırma ve regresyon aynı bölmeyi kullanır.
- Ön işleme (`StandardScaler`, `OneHotEncoder`) `Pipeline` içinde, yalnız eğitim verisine fit edilir.
- Model ve hiperparametre seçimi yalnız eğitim kümesinde 5 katlı çapraz doğrulamayla yapılır; test kümesi yalnızca son değerlendirmede kullanılır.
- Tüm rastgele işlemler `SEED = 42` ile sabitlenmiştir.

## Depo yapısı

```
diamonds_ml.ipynb   Tüm çalışma: veri tanıma, sınıflandırma, regresyon, kümeleme, sızıntı denetimi
data/diamonds.csv   Veri kümesi
requirements.txt    Gerekli Python paketleri
```

## Çalıştırma

**Google Colab:** Yukarıdaki "Colab'da aç" düğmesine tıklayın ve `Çalışma zamanı → Tümünü çalıştır` seçin.
Defter veriyi kaynağından kendisi indirir; ek kurulum gerekmez.

**Yerel bilgisayar:**

```bash
git clone https://github.com/Emir785/Makine-renmesi-D-nem-devi.git
cd Makine-renmesi-D-nem-devi
pip install -r requirements.txt
jupyter notebook diamonds_ml.ipynb
```

Ardından `Kernel → Restart & Run All` ile tüm hücreleri çalıştırın.

**Süre:** 20 çekirdekli bir dizüstü bilgisayarda yaklaşık 7 dakika. Ücretsiz Colab (2 çekirdek) daha uzun sürebilir; en uzun adımlar sınıflandırma ve regresyon hiperparametre aramalarıdır.
Defter, son çalıştırmanın tüm çıktı ve grafiklerini içerdiği için sonuçlar çalıştırmadan da GitHub üzerinde görülebilir.

Sonuçların üretildiği ortam: Python 3.10, scikit-learn 1.7.2, pandas 2.3.3, numpy 2.2.6, matplotlib 3.10.7, seaborn 0.13.2.
