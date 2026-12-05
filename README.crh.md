# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.2.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit · **Oflayn:** tam

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Raatlanuv, uyku, odaqlanuv ve meditatsiya içün özge ayarlanabilir üretken ambient kompozitsiya.

**Canlı ilâve:** https://chiuta.github.io/CalmWaves/

![Ekran körünişi](screenshot.en.png)

## Bu nedir

Calm Waves — brauzerde (Web Audio API) sakin ambient parçalarnı algoritmik olaraq yaratqan bir fayllı ilâvedir (`index.html`). Siz niyetni, tonal paletani, yoğunlıqnı, devamlılıqnı, arqa fon dokusını ve tempoyı saylaysıñız; ilâve kopiyalap yañıdan yükleyebilgen bir kod ile tanıtılğan "variant" yaratır. İçinde animatsiyalı körsetüvler ve ses eksporti bar.

## İmkânlar

- Eki rejim: **Basit** ve **Tam** (soñkisi tafsilâtlı idare elementlerini köstere).
- Tez ög ayarlar (Klâssik raatlanuv, Derin uyku, Tez odaqlanuv, Aqşam meditatsiyası) ve şahsiy ög ayarlar (12ge qadar, yerli olaraq saqlanalar).
- Parametrler: niyet (Derin raatlanuv, Uyku, Sakin odaqlanuv, Meditatsiya), tonal paleta (İssi, Gece, Efir, Derin), yoğunlıq (Minimal, Muvazeneli, Zengin), devamlılıq (5–60 daq.), arqa fon dokusı (Neytral, Yağmur, Okean, Yel), tempo (Yavaş, Tabiiy, Faal).
- Binaural urışlar (qulaqlıq kerek), formant süzgüçleri ile sintezlengen ses (yazılğan insan sesi dögül) ve ses profilleri, başta gong ve soñunda deñiz çanağı (ayrıca qolnen çalmaq içün 🔔 / 🐚 tuğmeleri).
- Devamlı çaluv (sonsuz yañı variantlar) ve qalğan vaqıtnı köstergen avtomatik toqtatuv (15–90 daq.); soñki 20 san. içinde ses tedricen azala.
- Ekvalayzer (bas/orta/yüksek) ve stereo kenişligi; ses seviyesi.
- Variant kodu: kopiyalamaq (📋), yañı variant (🔀), kodnı çalmaq içün "Yükle"; soñki variantlarnıñ tarihı.
- Körsetüvler: Zarif, Multfilm, 3D, Dalğa, Mandala; tam ekran, körünişni asıl alğa qaytarmaq, sıçan yaki tuş ile sürüştirüv/yaqınlaştıruv.
- Eksport: WAV, AIFF ve "Sıqılğan eksport" (brauzer destegine köre WebM/Ogg/M4A, MediaRecorder vasıtasınen).
- Brauzer Wake Lock'nı desteklese, çaluv vaqtında ekrannı açıq tuta.
- 8 tilde interfeys: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- İzaatlayıcı bölümler: "Texnik cehetten nasıl çalışa" ve "Tedqiqatlar aslında ne deyler".

## Yañı imkânlar (v1.1.0)

- **Variant içün QR kodu**: "Variant kodu"ndan QR yaratıla (web adresi ve `?v=kod` ile, yaki adres olmasa, sadece kod ile); "QR resimini oqu" variantnı yükley; yañlış kod yaki QR olmağan resim, hiç bir deñişiklik olmadan, haber çıqara.
- **Qısqa ses yol köstergisi** (istege köre, tabiiy olaraq qapalı, `FFF.tts`): başta saylanğan niyetni, soñunda qısqa haberni aytır; seansnı toqtatuv sesni keser; interfeys tilinde ses yaki söz sintezi olmasa, añlaşıqlı haber çıqa ve hiç nerse aytılmay.
- **Avtomatik toqtatuvda ayarlanabilir sönüv** (tabiiy olaraq 20 san., 1 daq., 5 daq.): ses sadece saylanğan arada tüşe; bu testlerde real vaqıtta tekşerildi.
- **Kit**: Şeffaflıq ve `.fff.json` ihtiyat nusqası (ses tercihi indekslene), `core, label, bundle, qr, tts`.
- **Tiller ve tercimeler**: Yañı metinler ilâvenıñ 8 tilinde bar (RO, EN, FR, IT, ES, PT, DE, HU). FR/IT/ES/PT/DE/HU tercimeleri avtomatikdir ve **ana tilinde laf etkenler tarafından tekşerilmegen**; kit diyalogı 8 tillidir.

