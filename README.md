# 👁️ OpenCV ile Bilgisayarlı Görü Uygulamaları

Bu depo, **IYC Tech Workshop - Bilgisayarlı Görü** eğitimi kapsamında Python ve OpenCV kütüphanesi kullanılarak geliştirilen temel ve orta seviye görüntü işleme uygulamalarını içermektedir.

## 📂 Proje İçeriği

* **`_1_Ders.py` (Temel Görüntü Okuma, Çizim ve Boyut Analizi):** Görsel okuma (`cv2.imread`), dosya bulunamadığında NumPy ile boş tuval oluşturup geometrik şekiller (`cv2.rectangle`, `cv2.circle`) çizme ve görselin yükseklik, genişlik, kanal (`shape`) bilgilerini elde etme uygulaması.
* **`_2_Ders.py` (Fonksiyonel Yapı ve Canlı Kamera Akışı):** Görüntü okuma ve canlı kamera yakalama (`cv2.VideoCapture`) işlemlerini modüler fonksiyonlar halinde düzenler; kamera karesini yeniden boyutlandırma (`resize`) ve yatay aynalama (`flip`) uygular.
* **`_3_Ders.py` (ROI, Döndürme ve Dijital Zoom):** Görüntü üzerinde İlgi Alanı (ROI) seçimi, seçili alana Gaussian Blur uygulama, `warpAffine` ile görüntü döndürme ve merkez odaklı 2x dijital yakınlaştırma işlemlerini 2x2 karşılaştırma panelinde sunar.
* **`_4_Ders.py` (Piksel Aritmetiği ve Canlı Filigran):** NumPy taşma (overflow) davranışı ile `cv2.add` doygunluk farkını gösterir. Kamera görüntüsü üzerine gerçek zamanlı yarı saydam filigran ekler; klavye kısayolları ile canlı parlaklık, saydamlık ayarı ve kare yakalama (`ciktilar/`) imkanı sağlar.
* **`_5_Ders.py` (Gerçek Zamanlı Kenar Tespiti ve Video Kaydı):** Kamera akışından Canny algoritması ile gerçek zamanlı kenar tespiti yapar, tespit edilen kenarları yeşil renkte görüntüye bindirir ve "REC" göstergesiyle `.mp4` formatında video kaydı alır.

## ⚙️ Kurulum ve Çalıştırma

Gerekli kütüphaneleri yükleyin:

```bash
pip install opencv-python numpy
