
# Görev 1 – Veri Analizi ve Olasılık

**Kullanılan Veri Seti Aralığı:** 3-5

## Verilen Bilgiler
- Toplam e-posta sayısı: **250**
- Gerçek spam sayısı: **50**
- Sistem tarafından spam olarak işaretlenen e-posta sayısı: **65**
- Tespit edilemeyen gerçek spam sayısı: **15**

## 1. Sınıflandırma Sayılarının Hesaplanması
- **Doğru tespit edilen spam (TP):** 50 - 15 = **35**
- **Yanlışlıkla spam olarak işaretlenen normal (FP):** 65 - 35 = **30**
- **Gerçek normal e-posta sayısı:** 250 - 50 = **200**
- **Doğru sınıflandırılan normal (TN):** 200 - 30 = **170**
- **Tespit edilemeyen gerçek spam (FN):** **15**

*(Kontrol: 35 + 15 + 30 + 170 = 250)*

## 2. Sınıflandırma Sonuçları Tablosu

| Gerçek Durum \ Sistem Tahmini | Spam Olarak İşaretlendi | Normal Olarak İşaretlendi | Toplam |
| :--- | :---: | :---: | :---: |
| **Gerçek Spam** | 35 (Doğru Tespit) | 15 (Tespit Edilemeyen) | 50 |
| **Gerçek Normal** | 30 (Yanlışlıkla Spam) | 170 (Doğru Sınıflandırılan) | 200 |
| **Toplam** | 65 | 185 | 250 |

## 3. Olasılık Hesaplamaları

### a) Bir e-postanın gerçekten spam olma olasılığı
- Formül: Gerçek Spam / Toplam E-posta
- İşlem: 50 / 250 = 0,20 = **%20**

### b) Gerçek bir spam e-postanın sistem tarafından tespit edilme olasılığı
- Formül: Doğru Tespit Edilen Spam / Gerçek Spam
- İşlem: 35 / 50 = 0,70 = **%70**

### c) Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı
- Formül: Doğru Tespit Edilen Spam / Spam Olarak İşaretlenen Toplam
- İşlem: 35 / 65 ≈ 0,5385 = **%53,85**

### d) Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı
- Formül: Yanlışlıkla Spam İşaretlenen Normal / Gerçek Normal E-posta
- İşlem: 30 / 200 = 0,15 = **%15**
