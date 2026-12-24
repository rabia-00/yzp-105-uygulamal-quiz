
# Görev 5 – Bireysel Değerlendirme

**Kullanılan Veri Seti Aralığı:** 3-5

---

### 1. Hesaplamalar sırasında hangi sonuca ulaşmak sizi şaşırttı?
Görev 1'deki hesaplamalarda beni en çok **spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığının (%53,85)** bu kadar düşük çıkması şaşırttı. Sistem gerçek spamların **%70'ini** (35/50) yakalayabiliyorken, spam kutusuna gönderdiği toplam 65 mesajın neredeyse yarısı (**30 tanesi**) aslında normal e-postaydı. Yani 200 normal e-postanın **%15'inin** yanlışlıkla spam sayılması, beklediğimden çok daha yüksek bir hata oranı oldu.

---

### 2. Yapay zekânın ürettiği hangi cevabı yetersiz buldunuz?
* **Görev 2'de:** Yapay zekâ aracının *"Gerçek spamların tespit edilme olasılığı ile spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı her zaman aynıdır"* değerlendirmesini hatalı ve yetersiz buldum; kendi veri setimde bu iki oran **%70** ve **%53,85** olarak birbirinden tamamen farklı çıktı.
* **Görev 4'te:** Basit prompt (`Prompt 1`) kullandığımda belirsiz e-postaya (`E-posta 3`) hiçbir gerekçe sunmadan doğrudan **"Büyük ihtimalle spam"** yanıtını vermesi yetersizdi. Bu yaklaşım, gerçek bir öğrenci etkinliği veya burs duyurusunun yanlışlıkla engellenmesine yol açabilirdi.

---

### 3. İnsan kontrolünün gerekli olduğu bir durum belirleyiniz.
* **Görev 3'te** `B e-postası` (%85 spam skoru) buna net bir örnektir. Sistem 1 bu mesajı doğrudan spam sayıp engellerken, Sistem 2'de %50–%89 aralığına girdiği için **insan kontrolüne** bırakılır.
* **Görev 4'te** ise kurumsal olmayan bir alan adından gelen ama kredi kartı/şifre istemeyen `E-posta 3` (ücretsiz sertifika programı duyurusu) gibi sınırda kalan mesajlar, otomatik silinmeden önce mutlaka insan tarafından kontrol edilmelidir.

---

### 4. Sistemi geliştirme imkânınız olsaydı ilk olarak neyi değiştirirdiniz?
İlk olarak **karar eşik değerlerini ve belirsiz mesaj akışını** değiştirirdim. `3-5` veri setinde 30 normal e-postanın yanlışlıkla spam olarak işaretlenmesi (%15), önemli üniversite duyurularının kaybolması açısından ciddi bir risk. Bu nedenle Görev 3'teki **Sistem 2** yapısına geçip spam eşiğini **%90**'a çıkarır, **%50–%89** arasındaki e-postaları doğrudan engellemek yerine insan kontrolüne yönlendirirdim. Ardından prompt tasarımını `Prompt 3`'teki gibi hem gerçeklik hem risk işaretlerini listeleyen bir yapıya çevirirdim.
