
# Görev 2 – Yapay Zekânın Hatalarını Bulma

**Kullanılan Veri Seti Aralığı:** 3-5 (Toplam: 250, Gerçek Spam: 50, Gerçek Normal: 200)

Aşağıda yapay zekâ aracının sistem hakkında yaptığı 5 değerlendirme ayrı ayrı incelenmiş, yanlışlar düzeltilmiş ve sayısal olarak kontrol edilebilen ifadeler `3-5` veri seti ile doğrulanmıştır.

---

### 1. İfade: "Toplam e-posta sayısının tamamı doğru sınıflandırılmıştır."
* **Değerlendirme:** **Yanlış**
* **Neden:** Sistemin hem kaçırdığı spam e-postalar (yanlış negatif) hem de yanlışlıkla spam olarak işaretlediği normal e-postalar (yanlış pozitif) bulunmaktadır.
* **Sayısal Doğrulama (3-5 Veri Seti):**
  * Doğru sınıflandırılanlar: `35 (Doğru Spam) + 170 (Doğru Normal) = 205` e-posta (**%82**)
  * Hatalı sınıflandırılanlar: `15 (Kaçırılan Spam) + 30 (Yanlışlıkla Spam İşaretlenen Normal) = 45` e-posta (**%18**)
* **Doğru Hâli:** Toplam 250 e-postanın tamamı değil, yalnızca **205 tanesi (%82)** doğru sınıflandırılmıştır; **45 e-posta (%18)** hatalı sınıflandırılmıştır.

---

### 2. İfade: "Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır."
* **Değerlendirme:** **Yanlış**
* **Neden:** Bu iki oran farklı soruları yanıtlar ve paydaları farklıdır. İlki modelin gerçek spamların ne kadarını yakaladığını (duyarlılık / *recall*), ikincisi ise spam diye işaretlediği mesajların ne kadarının gerçekten spam olduğunu (keskinlik / *precision*) ölçer.
* **Sayısal Doğrulama (3-5 Veri Seti):**
  * Gerçek spamların tespit edilme olasılığı: `35 / 50 = 0,70` (**%70**)
  * Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı: `35 / 65 ≈ 0,5385` (**%53,85**)
  * `%70 ≠ %53,85` olduğu için iki değer aynı değildir.
* **Doğru Hâli:** Gerçek spamların tespit edilme olasılığı ile spam işaretlenen e-postanın gerçekten spam olma olasılığı farklı ölçütlerdir ve her zaman aynı sonucu vermezler.

---

### 3. İfade: "Bir model %95 güven skoru veriyorsa yanlış karar verme ihtimali bulunmaz."
* **Değerlendirme:** **Yanlış**
* **Neden:** Yapay zekâ modelleri kesinlik değil, olasılık üretir. %95 güven skoru, modelin tahminden yüksek oranda emin olduğunu gösterse de istatistiksel olarak hâlâ **%5** hata payı vardır. Ayrıca model yüksek güvenle de yanlış sınıflandırma yapabilir.
* **Sayısal Doğrulama:** Bu ifade veri setinden doğrudan test edilemese de olasılık mantığı gereği `100% - %95 = %5` oranında hata ihtimali her zaman devam eder.
* **Doğru Hâli:** Bir model %95 güven skoru verdiğinde bile yanlış karar verme ihtimali vardır (%5 olasılıkla hata yapabilir); güven skoru kesin doğruluk garantisi değildir.

---

### 4. İfade: "Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi önemsizdir."
* **Değerlendirme:** **Yanlış**
* **Neden:** Yanlış pozitif olarak adlandırılan bu hata, gerçek dünyada ciddi sonuçlar doğurabilir. Bir üniversite ortamında öğrencilerin sınav duyuruları, ödev bildirimleri, staj kabulleri veya resmi yazışmalar spam kutusuna düşerse zamanında fark edilmeyip mağduriyet yaratabilir.
* **Sayısal Doğrulama (3-5 Veri Seti):** Sistem 200 normal e-postanın **30 tanesini (%15)** yanlışlıkla spam olarak işaretlemiştir. Yani yaklaşık her 7 normal e-postadan 1'i kaybolma riski taşır; bu ihmal edilemeyecek kadar yüksek bir orandır.
* **Doğru Hâli:** Normal bir e-postanın yanlışlıkla spam klasörüne gönderilmesi (yanlış pozitif) önemli bilgi kayıplarına yol açabileceği için kritik bir hatadır.

---

### 5. İfade: "Yapay zekâ sistemlerinde insan kontrolüne ihtiyaç yoktur."
* **Değerlendirme:** **Yanlış**
* **Neden:** Yapay zekâ sistemleri yanılabilir ve bağlamı (ironi, yeni dolandırıcılık yöntemleri, alışılmadık ama resmi e-postalar gibi) her zaman doğru yorumlayamaz. Bu nedenle özellikle güven skorunun sınırda kaldığı belirsiz durumlarda insan denetimi gereklidir.
* **Sayısal Doğrulama (3-5 Veri Seti):** Sistemin toplam **45 e-postada (%18)** hata yapmış olması (15 spamı kaçırması ve 30 normal e-postayı spam sayması), tek başına tam otomatik karar verilemeyeceğini gösterir.
* **Doğru Hâli:** Yapay zekâ sistemleri hata yapabildiği için özellikle belirsiz ve kritik kararlarda insan kontrolüne (insan-döngüde yaklaşıma) ihtiyaç vardır.
