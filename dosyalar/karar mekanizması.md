
# Görev 3 – Karar Mekanizması Tasarlama

Bu görevde yapay zekâ sisteminin ürettiği güven skorlarına göre iki farklı karar mekanizması tasarlanmış ve verilen 6 e-posta bu iki sisteme göre karşılaştırılmıştır.

## Verilen E-posta Güven Skorları

| E-posta | Spam Skoru |
| :---: | :---: |
| A | %98 |
| B | %85 |
| C | %67 |
| D | %52 |
| E | %29 |
| F | %8 |

---

## 1. Karar Aralıklarının Belirlenmesi

### Sistem 1: Daha fazla spam mesajı engellemeyi amaçlayan sistem
Bu sistemde spam yakalama oranı (duyarlılık) önceliklidir. Bu yüzden spam eşik değeri daha düşük tutulmuştur:
* **Spam:** `%70 – %100`
* **İnsan Kontrolü:** `%30 – %69`
* **Normal E-posta:** `%0 – %29`

### Sistem 2: Normal mesajların yanlışlıkla engellenmesini azaltmayı amaçlayan sistem
Bu sistemde önemli normal e-postaların kaybolmaması (düşük yanlış pozitif) önceliklidir. Bu yüzden yalnızca çok yüksek skorlu e-postalar doğrudan spam kabul edilir; sınırda kalanlar insan kontrolüne gönderilir:
* **Spam:** `%90 – %100`
* **İnsan Kontrolü:** `%50 – %89`
* **Normal E-posta:** `%0 – %49`

---

## 2. Altı E-postanın Karşılaştırmalı Tablosu

| E-posta | Spam Skoru | Sistem 1 Sonucu (Spam Odaklı) | Sistem 2 Sonucu (Güvenlik Odaklı) |
| :---: | :---: | :---: | :---: |
| **A** | %98 | Spam | Spam |
| **B** | %85 | Spam | İnsan Kontrolü |
| **C** | %67 | İnsan Kontrolü | İnsan Kontrolü |
| **D** | %52 | İnsan Kontrolü | İnsan Kontrolü |
| **E** | %29 | Normal E-posta | Normal E-posta |
| **F** | %8 | Normal E-posta | Normal E-posta |

---

## 3. Hangi Sistem Tercih Edilmeli ve Neden?

Bir üniversite ortamında **Sistem 2**'yi tercih ederim.

**Nedenleri:**
1. **Önemli mesajların kaybolma riskini azaltır:** Üniversitede sınav duyuruları, ödev bildirimleri, staj kabulleri veya resmi yazışmaların yanlışlıkla spam klasörüne düşmesi ciddi mağduriyet yaratabilir.
2. **Sınırda kalan e-postaları insana bırakır:** Örneğin **B e-postası (%85)** Sistem 1'de doğrudan spam sayılırken, Sistem 2'de insan kontrolüne gönderilir. %15 hâlâ azımsanmayacak bir hata payı olduğu için bu yaklaşım daha güvenlidir.
3. **Veri setiyle uyum:** Görev 1'deki analizde (`3-5` veri seti) sistem zaten 200 normal e-postadan 30'unu (**%15**) yanlışlıkla spam olarak işaretlemiştir. Bu nedenle spam eşiğini daha düşük tutan Sistem 1 yerine, yanlış pozitifleri azaltan Sistem 2 daha mantıklı bir tercihtir.
