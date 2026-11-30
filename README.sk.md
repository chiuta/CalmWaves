# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.2.3 · **Naposledy aktualizované:** 2026-11-22

**Stav:** stabilná · **Offline:** úplne

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Prispôsobiteľná generatívna ambientná kompozícia na relaxáciu, spánok, sústredenie a meditáciu.

**Živá aplikácia:** https://chiuta.github.io/CalmWaves/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

Calm Waves je jednosúborová aplikácia (`index.html`), ktorá algoritmicky generuje pokojné ambientné skladby priamo v prehliadači (Web Audio API). Vyberiete zámer, tónovú paletu, hustotu, trvanie, textúru pozadia a tempo a aplikácia vygeneruje „variant“ identifikovateľný kódom, ktorý môžete skopírovať a znova načítať. Obsahuje animované vizualizácie a export zvuku.

## Funkcie

- Dva režimy: **Jednoduchý** a **Plný** (ten zobrazuje pokročilé ovládacie prvky).
- Rýchle predvoľby (Klasická relaxácia, Hlboký spánok, Rýchle sústredenie, Večerná meditácia) a vlastné predvoľby (až 12, ukladajú sa lokálne).
- Parametre: zámer (Hlboká relaxácia, Spánok, Pokojné sústredenie, Meditácia), tónová paleta (Teplá, Nočná, Éterická, Hlboká), hustota (Minimálna, Vyvážená, Bohatá), trvanie (5 – 60 min), textúra pozadia (Neutrálna, Dážď, Oceán, Vietor), tempo (Pomalé, Prirodzené, Aktívne).
- Binaurálne rytmy (vyžadujú sa slúchadlá), hlas syntetizovaný formantovými filtrami (nie nahraný ľudský hlas) s hlasovými profilmi, gong na začiatku a lastúra na konci (a ručné tlačidlá 🔔 / 🐚).
- Nepretržité prehrávanie (nekonečne nové varianty) a automatické zastavenie (15 – 90 min) so zobrazeným zostávajúcim časom a postupným zoslabovaním hlasitosti počas posledných 20 s.
- Ekvalizér (basy/stredy/výšky) a šírka stereo obrazu; hlasitosť.
- Kód variantu: kopírovanie (📋), nový variant (🔀), „Načítať“ na prehranie kódu; história posledných variantov.
- Vizualizácie: Elegantná, Kreslená, 3D, Vlna, Mandala; celá obrazovka, obnovenie zobrazenia, posun/priblíženie myšou alebo dotykom.
- Export: WAV, AIFF a „Exportovať komprimovane“ (WebM/Ogg/M4A podľa toho, čo prehliadač podporuje, cez MediaRecorder).
- Počas prehrávania udržiava obrazovku zapnutú, ak prehliadač podporuje Wake Lock.
- Rozhranie v 8 jazykoch: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Vysvetľujúce sekcie: „Ako to funguje technicky“ a „Čo výskum v skutočnosti hovorí“.

## Nové funkcie (v1.1.0)

- **QR kód variantu**: z „Kód variantu“ sa vygeneruje QR (s webovou adresou a `?v=kód`, alebo iba kód, ak adresa nie je k dispozícii); „Načítať obrázok QR“ načíta variant; neplatný kód alebo obrázok bez QR zobrazí správu, bez akýchkoľvek zmien.
- **Krátke hlasové vedenie** (voliteľné, predvolene vypnuté, `FFF.tts`): na začiatku vysloví zvolený zámer a na konci krátku správu; zastavenie relácie hlas preruší; ak v jazyku rozhrania nie je k dispozícii hlas alebo syntéza reči, zobrazí sa jasná správa a nič sa nevysloví.
- **Konfigurovateľné zoslabovanie pri automatickom zastavení** (predvolene 20 s, 1 min, 5 min): hlasitosť klesá iba v rámci zvoleného intervalu, čo sa v testoch overuje v reálnom čase.
- **Kit**: Transparentnosť a záloha `.fff.json` (hlasová preferencia je indexovaná), `core, label, bundle, qr, tts`.
- **Jazyky a preklady**: Nové texty sú v 8 jazykoch aplikácie (RO, EN, FR, IT, ES, PT, DE, HU). Preklady FR/IT/ES/PT/DE/HU sú automatické a **neoverené rodenými hovorcami**; dialóg kitu má 8 jazykov.

## Používateľská príručka

1. Vyberte jazyk v prepínači jazyka v hlavičke.
2. Vyberte režim **Jednoduchý** alebo **Plný**.
3. Vyberte rýchlu predvoľbu alebo ručne nastavte zámer, paletu, hustotu, trvanie, textúru a tempo.
4. Stlačením ▶ (Počúvať) spustíte prehrávanie. Klávesy: **Medzerník** = prehrať/pozastaviť, **↑ / ↓** = hlasitosť (±5). Klávesy nepôsobia, keď je fokus na poli, tlačidle alebo zozname.
5. Zmeňte vizualizáciu (Elegantná / Kreslená / 3D / Vlna / Mandala); presúvajte ťahaním, približujte kolieskom alebo štipnutím, obnovte dvojitým kliknutím.
6. Skladbu znovu vytvoríte takto: skopírujte „Kód variantu“ (📋) a neskôr ho vložte a stlačte „Načítať“. 🔀 vygeneruje nový variant.
7. Pre vlastnú predvoľbu (v Plnom režime): zadajte názov do „Názov novej predvoľby“ a stlačte „+ Pridať aktuálnu predvoľbu“ (alebo Enter).
8. Ak počúvate pred spaním, nastavte „Automatické zastavenie“.
9. Export: „Exportovať ako WAV“, „AIFF“ alebo „Exportovať komprimovane“ (s „Zrušiť“ na zastavenie).

