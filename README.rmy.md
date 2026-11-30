# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versia:** 2.2.3 · **Ultimo nevipen:** 2026-11-22

**Statuso:** stabilo · **Offline:** kompleto

Ćhibe le interfejsosqe: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Ambient kompozicia generativo, so šaj ćerdol sar kames, sa o relaksarimaske, o sovibnaske, e koncentrarime thaj e meditaciaske.

**Aplikacia online:** https://chiuta.github.io/CalmWaves/

![Fotografia le ekranosqi](screenshot.en.png)

## So si

Calm Waves si jekh aplikacia ando jekh file (`index.html`), save ćerel algoritmikane ambient muzika mišto ando browseri (Web Audio API). Ti alosares o kamipen, e tonalo paleta, e dendzimos, o vaxt, e textura andar o pale thaj o tempo, thaj e aplikacia ćerel jekh "varianta", so sikavdol anda jekh kodo save šaj kopirines thaj pale ćhuves. Si la animime vizualizacie thaj eksporto le audioske.

## Funkcie

- Duj modurja: **Simplo** thaj **Kompleto** (o kompleto sikavel e avanserime kontrolurja).
- Lokhe presetsurja (Klasiko relaksarimos, Zuralo sovibe, Lokho koncentrarimos, Meditacia sera) thaj presetsurja ćerde nesave (źi ko 12, garudine mashkar tuke).
- Parametrurja: kamipen (Zuralo relaksarimos, Sovibe, Mišto koncentrarimos, Meditacia), tonalo paleta (Taturi, Kalo rački, Eterika, Zuralo), dendzimos (Minimo, Echilibrime, Barvalo), vaxt (5–60 min), textura andar o pale (Neutralo, Brišind, Okeano, Balval), tempo (Ćhinavno, Naturalo, Aktivo).
- Binauralo taktusa (trubul slušalkure), glaso sintetizime prin formantno filturja (na glaso manušikano inregistrime) le glasoske profilurja, jekh gongo ando start thaj jekh školka-truba ando agor (thaj pogonurja 🔔 / 🐚 manuale).
- Kontinuo ašunipen (nevi variante bi agor) thaj auto-stop (15–90 min) le vaxtesa so ačhilo sikavdo thaj jekh pomalo tel-džipe le zorales ando ultimo 20 s.
- Ekvalaizeri (basi/mediu/akuta) thaj stereo phandipen; zor.
- Kodo le variantaqo: kopiripen (📋), nevi varianta (🔀), "Ćhiv" te ašunes jekh kodo; istoria le ultimone variantengi.
- Vizualizacie: Elegantno, Cartoon, 3D, Valuri, Mandala; pherdo ekrano, reset le dikhipnaske, pan/zoom le mausesa vaj le angušesa.
- Eksporto: WAV, AIFF thaj "Eksporto kompresime" (WebM/Ogg/M4A, sar sikavel o browseri, prin MediaRecorder).
- Rakhel o ekrano phanglo kana ašunes, te del o browseri Wake Lock.
- Interfejsi ande 8 ćhibe: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Sekcie so explikin: "Sar kerel, tehnikane" thaj "So sikavel realmente o ćirdipen".

## Neve funkcie (v1.1.0)

- **QR kodo le variantaqo**: andar "Kodo le variantaqo" ćerdol jekh QR (e web adresasa thaj `?v=kodo`, vaj numa o kodo te naj adresa); "Ćitin QR imaža" ćhuvel e varianta; jekh na lačho kodo vaj jekh imaža bi QR del jekh mesaži, bi ni jekh paruvipen.
- **Churdi glasoskiri vodiča** (opcionalo, ćhindo sar bazno, `FFF.tts`): phenel o alosardo kamipen ando start thaj jekh churdo mesaži ando agor; te ačhoves e sesiuna, o glaso ačhol; te naj glaso ando ćhib le interfejsosqo vaj sintesa le vorbakiri, avel jekh sikavdo mesaži thaj khanć na phenel.
- **Fade konfigurabilo ko auto-stop** (20 s ka bazno, 1 min, 5 min): e zor perel numa ando alosardo intervalo, dikhlo ando vaxt realo ande testurja.
- **Kit**: Transparencia thaj backup `.fff.json` (e preferinca le glasoski si indeksime), `core, label, bundle, qr, tts`.
- **Ćhibe thaj prevodurja**: o neve textsurja si ande 8 ćhibe le aplikaciaqe (RO, EN, FR, IT, ES, PT, DE, HU). O prevodurja FR/IT/ES/PT/DE/HU si automatikane thaj **na verifikime katar vorbitorurja nativone**; o dialogo le kitosqo si ande 8 ćhibe.

