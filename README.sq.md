# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.2.3 · **Përditësuar së fundi:** 2026-11-22

**Statusi:** i qëndrueshëm · **Jashtë linje:** i plotë

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Kompozim ambienti gjenerativ i personalizueshëm për çlodhje, gjumë, përqendrim dhe meditim.

**Aplikacioni në linjë:** https://chiuta.github.io/CalmWaves/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Calm Waves është një aplikacion me një skedar të vetëm (`index.html`) që gjeneron në mënyrë algoritmike pjesë ambienti të qeta në shfletues (Web Audio API). Ju zgjidhni qëllimin, paletën tonale, dendësinë, kohëzgjatjen, teksturën e sfondit dhe ritmin, dhe aplikacioni gjeneron një «variant» që identifikohet nga një kod që mund ta kopjoni dhe ta ngarkoni përsëri. Përfshin vizualizime të animuara dhe eksportim audio.

## Veçoritë

- Dy mënyra: **E thjeshtë** dhe **E plotë** (kjo e fundit shfaq kontrollet e avancuara).
- Paracaktime të shpejta (Çlodhje klasike, Gjumë i thellë, Përqendrim i shpejtë, Meditim mbrëmjeje) dhe paracaktime të personalizuara (deri në 12, të ruajtura në vend).
- Parametra: qëllimi (Çlodhje e thellë, Gjumë, Përqendrim i qetë, Meditim), paleta tonale (E ngrohtë, Nate, Eterike, E thellë), dendësia (Minimale, E ekuilibruar, E pasur), kohëzgjatja (5–60 min), tekstura e sfondit (Neutrale, Shi, Oqean, Erë), ritmi (I ngadaltë, Natyral, Aktiv).
- Ritme binaurale (kërkohen kufje), zë i sintetizuar përmes filtrave formantë (jo zë njerëzor i regjistruar) me profile zëri, një gong në fillim dhe një guaskë deti në fund (dhe butona manualë 🔔 / 🐚).
- Luajtje e vazhdueshme (variante të reja pa fund) dhe ndalim automatik (15–90 min) me shfaqjen e kohës së mbetur dhe uljen graduale të volumit gjatë 20 s të fundit.
- Ekualizues (bas/mes/të lartë) dhe gjerësi stereo; volum.
- Kodi i variantit: kopjo (📋), variant i ri (🔀), «Ngarko» për të luajtur një kod; historiku i varianteve të fundit.
- Vizualizime: Elegant, Vizatim i animuar, 3D, Valë, Mandala; ekran i plotë, rivendosje e pamjes, zhvendosje/zmadhim me maus ose me prekje.
- Eksportim: WAV, AIFF dhe «Eksporto të kompresuar» (WebM/Ogg/M4A, sipas asaj që mbështet shfletuesi, përmes MediaRecorder).
- E mban ekranin të ndezur gjatë luajtjes, nëse shfletuesi mbështet Wake Lock.
- Ndërfaqe në 8 gjuhë: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Seksione shpjeguese: «Si funksionon, teknikisht» dhe «Çfarë thotë realisht kërkimi shkencor».

## Veçori të reja (v1.1.0)

- **Kod QR për një variant**: nga «Kodi i variantit» gjenerohet një QR (me një adresë uebi dhe `?v=code`, ose vetëm kodi nëse nuk ka adresë); «Lexo imazhin QR» ngarkon variantin; një kod i pavlefshëm ose një imazh pa QR jep një mesazh, pa ndryshime.
- **Udhëzim i shkurtër me zë** (opsional, i çaktivizuar si parazgjedhje, `FFF.tts`): shqipton qëllimin e zgjedhur në fillim dhe një mesazh të shkurtër në fund; ndalimi i seancës e ndërpret zërin; kur nuk ka zë në gjuhën e ndërfaqes ose nuk ka sintezë të të folurit, shfaqet një mesazh i qartë dhe nuk shqiptohet asgjë.
- **Zbehje e konfigurueshme në ndalimin automatik** (20 s si parazgjedhje, 1 min, 5 min): volumi bie vetëm brenda intervalit të zgjedhur, e verifikuar në kohë reale në teste.
- **Kit**: Transparencë dhe kopje rezervë `.fff.json` (preferenca e zërit indeksohet), `core, label, bundle, qr, tts`.
- **Gjuhët dhe përkthimet**: Tekstet e reja janë në 8 gjuhët e aplikacionit (RO, EN, FR, IT, ES, PT, DE, HU). Përkthimet FR/IT/ES/PT/DE/HU janë automatike dhe **nuk janë verifikuar nga folës amtarë**; dialogu i kit-it ka 8 gjuhë.

