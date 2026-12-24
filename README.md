

# YZP105 – Uygulamalı Quiz: Akıllı E-Posta Filtreleme ve Karar Analizi

Bu depo, Bartın Üniversitesi – Bartın Meslek Yüksekokulu **YZP105 Yapay Zekâya Giriş** dersi uygulamalı quiz çalışmasını içermektedir.

* **Ders:** YZP105 – Yapay Zekâya Giriş
* **Konu:** Akıllı E-Posta Filtreleme ve Karar Analizi
* **Kullanılan Veri Seti Aralığı:** `3-5` *(Toplam: 250 | Gerçek Spam: 50 | Spam İşaretlenen: 65 | Tespit Edilemeyen Spam: 15)*

*(Gizlilik gereği öğrenci numarasının tamamı paylaşılmamış, yalnızca veri seti aralığı belirtilmiştir.)*

## Depodaki Dosyalar

| Dosya Adı | İlgili Görev | Açıklama |
| :--- | :--- | :--- |
| `README.md` | Genel | Proje özeti, veri seti aralığı ve dosya listesi |
| `veri_analizi.md` | Görev 1 (25 puan) | 4'lü sınıflandırma tablosu ve olasılık hesaplamaları |
| `hata_tespiti.md` | Görev 2 (20 puan) | Yapay zekâ değerlendirmelerindeki hataların tespiti ve sayısal doğrulama |
| `karar_mekanizmasi.md` | Görev 3 (20 puan) | Sistem 1 ve Sistem 2 eşik değerleri ile 6 e-postanın karşılaştırması |
| `prompt_deneyleri.md` | Görev 4 (25 puan) | 3 kurgusal e-posta üzerinde basit, geliştirilmiş ve 3. prompt deneyleri |
| `bireysel_degerlendirme.md` | Görev 5 (10 puan) | Çalışmaya dayalı bireysel değerlendirme yanıtları |

## Kısa Özet Sonuçlar (`3-5` Veri Seti)
* **Doğru tespit edilen spam (TP):** 35
* **Yanlışlıkla spam işaretlenen normal (FP):** 30
* **Doğru sınıflandırılan normal (TN):** 170
* **Tespit edilemeyen gerçek spam (FN):** 15
* **Genel doğruluk oranı:** %82 (205 / 250)
* **Tercih edilen sistem:** Sistem 2 (önemli normal e-postaların kaybolmasını önlemek için)
