# İmeceDev · İş Analizi Portföyü

**Gamze Tunç · 2 Aralık 2026**

İmeceDev, Türk bağımsız geliştiricilerin Google Play kapalı testi için birbirinin uygulamasını test ettiği bir dayanışma platformudur ([proje deposu](https://github.com/Tunc-Gamze/imecedev)). Geliştiriciler ve uygulaması olmayan destekçiler "halka" adı verilen gruplarda toplanır. Halka hazır olduğunda herkes aynı 14 günü birlikte geçirir.

Bu çalışma, ürün geliştirildikten sonra yapılan geriye dönük bir iş analizidir. İhtiyaç, kendi oyunlarımızı Google Play'de yayımlamaya çalışırken aniden ortaya çıktı. Bu yüzden analiz, geliştirme öncesinde hazırlanan ürün dokümanı ile kodun, veritabanı kurallarının ve testlerin incelenmesine dayanır. Ürün canlıdadır ama ilk gerçek halka henüz 14 günü tamamlamadı. Başarı ölçütleri ve test senaryoları bu ilk halkadan önce tanımlandı. Projede ürün sahibi ve iş analisti rollerini üstlendim. Geliştirme yapay zekâ destekli araçlarla yapıldı.

> **Bu dokümanın odak noktası:** Dışarıdan gelen tek bir kural (Google Play'in 12 kişi / 14 gün şartı), ürünün içinde nasıl bir başlangıç kararına, katılım kuralına ve istisna akışına dönüştü?

---

## 01 Problem ve Hedef

**Dış koşul.** Google Play, 13 Kasım 2023'ten sonra açılan kişisel geliştirici hesaplarından bir şart istiyor. Uygulama üretime çıkmadan önce, en az 12 test kullanıcısının son 14 gün boyunca kapalı teste kesintisiz kayıtlı kalması gerekiyor. Kurum hesapları bu şarttan muaf.

**Problem.** Bağımsız bir geliştirici için 12 test kullanıcısı bulmak başlı başına zor. Çevresinde yeterince Android kullanıcısı olmayan geliştirici, Reddit'te ve Türk forumlarında dağınık ilanlarla kişileri tek tek toplamaya çalışıyor. Geliştiricileri ve test etmek isteyen gönüllüleri bir araya getiren Türkçe bir yer yok. Ücretli "onay garantili" servisler hız sağlıyor ama gerçek kullanıcı geri bildirimi vermiyor. Kişiler bulunduktan sonra da bir dış bağımlılık kalıyor: Google'da 14 gün kesintisiz kalmak gerekiyor ve 12 kişiden biri bile ayrılırsa süre boşa gidiyor.

**Vizyon.** İmeceDev, oyun ve uygulama geliştiricileri ile gönüllü test kullanıcılarını aynı yerde toplayan, Türkçe ve ücretsiz bir topluluk sunar. Geliştiriciler karşılıklılık ilkesiyle birbirini test eder, gönüllüler destekçi olarak katılır. Her halka herkesin 14 gününü aynı anda başlatır ve doğrulanamayan hiçbir bilgiyi doğrulanmış gibi göstermez.

### Paydaşlar

| Paydaş | Beklenti | Kaygı | Yaklaşım |
| --- | --- | --- | --- |
| Geliştirici (kişisel Play hesabı) | 12+ kişiyi hızlı bulmak, 14 günü sorunsuz bitirmek | 10. günde birinin ayrılıp sürenin boşa gitmesi | Yakından yönet: tasarımın merkezinde |
| Destekçi (uygulaması olmayan test eden) | Yeni uygulamaları erken denemek, katkısının görünmesi | Zararlı uygulama, kişisel verisinin yayılması | Yakından yönet: halkaların dolması destekçilere bağlı. Katılım kolay, e-postası yalnızca ilgili geliştiriciye görünür |
| Yönetici / moderatör | Az zamanla güvenli bir topluluk | Sahte katılım, şikâyet yükü, kural dışı çıkışlar | Yakından yönet: istisna kararları ona gelir |
| Google Play | Gerçek kullanım ve kalite | Sahte test çiftlikleri | Memnun tut: kural kısıt olarak ele alınır ve parametre olarak tutulur, ürün ilkeleri politikaya uyumludur |
| Türk geliştirici toplulukları (forumlar, Reddit) | Ortak sorunun yapılandırılmış bir çözümü | Reklam ve spam | Bilgilendir: ilk halkalar bu topluluklardan toplanır |

```mermaid
quadrantChart
    title Paydaş etki / ilgi haritası
    x-axis Düşük ilgi --> Yüksek ilgi
    y-axis Düşük etki --> Yüksek etki
    quadrant-1 Yakından yönet
    quadrant-2 Memnun tut
    quadrant-3 İzle
    quadrant-4 Bilgilendir
    Geliştirici: [0.88, 0.82]
    Yönetici: [0.72, 0.9]
    Google Play: [0.2, 0.95]
    Destekçi: [0.66, 0.6]
    Topluluklar: [0.55, 0.22]
```

### Hedefler ve Temel Varsayımlar

| Kod | Hedef | Ölçüt |
| --- | --- | --- |
| H1 | Test kullanıcısı bulmayı kolaylaştırmak | Halkanın hazır olma süresi (medyan) |
| H2 | 14 günün 12+ kişiyle tamamlanması | 12'nin altına düşmeden biten halkaların oranı |
| H3 | Gerçek kullanım ve faydalı geri bildirim | Üye başına gönderilen geri bildirim aşaması, "faydalı" bulunma oranı |
| H4 | Güvenin korunması | Doğrulanmış gibi gösterilen beyan sayısı (hedef: 0), onaylanan şikâyet oranı |

> **V1:** Geliştiriciler, kendi uygulamaları da test edildiği sürece 14 gün halkada kalır. Platform Google tarafında ayrılmayı engelleyemediği için ürün bu varsayıma dayanır.
> **V2:** Halkaların dolmasına yetecek kadar talep vardır. Kullanıcı görüşmesi yapılamadığı için bu varsayım ilk halkalarda ölçülecek.

---

## 02 AS-IS / TO-BE

Aynı örnek iki kez çizildi: ilk uygulamasını yayımlamak isteyen, kişisel Play hesabı olan bir geliştirici.

### AS-IS: Dağınık ilanlarla test kullanıcısı toplamak

```mermaid
flowchart TD
    subgraph G["Geliştirici"]
        A([Kapalı test hazır]) --> B[Forum ve Reddit'e ilan ver]
        B --> C[Gelen e-postaları tek tek Play Console listesine ekle]
        C --> D[Katılım bağlantısını herkese ayrı ayrı gönder]
        D --> E{12 kişi oldu mu?}
        E -- Hayır --> B
        E -- Evet --> F[14 gün bekle]
        F --> H{Kimse ayrıldı mı?}
        H -- "Bilinmiyor, takip yok" --> I[Play Console'da sayıya bak]
        I --> J{Sayı 12'nin altında mı?}
        J -- Evet --> K[Yeni kişi bul, süre baştan başlar]
        K --> B
        J -- Hayır --> L([Üretim erişimine başvur])
    end
    subgraph T["Test kullanıcısı"]
        M[İlana yanıt ver] --> N[Katılım bağlantısına tıkla]
        N --> O[Uygulamayı indir]
        O --> P[Birkaç gün sonra unut ya da sil]
    end
    B -.-> M
    D -.-> N
```

### TO-BE: Halka ile aynı 14 günü birlikte geçirmek

```mermaid
flowchart TD
    subgraph U["Üye (geliştirici ya da destekçi)"]
        A([Google ile giriş]) --> B[Profil: cihaz, test hesabı, 18+ ve KVKK onayı]
        B --> C[Açık bir halka seç]
        C --> D[Taahhüdü onayla ve katıl]
        D --> K[Kontrol listesi: gruba katıl, katılımı onayla, Play'den indir]
        K --> L[1., 7. ve 14. gün geri bildirim]
        L --> M([14 gün tamamlandı])
    end
    subgraph P["Platform"]
        D --> E{Her uygulamanın 14 test kullanıcısı var mı?}
        E -- Hayır --> F[Toplanmaya devam, hedef tarih haftalık ertelenir]
        E -- Evet --> G[Halka hazır: ertesi gün başlar]
        G --> H[Katılım kapanır]
        H --> I[Halka başladı bildirimi ve günlük e-posta özeti]
        I --> K
    end
    subgraph D2["Uygulama sahibi"]
        K --> N[Test edeni Play Console listesinde gördüğünü onaylar]
        L --> O[Geri bildirimi faydalı / faydasız olarak değerlendirir]
    end
```

### Aksaklıklar ve TO-BE'deki Karşılıkları

| Aksaklık (AS-IS) | TO-BE'deki karşılığı |
| --- | --- |
| Test kullanıcıları tek tek, dağınık ilanlarla toplanıyor | Herkes herkesi test eder. Bir halkaya katılmak, halkadaki tüm uygulamalara test kullanıcısı olmak demektir |
| Herkesin 14 günü farklı günde başlıyor, karşılıklılık sıralı ve kırılgan | Halka hazır olunca herkesin 14 günü aynı gün başlar |
| 12 kişiyle başlanıyor, tek bir ayrılma süreyi sıfırlıyor | Halka uygulama başına 14 kişiyle başlar. 2 kişilik tampon ayrılmalara karşı pay bırakır |
| Kimin kaldığı bilinmiyor | Kontrol listesi adımları zaman damgasıyla kaydedilir, geliştirici onayı ayrıca gösterilir |
| Test kullanıcısı birkaç gün sonra uygulamayı unutuyor | 1., 7. ve 14. gün geri bildirim aşamaları ve günlük e-posta özeti |
| Ayrılma sessizce oluyor | Test sürerken "ayrıl" yerine çıkış talebi vardır. Talep, sayıyı 12'nin altına düşürecekse yöneticiye gider |

---

## 03 Gereksinimler

Gereksinimler dört katmanda yazıldı ve izlenebilirlik matrisiyle birbirine bağlandı. İş gereksinimi (BR) "ne ve neden", sistem gereksinimi (FR/NFR) "sistem nasıl davranmalı", user story (US) "kim için, hangi değerle" sorusunu cevaplar.

```mermaid
flowchart LR
    P["Problem<br/>7 problem"] --> BR["İş gereksinimi<br/>BR-1…BR-7"] --> SR["Sistem gereksinimi<br/>FR-01…FR-14 · NFR-01…NFR-07"] --> US["User story<br/>US-1…US-8"] --> UAT["Kabul testi<br/>UAT-01…UAT-12"]
    P2["Tek ayrılma süreyi sıfırlıyor"] --> BR2["BR-3 · Halka tamponla başlar,<br/>ayrılma kontrollüdür"] --> SR2["FR-06, FR-08, FR-09"] --> US2["US-4"] --> UAT2["UAT-05…08"]
```

**Şema nasıl okunur?** Üst satır her katmanda kaç kayıt olduğunu, alt satır tek bir örneğin izini gösterir. "Tek ayrılma süreyi sıfırlıyor" aksaklığı BR-3'e, oradan halka başlama ve çıkış kurallarına (FR-06, FR-08, FR-09), çıkış talebi hikâyesine (US-4) ve onu doğrulayan kabul testlerine bağlanır.

### İzlenebilirlik Matrisi (RTM)

| Problem | İş gereksinimi (BR) | Sistem gereksinimi | Hikâye | Test |
| --- | --- | --- | --- | --- |
| Test kullanıcısı dağınık ilanlarla toplanıyor | BR-1 · Üyeler bir halkada toplanır, herkes herkesi test eder | FR-03, FR-04, FR-05 | US-1, US-2 | UAT-01, 02 |
| 14 günler farklı günlerde başlıyor | BR-2 · Halka hazır olunca herkesin 14 günü aynı gün başlar | FR-06, FR-07 | US-3 | UAT-03, 04 |
| Tek ayrılma süreyi sıfırlıyor | BR-3 · Halka tamponla başlar, ayrılma kontrollüdür | FR-06, FR-08, FR-09 | US-4 | UAT-05–08 |
| Kimin kaldığı bilinmiyor | BR-4 · Katılım adımları kaydedilir, kaynağı etiketlenir | FR-10, NFR-07 | US-5 | UAT-09 |
| Test kullanıcısı uygulamayı unutuyor | BR-5 · Gerçek kullanım teşvik edilir ve görünür olur | FR-11, FR-12, FR-13 | US-6, US-7 | UAT-10, 11 |
| Sahte katılım ve zararlı uygulama riski | BR-6 · Topluluk güvenli ve dürüst tutulur | FR-01, FR-02, FR-14, NFR-03 | US-8 | UAT-12 |
| Kişisel verinin yayılması | BR-7 · Veri yalnızca gereken kişiye görünür, KVKK haklarına uyulur | NFR-03, NFR-04 | — | RLS testleri |

### Sistem Gereksinimleri

| Kod | Tür | Gereksinim |
| --- | --- | --- |
| FR-01 | Fonksiyonel | Giriş yalnızca Google ile yapılır. Halkaya katılmadan önce profil, 18 yaş beyanı ve KVKK onayı tamamlanır |
| FR-02 | Fonksiyonel | Uygulama bağlantısı olarak yalnızca `play.google.com` ve `groups.google.com` kabul edilir, APK bağlantısı reddedilir |
| FR-03 | Fonksiyonel | Kullanıcı halkaya uygulamasıyla (geliştirici) ya da uygulamasız (destekçi) katılabilir |
| FR-04 | Fonksiyonel | Bir uygulama aynı anda yalnızca bir halkada olabilir. Kullanıcı en fazla 5 uygulama ekleyebilir |
| FR-05 | Fonksiyonel | Uygulama başına test kullanıcısı sayısı = (halkadaki uygulama sayısı − 1) + destekçi sayısı |
| FR-06 | Fonksiyonel | Halkadaki her uygulama 14 test kullanıcısına ulaştığı gün halka hazır olur ve ertesi gün başlar. Hazırlık gününde koşul bozulursa hazır durumu geri alınır |
| FR-07 | Fonksiyonel | Koşul sağlanmazsa hedef başlangıç tarihi haftalık ertelenir |
| FR-08 | Fonksiyonel | Halka başladıktan sonra ya da uygulama başına 16 test kullanıcısına ulaşınca katılım kapanır |
| FR-09 | Fonksiyonel | Test sürerken ayrılma, çıkış talebi olarak işlenir (bkz. iş kuralları) |
| FR-10 | Fonksiyonel | Kontrol listesi (gruba katıl, katılımı onayla, indir) sırayla işaretlenir. Her adım zaman damgasıyla kaydedilir |
| FR-11 | Fonksiyonel | Geri bildirim üç aşamalıdır (1., 7., 14. gün). Her aşama kendi gününden 17. güne kadar açık kalır |
| FR-12 | Fonksiyonel | Uygulama sahibi geri bildirimi "faydalı / faydasız" olarak değerlendirir |
| FR-13 | Fonksiyonel | Uygulama içi bildirimler ve kullanıcının açıp kapatabildiği günlük e-posta özeti gönderilir |
| FR-14 | Fonksiyonel | Kullanıcılar uygulama, kullanıcı ve geri bildirim şikâyet edebilir. Şikâyetler yönetici kuyruğuna düşer |
| NFR-01 | Kullanılabilirlik | Arayüz Türkçe. Mobil öncelikli, 360 px genişlikte tek elle kullanılabilir, dokunma hedefi en az 44 px |
| NFR-02 | Maliyet | MVP'de aylık sabit maliyet sıfır. Ücretli servis ürün sahibinin onayı olmadan açılmaz |
| NFR-03 | Güvenlik | Her tabloda satır düzeyi güvenlik (RLS) açıktır. Her politika otomatik testle doğrulanır |
| NFR-04 | Gizlilik / KVKK | Aydınlatma metni, verilerimi indir ve hesap silme. Veri AB bölgesinde (Frankfurt) tutulur |
| NFR-05 | Dürüstlük | Her durum üç etiketten biriyle gösterilir: beyan, geliştirici onayı, platform kaydı. "Google tarafından doğrulandı" etiketi yoktur |
| NFR-06 | Uyarlanabilirlik | Google'ın kuralı değişebileceği için halka boyutu ve süre veritabanında parametre olarak tutulur |
| NFR-07 | Denetlenebilirlik | Katılım adımları silinmeyen olay kaydı olarak saklanır |

### İş Kuralları

Bu vakanın merkezindeki kurallar, Google'ın 12 kişi / 14 gün şartından türetildi.

| Kod | Kural | Gerekçe |
| --- | --- | --- |
| İK-1 | Halka, her uygulama 14 test kullanıcısına ulaştığında **ertesi gün** başlar | Google 12 ister. Aradaki 2 kişi, test sırasındaki ayrılmalara karşı tampondur. Ertesi gün kuralı, son katılanlara kurulum için zaman tanır |
| İK-2 | Test başladıktan sonra **yeni katılım yoktur** | Google'da her kişinin 14 günü kendi katıldığı gün başlar. Ortada katılan biri, halka bittiğinde kendi 14 gününü tamamlamamış olur ve yarıda kalır. Halkanın ortak 14 gününe de katkı sağlamaz |
| İK-3 | Test sürerken ayrılma, kalan her uygulamada en az 12 test kullanıcısı bırakıyorsa **hemen onaylanır** | Tampon bunun için vardır. Kişiyi gereksiz yere bekletmemek gerekir |
| İK-4 | Ayrılma bir uygulamayı 12'nin altına düşürecekse talep **yöneticiye gider** | Platform Google tarafında ayrılmayı engelleyemez. Karar, durumu bilen bir insana bırakıldı |
| İK-5 | Yönetici talebi reddedebilir ya da zorunlu durum (telefon bozuldu vb.) olarak onaylayabilir | Gerçek zorunluluklar kuralın dışında tutulmalı |
| İK-6 | Katılırken üye taahhüt onaylar: "Halka başladıktan sonra, yerim doldurulmadan ayrılmayacağım" | Yaptırım gücü olmadığı için kural taahhüt ve karşılıklılık üzerine kuruldu |
| İK-7 | Sona kadar kalmamak güvenilirlik puanını düşürür. Halka başlamadan ayrılmak puanı etkilemez | Yaptırım yerine görünür bir itibar. Puan diğer üyeler tarafından görülür |
| İK-8 | Uygulaması olmayan biri destekçi olarak katılabilir ve halkadaki tüm uygulamaları test eder | Ana hedef test kullanıcısını kolay bulmak (18 Kasım kararı) |

```mermaid
flowchart TD
    A([Üye test sürerken ayrılmak istiyor]) --> B{Ayrılınca her uygulamada<br/>en az 12 kişi kalıyor mu?}
    B -- Evet --> C[Çıkış hemen onaylanır]
    B -- Hayır --> D[Durum: çıkış talebi<br/>Üye sayılmaya devam eder]
    D --> E{Yönetici kararı}
    E -- Reddet --> F[Üye halkada kalır]
    E -- Zorunlu durum olarak onayla --> G[Çıkış onaylanır,<br/>bir uygulama 12'nin altına düşer]
    C --> H[Güvenilirlik puanında<br/>tamamlanmayan halka]
    G --> H
```

> **Hesap nasıl yapılıyor?** Halkada herkes herkesi test ettiği için bir uygulamanın test kullanıcısı sayısı, aktif üye sayısının bir eksiğidir (uygulamanın sahibi kendini saymaz). Ayrılan kişiyle birlikte bu sayı iki eksilir. Sistem bu yüzden "aktif üye − 2 ≥ 12" koşuluna bakar. 15 üyeli bir halkada iki kişi sorunsuz ayrılabilir, üçüncüsünün talebi yöneticiye gider.

### Örnek: US-4 · Test Sürerken Ayrılma

> Halka üyesi olarak, test sürerken ayrılmam gerekirse bunu platformdan bildirmek istiyorum. Böylece ayrılmam diğer üyelerin 14 gününü boşa çıkarmasın ve durumum yöneticiye görünsün.

| Ön koşul (Given) | Eylem (When) | Sonuç (Then) |
| --- | --- | --- |
| Halka aktif, 15 üye var | Bir üye ayrılır | Çıkış hemen onaylanır, her uygulamada 13 test kullanıcısı kalır |
| Halka aktif, 13 üye var | Bir üye ayrılmak ister | Üye çıkış talebi durumuna geçer, sayılmaya devam eder, talep yönetici kuyruğuna düşer |
| Bekleyen çıkış talebi var | Yönetici zorunlu durum işaretlemeden onaylamaya çalışır | İşlem reddedilir: "Bu çıkış bir uygulamayı 12 test kullanıcısının altına düşürür" |
| Halka henüz başlamadı | Üye ayrılır | Kaydı silinir, hazır olma koşulu yeniden hesaplanır, puanı etkilenmez |

Dört kriterden üçü mutlu yolu değil, ters giden durumları test eder.

### Diğer Hikâyeler

| Kod | Hikâye (özet) | Öncelik |
| --- | --- | --- |
| US-1 | Geliştirici, Play kapalı test bağlantısıyla uygulamasını ekler | Must |
| US-2 | Uygulaması olmayan biri destekçi olarak halkaya katılır | Must |
| US-3 | Üye, halkanın ne zaman başlayacağını ve kaç kişi eksik olduğunu görür | Must |
| US-5 | Test eden kontrol listesini adım adım tamamlar, uygulama sahibi onaylar | Must |
| US-6 | Test eden 1., 7. ve 14. gün geri bildirimini gönderir | Must |
| US-7 | Uygulama sahibi geri bildirimi faydalı / faydasız olarak değerlendirir | Must |
| US-8 | Kullanıcı kural dışı bir uygulamayı ya da kişiyi şikâyet eder | Must |

---

## 04 Backlog

MVP, bir halkanın 14 günü 12+ test kullanıcısıyla tamamlayabildiğini ve her üyenin kullanılabilir geri bildirim aldığını kanıtlayan en küçük sürümdür. Bu hedefe hizmet etmeyen her şey sonraki sürüme bırakıldı.

| Öncelik | Kapsam | Durum |
| --- | --- | --- |
| Must | Google ile giriş, profil ve cihaz; uygulama ekleme; halka oluşturma ve katılma; hazır olunca başlama; kontrol listesi ve üç etiket; 3 aşamalı geri bildirim; çıkış talebi; şikâyet ve yönetici paneli; KVKK akışları ve hesap silme | Yapıldı |
| Must (18 Kasım'da eklendi) | Destekçi katılımı | Yapıldı |
| Should | Güvenilirlik puanı, uygulama içi bildirimler, e-posta özeti | Yapıldı |
| Should | Web push bildirimi, yedek üye havuzu, Google başvurusu için hazırlık raporu, harici test kullanıcısı beyanı | Ertelendi |
| Could | Rozetler, liderlik tablosu | Ertelendi |
| Won't (bu sürüm) | Yapay zekâ özeti, yerel Android uygulaması, iOS, ödeme | Kapsam dışı |

```mermaid
quadrantChart
    title Değer / efor matrisi
    x-axis Düşük efor --> Yüksek efor
    y-axis Düşük değer --> Yüksek değer
    quadrant-1 Planla
    quadrant-2 Hemen yap
    quadrant-3 Bekleyebilir
    quadrant-4 Kaçın
    Halka ve başlama kuralı: [0.55, 0.95]
    Çıkış talebi: [0.35, 0.85]
    Destekçi: [0.25, 0.8]
    Geri bildirim: [0.5, 0.75]
    Güvenilirlik puanı: [0.4, 0.55]
    E-posta özeti: [0.16, 0.6]
    Hazırlık raporu: [0.75, 0.6]
    Yedek havuzu: [0.6, 0.3]
    Web push: [0.65, 0.35]
    Rozetler: [0.45, 0.15]
```

**Yerel Android uygulaması neden yok?** Kendi uygulamamız da aynı 12 kişi / 14 gün kuralına takılırdı. Mobil uyumlu bir web uygulaması bu döngüyü kırıyor.

**Yedek havuzu neden ertelendi?** İK-2'ye göre test başladıktan sonra kimse katılamıyor. Sonradan gelen bir yedek de 14 gününü tamamlayamıyor. Tampon, yedek üyeden daha etkili bir güvence. Bu karar 06'daki bir tutarsızlığı da ortaya çıkardı.

**Geliştirme akışı.** Her iş ayrı bir dalda yapıldı, PR açıldı ve CI yeşil olmadan birleştirilmedi.

| Sprint | Çıktı |
| --- | --- |
| S1 | İskelet, Google girişi, profil, RLS ve CI |
| S2 | Uygulamalar, halkalar, katılım kontrol listesi |
| S3a–3e | Destekçiler ve hazır olunca başlama, katılımın kapanması, geri bildirim, çıkış talepleri ve şikâyetler, güvenilirlik puanı |
| S4a–4b | Uygulama içi bildirimler, e-posta özeti |
| S5 | Yayına hazırlık: koşullar, aydınlatma metni, hata sayfaları, hesap silme |

**Kapsam dışı:** Play Console verisine erişim (API buna izin vermiyor), Play kimlik bilgisi saklama, puan veya yorum karşılığı test, test kullanıcısı satışı.

---

## 05 Sistem Mimarisi

```mermaid
flowchart LR
    U["Kullanıcı<br/>mobil tarayıcı"] --> W["Next.js web uygulaması<br/>Vercel · Frankfurt"]
    W --> AU["Supabase Auth<br/>Google ile giriş"]
    W --> DB[("PostgreSQL<br/>RLS + veritabanı fonksiyonları")]
    CR["Günlük zamanlanmış iş"] --> W
    W --> SM["Gmail SMTP<br/>e-posta özeti"]
    U -. "kendisi katılır" .-> GP["Google Play<br/>kapalı test"]
    W -. "veri alışverişi yok" .- GP
```

Kritik kurallar (hazır olma, katılımın kapanması, çıkış kontrolü, puan) uygulama kodunda değil, veritabanı fonksiyonlarında çalışır. Böylece arayüzden gelen hatalı bir istek kuralı delemez.

### Karar Gerekçeleri

| Karar | Gerekçe | Ödünleşim |
| --- | --- | --- |
| Mobil uyumlu web uygulaması | Kurulum gerektirmez, bir bağlantıyla açılır. Kendi uygulamamız 12 / 14 kuralına takılmaz | İşletim sistemi düzeyinde anında bildirim yok |
| Next.js + Supabase (PostgreSQL) | Halka, üye ve katılım ilişkisel veri. Ücretsiz katman, standart ve taşınabilir PostgreSQL | Supabase'e bağımlılık |
| Kurallar veritabanı fonksiyonlarında | Tek doğruluk kaynağı, yarış durumlarına karşı satır kilidi | İş kuralını değiştirmek migration gerektirir |
| Play Console verisi okunmaz | API kişi bazında katılım bilgisi vermiyor. Geliştiriciden kimlik bilgisi istemek büyük bir güvenlik yükü olur | Sayılar beyan ve onaya dayanır. Bu, etiketlerle açıkça gösterilir |
| Halka boyutu ve süre parametre | Google kuralı 2024'te 20'den 12'ye indi, yine değişebilir | Ek yapılandırma alanları |
| Güvenilirlik puanı saklanmaz, her seferinde hesaplanır | Puan elle değiştirilemez, kayıtlarla her zaman tutarlıdır | Her istekte hesaplama maliyeti |
| Tampon (14 ile başlama) yedek havuzuna tercih edildi | Geç gelen yedek 14 gününü dolduramaz | Halkanın hazır olması biraz daha uzun sürer |
| SMS yok, yalnızca Google girişi | Ücretsiz ve sürtünmesiz | Sahte hesaba karşı daha zayıf. Sorun görülürse yeniden değerlendirilecek |

### Halka Durumları

```mermaid
stateDiagram-v2
    [*] --> Toplaniyor: halka açılır
    Toplaniyor --> Toplaniyor: hedef tarih geçti, haftalık ertele
    Toplaniyor --> Hazir: her uygulama 14 test kullanıcısına ulaştı
    Hazir --> Toplaniyor: hazırlık gününde biri ayrıldı
    Hazir --> Aktif: ertesi gün, katılım kapanır
    Aktif --> Tamamlandi: 14 gün doldu
    Toplaniyor --> Iptal: yönetici
    Aktif --> Iptal: yönetici
    Tamamlandi --> [*]
    Iptal --> [*]
```

### Üyelik Durumları

```mermaid
stateDiagram-v2
    [*] --> Katildi: taahhüt onaylandı
    Katildi --> [*]: halka başlamadan ayrıldı (kayıt silinir)
    Katildi --> Ayrildi: test sürerken, en az 12 kişi kalıyor
    Katildi --> CikisTalebi: test sürerken, 12'nin altına düşürüyor
    CikisTalebi --> Katildi: yönetici reddetti
    CikisTalebi --> Ayrildi: yönetici zorunlu durum olarak onayladı
```

### Güvenilirlik Puanı

Puan, platformun kendi kayıtlarından hesaplanır ve "platform kaydı" etiketiyle gösterilir.

| Bileşen | Ağırlık | Ölçtüğü |
| --- | --- | --- |
| Tamamlama | %40 | Başlamış ve bitmiş halkalarda sona kadar kalma oranı |
| Zamanında geri bildirim | %35 | Süresi dolmuş aşamalardan gönderilenlerin oranı |
| Faydalı geri bildirim | %25 | Değerlendirilen geri bildirimlerden "faydalı" bulunanların oranı |

Verisi olmayan bileşen hesaba katılmaz, ağırlıklar yeniden dağıtılır. Hiç verisi olmayan kişi "yeni üye" olarak gösterilir. Yeni olmak olumsuz gösterilmez.

### Roller ve Yetkiler

| İşlem | Destekçi | Geliştirici | Yönetici |
| --- | --- | --- | --- |
| Halkaya katılma, test etme, geri bildirim | ✓ | ✓ | — |
| Uygulama ekleme, test edeni onaylama, geri bildirimi değerlendirme | — | ✓ | — |
| Test edenin e-postasını görme | — | Yalnızca kendi uygulamasına katılanlar | — |
| Şikâyet açma | ✓ | ✓ | — |
| Çıkış talebine karar, şikâyet sonuçlandırma, uygulama kaldırma, halka iptali | — | — | ✓ |

---

## 06 Test ve Sonuçlar

> İlk gerçek halka henüz 14 günü tamamlamadı. Bu bölüm, sonuçların sonradan istenen yöne yorumlanmaması için önceden tanımlanan test ve değerlendirme planını, otomatik test durumunu ve analiz sırasında bulunanları içerir.

### Otomatik Testler

Her PR'da CI şunları çalıştırır: lint, tip kontrolü, birim testleri, build, migration ve RLS testleri.

| Katman | Kapsam |
| --- | --- |
| Veritabanı (pgTAP) | 7 dosyada 107 kontrol: profil ve cihaz, uygulama ve halka, geri bildirim, çıkış ve şikâyet, puan, bildirim, hesap silme politikaları |
| Birim (Vitest) | 8 dosyada 56 test: girdi doğrulama, gün hesabı, puan etiketi, e-posta özeti, yönlendirme |

### Kullanıcı Kabul Testi (UAT)

| Grup | Senaryolar | Örnek |
| --- | --- | --- |
| Katılım | UAT-01–04 | 13 test kullanıcısında halka başlamaz. 14'e ulaşınca ertesi gün başlar ve katılım kapanır |
| Çıkış (İK-3–5) | UAT-05–08 | 13 üyeli aktif halkada ayrılma talebi yöneticiye düşer, üye sayılmaya devam eder |
| Takip ve geri bildirim | UAT-09–11 | 7. gün aşaması 6. günde açık değildir, 17. günden sonra kapanır |
| Güvenlik | UAT-12 | APK bağlantısıyla uygulama eklenemez |

**Çıkış kriteri:** Tüm Must senaryoları geçer, açık kritik hata kalmaz ve ürün sahibi kabul eder.

### İlk Halka İçin Başarı Ölçütleri

| Metrik | Neyi gösterir | Hedef |
| --- | --- | --- |
| Halka tamamlama oranı (12+ kişiyle) | Çekirdek vaat (H2) | %80 üstü |
| Halkanın hazır olma süresi (medyan) | Talep yeterli mi (V2) | 7 gün altı |
| Erken ayrılma oranı | V1 tutuyor mu | %10 altı |
| Üye başına gönderilen geri bildirim aşaması | Gerçek kullanım (H3) | 3'te en az 2,5 |
| "Faydalı" bulunan geri bildirim oranı | Geri bildirim kalitesi | %70 üstü |

### Riskler

| Risk | Olasılık | Etki | Önlem |
| --- | --- | --- | --- |
| Test sürerken sayı 12'nin altına düşer | Yüksek | Yüksek | 2 kişilik tampon, taahhüt, çıkış talebi, güvenilirlik puanı |
| Halkalar dolmaz (soğuk başlangıç) | Yüksek | Çok yüksek | Destekçi katılımı, haftalık erteleme, ilk halkaları topluluklardan toplamak |
| Bir kişinin birden çok hesapla halka doldurması | Orta | Yüksek | Google girişi, uygulama başına tek halka, şikâyet |
| Platformun "test çiftliği" olarak algılanması | Düşük–orta | Çok yüksek | Puan veya yorum karşılığı hiçbir şey yok, dürüst etiketler, geri bildirim odağı |
| Google kuralı değişir | Orta | Yüksek | Halka boyutu ve süre parametre |

### Değişiklikler

| Tarih | Önceki | Yeni | Neden |
| --- | --- | --- | --- |
| 18 Kasım | Herkes bir uygulama getirir | Destekçiler de katılabilir | Ana hedef test kullanıcısını kolay bulmak |
| 18 Kasım | Sabit başlangıç tarihi | Her uygulama 14'e ulaşınca ertesi gün | Halka dolar dolmaz başlasın, kimse beklemesin |
| 18 Kasım | Halka dolunca katılım kapanır | Test başlayınca ya da uygulama başına 16'da kapanır | Geç katılan 14 günü tamamlayamaz |
| 18 Kasım | İlk uygulama moderasyon onayı bekler | Onaysız yayınlanır, yönetici kaldırabilir | Yalnızca Play bağlantısı kabul edildiği için uygulama zaten Google'ın incelemesinden geçmiş |
| Analiz | "Yeri dolmadan çıkış yok" zorunluluğu | Taahhüt + yönetici kararı + puan | Platform, Google tarafında ayrılmayı teknik olarak engelleyemez |

### Analizin Bulduğu Açık Konu

Kural doğru, sorun metinlerde. Taahhüt metni ("yerim doldurulmadan ayrılmayacağım") ve çıkış talebi mesajı ("yerine yedek üye bulunana kadar halkada kalmanı rica ediyoruz"), ayrılan kişinin yerinin dolabileceğini ima ediyor. Ama İK-2'ye göre test başladıktan sonra kimse katılamıyor ve yedek havuzu ertelendi. Yani test sürerken yer hiçbir zaman dolmuyor. Metin bu haliyle ya hiç ayrılmamayı ya da gerçekleşmeyecek bir şeyi beklemeyi vaat ettiriyor. Asıl kural ise "ayrılmam bir uygulamayı 12'nin altına düşürecekse ayrılmamak". Talep ancak yönetici karar verince ya da halka bitince sonuçlanıyor.

**Öneri:** Metinler, gerçekte olanı söyleyecek şekilde düzeltilmeli. Örneğin: "Halka başladıktan sonra, ayrılmam bir uygulamayı 12 kişinin altına düşürecekse 14 gün bitene kadar ayrılmayacağım." Bekleyen talepler için yöneticiye bir karar süresi tanımlanmalı. Bu, ilk halkadan önce kapatılacak tek açık konu.

### Öğrenilenler

- **Dış kural, ürünün iç kuralı olur.** "12 kişi / 14 gün" tek bir cümle. Ürün içinde bir başlangıç eşiğine, bir katılım kapanışına, bir istisna akışına ve bir puan bileşenine dönüştü.
- **Yaptırım gücü yoksa karar insana bırakılır.** İstenen kural "çıkamaz" idi. Platform bunu sağlayamadığı için akış taahhüt, görünür itibar ve yönetici kararına bölündü.
- **Tampon, yedekten iyidir.** Süreye bağlı bir kuralda geç gelen kişi eksiği kapatamaz. Başta fazla kişiyle başlamak tek gerçek güvencedir.
- **Dürüstlük bir gereksinimdir.** Play Console verisi okunamadığı için her bilgi kaynağıyla etiketlendi. Bu, ürünü rakiplerinden ayıran özellik oldu.

---

[← Portföy ana sayfası](README.md)