## Udhëzues përdorimi

1. Zgjidhni gjuhën nga përzgjedhësi i gjuhës në krye.
2. Zgjidhni mënyrën **E thjeshtë** ose **E plotë**.
3. Zgjidhni një paracaktim të shpejtë ose vendosni manualisht qëllimin, paletën, dendësinë, kohëzgjatjen, teksturën dhe ritmin.
4. Shtypni ▶ (Dëgjo) për të nisur. Tastet: **Hapësira** = luaj/pusho, **↑ / ↓** = volumi (±5). Tastet nuk veprojnë kur fokusi është në një fushë, buton ose listë.
5. Ndryshoni vizualizimin (Elegant / Vizatim i animuar / 3D / Valë / Mandala); tërhiqni për të lëvizur, bëni scroll ose prekni me dy gishta për të zmadhuar, klikoni dy herë për rivendosje.
6. Për të rikrijuar një pjesë: kopjoni «Kodin e variantit» (📋), dhe më vonë ngjiteni dhe shtypni «Ngarko». 🔀 gjeneron një variant të ri.
7. Për paracaktimin tuaj (mënyra e plotë): shkruani një emër te «Emri i paracaktimit të ri» dhe shtypni «+ Shto paracaktimin aktual» (ose Enter).
8. Vendosni «Ndalimin automatik» nëse dëgjoni para gjumit.
9. Eksportim: «Eksporto si WAV», «AIFF» ose «Eksporto të kompresuar» (me «Anulo» për ta ndalur).

## Privatësia dhe rrjeti

- Kit-i «trade-free» (`fff-kit`, modulet `core, label, bundle, qr, tts`) është i integruar në `index.html`: nuk bën asnjë kërkesë rrjeti. Dialogu «Transparencë» (klikoni mbi versionin) tregon rrjetin e deklaruar (0 kërkesa të jashtme), çelësat e `localStorage`, SHA-256 të skedarit dhe ofron një kopje rezervë `.fff.json` (opsionalisht e enkriptuar me fjalëkalim, AES-GCM). Kodet QR gjenerohen dhe lexohen lokalisht; leximi bëhet vetëm nga një imazh i zgjedhur nga përdoruesi, pa kamerë.

- **Ruajtja lokale:** vetëm paracaktimet e personalizuara, në `localStorage` (çelësi `calmWavesCustomPresets`). Nuk gjeta çelësa të tjerë të përhershëm në kod.
- **Rrjeti:** kodi nuk bën thirrje `fetch`/XHR dhe nuk ngarkon skripte, shkronja apo burime të jashtme; audioja dhe grafika gjenerohen lokalisht. Të vetmet adresa të jashtme janë lidhje navigimi që hapen me klikim: trade-free.org, Buy Me a Coffee (butoni ♥).
- Fundi i aplikacionit deklaron: MIT, trade-free, 100% jashtë linje, pa telemetri.

## Kufizimet dhe shfajësimi

Përmbajtje informuese dhe çlodhëse; nuk është pajisje mjekësore dhe nuk zëvendëson këshillën ose trajtimin mjekësor. Seksioni «Çfarë thotë realisht kërkimi shkencor» përmbledh pohime për studime (p.sh. ritmet binaurale dhe ankthi) që nuk janë verifikuar në mënyrë të pavarur (më 11.10.2026 verifikimi me kërkim në ueb mbeti jopërfundimtar; aplikacioni tani shfaq një shënim për këtë, në të 8 gjuhët) dhe nuk duhen marrë si premtim terapeutik. Personat me epilepsi ose gjendje neurologjike duhet të kërkojnë këshillën e mjekut para se të përdorin ritme binaurale. Faqja tani ka një Content-Security-Policy të rreptë (`default-src 'none'`, pa lidhje të jashtme).