## Ghid le userosqo

1. Ćhin e ćhib andar o selektori le ćhibengo ando header.
2. Ćhin o modo **Simplo** vaj **Kompleto**.
3. Ćhin jekh lokho preset vaj thov manualo o kamipen, e paleta, o dendzimos, o vaxt, e textura thaj o tempo.
4. Dab ▶ (Ašun) te ćhines o start. Tastura: **Space** = play/pauza, **↑ / ↓** = zor (±5). O tastura na kerel buti kana o fokuso si pe jekh polje, pogon vaj lista.
5. Paruv e vizualizacia (Elegantno / Cartoon / 3D / Valuri / Mandala); ćhuv te mişkes, ćhuv e rota vaj phandav e angušta te baraves, dujto klik te resetines.
6. Te ćeres pale jekh bući: kopir o "Kodo le variantaqo" (📋) thaj pale ćhiv les thaj dab "Ćhiv". 🔀 ćerel nevi varianta.
7. Vaš tiro preset (Modo kompleto): ćhiv jekh nav ando "Nav le neve presetosqo" thaj dab "+ Ćhiv o preset akanutno" (vaj Enter).
8. Thov "Auto-stop" te ašunes kana džas te sove.
9. Eksporto: "Eksporto sar WAV", "AIFF" vaj "Eksporto kompresime" (le "Anulo" te ačhoves).

## Garudipen thaj mreža

- O kit "trade-free" (`fff-kit`, modulurja `core, label, bundle, qr, tts`) si ando `index.html`: ni jekh cerere ando mreža na kerel. O dialogo "Transparencia" (klik pe versia) sikavel e mreža declarime (0 cererurja avrutne), e kheiurja `localStorage`, o SHA-256 le fajlosqo thaj del jekh backup `.fff.json` (opcionalo kriptime le parolasa, AES-GCM). O QR kodurja ćerdon thaj ćitindon mishto, ando kher; o ćitipen kerdol numa andar jekh imaža alosardi le userose, bi kamera.

- **Garudipen lokalo:** numa o presetsurja nesave, ando `localStorage` (kheia `calmWavesCustomPresets`). Na arakhlem aver kheiurja ačhe ando kodo.
- **Mreža:** o kodo ni jekh `fetch`/XHR na kerel thaj ni jekh script, font vaj resursa avrutni na lel; o audio thaj e grafika ćerdon lokalo. O jekhe avrutne adresurja si linkurja de navigacia so putrenas ko klik: trade-free.org, Buy Me a Coffee (o pogon ♥).
- O footer le aplikaciaqo phenel: MIT, trade-free, 100% offline, bi telemetria.

## Limiturja thaj declaracia

Informativo thaj relaksarimaske zuvinde; na si medikalo aparato thaj na ćhivel o tel o medikalo sfato vaj kuruko. E sekcia "So sikavel realmente o ćirdipen" sumarizil e phenipnaske pal e studiurja (sar o binauralo taktusa thaj e anksietatea) save na si verifikime nezavisimo (ko 11.10.2026 e verifikacia prin web-ćirdipen ačhili na konkluzivo; e aplikacia akana sikavel jekh nota pal akava, ande sa e 8 ćhibe) thaj na trubul te lelpe sar jekh terapeutiko vorba. O manuśa le epilepsiasa vaj le neurologike nasvalimasa trubul te pućhen jekh doktor angla te xasnaren o binauralo taktusa. E pagina si akana jekh strikto Content-Security-Policy (`default-src 'none'`, bi avrutne phandipnaske).