## Súkromie a sieť

- Kit „trade-free“ (`fff-kit`, moduly `core, label, bundle, qr, tts`) je vložený v `index.html`: nevykonáva žiadne sieťové požiadavky. Dialóg „Transparentnosť“ (kliknutie na verziu) zobrazuje deklarovanú sieť (0 externých požiadaviek), kľúče `localStorage`, SHA-256 súboru a ponúka zálohu `.fff.json` (voliteľne zašifrovanú heslom, AES-GCM). QR kódy sa generujú a čítajú lokálne; čítanie prebieha iba z obrázka vybraného používateľom, bez kamery.

- **Lokálne úložisko:** iba vlastné predvoľby, v `localStorage` (kľúč `calmWavesCustomPresets`). V kóde som nenašiel žiadne iné trvalé kľúče.
- **Sieť:** kód nevykonáva žiadne volania `fetch`/XHR a nenačítava žiadne externé skripty, písma ani zdroje; zvuk a grafika sa generujú lokálne. Jediné externé adresy sú navigačné odkazy otvárané kliknutím: trade-free.org, Buy Me a Coffee (tlačidlo ♥).
- Pätička aplikácie deklaruje: MIT, trade-free, 100 % offline, bez telemetrie.

## Obmedzenia a vylúčenie zodpovednosti

Informatívny a relaxačný obsah; nie je to zdravotnícka pomôcka a nenahrádza lekársku radu ani liečbu. Sekcia „Čo výskum v skutočnosti hovorí“ zhŕňa tvrdenia o štúdiách (napr. binaurálne rytmy a úzkosť), ktoré neboli nezávisle overené (dňa 11.10.2026 zostalo overenie vyhľadávaním na webe nepreukázateľné; aplikácia teraz zobrazuje príslušnú poznámku vo všetkých 8 jazykoch) a nemožno ich brať ako terapeutický sľub. Osoby s epilepsiou alebo neurologickými ochoreniami by sa pred použitím binaurálnych rytmov mali poradiť s lekárom. Stránka má teraz prísnu Content-Security-Policy (`default-src 'none'`, bez externých pripojení).

Pod pätičkou aplikácie sa zobrazuje krátka poznámka (RO/EN).

## Lokálne použitie / offline

Stiahnite si `index.html` a otvorte ho v prehliadači; internet nie je potrebný. Niektoré funkcie závisia od prehliadača (Wake Lock, MediaRecorder pre komprimovaný export).

## Licencia

MIT — pozri súbor LICENSE.

## Audit

Audit: 2026-10-10 — tvrdenia „bez siete / bez telemetrie“ zodpovedajú kódu (žiadne `fetch`/XHR/CDN).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Anglické zhrnutie

Calm Waves je jednosúborová generatívna ambientná hudobná aplikácia (Web Audio API) s ovládaním zámeru, palety, hustoty, trvania, textúry a tempa, binaurálnymi tónmi, syntetizovanými formantovými hlasmi, zdieľateľnými kódmi variantov, piatimi vizualizáciami a exportom WAV/AIFF/komprimovane. 8 jazykov rozhrania. V localStorage sa ukladajú iba vlastné predvoľby; žiadne sieťové požiadavky okrem voliteľných odchádzajúcich odkazov. Licencia MIT.

## Pozri aj: súvisiace aplikácie (nezlúčené)

