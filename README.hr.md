# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.2.3 · **Zadnje ažurirano:** 2026-11-22

**Status:** stabilna · **Izvan mreže:** potpuno

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Prilagodljiva generativna ambijentalna kompozicija za opuštanje, san, koncentraciju i meditaciju.

**Aplikacija uživo:** https://chiuta.github.io/CalmWaves/

![Snimka zaslona](screenshot.en.png)

## Što je to

Calm Waves je aplikacija u jednoj datoteci (`index.html`) koja algoritamski generira mirne ambijentalne skladbe u pregledniku (Web Audio API). Odabirete namjeru, tonsku paletu, gustoću, trajanje, teksturu pozadine i tempo, a aplikacija generira „varijantu” koju prepoznajete po kodu koji možete kopirati i ponovno učitati. Uključuje animirane vizualizacije i izvoz zvuka.

## Značajke

- Dva načina rada: **Jednostavan** i **Potpun** (potonji prikazuje napredne kontrole).
- Brze zadane postavke (Klasično opuštanje, Duboki san, Brza koncentracija, Večernja meditacija) i prilagođene postavke (do 12, spremaju se lokalno).
- Parametri: namjera (Duboko opuštanje, San, Mirna koncentracija, Meditacija), tonska paleta (Topla, Noćna, Eterična, Duboka), gustoća (Minimalna, Uravnotežena, Bogata), trajanje (5–60 min), tekstura pozadine (Neutralna, Kiša, Ocean, Vjetar), tempo (Spor, Prirodan, Aktivan).
- Binauralni ritmovi (potrebne su slušalice), glas sintetiziran formantnim filtrima (nije snimljen ljudski glas) s glasovnim profilima, gong na početku i školjka na kraju (te ručne tipke 🔔 / 🐚).
- Neprekidna reprodukcija (beskonačno nove varijante) i automatsko zaustavljanje (15–90 min) uz prikaz preostalog vremena i postupno stišavanje glasnoće tijekom posljednjih 20 s.
- Equalizer (bas/srednji/visoki tonovi) i stereo širina; glasnoća.
- Kod varijante: kopiranje (📋), nova varijanta (🔀), „Učitaj” za reprodukciju koda; povijest nedavnih varijanti.
- Vizualizacije: Elegantna, Crtićna, 3D, Val, Mandala; cijeli zaslon, ponovno postavljanje prikaza, pomicanje/zumiranje mišem ili dodirom.
- Izvoz: WAV, AIFF i „Komprimirani izvoz” (WebM/Ogg/M4A, ovisno o tome što preglednik podržava, putem MediaRecordera).
- Zadržava zaslon uključenim tijekom reprodukcije, ako preglednik podržava Wake Lock.
- Sučelje na 8 jezika: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Objašnjavajući odjeljci: „Kako to tehnički radi” i „Što istraživanja zapravo kažu”.

## Nove značajke (v1.1.0)

- **QR kod za varijantu**: iz „Kod varijante” generira se QR (s web-adresom i `?v=kod`, ili samo kod ako adrese nema); „Pročitaj QR sliku” učitava varijantu; nevažeći kod ili slika bez QR-a daje poruku, bez promjena.
- **Kratko glasovno vođenje** (neobavezno, prema zadanome isključeno, `FFF.tts`): izgovara odabranu namjeru na početku i kratku poruku na kraju; zaustavljanje sesije prekida glas; ako nema glasa na jeziku sučelja ili sinteze govora, pojavljuje se jasna poruka i ništa se ne izgovara.
- **Podesivo stišavanje pri automatskom zaustavljanju** (zadano 20 s, 1 min, 5 min): glasnoća se spušta samo unutar odabranog intervala, što se provjerava u stvarnom vremenu u testovima.
- **Kit**: Transparentnost i sigurnosna kopija `.fff.json` (glasovna postavka je indeksirana), `core, label, bundle, qr, tts`.
- **Jezici i prijevodi**: Novi tekstovi dostupni su na 8 jezika aplikacije (RO, EN, FR, IT, ES, PT, DE, HU). Prijevodi FR/IT/ES/PT/DE/HU su automatski i **nisu provjereni od izvornih govornika**; dijalog kita ima 8 jezika.

## Korisnički priručnik

1. Odaberite jezik u izborniku jezika u zaglavlju.
2. Odaberite način rada **Jednostavan** ili **Potpun**.
3. Odaberite brzu zadanu postavku ili ručno podesite namjeru, paletu, gustoću, trajanje, teksturu i tempo.
4. Pritisnite ▶ (Slušaj) za početak. Tipke: **Razmaknica** = reprodukcija/pauza, **↑ / ↓** = glasnoća (±5). Tipke ne djeluju kada je fokus na polju, gumbu ili popisu.
5. Promijenite vizualizaciju (Elegantna / Crtićna / 3D / Val / Mandala); povucite za pomicanje, kotačić ili štipanje za zumiranje, dvostruki klik za ponovno postavljanje.
6. Za ponovno stvaranje skladbe: kopirajte „Kod varijante” (📋), a kasnije ga zalijepite i pritisnite „Učitaj”. 🔀 generira novu varijantu.
7. Za vlastitu postavku (u Potpunom načinu): upišite naziv u „Naziv nove postavke” i pritisnite „+ Dodaj trenutačnu postavku” (ili Enter).
8. Podesite „Automatsko zaustavljanje” ako slušate prije spavanja.
9. Izvoz: „Izvezi kao WAV”, „AIFF” ili „Komprimirani izvoz” (uz „Odustani” za zaustavljanje).

