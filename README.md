# İstanbul İli Gelen ve Giden Yolcu Sayısı Analizi

Bu proje, 2019 - 2024 yılları arası İstanbul'un havalimanı ve limanlarından gelen ve giden yolcu verilerinin kapsamlı analizini içeren bir veri analizi projesidir.

## Proje Özeti

İstanbul'un stratejik konumu nedeniyle önemli bir ulaşım merkezi olan havalimanları ve limanlarının yolcu trafiğini analiz eden bu çalışma, zaman serisi analizi, görselleştirmeler ve istatistiksel değerlendirmeler sunmaktadır.

## Dosyalar

- `main.ipynb` - Main dosya
- `istanbul-ili-gelen-ve-giden-yolcu-sayisi.csv` - Ham veri seti
- `README.md`

## Analiz İçeriği

### 1. Keşifsel Veri Analizi (EDA)
- Veri yapısı ve kalite kontrolü
- Eksik değer ve duplicate analizi
- Kategorik değişken dağılımları
- Temel istatistiksel özetler

### 2. Feature Engineering
- **Zaman Bazlı Özellikler**: Yıl, ay, gün, hafta, hafta günü
- **Mevsimlik Özelliği**: 4 mevsim kategorisi
- **Giriş Tipi**: Hava/Deniz ayrımı
- **Hafta İçi/Hafta Sonu**: İş günü analizi

### 3. Görselleştirmeler
- **Countplot**: En çok kullanılan liman/havalimanları
- **Pie Chart**: Gelen/giden yolcu oranları
- **Bar Plot**: Aylık ve yıllık trendler
- **Heatmap**: Korelasyon analizi
- **Time Series**: Zaman bazlı değişimler

### 4. Zaman Serisi Analizi
- Aylık toplam yolcu trendleri
- Gelen/giden yolcu karşılaştırması
- Mevsimsel ayrıştırma (Seasonal Decomposition)
- Trend, mevsimsellik ve residual analizi

### 5. İleri Seviye Analizler
- Liman vs Havalimanı karşılaştırmaları
- Mevsimsel yoğunluk analizleri
- Yıllık büyüme trendleri
- Uyruk bazlı dağılım analizleri

## Kullanılan Teknolojiler

```python
# Temel Kütüphaneler
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

# İstatistiksel Analiz
from statsmodels.tsa.seasonal import seasonal_decompose
```

## Gereksinimler

```
pandas>=1.3.0
numpy>=1.21.0
matplotlib>=3.4.0
seaborn>=0.11.0
statsmodels>=0.12.0
```

## Kurulum ve Çalıştırma

1. **Repository'yi klonlayın**
```bash
git clone <repository-url>
cd istanbul-yolcu-analizi
```

2. **Gerekli kütüphaneleri yükleyin**
```bash
pip install pandas numpy matplotlib seaborn statsmodels
```

3. **Jupyter Notebook'u başlatın**
```bash
jupyter notebook main.ipynb
```

4. **Hücreleri sırayla çalıştırın**
   - "Run All" ile tüm analizi çalıştırabilirsiniz
   - Her hücre yaklaşık 1-2 saniye sürer

## Ana Bulgular

### En Popüler Giriş Noktaları
1. **İstanbul Havalimanı** - En yüksek yolcu trafiği
2. **Sabiha Gökçen Havalimanı** - İkinci sırada
3. **Atatürk Havalimanı** - Tarihi dönem verileri

### Mevsimsel Trendler
- **Yaz ayları**: En yoğun dönem (Haziran-Ağustos)
- **Kış ayları**: En düşük trafik (Aralık-Şubat)
- **Bahar/Sonbahar**: Orta seviye yoğunluk

### Uyruk Dağılımı
- Türk vatandaşları: Dominant grup
- Yabancı uyruklular: Belirgin mevsimsel değişim

### Yıllık Büyüme
- Sürekli artan trend (pandemi öncesi)
- Havalimanı trafiği > Liman trafiği
- İstanbul Havalimanı'nın etkisi belirgin

## Veri Seti Hakkında