Jekh churdi nota (RO/EN) sikavdol tele le footerestar le aplikaciaqo.

## Lokalo / offline xasnaripen

Tel `index.html` thaj putr les ando browseri; na trubul internet. Nesave funkcie phirenas katar o browseri (Wake Lock, MediaRecorder vaš o eksporto kompresime).

## Licenca

MIT — dikh o fajlo LICENSE.

## Audito

Audito: 2026-10-10 — e phenipnaske "bi mreža / bi telemetria" lenas le kodosa (naj `fetch`/XHR/CDN).

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf.

## Sumaro

Calm Waves si jekh aplikacia generativo vaš ambient muzika ando jekh fajlo (Web Audio API), le kontrolurjasa vaš kamipen, paleta, dendzimos, vaxt, textura thaj tempo, binauralo tonurja, formantno glasurja sintetizime, kodurja le variantengo te del tuke, panč vizualizacie thaj eksporto WAV/AIFF/kompresime. 8 ćhibe le interfejsosqe. Ando localStorage garudon numa o presetsurja nesave; ni jekh cerere ando mreža avri katar o linkurja avrutne opcionale. Licenca MIT.

## Dik vi: aplikacie les kerde (na jekhdime)

Kala aplikacie si kerde maškar pende pala o skopo (lašo glaso vaš relaksarimos thaj sovibe), ali kerenpe aver tranda thaj **na si jekhdine**. **CalmWaves** si jekh kompozicia ambient generativo (kamipen, tonalo paleta, dendzimos) le kodosa le variantaqo, glaso sintetizime thaj vizualizacie. Dik vi: [ASMR](https://chiuta.github.io/ASMR/) — jekh miksero le sunetengo thaj le atingipnaskere trigerengo (ASMR), le scenasa le vaxtosa thaj jekh timer vaš o sovibe; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — jekh kompoziteri le originalone muzikako pala o žanro thaj o seed (le eksportosa WAV/FLAC/MIDI thaj kodurja te del), le opcionalone relaksarimaske sluiurjasa; [Aurora](https://chiuta.github.io/Aurora/) — tonurja le ćakrengo, binauralo taktusa thaj jekh vodiči le ušćipnaske vaš meditacia. Ćhin pala o trubuipen: sunetenge peizaži thaj trigerurja = ASMR; jekh bućarde ambient piesa = CalmWaves; muzika pala žanro/seed = BorderlessMelodies; meditacia le ćakrenca = Aurora.

## Modo Ambience (v2.1.0)

Jekh neve panel "Ambience" anel ando CalmWaves, **kopirisardi e logika so trubul** (e aplikacie na si phandle maškar pende): katar ASMR, 11 sluiurja le glasoskere (brišind, okeano, jag, balval, rat, zgomoto alo/rozo/kafeno, rakoritori, ventilatori, mardipen dur le bolimasko), jekh link le mikseske te del (`#amb=…`; ni kana na kerel ašunipen korkoro), jekh timer te ačhol le fade-out konfigurabilo (10 s / 30 s / 2 min / 5 min) thaj jekh start amanato "lašo ušćipen" le zorasa so barol lokhes; katar Aurora, jekh tono le frekvencako thaj binauralo taktusa; katar BorderlessMelodies, jekh melodia kerdi le seed-esa, le alosaripen le gamako thaj le tonikako. E melodia si jekh **generatoro simplificime**: na ćerel e ista piesa sar BorderlessMelodies.

O panel si les peskero limitatoro (kompresori + hard clip + plafoni dB, ka bazno −6 dB, ramol) thaj mangel jekh konfirmacia le protekciaqi le kanengi angla o dujto sunet. ASMR, Aurora, BorderlessMelodies thaj generator-frecvente ačhon, bi paruvipen, ko peskere adresurja.

**Limiturja.** O start amanato kerel buti numa dok e pagina si putardi thaj o aparato na ćhivel pe suspend vaj na phandel o audio: na si jekh ora so zurales ušťavel (xasnar vi o alarmo le aparatosqo). O nava thaj o efektura le tonurjengo "solfeggio"/ćakre naj le thaj ni jekh sikaviben stiintifiko. O neve textsurja si ćhindine ande ćhib romana thaj engleziko; o prevodurja FR/IT/ES/PT/DE/HU si prevodurja masinake, na validime katar vorbitorurja nativone.

## Istoria / Changelog
- **2.1.0 — 2026-10-27:** modo "Ambience" (sluiurja, mikseri te del, timer + fade-out, start amanato lašo, tono le frekvencako, binauralo taktusa, melodia le seed-esa le gamasa thaj le tonikasa) le peskere limitatorosa thaj konfirmacia le protekciaqi le kanengi; neve fajlo le testurengo; CHANGELOG.md (angluno: v2.0.1).
- **2.0.1 — 2026-10-27:** nota "dik vi" (ASMR, BorderlessMelodies, Aurora) so explikil sar si diferite e aplikacie, bi jekhdipen; rindurja Status/Offline; CHANGELOG.md (angluno: v2.0.0).

- 1.2.7 — 2026-10-23: paritatea i18n kontrolime: e kheia `sevaLink` si ande sa e 8 ćhibe (pherdi ando vaxt le butiaqo), dokumentime sar eksceptia ando `fff.config.json` (kontrola fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: ćhuvde le atingipnaske thaj minimo baripen le textosqi
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600.000 iteracie, protekcia anti-clickjacking
- 1.2.3 — 2026-10-22: lačharipen mobile thaj accesibilitate: text la minimo 12 px thaj ćhuvde le atingipnaske la minimo 24 px.
- **1.2.2 — 2026-10-22:** e etiketa le accesibilitatiaqi le poljesqi le kodosa le variantaqo akanutno si akana prevodime ande sa e ćhibe (ačhilo ando romanes).
- 1.2.1 — 2026-10-22: **koriguipen**: e declaracia medikalo statika, e etiketurja ARIA thaj e tooltipsurja si akana prevodime ande sa e ćhibe; e stringurja le interfejsosqe ungrike si pherde (vodiči le glasoskiri, QR, link SEVA).
- 1.1.1 — 2026-10-19: **koriguipen**: o parametro `?v=<kodo le variantaqo>` ando adresa na pherdol pale le varianta le bazna ko ćhuvipen (o mesaži "Varianta ćhutí" sas falso); link informativo kote SEVA (sovibe, relaksarimos, meditacia).
- 1.1.0 — 2026-10-14: QR kodo le variantaqo, vodiči le glasoskiri, fade konfigurabilo, kit "trade-free". Testurja: `tests/fff-r8.test.mjs`.

### 12 oktombri 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: o versia thaj e data le ultime nevipnaski sikavdon ando aplikacia

### 11 oktombri 2026
- O eksporto sikavel o progreso (procento) ando renderizipen; o extensia ando agorutno mesaži lel le alosardo formato. Te o audio na ašola (kontexto suspendime), avel jekh nota dikhli pala ~2,5 s (7 ćhibe).
- O auto-stop sikavel o vaxt so ačhilo (7 ćhibe) thaj tel-anel o zor pomalo ando ultimo 20 s, na dendzimos. CSP: `script-src` pe hash SHA-256, bi `'unsafe-inline'` vaš o scriptsurja.
- Ćhutí jekh Content-Security-Policy restriktivo (meta); o eksporto WAV/AIFF thaj o ašunipen verifikime tel CSP.
- E sekcia "So phenel o ćirdipen" si jekh nota explicito (7 ćhibe) kaj o sumari na sas pale verifikime nezavisimo.
- Kontrolurja axe (1280 thaj 360 px): 0 violacie; bi overflow orizontalo.

Izvorurja verifikime ko 11.10.2026: o ćirdipen ando web vaš meta-analizi pe binauralo taktusa thaj vaš ultrasonike repelenturja na delas konfirmacie konkluzive, ando kova ačhon e phenipnaske markime sar neverifikime