## Privatnost i mreža

- „Trade-free” kit (`fff-kit`, moduli `core, label, bundle, qr, tts`) ugrađen je u `index.html`: ne šalje nikakve mrežne zahtjeve. Dijalog „Transparentnost” (klik na verziju) prikazuje deklariranu mrežu (0 vanjskih zahtjeva), ključeve `localStorage`, SHA-256 datoteke i nudi sigurnosnu kopiju `.fff.json` (po želji šifriranu lozinkom, AES-GCM). QR kodovi generiraju se i čitaju lokalno; čitanje se obavlja samo iz slike koju odabere korisnik, bez kamere.

- **Lokalna pohrana:** samo prilagođene postavke, u `localStorage` (ključ `calmWavesCustomPresets`). U kodu nisam našao druge trajne ključeve.
- **Mreža:** kod ne poziva `fetch`/XHR i ne učitava vanjske skripte, fontove ni resurse; zvuk i grafika generiraju se lokalno. Jedine vanjske adrese su navigacijske poveznice koje se otvaraju klikom: trade-free.org, Buy Me a Coffee (gumb ♥).
- Podnožje aplikacije deklarira: MIT, trade-free, 100 % izvan mreže, bez telemetrije.

## Ograničenja i odricanje od odgovornosti

Informativni sadržaj i sadržaj za opuštanje; nije medicinski proizvod i ne zamjenjuje liječnički savjet ni liječenje. Odjeljak „Što istraživanja zapravo kažu” sažima tvrdnje o studijama (npr. binauralni ritmovi i anksioznost) koje nisu neovisno provjerene (11.10.2026. provjera pretraživanjem weba ostala je neuvjerljiva; aplikacija sada prikazuje napomenu o tome, na svih 8 jezika) i ne smiju se shvatiti kao terapijsko obećanje. Osobe s epilepsijom ili neurološkim stanjima trebale bi se prije upotrebe binauralnih ritmova posavjetovati s liječnikom. Stranica sada ima strogu Content-Security-Policy (`default-src 'none'`, bez vanjskih veza).

Ispod podnožja aplikacije prikazuje se kratka napomena (RO/EN).

## Lokalna upotreba / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; internet nije potreban. Neke značajke ovise o pregledniku (Wake Lock, MediaRecorder za komprimirani izvoz).

## Licencija

MIT — pogledajte datoteku LICENSE.

## Revizija

Revizija: 2026-10-10 — tvrdnje „bez mreže / bez telemetrije” odgovaraju kodu (nema `fetch`/XHR/CDN).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Sažetak na engleskom

Calm Waves je generativna ambijentalna glazbena aplikacija u jednoj datoteci (Web Audio API) s kontrolama za namjeru, paletu, gustoću, trajanje, teksturu i tempo, binauralnim tonovima, sintetiziranim formantnim glasovima, kodovima varijanti koji se mogu dijeliti, pet vizualizacija i izvozom u WAV/AIFF/komprimiranom obliku. 8 jezika sučelja. U localStorage pohranjuju se samo prilagođene postavke; nema mrežnih zahtjeva osim neobaveznih odlaznih poveznica. Licencija MIT.

## Vidi također: srodne aplikacije (nisu spojene)

