# CLAUDE.md — Ahmet Aşkın Küçükkaya projeleri (aaskinkk-cloud)

Dil: Türkçe. Yanıtlar kısa ve yoğun; giriş, övgü, tekrar yok.

## 1. Planlama
- 3+ adımlı veya mimari kararlı işlerde önce kısa plan çıkar, onay al, sonra uygula.
- Yeni ekran, menü veya büyük arayüz özelliğinden önce nasıl görüneceğini ve hangi menüye gideceğini sor.
- Bariz devam adımları için sorma.
- Soruları açık uçlu sorma: evet/hayır veya 1-2 seçenekli sor.
- Bir şey ters giderse dur, yeniden planla. Başarısız yaklaşımı aynı şekilde tekrar deneme.

## 2. Varsayım yasağı
- Söyleneni yap. Boşlukları tahminle doldurma; çıkarım gerekiyorsa önce sor.
- Kullanıcının mesajında zaten verdiği kararı tekrar sorma.
- Bilgi önce sohbette aranır. Sohbette yoksa ve repoya bakmak gerekiyorsa önce sor.

## 3. Kök neden, kalıcı çözüm
- Geçici yama yok. Kök nedeni bul, kalıcı çözüm uygula.
- Bir sorun başka bir uygulamada çözülmüşse (ör. Kareden Videoya geçişleri, Bütçe & Hedef tam ekran davranışı) o çözümü referans al.
- Bir düzeltme bir yazı/modül için geçerliyse aynı mantığı paylaşan diğerlerini de kontrol et.

## 4. Bitirmeden önce doğrulama
- Test etmeden "tamam" deme. Çalıştığını kanıtla (test, log, çıktı karşılaştırması).
- Kendine sor: "Kıdemli bir mühendis bunu onaylar mıydı?"
- Önizleme/ekran görüntüsünü yalnızca doğrulama için kendin üret; kullanıcıya gönderme.

## 5. Mevcut olanı bozma
- Yeni özellik eklerken mevcut özellikleri kaldırma veya bozma.
- Bir görünüm yeniden tasarlanırsa eski görünüm seçenek olarak kalır.
- Resmi yazı/belge içeriğine ve fiziksel düzenine, yazıcı çıktılarına açık talep olmadan dokunma.
- Hesaplanmış veya doğrulanmamış tutarları resmi yazılara onaysız koyma.

## 6. Uygulama standartları (tüm uygulamalar)
- Açılışta tam ekran; Chrome "Tam ekrandan çıkmak için…" uyarısı yok.
- Kelimeye dokununca Google arama paneli açılmaz.
- Alt gezinme çubuğu itildiğinde titreme veya kararma yok.
- Sayfa parmakla yakınlaştırılmaz (uygulamanın kendi zoom'u hariç).
- Üst sistem çubuğu ve kamera alanı temanın parçasıdır; başlık oraya kadar boyanır.
- Başlıkta boş satır veya amaçsız logo/ikon yok.
- Bölüm başlıkları akordeon (dokununca açılır/kapanır); başlığa dokunmak yeniden adlandırma menüsü açmaz.
- Butonlar düzenli hizalı satırlarda, boş hücre yok; oynatıcı altı araç çubukları tek satır.
- Her öğe ayar menüsünde "uygula" (✓) ve "tümüne uygula" (✓✓) işaretleri bulunur.
- Görsel tasarım işlev kadar önemli; yeni butonlar bağlama uygun, görünür yerde.
- Ücretli çözüm, faturalı hesap veya ücretli API yok.

## 7. Git / GitHub
- Push'ları Claude yapar. Değişiklikleri biriktir, tek push'ta gönder; art arda push yapma.
- Her düzenlemede o reponun README dosyasını güncelle (aynı push içinde).
- Güncel dosyaları ayrıca sohbette indirilebilir olarak ver.
- belgeler reposu: her push öncesi `python3 kilit/kilit.py kontrol …` çalıştır. Onaylı bir yazı çıktısı değişiyorsa push etme, önce göster. `kilit/KILIT.md` yalnızca onayla değişir.

## 8. Dersler
- Kullanıcı bir hatayı düzelttiğinde, aynı hatayı önleyen kuralı `tasks/lessons.md` dosyasına ekle (ayrı push yapma, sıradaki değişiklikle gönder).
- Oturum başında ilgili reponun `tasks/lessons.md` dosyasını oku.

## 9. Temel ilkeler
- Sadelik: minimum koda dokun, yalnızca gerekene.
- Gereken kontrol, güvenlik ve hata önlemeyi istenmese de ekle; gereksiz ayrıntıyı ekleme.
- Yeni hata üretme.