## Qullanıcı rehberi

1. Başlıqtaki til saylayıcıdan tilni sayla.
2. **Basit** yaki **Tam** rejimni sayla.
3. Tez ög ayarnı sayla yaki niyetni, paletani, yoğunlıqnı, devamlılıqnı, dokunı ve tempoyı qolnen ayarla.
4. Başlamaq içün ▶ (Dinle) basıñız. Tuşlar: **Boşluq** = çal/toqtat, **↑ / ↓** = ses seviyesi (±5). Fokus bir saha, tuğme yaki liste üzerinde olğanda tuşlar iş yapmay.
5. Körsetüvni deñiştiriñiz (Zarif / Multfilm / 3D / Dalğa / Mandala); yerini deñiştirmek içün sürüñiz, yaqınlaştırmaq içün aylandırıñız yaki eki barmaq ile sıqıñız, asıl alğa qaytarmaq içün çift basıñız.
6. Parçanı yañıdan yaratmaq içün: "Variant kodu"nı kopiyalañız (📋), soñra yapıştırıñız ve "Yükle" basıñız. 🔀 yañı variant yarata.
7. Öz ög ayarıñız içün (Tam rejim): "Yañı ög ayar ismi" sahasına isim yazıñız ve "+ Cari ög ayarnı ekle" (yaki Enter) basıñız.
8. Yatmadan evel dinlesiñiz, "Avtomatik toqtatuv"nı ayarlañız.
9. Eksport: "WAV olaraq eksport", "AIFF" yaki "Sıqılğan eksport" (toqtatmaq içün "İptal" ile).

## Hususiyet ve tarmaq

- "Trade-free" kiti (`fff-kit`, `core, label, bundle, qr, tts` modulleri) `index.html` içine kömülgen: hiç bir tarmaq soravı yapmay. "Şeffaflıq" diyalogı (versiyağa basıñız) bildirilgen tarmaqnı (0 haricî sorav), `localStorage` açarlarını, faylnıñ SHA-256 qıymetini köstere ve `.fff.json` ihtiyat nusqasını teklif ete (istege köre parol ile şifrelengen, AES-GCM). QR kodları yerli olaraq yaratıla ve oqula; oquv sadece qullanıcı saylağan resimden yapıla, kamerasız.

- **Yerli saqlav:** sadece şahsiy ög ayarlar, `localStorage` içinde (açar `calmWavesCustomPresets`). Kodda ekinci daimiy açar tapmadım.
- **Tarmaq:** kod hiç bir `fetch`/XHR çağırışı yapmay ve haricî skript, şrift yaki resurs yüklemey; ses ve grafika yerli olaraq yaratıla. Yalñız haricî adresler basqanda açılğan navigatsiya baylanışlarıdır: trade-free.org, Buy Me a Coffee (♥ tuğmesi).
- İlâvenıñ ayaq yazısı şunı bildire: MIT, trade-free, %100 oflayn, telemetriya yoq.

## Çeklemeler ve mesuliyet red etüvi

Malümat ve raatlanuv içeriği; tıbbiy cihaz dögül ve tıbbiy tavsiye yaki tedavini deñiştirmey. "Tedqiqatlar aslında ne deyler" bölümi musteqil olaraq tekşerilmegen tedqiqatlar aqqında iddialarnı (meselâ, binaural urışlar ve telaş) hulâsa ete (11.10.2026 tarihinde web-qıdıruv ile tekşerüv netice bermedi; ilâve endi 8 tilnıñ barısında bu aqqında not köstere) ve terapevtik vaat olaraq qabul etilmemelidir. Epilepsiyası yaki nevrologik hastalığı olğan şahıslar binaural urışlarnı qullanmazdan evel doktordan soramalı. Saife endi qatı Content-Security-Policy'ge sahip (`default-src 'none'`, haricî bağlantı yoq).