Tieto aplikácie sa účelom prekrývajú (pokojný zvuk na relaxáciu a spánok), no fungujú odlišne a **neboli zlúčené**. **CalmWaves** je generatívna ambientná kompozícia (zámer, tónová paleta, hustota) s kódom variantu, syntetizovaným hlasom a vizualizáciami. Pozri aj: [ASMR](https://chiuta.github.io/ASMR/) — mixér zvukových scenérií a dotykových spúšťačov (ASMR), s časovanými scénami a časovačom spánku; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — skladateľ originálnej hudby podľa žánru a seedu (s exportom WAV/FLAC/MIDI a zdieľateľnými kódmi), s voliteľnými relaxačnými vrstvami; [Aurora](https://chiuta.github.io/Aurora/) — tóny čakier, binaurálne rytmy a dychový sprievodca pre meditáciu. Vyberte podľa potreby: zvukové scenérie a spúšťače = ASMR; generovaná ambientná skladba = CalmWaves; hudba podľa žánru/seedu = BorderlessMelodies; meditácia s čakrami = Aurora.

## Režim Ambience (v2.1.0)

Nový panel „Ambience“ prináša do CalmWaves, **skopírovaním potrebnej logiky** (aplikácie nie sú prepojené): z ASMR 11 zvukových vrstiev (dážď, oceán, oheň, vietor, noc, biely/ružový/hnedý šum, potok, ventilátor, vzdialená búrka), zdieľateľný odkaz na mix (`#amb=…`; nikdy sa nespúšťa sám), časovač zastavenia s konfigurovateľným zoslabovaním (10 s / 30 s / 2 min / 5 min) a oneskorený štart „jemné prebudenie“ s pomalým nárastom hlasitosti; z Aurory frekvenčný tón a binaurálne rytmy; z BorderlessMelodies melódiu riadenú seedom s voľbou stupnice a tóniny (tónika). Melódia je **zjednodušený generátor**: nevytvára rovnakú skladbu ako BorderlessMelodies.

Panel má vlastný limiter (kompresor + tvrdé orezanie + strop v dB, predvolene −6 dB, zapamätaný) a pred prvým zvukom žiada o potvrdenie ochrany sluchu. ASMR, Aurora, BorderlessMelodies a generator-frecvente zostávajú dostupné, nezmenené, na vlastných adresách.

**Obmedzenia.** Oneskorený štart funguje, iba kým zostane stránka otvorená a zariadenie nepozastaví ani neblokuje zvuk: nie je to spoľahlivý budík (použite aj budík zariadenia). Názvy/účinky tónov „solfeggio“/frekvencií čakier nemajú vedeckú validáciu. Nové texty boli napísané v rumunčine a angličtine; preklady FR/IT/ES/PT/DE/HU sú strojové preklady, neoverené rodenými hovorcami.

## História / Zoznam zmien
- **2.1.0 — 2026-10-27:** režim „Ambience“ (vrstvy, zdieľateľný mix, časovač + zoslabovanie, oneskorený jemný štart, frekvenčný tón, binaurálne rytmy, melódia zo seedu so stupnicou a tóninou) s vlastným limiterom a potvrdením ochrany sluchu; nový testovací súbor; CHANGELOG.md (predchádzajúca: v2.0.1).
- **2.0.1 — 2026-10-27:** poznámka „pozri aj“ (ASMR, BorderlessMelodies, Aurora) vysvetľujúca, ako sa aplikácie líšia, bez zlúčenia; riadky Stav/Offline; CHANGELOG.md (predchádzajúca: v2.0.0).

- 1.2.7 — 2026-10-23: audit parity i18n: kľúč `sevaLink` je prítomný vo všetkých 8 jazykoch (dopĺňa sa za behu), zdokumentovaný ako výnimka v `fff.config.json` (kontrola fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: dotykové plochy a minimálna veľkosť textu
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu
- 1.2.3 — 2026-10-22: vylepšenia pre mobily a prístupnosť: text aspoň 12 px a dotykové plochy aspoň 24 px.
- **1.2.2 — 2026-10-22:** popisok prístupnosti poľa s kódom aktuálneho variantu je teraz preložený do všetkých jazykov (zostal v rumunčine).
- 1.2.1 — 2026-10-22: **oprava**: statické lekárske upozornenie, štítky ARIA a popisky sú teraz preložené do každého jazyka; dokončené maďarské reťazce rozhrania (hlasové vedenie, QR, odkaz SEVA).
- 1.1.1 — 2026-10-19: **oprava**: parameter `?v=<kód variantu>` v adrese sa už pri načítaní neprepisuje predvoleným variantom (správa „Variant načítaný“ bola nepravdivá); informatívny odkaz na SEVA (spánok, relaxácia, meditácia).
- 1.1.0 — 2026-10-14: QR kód variantu, hlasové vedenie, konfigurovateľné zoslabovanie, kit „trade-free“. Testy: `tests/fff-r8.test.mjs`.

### 12. októbra 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii

### 11. októbra 2026
- Export zobrazuje priebeh (v percentách) počas renderovania; prípona v záverečnej správe zodpovedá zvolenému formátu. Ak sa zvuk nespustí (pozastavený kontext), po ~2,5 s sa zobrazí viditeľná poznámka (7 jazykov).
- Automatické zastavenie zobrazuje zostávajúci čas (7 jazykov) a v posledných 20 s postupne znižuje hlasitosť namiesto náhleho zastavenia. CSP: `script-src` na hash SHA-256, bez `'unsafe-inline'` pre skripty.
- Pridaná reštriktívna Content-Security-Policy (meta); export WAV/AIFF a prehrávanie overené pod CSP.
- Sekcia „Čo hovorí výskum“ má výslovnú poznámku (7 jazykov), že zhrnutie nebolo nezávisle znovu overené.
- Kontroly axe (1280 a 360 px): 0 porušení; žiadne horizontálne pretekanie.

Zdroje overené 11.10.2026: vyhľadávanie na webe metaanalýz o binaurálnych rytmoch a o ultrazvukových odpudzovačoch neposkytlo žiadne preukazné potvrdenia, preto tvrdenia zostávajú označené ako neoverené