**Kaynak**: [Ulusal Akıllı Şehir Açık Veri Platformu](https://ulasav.csb.gov.tr/dataset/34-istanbul-ili-gelen-ve-giden-yolcu-sayisi)

**Özellikler**:
- **tarih**: Giriş/çıkış tarihi
- **yolcu_turu**: Gelen/Giden yolcu
- **uyruk**: Yolcu uyruğu
- **cikis_turu**: Çıkış türü
- **liman_sinir_kapisi**: Giriş noktası
- **ziyaretci_sayisi**: Yolcu sayısı

## Örnek Görselleştirmeler

### Aylık Gelen - Giden Yolcu Sayısı
![Aylık Gelen - Giden Yolcu Sayısı](images/aylikgelengiden.png)

### Limanlara Göre Yıl Bazlı Ortalama Ziyaretçi
![Limanlara Göre Yıl Bazlı Ortalama Ziyaretçi](images/limanlaragoreyillikortalama.png)

### Zaman Serisi ve Trend Bileşen
![Zaman Serisi ve Trend Bileşen](images/orjinalzamanserisi_trendbilesen.png)

### Liman Bazında Toplam Ziyaretçi
![Liman Bazında Toplam Ziyaretçi](images/liman_toplam_ziyaretci.png)

## Metodoloji

1. **Veri Temizleme**: Eksik değer kontrolü, tarih formatı düzeltme
2. **Feature Engineering**: Zaman bazlı değişkenler oluşturma
3. **Keşifsel Analiz**: Dağılımlar ve temel istatistikler
4. **Görselleştirme**: Matplotlib/Seaborn ile 15+ grafik
5. **Zaman Serisi**: Statsmodels ile trend analizi
6. **Karşılaştırmalı Analiz**: Kategorisel gruplandırmalar

# İstanbul İli Gelen ve Giden Yolcu Sayısı — Veri Analizi

Kısa açıklama
----------------
Bu depo İstanbul iline ilişkin gelen ve giden yolcu sayılarını içeren açık veri seti üzerinde yürütülen kapsamlı bir veri analizi çalışması içerir. Analiz, keşifsel veri analizi (EDA), özellik mühendisliği, güçlü görselleştirmeler ve zaman serisi ayrıştırmasını kapsar.

Özet
-----
İstanbul'un liman ve havalimanlarından gelen/giden yolcu trafiğinin yıllık, aylık ve mevsimsel değişimini analiz eder. Ayrıca liman/havalimanı, yolcu türü ve uyruk bazlı karşılaştırmalar içerir.

Dosya Yapısı
------------
- `main.ipynb` — Ana analiz notebook'u
- `istanbul-ili-gelen-ve-giden-yolcu-sayisi.csv` — Ham veri
- `README.md` — Bu dosya

Veri Hakkında
--------------
Kaynak: Ulusal Akıllı Şehir Açık Veri Platformu (Açık veri)

Önemli sütunlar:
- `tarih` — Tarih (datetime)
- `yolcu_turu` — "Gelen Yolcu" veya "Giden Yolcu"
- `uyruk` — Yolcunun uyruk bilgisi
- `cikis_turu` — Çıkış türü
- `liman_sinir_kapisi` — Liman veya Havalimanı adı
- `ziyaretci_sayisi` — Yolcu sayısı (int)

Analiz Akışı (Notebook içinde)
--------------------------------
1. Kurulum & kütüphane importları
2. Veri yükleme ve temel EDA (head, info, describe, isnull, duplicated)
3. Kategorik değişken incelemeleri (unique ve frekanslar)
4. Feature engineering (yıl/ay/gün/hafta/mevsim, giris_tipi, hafta_ici_mi)
5. Görselleştirmeler (liman dağılımı, aylık/yıllık trendler, mevsim grafikleri vb.)
6. Zaman serisi analizi (aylık toplam, seasonal_decompose)

Ana Bulgular
--------------------
- İstanbul Havalimanı ve Sabiha Gökçen en yoğun giriş noktalarıdır.
- Karaköy limanı 2021 sonrası trafik oldukça yoğunlaşmış.
- Yaz ayları (Haziran-Ağustos) en yoğun dönemdir; kış ayları görece daha sakindir.
- Havalimanı trafiği genel olarak liman trafiğinden yüksektir.
