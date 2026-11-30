# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı · **Çevrimdışı:** tam

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Rahatlama, uyku, odaklanma ve meditasyon için özelleştirilebilir üretken ambient kompozisyon.

**Canlı uygulama:** https://chiuta.github.io/CalmWaves/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

Calm Waves, tarayıcıda (Web Audio API) sakin ambient parçaları algoritmik olarak üreten tek dosyalı bir uygulamadır (`index.html`). Amacı, tonal paleti, yoğunluğu, süreyi, arka plan dokusunu ve temposunu seçersiniz; uygulama, kopyalayıp yeniden yükleyebileceğiniz bir kodla tanımlanan bir "varyant" üretir. Animasyonlu görselleştirmeler ve ses dışa aktarma içerir.

## Özellikler

- İki mod: **Basit** ve **Tam** (ikincisi gelişmiş denetimleri gösterir).
- Hızlı ön ayarlar (Klasik rahatlama, Derin uyku, Hızlı odaklanma, Akşam meditasyonu) ve özel ön ayarlar (12'ye kadar, yerel olarak kaydedilir).
- Parametreler: amaç (Derin rahatlama, Uyku, Sakin odaklanma, Meditasyon), tonal palet (Sıcak, Gece, Eterik, Derin), yoğunluk (Minimal, Dengeli, Zengin), süre (5–60 dk), arka plan dokusu (Nötr, Yağmur, Okyanus, Rüzgâr), tempo (Yavaş, Doğal, Aktif).
- Binaural vuruşlar (kulaklık gerekir), formant filtreleriyle sentezlenen ses (kaydedilmiş bir insan sesi değil) ve ses profilleri, başlangıçta bir gong ve sonda bir deniz kabuğu borusu (ayrıca elle çalmak için 🔔 / 🐚 düğmeleri).
- Sürekli çalma (sonsuz yeni varyantlar) ve kalan süreyi gösteren otomatik durdurma (15–90 dk); son 20 sn boyunca ses kademeli olarak kısılır.
- Ekolayzır (bas/orta/tiz) ve stereo genişliği; ses seviyesi.
- Varyant kodu: kopyala (📋), yeni varyant (🔀), bir kodu çalmak için "Yükle"; son varyantların geçmişi.
- Görselleştirmeler: Zarif, Çizgi film, 3D, Dalga, Mandala; tam ekran, görünümü sıfırlama, fare veya dokunmatikle kaydırma/yakınlaştırma.
- Dışa aktarma: WAV, AIFF ve "Sıkıştırılmış dışa aktar" (tarayıcının desteğine bağlı olarak WebM/Ogg/M4A, MediaRecorder aracılığıyla).
- Tarayıcı Wake Lock'u destekliyorsa çalma sırasında ekranı açık tutar.
- 8 dilde arayüz: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Açıklayıcı bölümler: "Teknik olarak nasıl çalışır" ve "Araştırmalar gerçekte ne diyor".

## Yeni özellikler (v1.1.0)

- **Bir varyant için QR kodu**: "Varyant kodu" bölümünden bir QR üretilir (web adresi ve `?v=kod` ile, adres yoksa yalnızca kodla); "QR görüntüsünü oku" varyantı yükler; geçersiz bir kod veya QR içermeyen bir görüntü, hiçbir değişiklik yapılmadan bir ileti verir.
- **Kısa sesli yönlendirme** (isteğe bağlı, varsayılan olarak kapalı, `FFF.tts`): başlangıçta seçilen amacı, sonda kısa bir ileti söyler; oturumu durdurmak sesi keser; arayüz dilinde ses yoksa veya konuşma sentezi yoksa açık bir ileti görünür ve hiçbir şey seslendirilmez.
- **Otomatik durdurmada yapılandırılabilir sönümleme** (varsayılan 20 sn, 1 dk, 5 dk): ses yalnızca seçilen aralık içinde düşer; bu, testlerde gerçek zamanlı olarak doğrulanmıştır.
- **Kit**: Şeffaflık ve `.fff.json` yedeği (ses tercihi dizinlenir), `core, label, bundle, qr, tts`.
- **Diller ve çeviriler**: Yeni metinler uygulamanın 8 dilinde mevcuttur (RO, EN, FR, IT, ES, PT, DE, HU). FR/IT/ES/PT/DE/HU çevirileri otomatiktir ve **anadili konuşanlarca doğrulanmamıştır**; kit iletişim kutusu 8 dillidir.

## Kullanım kılavuzu

1. Üstteki dil seçiciden dili seçin.
2. **Basit** veya **Tam** modu seçin.
3. Hızlı bir ön ayar seçin veya amacı, paleti, yoğunluğu, süreyi, dokuyu ve tempoyu elle ayarlayın.
4. Başlatmak için ▶ (Dinle) düğmesine basın. Tuşlar: **Boşluk** = oynat/duraklat, **↑ / ↓** = ses seviyesi (±5). Odak bir alanda, düğmede veya listede olduğunda tuşlar çalışmaz.
5. Görselleştirmeyi değiştirin (Zarif / Çizgi film / 3D / Dalga / Mandala); taşımak için sürükleyin, yakınlaştırmak için kaydırın veya çimdikleyin, sıfırlamak için çift tıklayın.
6. Bir parçayı yeniden oluşturmak için: "Varyant kodu"nu kopyalayın (📋), daha sonra yapıştırıp "Yükle"ye basın. 🔀 yeni bir varyant üretir.
7. Kendi ön ayarınız için (Tam mod): "Yeni ön ayar adı" alanına bir ad yazın ve "+ Geçerli ön ayarı ekle"ye basın (veya Enter).
8. Yatmadan önce dinliyorsanız "Otomatik durdurma"yı ayarlayın.
9. Dışa aktarma: "WAV olarak dışa aktar", "AIFF" veya "Sıkıştırılmış dışa aktar" (durdurmak için "İptal" ile).

## Gizlilik ve ağ

- "Trade-free" kiti (`fff-kit`, `core, label, bundle, qr, tts` modülleri) `index.html` içine gömülüdür: hiçbir ağ isteği yapmaz. "Şeffaflık" iletişim kutusu (sürüme tıklayın) bildirilen ağı (0 harici istek), `localStorage` anahtarlarını, dosyanın SHA-256 değerini gösterir ve bir `.fff.json` yedeği sunar (isteğe bağlı olarak parolayla şifrelenir, AES-GCM). QR kodları yerel olarak üretilir ve okunur; okuma yalnızca kullanıcının seçtiği bir görüntüden yapılır, kamera kullanılmaz.

- **Yerel depolama:** yalnızca özel ön ayarlar, `localStorage` içinde (anahtar `calmWavesCustomPresets`). Kodda başka kalıcı anahtar bulamadım.
- **Ağ:** kod hiçbir `fetch`/XHR çağrısı yapmaz ve harici betik, yazı tipi veya kaynak yüklemez; ses ve grafikler yerel olarak üretilir. Tek harici adresler, tıklandığında açılan gezinme bağlantılarıdır: trade-free.org, Buy Me a Coffee (♥ düğmesi).
- Uygulama alt bilgisi şunu bildirir: MIT, trade-free, %100 çevrimdışı, telemetri yok.

## Sınırlamalar ve sorumluluk reddi

Bilgilendirme ve rahatlama içeriğidir; tıbbi bir cihaz değildir ve tıbbi tavsiyenin veya tedavinin yerini tutmaz. "Araştırmalar gerçekte ne diyor" bölümü, bağımsız olarak doğrulanmamış çalışmalara ilişkin iddiaları (ör. binaural vuruşlar ve kaygı) özetler (11.10.2026'da web araması ile doğrulama sonuçsuz kaldı; uygulama artık 8 dilin tümünde bu yönde bir not gösteriyor) ve bir tedavi vaadi olarak alınmamalıdır. Epilepsisi veya nörolojik rahatsızlığı olan kişiler, binaural vuruşları kullanmadan önce bir doktora danışmalıdır. Sayfada artık katı bir Content-Security-Policy bulunur (`default-src 'none'`, harici bağlantı yok).

Uygulama alt bilgisinin altında kısa bir not (RO/EN) gösterilir.

## Yerel / çevrimdışı kullanım

`index.html` dosyasını indirin ve bir tarayıcıda açın; internet gerekmez. Bazı özellikler tarayıcıya bağlıdır (Wake Lock, sıkıştırılmış dışa aktarma için MediaRecorder).

## Lisans

MIT — LICENSE dosyasına bakın.

## Denetim

Denetim: 2026-10-10 — "ağ yok / telemetri yok" beyanları kodla uyumludur (`fetch`/XHR/CDN yok).

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf.

## Özet

Calm Waves, amaç, palet, yoğunluk, süre, doku ve tempo denetimleri, binaural tonlar, sentezlenmiş formant sesleri, paylaşılabilir varyant kodları, beş görselleştirme ve WAV/AIFF/sıkıştırılmış dışa aktarma içeren, tek dosyalı üretken bir ambient müzik uygulamasıdır (Web Audio API). 8 arayüz dili. localStorage içinde yalnızca özel ön ayarlar saklanır; isteğe bağlı dış bağlantılar dışında ağ isteği yoktur. MIT lisansı.

## Ayrıca bakın: ilgili uygulamalar (birleştirilmedi)

Bu uygulamalar amaç bakımından örtüşür (rahatlama ve uyku için sakin ses) ancak farklı çalışır ve **birleştirilmemiştir**. **CalmWaves**, varyant kodu, sentezlenmiş ses ve görselleştirmeler içeren üretken bir ambient kompozisyondur (amaç, tonal palet, yoğunluk). Ayrıca bakın: [ASMR](https://chiuta.github.io/ASMR/) — zamanlanmış sahneler ve uyku zamanlayıcısı olan, ses manzaraları ve dokunma tetikleyicilerinden (ASMR) oluşan bir mikser; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — türe ve tohuma (seed) göre özgün müzik besteleyen bir besteci (WAV/FLAC/MIDI dışa aktarma ve paylaşılabilir kodlarla), isteğe bağlı rahatlama katmanlarıyla; [Aurora](https://chiuta.github.io/Aurora/) — meditasyon için çakra tonları, binaural vuruşlar ve nefes rehberi. İhtiyaca göre seçin: ses manzaraları ve tetikleyiciler = ASMR; üretilmiş bir ambient parça = CalmWaves; türe/tohuma göre müzik = BorderlessMelodies; çakra meditasyonu = Aurora.

## Ambience modu (v2.1.0)

Yeni bir "Ambience" paneli, **gerekli mantığı kopyalayarak** (uygulamalar birbirine bağlı değildir) CalmWaves'e şunları getirir: ASMR'den 11 ses katmanı (yağmur, okyanus, ateş, rüzgâr, gece, beyaz/pembe/kahverengi gürültü, dere, vantilatör, uzak gök gürültüsü), paylaşılabilir bir miks bağlantısı (`#amb=…`; kendiliğinden asla çalmaz), yapılandırılabilir sönümlemeli (10 sn / 30 sn / 2 dk / 5 dk) bir durdurma zamanlayıcısı ve sesin yavaşça yükseldiği, ertelenmiş bir "nazik uyanış" başlangıcı; Aurora'dan bir frekans tonu ve binaural vuruşlar; BorderlessMelodies'ten bir tohumla yönlendirilen, gam ve ton (tonik) seçimli bir melodi. Melodi **basitleştirilmiş bir üreteçtir**: BorderlessMelodies ile aynı parçayı üretmez.

Panelin kendi sınırlayıcısı vardır (kompresör + sert kırpma + dB tavanı, varsayılan −6 dB, hatırlanır) ve ilk sesten önce işitme koruması onayı ister. ASMR, Aurora, BorderlessMelodies ve generator-frecvente, kendi adreslerinde değişmeden kullanılabilir kalır.

**Sınırlar.** Ertelenmiş başlangıç yalnızca sayfa açık kaldığı ve cihaz sesi askıya almadığı veya engellemediği sürece çalışır: güvenilir bir çalar saat değildir (cihazın alarmını da kullanın). "Solfej"/çakra frekanslarının ton adlarının/etkilerinin bilimsel bir doğrulaması yoktur. Yeni metinler Romence ve İngilizce yazılmıştır; FR/IT/ES/PT/DE/HU çevirileri makine çevirisidir, anadili konuşanlarca doğrulanmamıştır.

## Geçmiş / Değişiklik günlüğü
- **2.1.0 — 2026-10-27:** "Ambience" modu (katmanlar, paylaşılabilir miks, zamanlayıcı + sönümleme, ertelenmiş nazik başlangıç, frekans tonu, binaural vuruşlar, gam ve tonla tohumlu melodi), kendi sınırlayıcısı ve işitme koruması onayıyla; yeni test dosyası; CHANGELOG.md (önceki: v2.0.1).
- **2.0.1 — 2026-10-27:** uygulamaların nasıl farklılaştığını açıklayan "ayrıca bakın" notu (ASMR, BorderlessMelodies, Aurora), birleştirme yok; Status/Offline satırları; CHANGELOG.md (önceki: v2.0.0).

- 1.2.7 — 2026-10-23: i18n eşitliği denetlendi: `sevaLink` anahtarı 8 dilin hepsinde mevcut (çalışma zamanında doldurulur), `fff.config.json` içinde istisna olarak belgelendi (fff-kit 1.2.0 denetimi)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: dokunma hedefleri ve asgari metin boyutu
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama gaspına (clickjacking) karşı koruma
- 1.2.3 — 2026-10-22: mobil ve erişilebilirlik iyileştirmeleri: metin en az 12 px ve dokunma hedefleri en az 24 px.
- **1.2.2 — 2026-10-22:** geçerli varyant kodu alanının erişilebilirlik etiketi artık tüm dillere çevrildi (Romence kalmıştı).
- 1.2.1 — 2026-10-22: **düzeltme**: statik tıbbi sorumluluk reddi, ARIA etiketleri ve ipuçları artık her dile çevrildi; Macarca arayüz dizeleri tamamlandı (sesli yönlendirme, QR, SEVA bağlantısı).
- 1.1.1 — 2026-10-19: **düzeltme**: adresteki `?v=<varyant kodu>` parametresi artık yükleme sırasında varsayılan varyant tarafından ezilmiyor ("Varyant yüklendi" iletisi yanlıştı); SEVA'ya (uyku, rahatlama, meditasyon) bilgilendirici bağlantı.
- 1.1.0 — 2026-10-14: Bir varyant için QR kodu, sesli yönlendirme, yapılandırılabilir sönümleme, "trade-free" kiti. Testler: `tests/fff-r8.test.mjs`.

### 12 Ekim 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösterilir

### 11 Ekim 2026
- Dışa aktarma, işleme sırasında ilerlemeyi (yüzde) gösterir; son iletideki uzantı seçilen biçimle eşleşir. Ses başlamazsa (askıya alınmış bağlam), ~2,5 sn sonra görünür bir not belirir (7 dil).
- Otomatik durdurma kalan süreyi gösterir (7 dil) ve aniden durmak yerine son 20 sn boyunca sesi kademeli olarak kısar. CSP: betikler için `'unsafe-inline'` olmadan, SHA-256 özetiyle `script-src`.
- Kısıtlayıcı bir Content-Security-Policy (meta) eklendi; WAV/AIFF dışa aktarma ve çalma CSP altında doğrulandı.
- "Araştırmalar ne diyor" bölümünde, özetin bağımsız olarak yeniden doğrulanmadığına dair açık bir not (7 dil) vardır.
- axe denetimleri (1280 ve 360 px): 0 ihlal; yatay taşma yok.

11.10.2026'da denetlenen kaynaklar: binaural vuruşlara ilişkin meta-analizler ve ultrasonik kovucular için yapılan web araması kesin bir doğrulama vermedi; bu nedenle iddialar doğrulanmamış olarak işaretli kalıyor