Një shënim i shkurtër (RO/EN) shfaqet nën fundin e aplikacionit.

## Përdorim lokal / jashtë linje

Shkarkoni `index.html` dhe hapeni në një shfletues; nuk kërkohet internet. Disa veçori varen nga shfletuesi (Wake Lock, MediaRecorder për eksportin e kompresuar).

## Licenca

MIT — shihni skedarin LICENSE.

## Auditimi

Auditim: 2026-10-10 — pohimet «pa rrjet / pa telemetri» përputhen me kodin (pa `fetch`/XHR/CDN).

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Përmbledhje në anglisht

Calm Waves është një aplikacion muzike ambienti gjenerative me një skedar të vetëm (Web Audio API) me kontrolle për qëllimin, paletën, dendësinë, kohëzgjatjen, teksturën dhe ritmin, tone binaurale, zëra formantë të sintetizuar, kode variantesh të ndashme, pesë vizualizime dhe eksportim WAV/AIFF/të kompresuar. 8 gjuhë ndërfaqeje. Vetëm paracaktimet e personalizuara ruhen në localStorage; nuk ka kërkesa rrjeti përveç lidhjeve opsionale dalëse. Licencë MIT.

## Shihni edhe: aplikacione të lidhura (të pabashkuara)

Këto aplikacione përputhen në qëllim (tingull i qetë për çlodhje dhe gjumë), por funksionojnë ndryshe dhe **nuk janë bashkuar**. **CalmWaves** është një kompozim ambienti gjenerativ (qëllim, paletë tonale, dendësi) me kod varianti, zë të sintetizuar dhe vizualizime. Shihni edhe: [ASMR](https://chiuta.github.io/ASMR/) — një mikser peizazhesh zanore dhe nxitësish prekjeje (ASMR), me skena të kohëzuara dhe kohëmatës gjumi; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — një kompozitor muzike origjinale sipas zhanrit dhe farës (me eksportim WAV/FLAC/MIDI dhe kode të ndashme), me shtresa opsionale çlodhëse; [Aurora](https://chiuta.github.io/Aurora/) — tone çakrash, ritme binaurale dhe udhëzues frymëmarrjeje për meditim. Zgjidhni sipas nevojës: peizazhe zanore dhe nxitës = ASMR; një pjesë ambienti e gjeneruar = CalmWaves; muzikë sipas zhanrit/farës = BorderlessMelodies; meditim çakrash = Aurora.

## Mënyra Ambience (v2.1.0)

Një panel i ri «Ambience» sjell në CalmWaves, duke **kopjuar logjikën e nevojshme** (aplikacionet nuk janë të lidhura): nga ASMR, 11 shtresa zanore (shi, oqean, zjarr, erë, natë, zhurmë e bardhë/rozë/kafe, përrua, ventilator, bubullimë e largët), një lidhje miksi e ndashme (`#amb=…`; nuk luan kurrë vetë), një kohëmatës ndalimi me zbehje të konfigurueshme (10 s / 30 s / 2 min / 5 min) dhe një nisje e vonuar «zgjim i butë» me rritje të ngadaltë të volumit; nga Aurora, një ton frekuence dhe ritme binaurale; nga BorderlessMelodies, një melodi e drejtuar nga një farë, me zgjedhje shkalle dhe tonaliteti (toniku). Melodia është një **gjenerator i thjeshtuar**: nuk prodhon të njëjtën pjesë si BorderlessMelodies.

Paneli ka limituesin e vet (kompresor + prerje e fortë + tavan në dB, parazgjedhje −6 dB, i mbajtur mend) dhe kërkon konfirmim për mbrojtjen e dëgjimit para tingullit të parë. ASMR, Aurora, BorderlessMelodies dhe generator-frecvente mbeten të disponueshme, të pandryshuara, në adresat e tyre.

**Kufizimet.** Nisja e vonuar funksionon vetëm kur faqja mbetet e hapur dhe pajisja nuk pezullohet ose nuk bllokon audion: nuk është një orë me zile e besueshme (përdorni edhe alarmin e pajisjes). Emrat/efektet e toneve të frekuencave «solfexho»/çakrash nuk kanë vlerësim shkencor. Tekstet e reja u shkruan në rumanisht dhe anglisht; përkthimet FR/IT/ES/PT/DE/HU janë përkthime automatike, të pavlerësuara nga folës amtarë.

## Historiku / Regjistri i ndryshimeve
- **2.1.0 — 2026-10-27:** mënyra «Ambience» (shtresa, miks i ndashëm, kohëmatës + zbehje, nisje e butë e vonuar, ton frekuence, ritme binaurale, melodi me farë me shkallë dhe tonalitet) me limituesin e vet dhe konfirmim të mbrojtjes së dëgjimit; skedar i ri testesh; CHANGELOG.md (i mëparshmi: v2.0.1).
- **2.0.1 — 2026-10-27:** shënim «shihni edhe» (ASMR, BorderlessMelodies, Aurora) që shpjegon se si ndryshojnë aplikacionet, pa bashkim; rreshtat Status/Offline; CHANGELOG.md (i mëparshmi: v2.0.0).

- 1.2.7 — 2026-10-23: u auditua barazia e i18n: çelësi `sevaLink` është i pranishëm në të 8 gjuhët (plotësohet gjatë ekzekutimit), dokumentuar si përjashtim në `fff.config.json` (kontrolli fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking
- 1.2.3 — 2026-10-22: përsosje për celular dhe aksesueshmëri: tekst së paku 12 px dhe objektiva prekjeje së paku 24 px.
- **1.2.2 — 2026-10-22:** etiketa e aksesueshmërisë e fushës së kodit të variantit aktual tani është përkthyer në të gjitha gjuhët (kishte mbetur në rumanisht).
- 1.2.1 — 2026-10-22: **korrigjim**: shfajësimi mjekësor statik, etiketat ARIA dhe këshillat tani janë përkthyer në çdo gjuhë; u plotësuan tekstet hungareze të ndërfaqes (udhëzimi me zë, QR, lidhja SEVA).
- 1.1.1 — 2026-10-19: **korrigjim**: parametri `?v=<variant code>` në adresë nuk mbishkruhet më nga varianti i parazgjedhur gjatë ngarkimit (mesazhi «Varianti u ngarkua» ishte i rremë); lidhje informuese te SEVA (gjumë, çlodhje, meditim).
- 1.1.0 — 2026-10-14: kod QR për një variant, udhëzim me zë, zbehje e konfigurueshme, kit «trade-free». Teste: `tests/fff-r8.test.mjs`.

### 12 tetor 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion

### 11 tetor 2026
- Eksportimi shfaq përparimin (në përqindje) gjatë renderimit; shtesa në mesazhin përfundimtar përputhet me formatin e zgjedhur. Nëse audioja nuk nis (kontekst i pezulluar), pas ~2,5 s shfaqet një shënim i dukshëm (7 gjuhë).
- Ndalimi automatik shfaq kohën e mbetur (7 gjuhë) dhe ul volumin gradualisht gjatë 20 s të fundit, në vend që të ndalojë befas. CSP: `script-src` me hash SHA-256, pa `'unsafe-inline'` për skriptet.
- U shtua një Content-Security-Policy kufizuese (meta); eksportimi WAV/AIFF dhe luajtja u verifikuan nën CSP.
- Seksioni «Çfarë thotë kërkimi shkencor» ka një shënim të qartë (7 gjuhë) se përmbledhja nuk është rivërtetuar në mënyrë të pavarur.
- Kontrollet axe (1280 dhe 360 px): 0 shkelje; pa tejkalim horizontal.

Burimet e kontrolluara më 11.10.2026: kërkimi në ueb për meta-analiza mbi ritmet binaurale dhe mbi zmbrapsësit ultratingullorë nuk dha konfirmime përfundimtare, prandaj pohimet mbeten të shënuara si të paverifikuara