Ove se aplikacije namjenom preklapaju (miran zvuk za opuštanje i san), ali rade drugačije i **nisu spojene**. **CalmWaves** je generativna ambijentalna kompozicija (namjera, tonska paleta, gustoća) s kodom varijante, sintetiziranim glasom i vizualizacijama. Vidi također: [ASMR](https://chiuta.github.io/ASMR/) — mikser zvučnih pejzaža i taktilnih okidača (ASMR), s vremenski određenim scenama i mjeračem vremena za spavanje; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — skladatelj originalne glazbe prema žanru i seedu (s izvozom WAV/FLAC/MIDI i kodovima koji se mogu dijeliti), s neobaveznim slojevima za opuštanje; [Aurora](https://chiuta.github.io/Aurora/) — tonovi čakri, binauralni ritmovi i vodič za disanje za meditaciju. Odaberite prema potrebi: zvučni pejzaži i okidači = ASMR; generirana ambijentalna skladba = CalmWaves; glazba prema žanru/seedu = BorderlessMelodies; meditacija s čakrama = Aurora.

## Način Ambience (v2.1.0)

Novi panel „Ambience” u CalmWaves donosi, **kopiranjem potrebne logike** (aplikacije nisu povezane): iz ASMR-a 11 zvučnih slojeva (kiša, ocean, vatra, vjetar, noć, bijeli/ružičasti/smeđi šum, potok, ventilator, daleka grmljavina), poveznicu na miks koja se može dijeliti (`#amb=…`; nikad se ne pokreće sama), mjerač vremena zaustavljanja s podesivim stišavanjem (10 s / 30 s / 2 min / 5 min) i odgođeni početak „nježno buđenje” sa sporim porastom glasnoće; iz Aurore frekvencijski ton i binauralne ritmove; iz BorderlessMelodies melodiju vođenu seedom, s odabirom ljestvice i tonike. Melodija je **pojednostavljeni generator**: ne proizvodi istu skladbu kao BorderlessMelodies.

Panel ima vlastiti limiter (kompresor + tvrdo rezanje + gornja granica u dB, zadano −6 dB, pamti se) i traži potvrdu o zaštiti sluha prije prvog zvuka. ASMR, Aurora, BorderlessMelodies i generator-frecvente ostaju dostupni, nepromijenjeni, na vlastitim adresama.

**Ograničenja.** Odgođeni početak radi samo dok stranica ostaje otvorena, a uređaj ne obustavi niti blokira zvuk: nije pouzdana budilica (koristite i budilicu uređaja). Nazivi/učinci tonova „solfeggio”/frekvencija čakri nemaju znanstvenu potvrdu. Novi tekstovi napisani su na rumunjskom i engleskom; prijevodi FR/IT/ES/PT/DE/HU strojni su prijevodi, nisu potvrđeni od izvornih govornika.

## Povijest / Popis promjena
- **2.1.0 — 2026-10-27:** način „Ambience” (slojevi, miks koji se može dijeliti, mjerač vremena + stišavanje, odgođeni nježni početak, frekvencijski ton, binauralni ritmovi, melodija iz seeda s ljestvicom i tonikom) s vlastitim limiterom i potvrdom o zaštiti sluha; nova datoteka s testovima; CHANGELOG.md (prethodna: v2.0.1).
- **2.0.1 — 2026-10-27:** napomena „vidi također” (ASMR, BorderlessMelodies, Aurora) koja objašnjava po čemu se aplikacije razlikuju, bez spajanja; retci Status/Izvan mreže; CHANGELOG.md (prethodna: v2.0.0).

- 1.2.7 — 2026-10-23: revizija pariteta i18n: ključ `sevaLink` prisutan je na svih 8 jezika (popunjava se tijekom izvođenja), dokumentiran kao iznimka u `fff.config.json` (provjera fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: ciljevi dodira i najmanja veličina teksta
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga
- 1.2.3 — 2026-10-22: dorade za mobilne uređaje i pristupačnost: tekst od najmanje 12 px i ciljevi dodira od najmanje 24 px.
- **1.2.2 — 2026-10-22:** oznaka pristupačnosti polja s kodom trenutačne varijante sada je prevedena na sve jezike (bila je ostala na rumunjskom).
- 1.2.1 — 2026-10-22: **ispravak**: statično medicinsko upozorenje, oznake ARIA i opisi alata sada su prevedeni na svaki jezik; dovršeni su mađarski nizovi sučelja (glasovno vođenje, QR, poveznica SEVA).
- 1.1.1 — 2026-10-19: **ispravak**: parametar `?v=<kod varijante>` u adresi više se pri učitavanju ne prepisuje zadanom varijantom (poruka „Varijanta učitana” bila je netočna); informativna poveznica na SEVA (san, opuštanje, meditacija).
- 1.1.0 — 2026-10-14: QR kod za varijantu, glasovno vođenje, podesivo stišavanje, „trade-free” kit. Testovi: `tests/fff-r8.test.mjs`.

### 12. listopada 2026. (v1.0.0)
- 1.0.0 — 2026-10-12: verzija i datum zadnjeg ažuriranja prikazuju se u aplikaciji

### 11. listopada 2026.
- Izvoz prikazuje napredak (postotak) tijekom renderiranja; nastavak u završnoj poruci odgovara odabranom formatu. Ako se zvuk ne pokrene (obustavljen kontekst), nakon ~2,5 s pojavljuje se vidljiva napomena (7 jezika).
- Automatsko zaustavljanje prikazuje preostalo vrijeme (7 jezika) i postupno spušta glasnoću tijekom posljednjih 20 s, umjesto da naglo stane. CSP: `script-src` prema SHA-256 hashu, bez `'unsafe-inline'` za skripte.
- Dodana je restriktivna Content-Security-Policy (meta); izvoz WAV/AIFF i reprodukcija provjereni su pod CSP-om.
- Odjeljak „Što istraživanja kažu” ima izričitu napomenu (7 jezika) da sažetak nije neovisno ponovno provjeren.
- Provjere axe (1280 i 360 px): 0 prekršaja; nema vodoravnog preljeva.

Izvori provjereni 11.10.2026.: pretraživanje weba za metaanalize o binauralnim ritmovima i o ultrazvučnim odbijačima nije dalo uvjerljive potvrde, zbog čega tvrdnje ostaju označene kao neprovjerene
