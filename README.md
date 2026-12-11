# Hamsikov

**Hamsikov**, Escape from Tarkov için ganimet fiyatlayıcı, ortak görev takibi ve haritayı tek pencerede toplayan bir Windows uygulaması. Hamsideus yapımı. (Eski adı Raid Asistanı.)

## Neler yapar

### Ganimet fiyatları
- **F8:** İmlecin altındaki eşyanın fiyatını gösterir. Raid içinde de çalışır.
- **F9:** Ekrandaki bütün eşyaları tanır, her birinin üstüne değerini, ekranın üstüne toplamı yazar.
- **F10:** Sadece seçtiğin alanı tarar (ör. sırt çantası).
- Ekipman yuvalarını ve silah inceleme penceresindeki parçaları da tek tek fiyatlar.
- **Satma, lazım olacak:** Sende ya da arkadaşında açık bir görev veya hideout yükseltmesi için gereken eşyalar taramada etiketlenir (Görev, Görev · FIR, Hideout). Takasta ya da hideout üretiminde daha değerliyse ve fiyatı son 48 saatte ne kadar değiştiyse o da yazar.
- Raid sonrası liste, toplam, slot başı değer ve net kâr gösterir. Raidleri geçmişe kaydedebilirsin.

### Pazar
- **Fiyatlar:** Eşya ara; son 24 saatin en düşük / en yüksek fiyatı, vergi ve net, en iyi tüccar, fiyat geçmişi grafiği. Fiyat alarmı kur: hedefe gelince bildirim ve ses.
- **Kazanç:** Tüccardan alıp bit pazarında kârla satılabilecekler, bir eşyayı daha ucuza alma yolları, silah kitini söküp satınca daha çok edenler.
- **Üretim:** Bütün hideout üretimlerinin kârı ve saatlik kârı; sadece sana açık olanlar.
- PvP / PvE fiyatları ayrı.

### Ortak görev takibi
- Biriniz oda kurar, diğeri kodla katılır.
- Üzerinizdeki görevleri seçersiniz. Raid'de tiklediğin hedef arkadaşının ekranında anında görünür.
- Görevler oyunun kayıtlarından kendiliğinden işlenir: oyunda aldığın görev listene eklenir, teslim ettiğin biter.
- Bir görevin bütün hedefleri bitince "teslim et" uyarısı gelir. Aktif görevler için gereken eşyalar tek listede toplanır.
- **Raid hazırlığı:** Hangi haritada kimin kaç açık hedefi var ve yanına alınacaklar (anahtar, işaretleyici vb.).
- **Hideout:** İstasyon seviyelerin ve ikinizin sonraki yükseltmeler için ortak ihtiyaç listesi.
- Biten görevler ve Kappa ilerlemesi.
- Bağlantı doğrudan ikiniz arasındadır; görev verileriniz bir sunucuda saklanmaz.

### Harita
- Görev noktaları, PMC / ortak / Scav çıkışları, başka haritaya geçişler, şartlı çıkışların şartları.
- PMC ve boss doğuş noktaları, doğma şanslarıyla birlikte.
- **BTR:** Woods ve Streets'te BTR durakları ve duraklar arası tahmini güzergâh. Raid'deyken Streets, Woods ve Lighthouse'ta BTR kalkış sayacı: ilk kalkışa ne kadar kaldığı, BTR'nin yolda mı durakta mı olduğu, sonraki kalkış.
- **Rota:** Haritadaki açık görev hedeflerini en kısa sırayla dolaşan çizgi. Altta sıradaki hedefin uzaklığı ve yönü ("saat 2 yönünde").
- Raid'de kalan süre ve Tarkov saati.
- Katlı haritalarda kat seçimi, uydu ve plan görünümü.
- Birlikte çizim (kalem, ok, daire, not) ve ping.

### Canlı konum ve işaretler
- Oyunda ekran görüntüsü aldığında konumun ve baktığın yön haritada görünür. Odadaysan arkadaşının haritasında da çıkar; ikinizin arasındaki mesafe ve yön yazar.
- Otomatik ekran görüntüsüyle (30 / 60 sn) konumun raid boyunca güncel kalır.
- **F7 / F6:** "Düşman" / "Ganimet" işareti. Bulunduğun yer ve baktığın yön, arkadaşının haritasında 10 saniye görünür. Düşmana dönüp F7'ye basman yeter.

### Diğer
- Raid modu: pencere küçülür, görev listesi ya da mini harita kalır. Her zaman üstte ve saydam tutulabilir.
- Açık / koyu tema.
- Otomatik güncelleme: yeni sürümler uygulamanın içinden, imzalı gelir. "Yenilikler" sayfasında her sürümün notları durur.

## Kurulum
**Kurulum programıyla (önerilen):** [Hamsikov-Kurulum.exe](https://github.com/mgorkemaydin/raid-asistani/releases/latest/download/Hamsikov-Kurulum.exe)'yi indir, çalıştır, **Kur**'a bas. Yönetici izni istemez; Başlat menüsüne kısayol koyar, Windows Ayarlar > Uygulamalar'dan kaldırılabilir.

**Zip ile:** [Hamsikov.zip](https://github.com/mgorkemaydin/raid-asistani/releases/latest/download/Hamsikov.zip)'i bir klasöre çıkar ve `RaidAsistani.exe`'yi çalıştır (program dosyasının adı uyumluluk için böyle kaldı).

Windows "Bilgisayarınız korundu" uyarısı verirse **Ek bilgi → Yine de çalıştır** de. İlk açılışta fiyatlar ve eşya görselleri indirilir (yaklaşık 1 dakika).

**Gereken:** Windows 10/11. Oyun **Çerçevesiz (Borderless)** modda olmalı. Ekipman yuvalarının tanınması için oyun dili İngilizce olmalı.

Raid Asistanı, Raid Ganimeti ya da Tarkov Coop Tracker kullanıyorsan ayarların, raid geçmişin ve görevlerin aynen kalır.

> `latest.json` uygulamanın güncelleme kontrolü için var, indirmene gerek yok.

## Bilmen gerekenler
- Uygulama oyunun belleğine dokunmaz, oyunun dosyalarını değiştirmez. Ekranın görüntüsünü alır; ekran görüntüsü dosyalarının adını, oyunun kayıt (log) dosyalarını ve tuş ayar dosyasını (Control.ini) sadece okur.
- Otomatik ekran görüntüsü açıksa (varsayılan açık, 30 sn) ve F7 / F6 işaretlerinde oyunun ekran görüntüsü tuşuna senin yerine basar; bu bir makro sayılabilir. Ayarlar'dan kapatılabilir.
- Battlestate Games üçüncü parti araçları resmi olarak onaylamıyor. Kullanmak senin kararın.
- Veriler tarkov.dev'den, harita çizimleri tarkov.dev / Shebuka'dan gelir. Bu resmi bir uygulama değildir; Escape from Tarkov, Battlestate Games'in markasıdır.
