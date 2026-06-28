# Brazilian E-Commerce Public Dataset by Olist Analizi

## Proje Ekibi

| Öğrenci No | Ad Soyad |
|---|---|
| 1306230085 | Aleyna Tatar |
| 1306240038 | Oğuzhan Göynük |

---

## Proje Hakkında

Bu proje, Brezilya'nın en büyük e-ticaret platformlarından Olist'e ait gerçek sipariş verileri üzerinde uçtan uca bir veri bilimi iş akışı uygulamaktadır. Veri yükleme, temizleme, keşifsel analiz, görselleştirme ve basit modelleme adımlarını kapsamaktadır.

**Araştırma Soruları:**
1. En çok hangi ürün kategorileri satılmaktadır ve ortalama fiyatları nasıl farklılaşmaktadır?
2. Teslimat süresi müşteri memnuniyetini etkiliyor mu?
3. Hangi eyaletler en yüksek geliri üretmekte ve ödeme davranışları coğrafyaya göre farklılaşmakta mıdır?

---

## Veri Kaynağı ve Lisans

- **Veri Seti:** Brazilian E-Commerce Public Dataset by Olist
- **Kaynak:** Kaggle
- **Bağlantı:** https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
- **Lisans:** CC BY-NC-SA 4.0 (Creative Commons)
- **Kapsam:** 2016-2018 yılları arası ~99.000 sipariş, 9 CSV dosyası

---

## Kullanılan Kütüphaneler

```
pandas         - Veri yükleme, birleştirme ve temizleme
numpy          - Sayısal hesaplamalar
matplotlib     - Grafik oluşturma
seaborn        - İstatistiksel görselleştirme
scipy          - Pearson korelasyon testi
scikit-learn   - Lineer Regresyon modeli
jinja2         - Styled DataFrame görselleştirmesi
```

---

## Projeyi Çalıştırma Talimatları

**Adım 1 — Veri dosyalarını hazırlayın**

Kaggle'dan indirilen tüm CSV dosyalarını notebook ile aynı klasöre koyun:

```
olist_orders_dataset.csv
olist_order_items_dataset.csv
olist_order_payments_dataset.csv
olist_order_reviews_dataset.csv
olist_customers_dataset.csv
olist_products_dataset.csv
olist_sellers_dataset.csv
olist_geolocation_dataset.csv
product_category_name_translation.csv
```

**Adım 2 — Notebook'u açın**

[jupyter.org/try-jupyter/lab](https://jupyter.org/try-jupyter/lab) adresine gidin, dosyaları yükleyin ve `olist_analiz.ipynb` dosyasını açın.

**Adım 3 — Kütüphaneleri kurun**

Notebook'un en üstündeki ilk hücreyi çalıştırın:

```python
import micropip
await micropip.install(['seaborn', 'scikit-learn', 'jinja2'])
```

**Adım 4 — Tüm hücreleri çalıştırın**

Kernel menüsünden **Restart Kernel and Run All Cells** seçeneğini tıklayın.

---

## Dosya Yapısı

```
├── olist_analiz.ipynb       → Ana analiz notebook'u
├── rapor.pdf                → Proje raporu (3-5 sayfa)
├── prompt_gunlugu.docx      → AI prompt geliştirme günlüğü
├── README.md                → Bu dosya
└── *.csv                    → Veri dosyaları (Kaggle'dan indirilmeli)
```