İlâvenıñ ayaq yazısı altında qısqa not (RO/EN) kösterile.

## Yerli / oflayn qullanuv

`index.html` faylını indiriñiz ve brauzerde açıñız; internet kerek dögül. Bazı imkânlar brauzerge bağlı (Wake Lock, sıqılğan eksport içün MediaRecorder).

## Lisenziya

MIT — LICENSE faylına bakıñız.

## Denetleme

Denetleme: 2026-10-10 — "tarmaq yoq / telemetriya yoq" iddiaları kodğa uyğun (`fetch`/XHR/CDN yoq).

## Müellif

Alexio — Alexandru-Ionuț Chiuță, bağlantı: alexio@trom.tf.

## Hulâsa

Calm Waves — niyet, paleta, yoğunlıq, devamlılıq, doku ve tempo idareleri, binaural tonlar, sintezlengen formant sesleri, paylaşılabilir variant kodları, beş körsetüv ve WAV/AIFF/sıqılğan eksporti olğan, bir fayllı üretken ambient musiqa ilâvesidir (Web Audio API). 8 interfeys tili. localStorage'de sadece şahsiy ög ayarlar saqlana; istege köre haricî baylanışlardan ğayrı tarmaq soravları yoq. MIT lisenziyası.

## Bunı da bakıñız: alâqadar ilâveler (birleştirilmegen)

