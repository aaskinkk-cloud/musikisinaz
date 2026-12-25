# Dersler (musikisinaz / Tını)

- 04.12.2026 · Push reddedilirse kullanıcıya izin ayarı ya da elle yükleme tarif edilmez. Önce depo oturuma eklenir (add_repo, access: push), sonra tek push denenir. (Kullanıcı "GitHub'u zaten bağladım" diye düzeltti.)
- 04.12.2026 · Dosya teslimi gerekirse tek tek link değil, tek toplu indirme (zip) verilir. (Kullanıcı "toplu indirme linki neden vermiyorsun" dedi.)
- 07.12.2026 · "Yayında" demeden önce GitHub Pages yayınının bittiği kontrol edilir (`gh api repos/aaskinkk-cloud/musikisinaz/actions/runs`). Sırada bekliyorsa bunu açıkça söyle. (Kullanıcı uygulamada eski sürümü gördü.)
- 11.12.2026 · Yeri belirsiz arayüz isteğinde (ör. "boşluğa simge") ekran görüntüsündeki tüm durumlar (yerel / YouTube çalarken) kontrol edilir, çakışma varsa seçenekli sorulur.
- 24.12.2026 · Renk/biçim değişikliği istenince düğme ve işaret boyutlarına dokunulmaz; boyut ancak açıkça istenirse değişir. (Örnekte çal/durdur işareti büyütülmüştü, kullanıcı "boyut aynı kalsın" dedi.)
- 24.12.2026 · Oynatıcı düzeni 412 px'e ek olarak 300–320 px genişlikte de denenir: kullanıcının telefonunda büyük ekran/yazı ayarıyla sayfa yaklaşık 317 px. Yuvarlak düğmeye `flex:none` verilir, yoksa ovalleşir.
- 24.12.2026 · Renkli bant üzerinde kırmızı simge kullanılmaz (simgeler `--myt-on`); vurgu çizgileri tema renginin bir iki tık açık tonu olur, tam beyaz/siyah değil. Düğme arkasına kabartma/açık bant konmaz.
- 25.12.2026 · Tema rengi yazı olarak sabit beyaz zemine konmaz: sarı gibi açık renkte okunmaz. Seçili düğmede zemin `--myt-on`, yazı `--myt-sec` kullanılır; renk değişikliği sarı, pembe, turuncu ve beyaz temada denenir.
- 25.12.2026 · Bir düğme tam ekrandan habersiz çıkarmamalı: tam ekranı desteklemeyen sayfaya götüren düğme alt oynatıcıya konmaz; aç/kapat düğmesinin simgesi duruma göre değişir.
- 25.12.2026 · Listede vurgu zemini tam doygun tema rengi değil, açık tonu (`--myt-l`) olur; çizgiler 1 px ve zeminden iki tık koyu.
- 25.12.2026 · Düğmeler eşit kutuya sıkıştırılıp yazısı/simgesi kesilmez: genişlik yazıya göre, sığmazsa satır yatay kayar (`data-noswipe`); 317 px genişlikte denenir.
- 25.12.2026 · "Şu durumda yapma" koşulu isteği silmemeli, ertelemeli; kullanıcının bastığı düğme bekleme kuralına takılmaz. Kaydırma davranışı `cur` elle atanarak değil, liste gezilip gerçek ileri/geri/karıştır düğmelerine dokunularak denenir.
- 25.12.2026 · Bir çalma modu (kaset karışık gibi) eklenince ileri/geri/karıştır, kendiliğinden bitiş ve kilit ekranı aynı sıraya bağlanır (`step`, `setShuffle`, `trackDone`); gerçek uzun kayıtla düğmelere basılarak denenir.
- 25.12.2026 · Ses özelliği yalnız dosya seçerek (Blob) denenmez; telefondaki müzik APK'nın medya sunucusundan gelir ve WebView `Range` baytlarını kendisi de atlar. İleri/geri gidiş, çift atlamayı taklit eden sunucuyla ve büyük dosyayla denenir. APK bir gün yenilenirse `MainActivity.ses` içindeki `skip` kaldırılmalı.
