# Tını

**Uygulamayı aç:** https://aaskinkk-cloud.github.io/musikisinaz/ · Yedek: https://ahmet-uygulamalar.pages.dev/musikisinaz/
**Android uygulaması (APK):** https://aaskinkk-cloud.github.io/musikisinaz/tini.apk · Yedek: https://github.com/aaskinkk-cloud/musikisinaz/releases/download/android/tini.apk

## Android uygulaması (APK)

| | |
|---|---|
| **Simge ve ad** | Turuncu zemin, beyaz nota; ana ekranda **Tını Çalar** adıyla görünür (tarayıcıdan yüklenen koyu simgeli Tını'dan ayırt edilir) |
| **Kalıcı tam ekran** | Durum ve gezinme çubukları gizli; Chrome'un "Tam ekrandan çıkmak için…" uyarısı yok. Kaydırınca çubuklar geçici görünür |
| **Telefondaki müzikler** | İzin verince telefondaki bütün şarkılar kendiliğinden listelenir (dosya seçmeye, kopyalamaya gerek yok); yeni indirilen şarkı listeye kendiliğinden gelir. Zil/bildirim sesleri, 15 sn'den kısa kayıtlar, WhatsApp sesli mesajları ve arama kayıtları alınmaz |
| **Arka planda çalma** | Ana ekrana dönünce ya da ekran kapanınca müzik (YouTube dahil) sürer; geri tuşu uygulamayı kapatmaz, arkaya alır |
| **Bildirim ve kilit ekranı** | Önceki · Çal/Duraklat · Sonraki düğmeleri |
| **Araç / kulaklık** | Bluetooth ve direksiyon ileri-geri, çal/duraklat düğmeleri çalışır |
| **Bağlantılar** | YouTube, YouTube Music vb. bağlantılar telefondaki uygulamada açılır |
| **Silme** | ⋮ → Telefondan sil: şarkı telefondan kalıcı silinir (önce Tını, sonra Android onay sorar) |
| **Güncelleme** | Uygulama sayfayı GitHub'dan açar: web sürümüne gelen her güncelleme APK'ya da kendiliğinden gelir; GitHub açılmazsa Cloudflare kopyası açılır |

**Kurulum:** APK bağlantısına dokun → indir → aç → "Bilinmeyen kaynaklardan yükleme" iznini ver → Yükle. İlk açılışta **Müzik ve ses** ile **Bildirim** iznini ver.

## 6.63 (25.12.2026) — Telefonda kasetin ortasındaki şarkılar çalar
- **Kök neden:** APK'nın medya sunucusu (`MainActivity.ses`) `Range` isteğinde baştan atlıyor, Android WebView aynı baytları bir kez daha atlıyor. Uzun dosyada ileri gidince veri bulunamıyor; ses bekleyip hata veriyor ve başka dosyaya geçiyordu.
- **Çözüm (APK gerekmez):** telefondaki 6 dk+ kayıtlar önce belleğe alınır, oradan çalar. Kısa dosyada ileri gidiş takılırsa aynı yoldan, aynı saniyeden sürer.
- Kaset hazırlanırken ileri/geri başka dosyaya geçirmez.

## 6.62 (25.12.2026) — Kasetler listede açılır, kendi içinde çalar
- **Liste:** Kitaplıkta 6 dk+ kayda (kaset) dokununca şarkıları altında açılır; **Sırayla**, **Karışık** ve ⋮ düğmeleri var. Şarkıya dokununca oradan çalar, çalan şarkı işaretlenir.
- **İleri / geri / karıştır** (alt oynatıcı, çalma ekranı, kilit ekranı, araç) kaset çalarken kasetin içinde kalır; önceden listedeki başka dosyaya geçiyordu.
- Kaset bitince baştan başlar; "Liste bitince durur" seçiliyse durur.
- Şarkı araları bulunamayan kayıt: şarkı menüsü → **Kasetteki şarkıları yeniden ara (hassas)**.

## 6.61 (25.12.2026) — Albüm satırları toz mavi (MYT görünümü)
- Kitaplıkta albüm simgeli (6 dk ve uzun) kayıtlar açık toz mavi zemin ve toz mavi simgeyle ayrılır. Çalan satırın görünümü önceliklidir.

## 6.60 (25.12.2026) — Çalan şarkı her zaman ekrana gelir
- İleri, geri, karıştır ve çal düğmelerine basınca liste hemen çalan satıra gider (önce, liste yeni gezildiyse istek atlanıyordu).
- Şarkı kendiliğinden değişirse liste parmakla gezildikten 4 sn sonra gider; çoklu seçim ya da açık menü varsa kapanınca gider.
- Kaydırma yarıda kesilirse yeniden denenir.

## 6.59 (25.12.2026) — Seçim çubuğu düğmeleri kesilmez
- Kitaplıkta çoklu seçimde Menü · Listeden kaldır · Cihazdan sil düğmeleri yazısı kadar geniş; sığmazsa satır sağa sola kayar. Bu satırı kaydırmak sekme değiştirmez.
- Basılı tutarak seçimi başlatınca parmağı kaldırmak seçimi bozmaz, çubuğu kapatmaz.

## 6.58 (25.12.2026) — Çalan satır açık tonda (MYT görünümü)
- Çalan şarkının zemini karışık çal düğmesindeki açık tema tonunda; üstteki ve alttaki çizgi 1 px ve zeminden iki tık koyu. Kitaplık, Kuyruk ve YouTube listesinde aynı.

## 6.57 (25.12.2026) — Çalan şarkı listede belirgin ve hep görünür (MYT görünümü)
- **Çalan satır:** tema renginde zemin, üstte ve altta bir tık koyu ince çizgi, hareketli ekolayzır (Kitaplık, Kuyruk, YouTube listesi).
- **Listede takip:** şarkı değişince, sekmeye / uygulamaya dönünce ya da çalma ekranı kapanınca liste çalan satıra kayar. Liste parmakla gezildikten sonraki 8 saniyede, aramada, çoklu seçimde ve menü açıkken kaymaz.
- **Alt oynatıcıdaki düğme** (üç çizgi + ok) artık **tam ekran aç/kapat**; simgesi duruma göre değişir. Kuyruk, çalma ekranındaki **Kuyruk** düğmesinden açılır.
- **YouTube listesi:** taşıma işareti (⋮⋮) ile ✕ dar ekranda üst üste binmez.

## 6.56 (25.12.2026) — Okunmayan seçili yazı, çalma ekranında büyük kapak (MYT görünümü)
- **Seçili düğmeler okunur:** İçerik (Tümü…), Vokal ve Hız seçimlerinde açık temada (sarı gibi) koyu zemin üzerinde tema rengi; koyu temalarda beyaz zemin. Ayarlar → Renk → **Özel** ve YouTube listesindeki kilit düğmesi de düzeltildi.
- **Kapak / sanatçı resmi gizlenmez:** İçerik/Hız/Ses bölümü açıkken de ekolayzırın üstünde büyük durur; alttaki düğmeler için ekran aşağı kaydırılır.

## 6.55 (24.12.2026) — Düz oynatıcı düğmeleri, tam yuvarlak çal/durdur (MYT görünümü)
- **Çal/durdur:** iç renk ve çevre çizgisi seçili tema renginin bir iki tık açık tonu; beyaz/koyu çizgi kalktı.
- **Oval sorunu:** dar ekranda satır sığmayınca yalnız çal düğmesi sıkışıyordu; artık sıkışmaz, kenar payı daralır (300–412 px genişlikte denendi).
- **Diğer düğmeler düz:** alt oynatıcıda ve büyük çalma ekranında arkalarındaki açık renkli bant kaldırıldı; dokununca açık zemin kalmaz.
- **Kırmızı YouTube simgeleri** (video altı ve alt oynatıcı) diğer simgelerle aynı renkte.

## 6.54 (24.12.2026) — Çal/durdur yeniden yuvarlak (MYT görünümü)
- Düğmenin çevresinde ikon renginde tek ince çizgi, içinde sayfa renginin hafif açığı var; sayfa rengi değişince o da değişir. Boyutlar aynı.
- Alt oynatıcıda (Kitaplık, YouTube), YouTube videosunun altında ve büyük çalma ekranında geçerli. Afiş görünümü değişmedi.

## 6.53 (24.12.2026) — Çal/durdur ve süre çubuğu ikon renginde (MYT görünümü)
- **Çal/durdur:** beyaz daire kalktı; işaret diğer düğmelerle aynı renkte, boyutu aynı. Alt oynatıcıda (Kitaplık, YouTube), YouTube videosunun altında ve büyük çalma ekranında geçerli.
- **Süre çubuğu:** çizgi inceldi (6 → 3 px), tutamak küçük yuvarlak oldu; ikisi de ikon renginde. Dokunma alanı aynı. Afiş görünümü değişmedi.

## 6.52 (23.12.2026) — YouTube aramasında albüm önce; arama kutularında klavye düzeltmesi
- **Albümler en üstte:** YouTube aramasında, bulunabilirse albüm bütün şarkılarıyla sonuçların üstünde gelir. **Şarkıları seç** → liste açılır, yalnız işaretlenenler eklenir (Tümünü seç de var).
- Albüm araması ayrı bir istek kullanır: günlük yeni arama hakkı yaklaşık 100'den 50'ye iner. Bulunan albüm 30 gün hatırlanır; aynı arama tekrarında ek istek gitmez.
- **Arama kutuları (Kitaplık, YouTube, Spotify, klasik, web araması):** klavyeye "öneri verme" bildiren ayar kaldırıldı.
- **YouTube Music › Kitaplığımda ara:** kutu her harfte yeniden kurulduğu için Türkçe harfler bozuluyordu ("ş" → "şşa…"); artık yalnız liste yenilenir.

## 6.51 (23.12.2026) — Video çekerken müzik (yeni APK gerekir)
- **Tını'nın içindeki kamera APK'da açılıyor:** APK'da kamera ve mikrofon izni hiç tanımlı değildi, bu yüzden her zaman "izni verilmedi" diyordu. Artık ilk açılışta Android sorar.
- **Telefonun kendi kamerası:** çekim müziği durdurursa Tını arka planda hemen sürdürür (yerel ve YouTube). Kendin durdurduysan ya da telefon / görüntülü görüşmedeysen sürdürmez. Anahtar: Ayarlar › Çalma › **Durdurulunca kendiliğinden sürdür**.
- APK'da çekilen video Galeri'de **Tını** albümüne kaydedilir.

## 6.50 (16.12.2026) — Kitaplıkta toplu seçim: listeden kaldır / cihazdan sil
- Kitaplıkta bir şarkıya **basılı tut** → seçim başlar. Üstte çubuk: **İptal · N seçili · Tümünü seç (Seçimi kaldır)** ve **Menü · Listeden kaldır · Cihazdan sil**.
- Seçimdeyken satıra dokunmak seçer/bırakır (çalmaz). **Tümünü seç** o an listede görünen bütün şarkıları seçer (arama/sekme süzgecine göre).
- **Listeden kaldır:** iki dokunuşla onaylanır; şarkılar kitaplıktan çıkar, dosyalar cihazda kalır.
- **Cihazdan sil:** mevcut "Cihazdan sil" onay ekranı seçilen bütün şarkılar için açılır (Android uygulamasında telefondaki asıl dosya; bilgisayarda klasör izniyle asıl dosya; dosya seçiciyle eklenenlerde Tını'daki kopya).
- **Menü:** tek şarkı seçiliyken o şarkının menüsünü açar (eskiden basılı tutunca açılan menü).

## 6.49 (12.12.2026) — Ayarlarda "Müzik çalarken video çek"
- Ayarlar › Çalma: **Müzik çalarken video çek → Kamerayı aç**. Kamera Tını'nın içinde açılır, çalan şarkı (yerel ya da YouTube) durmaz; ortam sesiyle ya da yerel şarkıyı videoya temiz karıştırarak kaydeder. (Aynı kamera yerel çalar ekranındaki 📷 düğmesinde de var.)
- Ayarlar › Çalma: **Durdurulunca kendiliğinden sürdür** anahtarı — telefonun kamerası ya da başka bir uygulama müziği durdurursa Tını'ya dönünce kaldığı yerden devam eder. Artık YouTube için de geçerli (bildirimden / kilit ekranından / uyku zamanlayıcısıyla kendin durdurduysan sürdürmez).
- Kamera açılınca YouTube durmuşsa yeniden başlatılır.
- Depoya `CLAUDE.md` (çalışma kuralları) ve `tasks/lessons.md` (dersler) eklendi.

## 6.48 (11.12.2026) — Alt çalarda sayfa geçişi, Afiş resmini parmakla ayarlama
- **Alt çalar (MYT):** sağ alttaki yerde sayfa geçiş simgesi — Kitaplık sayfasındayken **YouTube**, diğer sayfalarda **Kitaplık** simgesi; diğer simgelerle aynı stilde. ♥ Favori bu yerden kalktı, şarkı menüsünde (soldaki ☰) duruyor.
- **Afiş görünümü:** sağ üstte **Resmi ayarla** düğmesi → iki parmakla büyüt/küçült, tek parmakla kaydır, çift dokunuş sıfırlar; **Kilitle** ile sabitlenir. Konum her video için ayrı hatırlanır. Kilitliyken eski davranış (dokun: doldur/sığdır, kaydır: önceki/sonraki).
- Yazı gizliyken **Aa** düğmesi sağda.

## 6.47 (07.12.2026) — Sayfa sayfa renk (MYT)
- Ayarlar › Görünüm › MYT renkleri altında sayfa seçimi: **Genel · Kitaplık · YouTube · Kuyruk · Spotify · Ekolayzır · Ayarlar**. Bir sayfa seçip renge dokununca yalnız o sayfanın rengi değişir; "Genel renge dön" ile kendi rengi kaldırılır. Sayfa değişince arayüz rengi de o sayfanın rengine geçer.
- Varsayılan: **YouTube sayfası YouTube kırmızısı (#FF0000)**, diğerleri genel renk. Renk listesine "YouTube" kırmızısı eklendi.

## 6.46 (07.12.2026) — Açılışta "Son çalınan"
- Ayarlar › Çalma › Açılışta ne çalsın? → yeni **Son çalınan** seçeneği: en son yerel, YouTube ya da Spotify'dan hangisi çaldıysa açılışta o kaynaktan, o şarkıdan devam eder. YouTube'da kaldığı saniyeden sürer (5 sn'de bir kaydedilir; liste sırası değişse de şarkı videodan bulunur). Araç bağlantısıyla açılışta da geçerli.

## 6.45 (07.12.2026) — Sekme sırası, arama kutusu, dinle ≠ ekle, ekolayzır şeridi, renkli liste başlıkları
- **Kaydırma sırası:** Kitaplık → YouTube → Kuyruk → … (Kuyruk YouTube'dan sonraya alındı; sekme çubuğu da aynı sırada).
- **Arama kutusu:** dokununca genişler, sağda yalnız pano ve ara düğmesi kalır; aramadan çıkınca eski hâline döner.
- **Arama sonuçları:** şarkıya ya da ▶ düğmesine dokunmak yalnız **çalar, listeye eklemez**. Eklemek için **+** (ya da Seç → Ekle). Çalan sonuç + ile eklenirse listede kalır; eklenmeden başka şarkıya geçilirse kendiliğinden silinir. Oynatma listesi sonuçları çalmak için yine listeye aktarılır.
- **Tam ekranda video kapalıyken** en üstte Afiş'teki ekolayzır şeridi görünür.
- **Liste başlıkları renkli:** her listenin başlığı, listenin ilk şarkısının kapağındaki baskın renkte (kapak okunamazsa listenin adından üretilen sabit bir renk). Renk bir kez hesaplanıp hatırlanır.

## 6.44 (07.12.2026) — Tam ekran YouTube: videoyu kapat
- Tam ekrandayken arama satırında yeni **video** düğmesi (tam ekran düğmesinin yanında): video kutusunu ve altındaki çalma çubuğunu tamamen kapatır; ekran arama satırı ve listeyle başlar. Müzik çalmaya devam eder (oynatıcı görünmez hâle gelir), kontrol alttaki mini çalarda. Tekrar dokununca geri açılır; seçim hatırlanır.

## 6.43 (07.12.2026) — Tam ekran YouTube: büyük kare görüntü + ekolayzır; Afiş yazı seçenekleri
- **YouTube sekmesi, tam ekranda:** video kutusu büyük ve kare; görüntü kenarlardan kırpılır (siyah yan bantlar gider), altına Afiş'teki ekolayzır çubukları biner (çalarken hareketli, durunca söner).
- Kutunun sağ üst köşesindeki küçük düğme: **Büyük kare ↔ Geniş (eski görünüm, kırpmasız)**; seçim hatırlanır. Tam ekran kapalıyken görünüm eskisi gibi.
- **Afiş görünümü — yazıya dokun:** büyük ortada → küçük solda → küçük sağda → gizli (sanatçı adı, şarkı adı ve süs çizgisi kalkar; resim, ekolayzır ve düğmeler kalır). Gizliyken **Aa** düğmesi yazıyı geri getirir. Seçim hatırlanır.

## 6.42 (07.12.2026) — YouTube listeleri: asansör aç-kapa ve kilit
- **Tek açık (asansör):** Liste başlığına dokununca o liste kayarak açılır, açık olan diğeri kapanır; aynı başlığa tekrar dokununca kapanır. Çalan liste de kapatılabilir (şarkı başka listeye geçince o liste bir kez kendiliğinden açılır).
- **🔒 Yalnız bu liste:** Başlıktaki kilit düğmesi diğer listeleri tamamen gizler, ekranda yalnız o liste kalır. Üstteki "Yalnız: … · Tümünü göster" şeridine ya da kilide tekrar dokununca hepsi geri gelir. Seçim hatırlanır.
- **Tek tek eklediklerim:** Hiçbir listeye ait olmayan (ya da tek şarkılık listeden gelen) şarkılar da artık bu adla kapanabilir bir listede; sırayla/karışık çal düğmeleri var, toplu sil yok (yanlışlıkla silmesin).
- MYT görünümünde liste başlığındaki düğmelerin sağdan kesilmesi düzeltildi.

## 6.41 (04.12.2026) — Afiş: video arka planda
- Afiş görünümünde YouTube videosu artık varsayılan olarak **arka planda**: çalmaya devam eder, ekranda görünmez.
- Sağ üstteki düğme: **Videoyu göster → Büyüt → Gizle** (seçim hatırlanır).
- Başlıkta tire yoksa sanatçı adı kanal adıyla ortak baş kelimelerden alınır (ör. "Hüseyin Altın Başım Dönüyor" → sanatçı HÜSEYİN ALTIN, şarkı BAŞIM DÖNÜYOR).

## 6.40 (04.12.2026) — YouTube çalma ekranına Afiş görünümü
- YouTube çalma ekranının üst çubuğunda (⌄ ile ⋮ arasında) **Afiş** düğmesi: Klasik ↔ Afiş arasında geçer, seçim hatırlanır. **Klasik görünüm aynen duruyor.**
- **Afiş görünümü:** videonun YouTube kapak resmi tam ekran zemin; üstte aralıklı harflerle sanatçı adı, altta büyük altın harflerle şarkı adı ve süs çizgisi; koyu zemin, sade kontroller (−10 · önceki · çal · sonraki · +10), altta renkli ekolayzır çubukları (çalarken hareketli, durunca söner).
- Sanatçı ve şarkı adı video başlığından ayrılır ("Sanatçı - Şarkı"); (Official Video), [HD], "| …" ekleri atılır. Tire yoksa sanatçı yerine kanal adı yazılır.
- Ekranda YouTube düğmeleri yok (YouTube'da aç, YouTube Music'te sürdür, YouTube etiketi gizli). Hız seçimi Klasik görünümde.
- Video köşede küçük pencerede kalır (YouTube oynatıcısı görünür olmak zorunda); **Büyüt / Küçült** ile genişler.
- Resmin boş alanına dokun: **Doldur / Sığdır**; sağa-sola kaydır: önceki/sonraki şarkı.
- Not: Ekolayzır çubukları görseldir — YouTube'un sesi tarayıcıda analiz edilemez.

## 6.39 (29.11.2026) — MYT: albüm/sanatçı/liste vitrini, düğmeler arama satırında
- **Albümler:** üçlü ızgara, küçük kapaklar; her kapağın arkasından plak çıkar (dokununca plak döner).
- **Sanatçılar:** üçlü ızgara, ana renkte halkalı yuvarlak resim.
- **Listeler:** akıllı listeler ve çalma listeleri ikili yatay kutucuk; her akıllı listenin kendi rengi (Favoriler pembe, Son çalınanlar mavi, En çok çalınanlar turuncu, Son eklenenler yeşil). Kutucuklar açılırken sırayla süzülür.
- **Tümünü çal / Karıştır** küçük düğme olarak arama satırında, tam ekran düğmesinin yanında (yalnız Şarkı sekmesinde).
- Sıralama menüsü düğmesinin simgesi sıralama simgesi oldu (menü: sıralama, yeniden tara, pasif müzikler).
- **YouTube görüntüsü** kitaplıkta alt çaların kapağının yerinde, kare kırpılmış olarak oynar; dokununca YouTube çalma ekranı açılır.

## 6.38 (29.11.2026) — MYT: daha uzun liste, tam ekran
- **Kitaplık listesi:** "Sanatçı - Şarkı" tek parça yazı, tek üç nokta; ⋮ kaldırıldı, menü **şarkıya basılı tutunca** açılır (MYT gibi). Etiketler (Yeni/Kesit/Albüm) yazıyı daraltmasın diye gizli; albümler nota yerine liste simgesiyle görünür. Ekranda ~9 yerine ~12 şarkı.
- **Daha geniş orta bölüm:** başlık, sekmeler, arama ve alt çalar inceldi; Tümünü çal / Karıştır seçeneklerin satırında yuvarlak simge oldu (ayrı satır yok).
- **Tam ekran düğmesi** (Kitaplık: arama kutusunun yanında, YouTube: Ara düğmesinin yanında): başlık ve sekmeler gizlenir, liste ekranı doldurur (~14 şarkı); aynı düğmeyle çıkılır, seçim hatırlanır.
- **YouTube:** resimler küçüldü, adlar kalın ve belirgin, satırlar kenarlara kadar geniş.
- **Kuyruk sekmesi gizlendi** (Ayarlar → Görünüm ve sekmeler → Kuyruk sekmesi ile geri açılır; kuyruğa çalma ekranından ulaşılır).

## 6.37 (29.11.2026) — Sadeleştirme + MYT görünümü
**Kalan görünümler:** Otomatik · Koyu · Açık (ana arayüz) · **MYT** · Klasik yeşil · Klasik mavi. Gün batımı, Yumuşak, Yumuşak (önceki YouTube) ve onun YouTube kart düzenleri (Kart/Kompakt/Geniş), Klasik yumuşak kaldırıldı. Bu görünümlerden birindeysen kendiliğinden geçer: Yumuşak → MYT, Gün batımı → Otomatik, Klasik yumuşak → Klasik mavi. Özellikler aynen duruyor; yalnız görünümler gitti (dosya 607 KB → ~520 KB).

**MYT görünümü** (Ayarlar → Görünüm → MYT ya da üstteki görünüm düğmesi):
- Renkli başlık; sekmeler başlığın altında yazılı (KİTAPLIK · YOUTUBE · EKOLAYZIR · AYARLAR, gizlediğin sekmeler gizli kalır), seçili sekmenin altında kayan çizgi.
- **Uzun liste:** arama kutusu hep açık ("N parça içinde ara…"), şarkılar tek satır **Sanatçı - Şarkı · süre**; kapak yerine nota, çalan satır renkli zeminli ve çalarken ritim çubuklu. Kuyruk da aynı düzende.
- **Alt çalar (3 sıra):** kapak · başlık · sanatçı · kuyruk · çalma ekranını aç / süre çubuğu (sürüklenir) / şarkı menüsü · karışık · önceki · **beyaz Çal** · sonraki · tekrar · favori.
- **Çalma ekranı:** ana renkte, kapağın bulanık yansıması; büyük başlık, beyaz hap tutamaklı süre çubuğu, kumanda hapı, **Sıradaki** kartı (dokun: kuyruk), İçerik/Hız/Ses özeti ve yazılı simgeler beşerli iki sırada: Uyku · Favorile · Hız · Ekolayzır · Kuyruk / Kesit · Vokal · Araç · Video · Bilgi. YouTube çalma ekranı da aynı renkte.
- **Şarkı menüsü** soldan açılır (başlığı renkli, büyük satırlar). Diğer pencereler alttan açılmaya devam eder.
- YouTube sekmesi: kart satırlar (büyük kapak, iki satır başlık), renkli kumanda hapı, yuvarlak ara düğmesi.
- **Renkler — Ayarlar → Görünüm → MYT renkleri:** 9 hazır renk (Mavi, Lacivert, Turkuaz, Yeşil, Turuncu, Kırmızı, Pembe, Mor, Grafit) + **Özel** (istediğin renk), **Açık / Koyu zemin**. Çok açık renk seçilince yazılar kendiliğinden koyulaşır; telefonun üst çubuğu da seçilen renge boyanır.
- Klasik görünüm açıkken MYT kuralları klasiğin sayfalarına karışmaz; klasik kapanınca MYT geri gelir.

## 6.36 (14.11.2026) — Klasik görünüm: Yumuşak mavi kaplama
- Klasik (Winamp) görünüme üçüncü tema: **Yumuşak mavi**. Yerleşim gümüş-mavi ile aynı; renk ve dokular Yumuşak temadan: buzlu açık mavi zemin, kabarık yuvarlak düğmeler, mavi ekranlar (süre, şarkı bilgisi, görselleştirici), açık ve içe gömük çalma listesi, beyaz yuvarlak kaydırıcı tutamakları, mavi Çal.
- Seçim: **Ayarlar → Görünüm → Klasik yumuşak**, üstteki tema düğmesi ya da klasik görünümde ≡ → Tema. Klasik yeşil ve gümüş-mavi aynen duruyor.

## 6.35 (14.11.2026) — YouTube sekmesi yeni Kart düzeni
- **Kart düzeni (yeni varsayılan, Yumuşak tema):** solda kare video (kapak gibi; yanlardan kırpılır, siyah bant yok), sağda **Şimdi Çalıyor** etiketi · ⋮ menüsü · başlık (2 satır) · sanatçı · ilerleme çubuğu ve süreler.
- Oynatma düğmeleri (karışık · önceki · **mavi Çal** · sonraki · YouTube) kartın altında **tam genişlikte tek sıra**; sıkışma ve sağdaki kesilme giderildi. Kart yukarıda sabit kalır.
- Arama kartı: geniş kutu, yumuşak yapıştır, **mavi yuvarlak Ara**.
- Seçim kartı: işaret · "N seçili / YouTube listem" iki satır · Tümü · kırmızı Sil · Vazgeç tek sırada.
- Önceki düzenler korunuyor: **Ayarlar → Görünüm → YouTube oynatıcı: Kart · Kompakt (6.34) · Geniş (6.32)**.

## 6.34 (12.11.2026) — Kompakt kart sadeleşti, küçük yumuşak düğmeler
- 🌐 🚗 🌙 ➕ düğmeleri yeniden üst başlıkta.
- Oynatma düğmeleri (karışık · önceki · çal · sonraki · YouTube) küçük, hepsi aynı yumuşak kabarık düğme; videonun sağında, başlığın altında. Çal yalnız mavi simgesiyle ayırt edilir. Kart ~150 px'e indi.
- Arama: yapıştır ve ara düğmeleri küçük yumuşak düğme, arama kutusu genişledi.
- Listedeki ✕ (listeden sil) küçüldü.
- APK artık siteden de iner: aaskinkk-cloud.github.io/musikisinaz/tini.apk (her APK derlemesinde kendiliğinden güncellenir).

## 6.33 (12.11.2026) — Kompakt YouTube kartı, telefondan / cihazdan silme
**YouTube sekmesi (Yumuşak tema):**
- Video küçüldü ve oynatma kontrolleriyle **tek kabarık kartta**: solda video, sağda başlık · sanatçı · ⋮ menüsü, altında ilerleme çubuğu (süreler iki yanda) ve oynatma düğmeleri (karışık · önceki · **mavi Çal** · sonraki · YouTube).
- Üst başlıktaki 🌐 İnternette ara · 🚗 Araç modu · 🌙 Tema · ➕ Müzik ekle düğmeleri bu sekmede karta taşındı; üstte yalnız "Tını" yazısı kalır.
- Kart yukarıda sabit kalır, liste altından kayar. Kontroller kartta olduğu için alttaki YouTube mini çalar bu sekmede gizlenir. Toplam alan ~500 px'ten ~220 px'e indi; kazanılan yer listeye kaldı.
- Masaüstünde video 320 px genişliğe çıkar, düğmeler büyür.
- Önceki büyük video düzeni korunuyor: **Ayarlar → Görünüm → YouTube oynatıcı → Geniş**.

**Silme (her yerel şarkının ⋮ menüsü → *Telefondan sil…* / *Cihazdan sil…*; Klasik görünümde çoklu seçimle de):**
- Önce onay penceresi açılır: hangi şarkıların, nereden ve kalıcı olarak silineceği yazılır.
- **Android uygulaması (APK):** telefondaki asıl dosya silinir. Android 11+ kendi onay penceresini de gösterir (Android 10'da gerekirse dosya dosya sorar, 9 ve öncesinde bir kez depolama izni ister).
- **Bilgisayar (Chrome / Edge, klasörden eklenen şarkılar):** tarayıcı bir kez klasörde düzenleme izni ister, sonra asıl dosya silinir. Silmeden önce dosya boyutu denetlenir; değişmişse silinmez.
- **Dosya seçiciyle eklenenler (Android Chrome dahil):** tarayıcı asıl dosyaya erişemez; Tını'daki kopya silinir, dosya adı panoya kopyalanır ve bu durum açıkça yazılır.
- Silinemeyen her dosya için neden gösterilir (izin verilmedi, onayda vazgeçildi, dosya kullanımda, APK eski…). Liste kendiliğinden güncellenir.
- YouTube kayıtları dosya değildir: onlar yalnız listeden kaldırılır (⋮ → Listeden çıkar), hiçbir dosya işlemi yapılmaz.
- **APK'da silme için APK'yı bir kez yeniden indirip kurmak gerekir** (bağlantı en üstte).

## 6.32 (10.11.2026) — Yumuşak tema: YouTube sekmesi yeni görünüm
- Yalnız **Yumuşak** temada ve yalnız **YouTube** sekmesinde değişiklik var. Diğer sekmeler ve temalar olduğu gibi duruyor.
- Video alanının altında kabarık **Şimdi Çalıyor** kartı: ritim etiketi, büyük başlık, sanatçı, sürüklenebilir ilerleme çubuğu (0:00 / süre), ⋯ menüsü. Altında yuvarlak düğmeler: karışık · önceki · büyük **mavi Çal** · sonraki · YouTube.
- Arama ayrı bir kartta: çukur yuvarlak kutu (büyüteçli), yuvarlak yapıştır düğmesi, mavi yuvarlak **Ara**.
- Seçim çubuğu: mavi onay kutusu, yuvarlak Tümü / kırmızı **Sil** / Vazgeç.
- **LİSTEM**: her liste ayrı kabarık kart; solda ilk videonun kapağı, ad ve şarkı sayısı, sağda **⋯** (Sırayla çal · Karışık çal · YouTube'dan yenile · Listeyi kaldır). Videolar da yuvarlatılmış kapaklı ayrı kartlar.
- Önceki Yumuşak YouTube görünümü: **Ayarlar → Tema → Yumuşak (önceki YouTube)**.

## 6.31 (07.11.2026) — "Yumuşak" tema, ekran büyümesi kilitlendi
- **Ayarlar → Tema → Yumuşak:** açık gri-mavi zemin, kabarık/çukur yumuşak gölgeler (neumorfik), lacivert yazı. Seçili sekme ve düğmeler içe basık görünür. Şarkılar tek kabarık kart içinde, kapaklar yuvarlak; albüm/sanatçı kartları kabarık kare + yuvarlak resim; başlıklar aralıklı büyük harf. Çalma ekranında yuvarlak plak görünümlü kapak, kare kabarık düğmeler. Ana sayfa mini çalarda ritim çubukları ince lacivert dalga formu. Telefonun üst çubuk rengi temaya uyar. Eski temalar olduğu gibi duruyor.
- **Ekran büyümesi:** iki parmakla ya da çift dokunuşla sayfanın yanlışlıkla büyümesi kapatıldı (sayfa ayarı + APK'da WebView yakınlaştırması kapalı). Web güncellemesi APK'ya kendiliğinden gelir; yeniden kurmak gerekmez.

## 6.30 (07.11.2026) — Mini çalar: cam görünüm, önceki düğmesi
- Ana sayfadaki 3 satırlı mini çalarda **Önceki** düğmesi artık her zaman görünüyor (önceden yerel şarkıda gizli kalıyordu; uygulamanın genel gizleme kuralı yüzünden).
- Görünüm: yarı saydam buzlu cam (arkası bulanık görünür), çalan şarkının kapağı arka planda bulanık **filigran** olarak yavaşça süzülüyor, köşede silik nota filigranı.
- Altta üç katmanlı **dalga**; dalgalar akarken yükseklikleri basın vuruşuna göre kabarıp iniyor. Ritim çubukları ışıltılı geçişli, Çal düğmesinde turuncu hale.
- Telefonda "hareketi azalt" açıksa dalga/filigran hareketi durur.

## 6.29 (06.11.2026) — Ana sayfada ritimli mini çalar
- Kitaplık (ana sayfa) açıkken alttaki mini çalar 3 satıra çıktı: kapak + şarkı/sanatçı · müziğe göre oynayan turuncu ışık çubukları · Karıştır, Önceki, Çal (büyük turuncu daire), Sonraki, Tekrar.
- Yerel şarkıda ses işleme hattı açıksa (ekolayzır, vokal, sessizlik atlama vb.) çubuklar gerçek sese göre hareket ediyor; değilse ve YouTube/Spotify çalarken ritim benzetimi kullanılıyor. Duraklatınca çubuklar iniyor; ekran kapalıyken çizim durduğu için pil harcamıyor.
- Karıştır/Tekrar düğmeleri büyük oynatıcıdakiyle aynı durumu gösteriyor. Diğer sekmelerde ve Gün temasında mini çalar eski tek satırlı halinde.

## 6.28 (06.11.2026) — YouTube Music kartı yerine taşındı
- Hesap bağlı değilken "YouTube Music hesabı" kartı YouTube sekmesinde görünmüyor. Kart **Ayarlar → YouTube ve Spotify** bölümünün en altında, açılıp kapanan bir akordiyon olarak duruyor ve kapalı geliyor.
- Hesap bağlanırsa kitaplık YouTube sekmesinde **Listem'in altında** aynı akordiyon olarak görünüyor; açık/kapalı durumu hatırlanıyor. Ses, eşitleme ve menü düğmeleri tek satırda.

## 6.27 (06.11.2026) — Listeyi YouTube'dan yenile (kurulumsuz yol)
- YouTube sekmesinde her liste grubunun başlığına **↻ Yenile** düğmesi eklendi. Dokununca liste YouTube'dan yeniden okunuyor ve sonradan eklenen şarkılar listenin sonuna geliyor. Var olanlara ve Tını'da sildiklerine dokunulmuyor.
- Herkese açık ve **liste dışı** listelerde çalışıyor; Google girişi ya da kurulum gerekmiyor.
- Ayarlarda YouTube arama anahtarı varsa çalma sürerken de yenileniyor; yoksa müzik duraklatılıp yenileniyor.
- Gizli liste okunamazsa "YouTube'da Liste dışı yap" diye uyarıyor.

## 6.26 (06.11.2026) — YouTube Music hesabım
YouTube sekmesinde **YouTube Music hesabım** bölümü var. Google'ın resmî yolunu kullanıyor: OAuth, yalnız okuma izni (`youtube.readonly`) ve YouTube Data API v3. Ücretsiz.

**Kurulum (bir kez):** kendi Google Cloud projende Web türünde bir OAuth istemcisi oluştur. Yönlendirme adresleri:
- `https://aaskinkk-cloud.github.io/musikisinaz/`
- `https://ahmet-uygulamalar.pages.dev/musikisinaz/`

İzin ekranı "Test" durumunda kalabilir; kendi Gmail adresini test kullanıcısı olarak ekle. Ardından istemci kimliğini Tını'ya yapıştır. Adımlar ve bağlantılar uygulamada "Kur ve bağlan" altında.

**Görünenler:**
- Beğendiklerim (YT Music beğenileri dahil).
- Kendi oluşturduğun listeler: **gizli ve liste dışı olanlar dahil**, kapak ve 🔒/🔗 rozetleriyle.
- Abone olduğun kanallar/sanatçılar ve onların videoları.
- Kendi kanalına yüklediklerin.
- Kitaplıkta arama ve ses kaydırıcısı. Çalma, duraklatma, önceki ve sonraki için mevcut YouTube oynatıcısı kullanılıyor.

**Çalma:**
- Bir liste çalınınca Listem'e "YT Music · liste adı" grubu olarak eşitleniyor; "Çal", "Karışık" ve "Listeme" düğmeleri var.
- Herkese açık ve liste dışı videolar uygulamanın içinde çalıyor.
- **Gizli** videoları YouTube başka uygulamalarda oynatmıyor; bunlara dokununca YouTube uygulaması açılıyor.

**Açılışta çal:**
- Hesap ilk bağlandığında "Açılışta ne çalsın?" **YT Music** oluyor (varsayılan açık). Son çalınan liste, yoksa Beğendiklerim çalıyor.
- Telefon ya da tarayıcı sesli otomatik başlatmayı engellerse tek dokunuşluk büyük **Çal** düğmesi çıkıyor.
- Kapatmak için Ayarlar → Çalma → Açılışta ne çalsın ya da hesap menüsü.

**Güvenlik:**
- Kodda anahtar ya da belirteç yok. İstemci kimliği kullanıcı tarafından giriliyor ve gizli bilgi değil.
- Erişim belirteci yalnız oturum boyunca tutuluyor (~1 saat).
- Dönüşte `state` doğrulanıyor.
- Kitaplık kopyası telefonda kalıyor; çalmak için yeniden giriş gerekmiyor, yalnız eşitleme için gerekiyor.

**APK:** Google, uygulama içi tarayıcıda girişe izin vermiyor. Bu yüzden giriş telefonun tarayıcısında açılıyor; bitince "Tını Çalar'a dön" ile `tini://ytm` bağlantısı uygulamaya dönüyor. Bu özellik için yeni APK gerekiyor.

**Resmî API'de olmayanlar (yapılamaz):**
- YT Music'te kaydedilen albümler ve başkalarının listeleri.
- Beğenmeden kitaplığa eklenen şarkılar.
- YT Music'e yüklenen kişisel müzik dosyaları.
- Dinleme geçmişi.

Çerez ya da gizli API kullanan resmî olmayan yollar YouTube kurallarına aykırı olduğu için kullanılmadı.

## 6.25 (01.11.2026) — Klasikte sanatçı resmi ve görsel ekolayzır
- **LCD'de sanatçı resmi:** sol üst ekranda, spektrumun yanında çalan şarkının sanatçısının küçük resmi var.
  - Turuncu çerçeveli ve parlıyor: yeşil temada siyah iç çizgiyle, gümüş-mavide beyaz iç halkayla.
  - YouTube'da başlıktaki "Sanatçı - Şarkı" kısmından sanatçı bulunuyor, bulunamazsa video kapağı gösteriliyor. Resim gelmezse baş harf çıkıyor.
- **Ekolayzır penceresinde AYAR | GÖRSEL anahtarı** (pencere başlığında). Seçim hatırlanıyor.
  - AYAR: kaydırıcılar, dans ve hazır ayarlar olduğu gibi duruyor.
  - GÖRSEL: kaydırıcıların yerine büyük spektrum geliyor. Yalnız görüntüdür; EQ ayarları ve ses değişmiyor.
- **Beş görsel çeşidi:**
  - **ÇUBUK:** LED parçalı çubuklar ve düşen tepe çizgileri.
  - **AYNA:** ortadan aşağı-yukarı simetrik çubuklar.
  - **DALGA:** parlayan osiloskop çizgisi.
  - **NOKTA:** LED nokta matrisi.
  - **HALKA:** ortada sanatçı resmi, çevresinde dönen dairesel spektrum.
- Her çeşit temanın renklerinde çiziliyor: yeşilde yeşil-sarı-kırmızı ve beyaz tepeler, gümüş-mavide mavi-beyaz ve turuncu tepeler.
- Yerel şarkılarda gerçek ses verisi kullanılıyor (EQ açıkken); YouTube'da ritim taklit ediliyor.
## 6.24 (31.10.2026) — Hızlı kutulara son dokunuş
- Gün batımı temasındaki dört hızlı kutu (Tümünü Çal · Favorilerim · Son Çalınan · Karışık): simge kendi renginde yumuşak bir halkanın içinde, yazı küçültüldü (kutuya sığar, kenara değmez), kutular cam görünümlü, üstte ince ışık, basınca hafif içe çökme.

## 6.23 (31.10.2026) — Gün batımı teması yeniden tasarlandı
- **Manzara:** derin lacivertten mora ve turuncuya geçen gökyüzü, parlayan güneş ve halesi, ışıklı kıyı kasabası, denizde güneş yolu, martılar; kenarlarda hafif karartma.
- **Manşet:** el yazısıyla "Müziğin En Güzel Hâli…" ve turuncu kıvrım. Yazı tipi uygulamanın içine gömülü, internetsiz de çalışıyor. Yanında çizim bir çay bardağı, Şimdi Dinle düğmesi ve sayfa noktaları.
- **Liste:** hızlı kutular buzlu beyaz cam. Altta hareketli ekolayzır simgeli "Şarkılarım" başlığı ve şarkı sayısı/süresi. Şarkılar tek parça, köşeleri yuvarlak cam bir listede; kapaklar büyüdü. Yinelenen Tümünü çal/Karıştır şeridi bu temada gizli.
- **Üst ve alt çubuklar:** üst çubuk koyu cam, simgeleri beyaz. Mini çalar ve sekmeler buzlu beyaz cam, çal düğmesi parlayan turuncu.
- **Çalma ekranı:** bulanık manzara; yuvarlak kapak turuncu haleyle parlıyor, çevresinde yavaşça dönen ışık yayı var. Çal düğmesi büyük ve turuncu, favori kalbi turuncu.

## 6.22 (31.10.2026) — Tek görünüm seçici
- Üstteki güneş/ay düğmesi artık **Görünüm seç** listesini açıyor: Otomatik · Koyu · Açık · Gün batımı · Klasik Winamp yeşil · Klasik Winamp gümüş-mavi.
- Klasik görünümdeki **TEMA** düğmesi de aynı listeyi açıyor; klasikten modern bir görünüme tek dokunuşla geçilebiliyor.
- Ayarlarda görünüm seçenekleri ilk bölüme taşındı (**Görünüm ve sekmeler**, açık geliyor). Klasik yeşil ve Klasik mavi de orada.

## 6.21 (31.10.2026) — Klasik görünüm sekmelerde de kalıyor
- Klasik görünümde YouTube, Ayarlar, Spotify ya da Kuyruk sekmesine geçince klasik görünüm artık kapanmıyor. Sayfa klasik pencerenin içinde ("TINI · YOUTUBE" vb.) açılıyor.
  - Başlık, üst çubuk (Web · Araç · Tema · Ekle), çalma düğmeleri ve alt sekmeler yerinde kalıyor.
- Sayfalar temanın renklerine bürünüyor:
  - Yeşil: siyah zemin, yeşil yazı, kabartma gri düğmeler, altın ana düğmeler.
  - Gümüş-mavi: gümüş zemin, hap düğmeler, mavi LCD giriş kutuları, beyaz kartlar.
- Kitaplık sekmesi ya da sayfa başlığındaki × klasik çalara (ekran, EQ, liste) geri dönüyor. Ekolayzır sekmesi klasik EQ penceresini açıyor.
- YouTube videosu klasik pencerenin içindeki oynatıcı alanında görünüyor.
- Klasik görünüm kapatılınca son açık sayfa modern arayüzde aynen sürüyor.

## 6.20 (31.10.2026) — Klasik görünümde üst ve alt menüler
- Klasik görünümde başlığın altına üst çubuk eklendi: **WEB** (internette müzik ara), **ARAÇ** (araç modu), **TEMA** (◐ yeşil ↔ gümüş-mavi) ve **EKLE**.
- En alta modern arayüzdeki sekmeler geldi: Kitaplık · YouTube · Ekolayzır · Ayarlar. Ayarlarda gizlediğin sekmeler burada da gizli kalıyor.
  - Ekolayzır sekmesi klasik görünümden çıkmadan EQ penceresini açıp kapatıyor ve açıkken yanık görünüyor.
  - Diğer sekmeler ilgili modern sayfaya geçiyor.
- Her iki tema kendi tarzında: yeşilde kabartma gri düğmeler ve yeşil simgeler, gümüş-mavide gümüş hap düğmeler ve lacivert sekme çubuğu.
- Başlıktaki ayrı ◐ düğmesi kaldırıldı; aynı işi artık üst çubuktaki TEMA görüyor.

## 6.19 (31.10.2026) — Gün batımı teması, EQ ışık hüzmeleri
- **Gün batımı** (Ayarlar → Görünüm: Otomatik · Koyu · Açık · Gün batımı): modern arayüzün yeni görünümü.
  - Arka planda gün batımı manzarası var (uygulamanın kendi çizimi, ek dosya yok); cam kartlar ve turuncu vurgular.
  - Kitaplık başında "Müziğin En Güzel Hâli…" manşeti, Şimdi Dinle düğmesi ve dört hızlı kutu: Tümünü Çal, Favorilerim, Son Çalınan, Karışık.
  - Çalma ekranında koyu manzara, yuvarlak kapak ve çevresinde turuncu hale; büyük turuncu çal düğmesi. Mini çalar ve alt sekmeler cam görünümünde.
- Klasik görünümün başlığına **◐** düğmesi eklendi: Klasik yeşil ve Gümüş-mavi arasında tek dokunuşla geçiş yapıyor.
- Gümüş-mavide dans sırasında her EQ düğmesinin altında mavi ışık hüzmesi yükselip iniyor, düğmenin üstünde parıltı var.

## 6.18 (31.10.2026) — Tema seçici, ayrıntılı gümüş-mavi
- Varsayılan tema yine **Klasik yeşil**. ≡ → **Tema ›** artık liste açıyor (Klasik yeşil · Gümüş-mavi); yeni temalar buraya eklenecek.
- Gümüş-mavi ayrıntıları:
  - Süre, şarkı adı ve kbps/kHz tek mavi LCD ekranda; kaydırıcılar ve EQ/PL gümüş tepside.
  - Ekolayzırda sekme başlık ve çerçeveli bant alanı; bantlar arasında noktalı çizgiler; 0 dB altı gölgeli; ölçek köşeli ve çentikli.
  - Çalma listesinde kabartma başlık ve köşede boyutlandırma ızgarası.
  - Alttaki süre kutusu iki satırlı mini LCD.

## 6.17 (31.10.2026) — Gümüş-mavi tema
- Klasik görünüme ikinci tema geldi: gümüş metal paneller, noktalı mavi LCD ekranlar, yuvarlak gümüş çalma düğmeleri, lacivert hap düğmeler, yuvarlak EQ düğmeleri ve mavi çalma listesi.
- Yerleşim aynı, yalnız görünüm değişti. Dans eden EQ düğmeleri de temaya uyuyor (yuvarlak, mavi parıltı).
- Varsayılan tema gümüş-mavi. Değiştirmek için başlıktaki ≡ menüsünde **Tema** seçeneği var; seçim hatırlanıyor.

## 6.16 (31.10.2026) — Dans eden ekolayzır
- Klasik görünümde ekolayzır çubuğuna **DANS** düğmesi eklendi (varsayılan açık). Şarkı çalarken ekolayzır düğmeleri müziğe göre oynuyor.
- **Yalnız görüntü:** sese, ekolayzır ayarlarına ve hazır ayarlara dokunmuyor. Durunca ya da duraklatınca düğmeler gerçek ayarlarına dönüyor.
- Bir banda dokununca dans duruyor ve gerçek düğmeler çıkıyor; elini çektikten 2,5 sn sonra dans yeniden başlıyor.
- Yerel şarkılarda gerçek frekans verisi kullanılıyor (EQ açıkken). YouTube'da tarayıcı ses verisine erişim vermediği için ritim taklit ediliyor (~126 vuruş/dk).

## 6.15 (31.10.2026) — Son eklenenleri geri al
- YouTube listesi ⋯ menüsü → **Son eklenenleri geri al…**: son 14 günde eklenen şarkılar yeniden eskiye, eklenme saatiyle listelenir.
- Bir seferde topluca gelenler ("toplu (20)") hazır işaretli, tek tek eklediklerin işaretsiz gelir; kontrol edip **Seçilenleri sil**.
- Eklenme zamanı her kaydın kimliğinden okunur; eski kayıtlar için de çalışır.

## 6.14 (31.10.2026) — YouTube listesi sadeleşti
- **Arama artık yalnız şarkı (video) döndürür.** Listeye 20 şarkı dolması, arama sonuçlarında çalma listelerinin çıkıp dokununca tümünün eklenmesinden kaynaklanıyordu. Çalma listesi sonuçları yalnız aramada "liste" / "playlist" geçerse gelir.
- Üst çubuktaki yeni simge düğmeleri soluk ve çerçevesiz.
- YouTube listesindeki her şarkının önünde **✕**: ilk dokunuş "Sil?" der, 3 sn içinde ikinci dokunuş siler.

## 6.13 (31.10.2026) — Albümden seçerek ekle
- Arama sonucundaki şarkıya dokununca şarkı çalar ve hemen **albümün şarkı listesi** açılır: yalnız seçtiğin şarkı işaretli (♪), listende olanlar soluk. İstediklerini işaretle → **Seçilenleri ekle**; hiçbirini istemiyorsan **Yalnız bu şarkı**. Artık albümün tamamı kendiliğinden eklenmez.
- Eklenenler albüm adıyla ayrı liste olarak durur (albüm sırasıyla).

## 6.12 (31.10.2026) — Modern başlık simgeleri
- Tını yazısının yanındaki simgeler yenilendi: ince çizgi, yumuşak zeminli yuvarlak kutular. İnternette ara → küre+büyüteç (kitaplık aramasından ayrışır), araç → yeni önden araç simgesi, tema → açıkta ay / koyuda güneş, ＋ gölgeli.
- Yeni araç simgesi uygulamanın her yerinde (araç modu düğmeleri dahil) kullanılır.

## 6.11 (31.10.2026) — Albümü sor
- YouTube aramasından bir şarkıyı çaldığında ya da eklediğinde şarkı hemen çalar; Tını arka planda şarkının **albümünü** bulur (YouTube Music albüm listesi) ve sorar: **Albümün tamamını ekle (n yeni şarkı)** · **Yalnız bu şarkı**.
- "Tamamını ekle" → albüm, YouTube listende **ayrı liste** olarak durur ("Albüm: Ad — Sanatçı"), albüm sırasıyla; çalan şarkı kesilmez, zaten olan şarkılar tekrar eklenmez.
- Albüm bulunamazsa soru çıkmaz. Sonuçlar telefonda saklanır (aynı şarkı için tekrar aranmaz). "Bir daha sorma" ya da Ayarlar › YouTube ve Spotify › **Albümü sor** ile kapatılır.
- Albüm araması API anahtarının günlük hakkından yer (şarkı başına bir arama).

## 6.10 (31.10.2026) — Liste bul
- YouTube sayfasında arama kutusunun altında küçük **Liste bul: YouTube Music · YouTube** düğmeleri: dokununca uygulamanın kendisi (listelerin sayfası) açılır. Listeyi bul → Paylaş → Bağlantıyı kopyala → Tını'ya dön → 📋 (dönüşte 📋 vurgulanır ve ipucu çıkar).

## 6.9 (31.10.2026) — YouTube sayfası sade
- **Tek kutu:** "Ara ya da bağlantı yapıştır" — bağlantı yapıştırılırsa listeye ekler, yazı yazılırsa arar (ayrı bağlantı kutusu kalktı); yanında 📋 yapıştır ve 🔍.
- **Küçük düğmeler:** oynatıcı altında ⇄ (listeler arası karışık) · ⏮ · ▶ · ⏭ · ▶YouTube (YouTube uygulamasında arka planda, Premium). Büyük "Arka planda çal" düğmesi simgeye dönüştü.
- **Listem başlığı:** ⇄ · Seç · ⋯ (Hepsini sırayla çal · Seç · Tekrar eden videoları temizle · Tümünü çalma listesine ekle · Bir YouTube listesini kaldır).
- **Listeler arası karışık çalma:** ⇄ → hangi listeler karışsın seç (tek tek eklediklerin de ayrı bir seçenek) → hepsi tek karışık sırada çalar; seçim hatırlanır.
- Liste başlıklarındaki ▶ ⇄ 🗑 düğmeleri küçültüldü, ince çerçeve. "Bilmen gerekenler" katlanır bilgi oldu.
- Çalma mantığına dokunulmadı.

## 6.8 (31.10.2026) — APK'da YouTube hesabına giriş (Premium → reklamsız)
- Reklam, **API anahtarıyla ilgili değildir**; anahtar yalnız aramaya yarar ve hangi Google hesabının anahtarı olursa olsun aynı çalışır.
- Reklamsız çalma için oynatıcının **Premium hesaba girişli** olması gerekir. APK'da: Ayarlar › YouTube ve Spotify › **YouTube hesabı (reklamsız) › Giriş yap** → Google girişi uygulamanın içinde açılır → giriş bitince Tını'ya kendiliğinden dönülür. Bir kez yeterli; satırda "Giriş yapıldı ✓" görünür.
- APK: üçüncü taraf çerezlere izin (YouTube oynatıcısı hesabı tanısın), Google girişini engelleyen "wv" işareti tarayıcı kimliğinden çıkarıldı. **Yeni APK'yı kurmak gerekir.**

## 6.7 (31.10.2026) — Dokun çal, basılı tut menü
- Klasik görünümde şarkıya **dokun → çalar**; **basılı tut → kısa menü** (tek sütun, sağda): üstte ⤒ ▲ ▼ ⤓ (taşırken açık kalır) ve 6 seçenek — Sıradaki olarak çal · Çalma listesine ekle · Listeden çıkar · Pasife al · Çoklu seçim · Şarkıyı sil (iki dokunuş, dosya telefonda kalır).
- Çoklu seçimde İŞLEM aynı menüyü seçilenler için açar ("Çoklu seçim" yerine "Seçilenleri çal").

## 6.6 (31.10.2026) — Klasik görünümde şarkı menüsü
- **Şarkıya dokun → menü açılır** (Winamp tarzı, iki sütun): ⤒ ▲ ▼ ⤓ (taşırken menü açık kalır, satır vurgulu ilerler) · Çal · Sıradaki çal · Listeye ekle · Şarkı bilgisi · Listeden çıkar · Pasife al · Kitaplıktan sil (iki dokunuş) · Telefondan sil · Birden çok seç.
- Menü açıkken **aynı şarkıya yine dokun → çalar**. Menünün dışına dokun → kapanır.
- **Alt çubuk her zaman tek sıra:** + EKLE · ARA · TÜMÜ · SEÇ. ARA'da kutu aynı sıraya açılır (✕ kapatır). Seçimde: İŞLEM (n) · TÜMÜNÜ SEÇ · BİTTİ — İŞLEM aynı menüyü seçilenler için açar. Satıra basılı tutmak da seçimi başlatır.
- 6.5'teki ikinci düğme sırası kaldırıldı.

## APK düzeltmesi (30.10.2026) — arka planda 2–3 şarkıdan sonra durma
- Şarkı geçişindeki çok kısa duraklamada uygulama "çalma bitti" sayılıp Android'in arka plan korumasından çıkıyordu; birkaç dakika sonra telefon uygulamayı uyutunca sıradaki şarkıya geçilemiyordu. Artık geçişlerde koruma sürer; yalnız gerçekten 45 sn'den uzun duraklatılınca bırakılır (bildirim kalır, oradan yeniden çalınır).
- Sayfa arka planda "görünmez" sayılmaz (iki yoldan da korunur) → zamanlayıcılar kısılmaz.
- İlk açılışta bir kez **pil kısıtlaması yok** izni istenir (Samsung'un pil tasarrufu arka plandaki çalmayı durdurmasın).
- **Yeni APK'yı kurmak gerekir** (eskinin üzerine).

## 6.5 (30.10.2026) — Klasik görünümde liste düzenleme
- **Seçim modu:** çalma listesinde bir satıra **basılı tut** ya da alttaki **SEÇ**'e dokun → satırlara dokunarak seç (☑).
- **▲ / ▼** seçilenleri bir sıra yukarı/aşağı taşır (birden çok seçili satır birlikte taşınır).
- **ÇIKAR** listeden çıkarır (şarkı kitaplıkta kalır; çalan şarkı çıkarılırsa sıradakine geçer).
- **PASİF** pasife alır (Listeler › Pasif müzikler'den geri alınır).
- **SİL** kitaplıktan kaldırır — yanlışlıkla olmasın diye **iki kez** dokunulur; dosyalar telefonda kalır.
- **⋯** Tümünü seç · Seçimi temizle · En üste / En alta taşı · Seçilenleri çal · Sıradaki olarak çal · Çalma listesine ekle · Telefondan da sil (tek şarkı) · Listeyi karıştır (çalan başta) · Listeyi çalma listesi olarak kaydet · Listeyi temizle.
- **BİTTİ (n)** seçim modundan çıkar. YouTube listesinde ▲▼ ve ÇIKAR çalışır; aramadayken PASİF, SİL ve ⋯ (sıraya/listeye ekle).
- Kitaplık listesinde düzenleyince görünen sıra kuyruk olur; ▶ ile o sırayla çalar.

## 6.2 (30.10.2026) — Klasik görünüm tek ekran
- Klasik görünüm telefon ekranına tam sığar ve hiçbir yerde boşluk bırakmaz (üstte kamera şeridi yok, kenarlar ve alt sıfır; TINI yazısı solda, kamera deliğinin altında kalmaz — 6.4): sayfa yukarı-aşağı kaymaz, başlık en üstte, alt çubuk (+ Ekle · Ara · Tümü) ekranın içinde.
- Çalma listesi kendi içinde kayar; sağda Winamp tarzı **asansör** (sürükle ya da çubuğa dokun). Çalan şarkı listede görünür tutulur.
- Ekolayzır sürgüleri kısa ekranlarda biraz kısalır, listeye yer açılır; frekans yazıları (ÖN, 60 … 16K) her ekran boyunda görünür (6.3).

## 6.1 (30.10.2026) — Sanatçı fotoğrafları
- Kapağı olmayan şarkılarda harf yerine **sanatçının fotoğrafı** (Deezer, ücretsiz, anahtarsız). Bulunan fotoğraflar telefonda saklanır, bir daha indirilmez; internet yokken ya da bulunamazsa harf kalır. "Türkü", "Music", "Bilinmeyen" gibi genel etiketler aranmaz; ad tam eşleşmezse fotoğraf konmaz.

## 6.0 (28.10.2026) — Android uygulaması + klasik görünüm
- **Android uygulaması (APK)** — yukarıdaki tablo.
- **Klasik görünüm (Winamp tarzı):** Ayarlar › Görünüm ve sekmeler › Klasik görünüm › Aç. Yeşil süre ekranı (dokun: kalan/geçen), kayan şarkı adı, spektrum, kbps/kHz, ses ve denge, konum çubuğu, ⏮ ▶ ‖ ■ ⏭ ⏏, ışıklı Karışık/Tekrar; 10 bant ekolayzır (ön yükseltme, hazır ayarlar, eğri) ve çalma listesi (ara, + Ekle, Tümü). EQ/PL pencereleri gizler; ekranın tamamını kaplar. "Açılışta klasik görünüm" seçilebilir.
- Tarayıcı sekmesinde açılınca "Uygulama olarak yükle" düğmesi.
- Büyük yazı boyutunda yana kayma giderildi.

## 5.13 (23.10.2026) — Tam ekran düğmesi geri
- Kurulu uygulamada gizlenen tam ekran düğmesi yeniden görünür ve çalışır. Düğmeye basınca Chrome kendi "Tam ekrandan çıkmak için…" uyarısını bir kez gösterir (tarayıcı kuralı). Dokununca kendiliğinden tam ekran isteği gönderilmez.

## 5.12 (22.10.2026) — Kurulu uygulamada tam ekran düğmesi
- Ana ekrandan yüklenen uygulama baştan tam ekran açıldığı için tam ekran düğmesi gizlendi ve basılsa da tam ekran isteği gönderilmez. Önceden düğmeye basınca uyarı çıkıyor, sayfa yeniden diziliyor, yazılar kayboluyor / sayfa değişiyordu.

## 5.11 (22.10.2026) — Tam ekran uyarısı kesin çözüm
- Sayfanın kendiliğinden tam ekrana geçme istekleri (ilk dokunuşta, açılışta, dosya seçiciden dönünce) **tamamen kaldırıldı**; Chrome'un "Tam ekrandan çıkmak için…" uyarısı ekrana dokununca artık çıkmaz. Tam ekran isteği yalnız tam ekran düğmesine basınca gönderilir. Ana ekrandan yüklenen uygulama zaten tam ekran açılır.

## 5.10 (22.10.2026) — Açılışta tam ekran
- Ana ekrandan açılınca uygulama **doğrudan tam ekran** gelir (`manifest.webmanifest`: `"display": "fullscreen"`). Tarayıcı içinden tam ekran isteği gönderilmediği için Chrome'un "Tam ekrandan çıkmak için…" uyarısı da çıkmaz.
- Daha önce yüklenmiş simge eski ayarla açılabilir: simgeyi kaldırıp Chrome › ⋮ › **Uygulamayı yükle** ile yeniden yükle.

## 5.9 (22.10.2026) — Sessiz ekran
- **Tam ekran uyarısı:** Ana ekrandan açılan (kurulu, tam ekran) uygulamada içeriden tam ekran isteği gönderilmez → Chrome'un "Tam ekrandan çıkmak için yukarıdan sürükleyip…" uyarısı çıkmaz. Chrome sekmesinde tam ekrana her girişte bu uyarıyı tarayıcı kendisi gösterir; sayfa kapatamaz.
- **Kelimeye dokununca Google paneli:** Chrome'un "Dokunarak ara" paneli açılmasın diye sayfa (ve içindeki çerçeveler) dokunuşu kendisi karşılar. Uzun basıp seçme çalışır.
- Blok `/* SESSİZ EKRAN */` adıyla `index.html`'in başındadır; tüm uygulamalarda aynıdır.

Tını: telefondaki şarkılarını çalan ücretsiz müzik çalar. 10 bant ekolayzır, vokal azaltma (yalnız müzik), sessizlik atlama, uyku zamanlayıcısı, araç modu, çalma listeleri, YouTube ve Spotify listeleri.

**Uygulamayı aç:** https://aaskinkk-cloud.github.io/musikisinaz/

## Özellikler

| | |
|---|---|
| **Kitaplık** | Telefondaki şarkılar; şarkı, albüm, sanatçı ve liste görünümü. 6 dakikadan uzun kayıtlar **Albüm** olur: dokununca içindeki şarkılar listede alt alta açılır, sırayla ya da kendi içinde karışık çalar |
| **Ekolayzır** | 10 bant, ön yükseltme, bas güçlendirici, stereo denge |
| **Vokal** | Tümü · Yalnız müzik (vokali azalt/kapat) · Yalnız sözler |
| **Şarkı bölümleri** | Sözlü yerleri ya da müzik aralarını atlayarak çalma (bölümleri şarkının kendisinden bulur) |
| **Akıllı çalma** | Sessizlik atlama, kesit (başlangıç-bitiş), süre sınırı, uyku zamanlayıcısı |
| **Şarkıya özel hız** | Çalma ekranında 1× · 1,1 · 1,2 · 1,3 · 1,5 — o şarkı hep bu hızda çalar |
| **Müzikle video çek** | Müzik durmadan Tını içinden kamera ile video kaydı (ortam sesi ya da müzik temiz + sesin) |
| **Diğer şarkıları getir** | Çalarken ⋮ menüsünden: *Sanatçının diğer şarkıları* / *Albümün diğer şarkıları* (telefondakiler + YouTube listendekiler) |
| **Benzer adlı sanatçılar** | Neşet Ertaş · NEŞET ERTAŞ · Neset Ertas · "feat." ekli adlar tek sanatçıda toplanır |
| **Sıralama** | Kuyruk, çalma listesi ve YouTube listende ⋮⋮ tutamağını **0,3 sn basılı tut + sürükle**; hızlı kaydırma yanlışlıkla taşımaz |
| **Çalma ekranı** | Tek sayfa; kapağı sola/sağa kaydır → sonraki/önceki şarkı; kapağın sağına/soluna çift dokun → ±10 sn; üstte sıra ve sıradaki şarkı |
| **Şarkılar arası geçiş** | Biten şarkı kısılır, yenisi yavaşça açılır (3/6/10 sn) |
| **Kaldığım yer** | 10 dk+ kayıtlar kaldığı saniyeden başlar |
| **İstatistik** | Bugün, son 7 gün, en çok dinlenen şarkı ve sanatçılar |
| **Ücretsiz sürümü bul** | İnternette ara → İnternet Arşivi (yasal, ücretsiz) ve YouTube'da bulur; tek dokunuşla listeye ekler |
| **YouTube çalma ekranı** | Alt oynatıcı son çalan kaynağı (yerel / YouTube / Spotify) iki satırda gösterir; YouTube'da dokununca tam ekran: video, ilerleme, ±10 sn, önceki/sonraki, videoya özel hız, kesit, uyku, tekrar; bilgi kartını kaydırınca video değişir |
| **Basit mod** | Ayarlar › Görünüm › Basit mod: büyük yazı ve düğmeler; kuyruk, ekolayzır ve ayrıntılı ayarlar gizlenir (silinmez). Üstteki "Basit ✕" ile tek dokunuşla çıkılır |
| **Seçerek ekleme** | Birden çok dosya eklerken liste açılır, istediklerini işaretlersin; kitaplıktan kaldırdıkların işaretsiz gelir, "Yeniden tara" onları geri getirmez |
| **Telefonda YouTube Music'e geç** | YouTube'dan çalarken mini oynatıcıdaki kırmızı düğme ya da YouTube çalma ekranındaki *YouTube Music'te sürdür* düğmesi şarkıyı kaldığı yerden YouTube Music (ya da YouTube) uygulamasında açar, Tını durur. Telefonda ana ekrana dönünce otomatik geçişi tarayıcı engeller; bu yüzden tek dokunuş |
| **Bilgisayarda YouTube Music'e geç** | Bilgisayarda Tını küçültülünce ya da arkada kalınca YouTube'dan çalan şarkı kaldığı saniyeden YouTube Music (ya da YouTube) penceresinde sürer, Tını durur. Bir kez *açılır pencere izni* gerekir (Ayarlar › YouTube ve Spotify › İzin nasıl verilir?). Elle geçiş: şarkı menüsü › *YouTube Music'te sürdür* |
| **Ayarlar akordiyon** | Bölümler katlanır; açılışta yalnız ilk bölüm (Görünüm ve sekmeler) açık. Kaydırırken ya da parmak kayınca düğmeler tetiklenmez (yanlışlıkla dokunma koruması) |
| **Sekme gizleme** | Kuyruk ve Spotify sekmeleri varsayılan gizli; Ayarlar › Görünüm ve sekmeler'den açılır. Kuyruğa çalma ekranından her zaman ulaşılır |
| **Tek satır üst alan** | Kitaplıkta arama · Şarkı/Albüm/Sanatçı/Liste · sıralama menüsü tek satırda; 🔍 dokununca arama kutusu açılır (✕ kapatır). Sıralama, Yeniden tara ve Pasif müzikler sağdaki menüde; şarkı sayısı ve süre Tümünü çal kartında |
| **Ferah kitaplık** | Tümünü çal / Karıştır çubuğu ve her şarkı ince çerçeveli, zeminli ayrı kartta; çalan şarkı vurgulu |
| **Klasik görünüm (Winamp tarzı)** | Ayarlar › Görünüm ve sekmeler › Klasik görünüm. Çalar, 10 bant ekolayzır ve çalma listesi tek ekranda; aynı kitaplık ve kuyruk. × ya da geri tuşu modern görünüme döndürür |
| **Pasif müzikler** | Şarkının ⋮ menüsünden *Pasife al*: kitaplıkta görünmez, çalınmaz, kuyruktan çıkar. Albüm/sanatçı sayfasında tümü birden pasife alınabilir. *Listeler › Pasif müzikler*'de görünür; *Aktif yap* / *Tümünü aktif yap* ile geri gelir (favori, çalma sayısı korunur) |
| **Tekrar yükleme yok** | Dosya eklerken kitaplıkta (aktif) ya da Pasif listesinde olan dosyalar ve aynı seçimde iki kez gelenler atlanır |
| **YouTube albüm** | "albüm/album" içeren aramada yalnız uzun tek videolar (tam albüm) gelir; oynatma listesi aktarılırken hangi videoların alınacağını seçersin |
| **Araç modu** | Büyük düğmeler, kaydırarak şarkı değiştirme |
| **Sanatçıyla birlikte** | Sanatçı/albüm sayfasında ve aramada, YouTube listendeki aynı sanatçının şarkıları altta; hepsini birlikte çal |
| **Listeler arası karışık** | YouTube sayfasında ⇄: seçtiğin YouTube listelerinin bütün şarkıları tek karışık sırada çalar |
| **YouTube ve Spotify** | Resmi oynatıcılarla liste; bağlantı yapıştırarak ekleme; YouTube listeleri başlık altında toplanır: sırayla ya da karışık çal, tek dokunuşla kaldır |

## Kurulum

Chrome'da adresi aç → menü → **Ana ekrana ekle**. İnternetsiz de çalışır; yeni sürüm çıkınca ekranda "Yenile" görünür.

## Gizlilik

Dosyaların ve verilerin **yalnız cihazında** işlenir ve saklanır; hiçbir sunucuya gönderilmez.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `index.html` | Uygulamanın tamamı (tek dosya) |
| `sw.js` | Çevrimdışı önbellek ve sürüm güncelleme |
| `manifest.webmanifest`, `icon-*.png`, `icon.svg` | Ana ekran simgesi ve uygulama bilgileri |
| `index.cloudflare.html` | Cloudflare kopyası için kaynak (simge adları farklı) |
| `tini.apk` | Android uygulamasının siteden indirilen kopyası (derleme her seferinde günceller) |
| `android/` | Android uygulaması (WebView kabuğu, çalma hizmeti, simgeler) |
| `.github/workflows/android.yml` | APK'yı derleyip *android* sürümüne yükler |

## Sürüm

**6.39** — MYT: albüm/sanatçı/liste vitrini, Tümünü çal/Karıştır arama satırında, YouTube görüntüsü alt çalar kapağında.

**6.38** — MYT: tek satır uzun liste, basılı tut menü, tam ekran, küçük YouTube resimleri; Kuyruk sekmesi gizli.

**6.37** — Sadeleştirme (Gün batımı, Yumuşak, Klasik yumuşak kaldırıldı); MYT görünümü ve renk seçimi.

**6.31** — Yumuşak (neumorfik) tema; sayfa büyümesi kilitlendi.

**6.30** — Mini çalar cam görünüm (filigran, dalga), Önceki düğmesi.

**6.29** — Ana sayfada 3 satırlı ritimli mini çalar (ışık çubukları + tam kontrol düğmeleri).

**6.28** — YouTube Music kartı: Ayarlar'da / Listem altında akordiyon.
**6.27** — Liste gruplarına ↻ YouTube'dan yenile (liste dışı listeler, kurulumsuz).
**6.26** — YouTube Music hesabım: OAuth ile beğeniler, gizli/liste dışı listeler, abonelikler, yüklenenler; açılışta çal.
**6.25** — Klasikte LCD'de sanatçı resmi; EQ penceresinde GÖRSEL kip (5 spektrum çeşidi).
**6.23** — Gün batımı teması baştan: yeni manzara, gömülü el yazısı, çay bardağı, cam liste, dönen ışık halkası.
**6.22** — Tek görünüm seçici (üst düğme, klasik TEMA, Ayarlar ilk bölüm).
**6.21** — Klasikte sekme sayfaları klasik pencere içinde ve tema renklerinde.
**6.20** — Klasik görünümde üst çubuk (Web · Araç · Tema · Ekle) ve alt sekmeler.
**6.19** — Gün batımı teması; klasikte ◐ tema düğmesi; mavide EQ ışık hüzmeleri.
**6.18** — Tema seçici (varsayılan yeşil); gümüş-mavi ayrıntılandı.
**6.17** — Klasik görünüme gümüş-mavi tema (≡ → Tema).
**6.16** — Klasik görünümde DANS: EQ düğmeleri müziğe göre oynar (yalnız görüntü).
**6.15** — Son eklenenleri geri al (toplu gelenler işaretli).
**6.14** — Arama yalnız şarkı; soluk üst düğmeler; YouTube listesinde ✕ ile onaylı silme.
**6.13** — Albüm şarkıları seçilebilir liste olarak; yalnız seçilenler eklenir.  
6.12 — Modern başlık simgeleri.  
6.11 — YouTube aramasından eklenen şarkının albümünü bulup ayrı liste olarak ekleme sorusu.  
6.10 — Liste bul: YouTube Music / YouTube uygulamasını açan küçük düğmeler.  
6.9 — YouTube sayfası sade; listeler arası karışık çalma; tekrarları temizle.  
6.8 — APK'da YouTube hesabına giriş (Premium → reklamsız).  
6.7 — Dokun çal, basılı tut kısa menü.  
6.6 — Klasik görünümde şarkıya dokununca menü; alt çubuk tek sıra.  
6.5 — Klasik görünümde listeden çıkarma, taşıma, pasif, silme (seçim modu).  
6.4 — Klasik görünümde üst, yan ve alt boşluklar kaldırıldı.  
6.3 — Ekolayzır frekans yazıları kesilmez.  
6.2 — Klasik görünüm tek ekrana sığar, listede asansör.  
6.1 — Kapaksız şarkılarda sanatçı fotoğrafı.  
6.0 — Android uygulaması (APK), klasik (Winamp tarzı) görünüm.  
5.8 — Kitaplık üst alanı 5 satırdan 2 satıra indi (arama, sekmeler ve sıralama tek satır; sayı Tümünü çal kartında).  
5.7 — Çalma ekranındaki A-B düğmesi kaldırıldı (alt çubuktan taşıyordu).  
5.6 — Ayarlar akordiyon + dokunma koruması, Kuyruk/Spotify sekmesi gizleme (varsayılan gizli), kitaplıkta çerçeveli ferah şarkı kartları.  
5.5 — Telefonda tek dokunuşla YouTube Music uygulamasına geçiş (mini oynatıcı + YouTube çalma ekranı düğmesi).  
5.4 — Bilgisayarda küçültünce YouTube'dan çalan şarkı YouTube Music'te kaldığı yerden sürer (açılır pencere izni gerekir); elle geçiş menüsü.  
5.3 — Pasif müzikler listesi: pasife alınan şarkılar yerel listede görünmez, çalınmaz; yüklerken aktif ve pasif dosyalar yeniden yüklenmez.  
5.2 — `?cal=1` ile açılınca telefondaki müzikler kaldığı yerden çalar (Milli Emlak › Multimedya › Tını bu adresi açar).  
5.1 — YouTube aramasında yalnız yazdığın sözcüklerin hepsi geçen videolar gelir ("Mahmut Tuncer fazile" → yalnız Fazile); diğerleri "Diğer sonuçları da göster" ile.  
5.0 — Seçerek ekleme, kaldırılan şarkıların hatırlanması, YouTube albüm araması ve listeden seçerek aktarma, ekran kapalıyken ağır inceleme yapılmaz, çalma günlüğü kalıcı.  
4.9 — Ekran kapalıyken kesintisiz şarkı geçişi (bitişe 0,3 sn kala sıradakine geçer; oynatıcı durmaz, kilit ekranı kumandası kaybolmaz); arka planda ses motoru beklenmez.  
4.8 — Ekran kapalıyken şarkı geçişinde ses kısık/sessiz kalma düzeltildi (yumuşak başlatma ve geçiş arka planda atlanır), çalma günlüğüne ses düzeyi ve sıra eklendi.  
4.7 — Liste bitince durmaz: baştan sürer, karışıksa her turda yeniden karıştırılır (Ayarlar › Liste bitince: Devam et / Dur); ekran kapalıyken çalma engellenirse otomatik yeniden dener; takılma bekçisi.  
4.6 — Kesik kesik çalma düzeltmesi (sistem durdurunca zorla yeniden çalma kaldırıldı), kilit ekranı kumandası her çalışta yeniden kurulur (YouTube dahil), Ayarlar'da çalma günlüğü, A-B en az 3 sn.  
4.5 — Basit mod.  
4.4 — YouTube tam ekran çalma ekranı; alt oynatıcı her zaman 2 satır ve çalan kaynağı gösterir; küçük video kutusu küçüldü.  
4.3 — Çalma ekranı her telefonda tek sayfa: İçerik/Hız/Ses özet düğmeleri, dokununca ayarlar açılır; yer kalmazsa kapak küçülür.  
4.2 — Tek sayfa çalma ekranı, kaydırarak şarkı değiştirme, 6 dk+ kayıtta Sonraki listedeki şarkıya geçer ("tek şarkı" işareti), YouTube/Spotify sekmesinde kendi kumandası, ücretsiz sürüm bulma, A-B, geçiş, kaldığım yer, istatistik.  
4.1 — Çalarken sanatçının/albümün diğer şarkılarını getir, benzer adlı sanatçıları birleştirme, basılı tut-sürükle sıralama, küçültünce ilk seferde susma düzeltmesi.  
4.0 — Şarkıya özel hız, müzik çalarken video çekme, sanatçı sayfasında YouTube şarkıları ve birlikte çalma, uzun adlar alt satıra geçer.  
3.9 — Albüm (6 dk+) alt listesi ve kendi içinde karışık çalma, YouTube listeleri başlık altında, sözlü/müzik bölümü bulma yenilendi, bölüm bölüm Ayarlar, "Telefondan da sil" yol göstericisi.  
3.8 — YouTube listesinden gelen şarkıları toplu kaldırma (Listeyi kaldır düğmesi, şarkı menüsü ya da liste bağlantısı).  
3.7 — Arama motorları için sayfa bilgileri ve README.  
3.6 — Açılışta kaynak seçimi, sekmeler arası kaydırma, Spotify sekmesi.