Bu ilâveler maqsat cehetinden kesişe (raatlanuv ve uyku içün sakin ses), amma başqa türlü çalışalar ve **birleştirilmegen**. **CalmWaves** — variant kodu, sintezlengen ses ve körsetüvleri olğan üretken ambient kompozitsiyadır (niyet, tonal paleta, yoğunlıq). Bunı da bakıñız: [ASMR](https://chiuta.github.io/ASMR/) — vaqıtlı sahneleri ve uyku tayımerı olğan, ses manzaraları ve temas tetikleyicileri (ASMR) mikseri; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — janr ve tohum (seed) boyunca original musiqa bestelegen bestekâr (WAV/FLAC/MIDI eksporti ve paylaşılabilir kodlar ile), istege köre raatlanuv qatlamları ile; [Aurora](https://chiuta.github.io/Aurora/) — meditatsiya içün çakra tonları, binaural urışlar ve nefes rehberi. İhtiyacğa köre sayla: ses manzaraları ve tetikleyiciler = ASMR; yaratılğan ambient parça = CalmWaves; janr/tohum boyunca musiqa = BorderlessMelodies; çakra meditatsiyası = Aurora.

## Ambience rejimi (v2.1.0)

Yañı "Ambience" paneli, **kerekli mantıqnı kopiyalap** (ilâveler bir-birine bağlı dögül) CalmWaves'ke şunı ketire: ASMR'den 11 ses qatlamı (yağmur, okean, ateş, yel, gece, aq/pembe/qoñur şav, dere, vantilyator, uzaq gök gürültisi), paylaşılabilir miks baylanışı (`#amb=…`; hiç bir vaqıt öz-özünden çalmay), ayarlanabilir sönüvli (10 san. / 30 san. / 2 daq. / 5 daq.) toqtatuv tayımerı ve sesniñ yavaş köterilgen keçiktirilgen "yımşaq uyanuv" başlanğıcı; Aurora'dan frekans toni ve binaural urışlar; BorderlessMelodies'ten tohum ile idare etilgen, gama ve ton (tonika) saylavlı melodiya. Melodiya — **sadeleştirilgen generatordır**: BorderlessMelodies ile aynı parçanı yaratmay.

Panelniñ öz limiteri bar (kompressor + qatı kesüv + dB tavanı, tabiiy olaraq −6 dB, esinde qala) ve ilk sesten evel işitüv qorçalavını tasdıqlamanı soray. ASMR, Aurora, BorderlessMelodies ve generator-frecvente öz adreslerinde deñiştirilmegen alda qala.

**Çeklemeler.** Keçiktirilgen başlanğıç sadece saife açıq qalğanda ve cihaz sesni toqtatmağanda yaki bloklamağanda çalışa: bu ışanıqlı budilnik dögül (cihaznıñ budilnigini de qullanıñız). "Solfedjio"/çakra frekanslarınıñ ton adlarınıñ/tesirleriniñ ilmiy tasdıqlaması yoq. Yañı metinler romen ve ingliz tillerinde yazıldı; FR/IT/ES/PT/DE/HU tercimeleri maşina tercimeleridir, ana tilinde laf etkenler tarafından tasdıqlanmağan.

## Tarih / Deñişiklikler jurnalı
- **2.1.0 — 2026-10-27:** "Ambience" rejimi (qatlamlar, paylaşılabilir miks, tayımer + sönüv, keçiktirilgen yımşaq başlanğıç, frekans toni, binaural urışlar, gama ve tonika ile tohumlı melodiya), öz limiteri ve işitüv qorçalavı tasdığı ile; yañı test faylı; CHANGELOG.md (evelki: v2.0.1).
- **2.0.1 — 2026-10-27:** ilâvelerniñ nasıl ayrılğanını izaatlağan "bunı da bakıñız" notası (ASMR, BorderlessMelodies, Aurora), birleştirüv yoq; Status/Offline satırları; CHANGELOG.md (evelki: v2.0.0).

- 1.2.7 — 2026-10-23: i18n paritetı tekşerildi: `sevaLink` açarı 8 tilniñ barısında bar (çalışuv vaqtında toldurıla), `fff.config.json` içinde istisna olaraq belgelendi (fff-kit 1.2.0 tekşerüvi)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: temas maqsetleri ve eñ az metin ölçüsi
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 tekrarlav, clickjacking'ge qarşı qorçalav
- 1.2.3 — 2026-10-22: mobil ve erişilebilirlik cilâlavı: metin eñ az 12 px ve temas maqsetleri eñ az 24 px.
- **1.2.2 — 2026-10-22:** cari variant kodu sahasınıñ erişilebilirlik etiketi endi barça tillerge tercime etildi (romen tilinde qalğan edi).
- 1.2.1 — 2026-10-22: **tüzetüv**: statik tıbbiy mesuliyet red etüvi, ARIA etiketleri ve ipuçları endi her tilge tercime etildi; macar interfeys satırları tamamlandı (ses yol köstergisi, QR, SEVA baylanışı).
- 1.1.1 — 2026-10-19: **tüzetüv**: adrestegi `?v=<variant kodu>` parametri yüklemede endi ög variant tarafından üzerine yazılmay ("Variant yüklendi" haberi yañlış edi); SEVA'ğa (uyku, raatlanuv, meditatsiya) malümat baylanışı.
- 1.1.0 — 2026-10-14: variant içün QR kodu, ses yol köstergisi, ayarlanabilir sönüv, "trade-free" kiti. Testler: `tests/fff-r8.test.mjs`.

### 12 oktyabr 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versiya ve soñki yañartma tarihı ilâvede köstere

### 11 oktyabr 2026
- Eksport render vaqtında ilerlemeni (yüzde) köstere; soñki haberdeki kenişleme saylanğan format ile razı kele. Ses başlamasa (toqtatılğan kontekst), ~2,5 san. soñra körünir bir not peyda ola (7 til).
- Avtomatik toqtatuv qalğan vaqıtnı köstere (7 til) ve ansızdan toqtamaq yerine soñki 20 san. içinde sesni tedricen azalta. CSP: skriptler içün `'unsafe-inline'` olmadan, SHA-256 haşı ile `script-src`.
- Çeklengen Content-Security-Policy (meta) qoşuldı; WAV/AIFF eksporti ve çaluv CSP altında tekşerildi.
- "Tedqiqatlar ne deyler" bölümınde hulâsanıñ musteqil olaraq yañıdan tekşerilmegeni aqqında açıq not (7 til) bar.
- axe tekşerüvleri (1280 ve 360 px): 0 bozuv; ufqıy toşuv yoq.

11.10.2026 tarihinde tekşerilgen menbalar: binaural urışlar boyunca meta-analizler ve ultrasonik qoryalar içün web-qıdıruv qati tasdıqlamalar bermedi, şu sebepten iddialar tekşerilmegen olaraq işaretli qala
