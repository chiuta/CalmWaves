# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.2.3 · **Naposledy aktualizováno:** 2026-11-22

**Stav:** stabilní · **Offline:** úplné

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Přizpůsobitelná generativní ambientní kompozice pro relaxaci, spánek, soustředění a meditaci.

**Živá aplikace:** https://chiuta.github.io/CalmWaves/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Calm Waves je jednosouborová aplikace (`index.html`), která algoritmicky generuje klidné ambientní skladby přímo v prohlížeči (Web Audio API). Zvolíte záměr, tónovou paletu, hustotu, délku, texturu pozadí a tempo a aplikace vygeneruje „variantu“ identifikovatelnou kódem, který můžete zkopírovat a znovu načíst. Obsahuje animované vizualizace a export zvuku.

## Funkce

- Dva režimy: **Jednoduchý** a **Plný** (ten zobrazuje pokročilé ovládací prvky).
- Rychlé předvolby (Klasická relaxace, Hluboký spánek, Rychlé soustředění, Večerní meditace) a vlastní předvolby (až 12, ukládají se lokálně).
- Parametry: záměr (Hluboká relaxace, Spánek, Klidné soustředění, Meditace), tónová paleta (Teplá, Noční, Éterická, Hluboká), hustota (Minimální, Vyvážená, Bohatá), délka (5–60 min), textura pozadí (Neutrální, Déšť, Oceán, Vítr), tempo (Pomalé, Přirozené, Aktivní).
- Binaurální rytmy (vyžadují sluchátka), hlas syntetizovaný formantovými filtry (nejde o nahraný lidský hlas) s hlasovými profily, gong na začátku a lastura na konci (a ruční tlačítka 🔔 / 🐚).
- Nepřetržité přehrávání (donekonečna nové varianty) a automatické zastavení (15–90 min) se zobrazeným zbývajícím časem a postupným zeslabováním hlasitosti během posledních 20 s.
- Ekvalizér (basy/středy/výšky) a šířka stereofonního obrazu; hlasitost.
- Kód varianty: kopírování (📋), nová varianta (🔀), „Načíst“ pro přehrání kódu; historie posledních variant.
- Vizualizace: Elegantní, Kreslená, 3D, Vlna, Mandala; celá obrazovka, obnovení zobrazení, posun/přiblížení myší nebo dotykem.
- Export: WAV, AIFF a „Komprimovaný export“ (WebM/Ogg/M4A podle toho, co prohlížeč podporuje, přes MediaRecorder).
- Během přehrávání udržuje obrazovku zapnutou, pokud prohlížeč podporuje Wake Lock.
- Rozhraní v 8 jazycích: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Vysvětlující sekce: „Jak to technicky funguje“ a „Co výzkum skutečně říká“.

## Nové funkce (v1.1.0)

- **QR kód varianty**: z „Kód varianty“ se vygeneruje QR (s webovou adresou a `?v=kód`, nebo jen kód, pokud adresa chybí); „Načíst obrázek QR“ načte variantu; neplatný kód nebo obrázek bez QR zobrazí zprávu, bez jakýchkoli změn.
- **Krátké hlasové vedení** (volitelné, ve výchozím stavu vypnuté, `FFF.tts`): na začátku vysloví zvolený záměr a na konci krátkou zprávu; zastavení relace hlas přeruší; pokud v jazyce rozhraní není k dispozici hlas nebo syntéza řeči, objeví se jasná zpráva a nic se nevysloví.
- **Konfigurovatelné zeslabení při automatickém zastavení** (výchozí 20 s, 1 min, 5 min): hlasitost klesá jen v rámci zvoleného intervalu, což se v testech ověřuje v reálném čase.
- **Kit**: Transparentnost a záloha `.fff.json` (hlasová preference je indexována), `core, label, bundle, qr, tts`.
- **Jazyky a překlady**: Nové texty jsou v 8 jazycích aplikace (RO, EN, FR, IT, ES, PT, DE, HU). Překlady FR/IT/ES/PT/DE/HU jsou automatické a **neověřené rodilými mluvčími**; dialog kitu má 8 jazyků.

## Uživatelská příručka

1. Zvolte jazyk v přepínači jazyka v záhlaví.
2. Zvolte režim **Jednoduchý** nebo **Plný**.
3. Zvolte rychlou předvolbu nebo ručně nastavte záměr, paletu, hustotu, délku, texturu a tempo.
4. Stisknutím ▶ (Poslouchat) spustíte přehrávání. Klávesy: **Mezerník** = přehrát/pozastavit, **↑ / ↓** = hlasitost (±5). Klávesy nepůsobí, když je fokus na poli, tlačítku nebo seznamu.
5. Změňte vizualizaci (Elegantní / Kreslená / 3D / Vlna / Mandala); tažením posouváte, kolečkem nebo štípnutím přibližujete, dvojitým kliknutím obnovíte.
6. Chcete-li skladbu znovu vytvořit: zkopírujte „Kód varianty“ (📋) a později ho vložte a stiskněte „Načíst“. 🔀 vygeneruje novou variantu.
7. Pro vlastní předvolbu (v Plném režimu): zadejte název do „Název nové předvolby“ a stiskněte „+ Přidat aktuální předvolbu“ (nebo Enter).
8. Pokud posloucháte před spaním, nastavte „Automatické zastavení“.
9. Export: „Exportovat jako WAV“, „AIFF“ nebo „Komprimovaný export“ (s „Zrušit“ pro zastavení).

## Soukromí a síť

- Kit „trade-free“ (`fff-kit`, moduly `core, label, bundle, qr, tts`) je vložen v `index.html`: neprovádí žádné síťové požadavky. Dialog „Transparentnost“ (kliknutí na verzi) zobrazuje deklarovanou síť (0 externích požadavků), klíče `localStorage`, SHA-256 souboru a nabízí zálohu `.fff.json` (volitelně zašifrovanou heslem, AES-GCM). QR kódy se generují a čtou lokálně; čtení probíhá pouze z obrázku zvoleného uživatelem, bez kamery.

- **Lokální úložiště:** pouze vlastní předvolby, v `localStorage` (klíč `calmWavesCustomPresets`). V kódu jsem nenašel žádné jiné trvalé klíče.
- **Síť:** kód neprovádí žádná volání `fetch`/XHR a nenačítá žádné externí skripty, písma ani zdroje; zvuk a grafika se generují lokálně. Jedinými externími adresami jsou navigační odkazy otevírané kliknutím: trade-free.org, Buy Me a Coffee (tlačítko ♥).
- Patička aplikace deklaruje: MIT, trade-free, 100% offline, bez telemetrie.

## Omezení a vyloučení odpovědnosti

Informativní a relaxační obsah; není to zdravotnický prostředek a nenahrazuje lékařskou radu ani léčbu. Sekce „Co výzkum skutečně říká“ shrnuje tvrzení o studiích (např. binaurální rytmy a úzkost), která nebyla nezávisle ověřena (dne 11.10.2026 zůstalo ověření vyhledáváním na webu nepřesvědčivé; aplikace nyní zobrazuje příslušnou poznámku ve všech 8 jazycích) a nelze je brát jako terapeutický slib. Osoby s epilepsií nebo neurologickými onemocněními by se před použitím binaurálních rytmů měly poradit s lékařem. Stránka má nyní přísnou Content-Security-Policy (`default-src 'none'`, žádná externí připojení).

Pod patičkou aplikace se zobrazuje krátká poznámka (RO/EN).

## Lokální použití / offline

Stáhněte si `index.html` a otevřete jej v prohlížeči; internet není potřeba. Některé funkce závisejí na prohlížeči (Wake Lock, MediaRecorder pro komprimovaný export).

## Licence

MIT — viz soubor LICENSE.

## Audit

Audit: 2026-10-10 — tvrzení „bez sítě / bez telemetrie“ odpovídají kódu (žádné `fetch`/XHR/CDN).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Anglické shrnutí

Calm Waves je jednosouborová generativní ambientní hudební aplikace (Web Audio API) s ovládáním záměru, palety, hustoty, délky, textury a tempa, binaurálními tóny, syntetizovanými formantovými hlasy, sdílitelnými kódy variant, pěti vizualizacemi a exportem WAV/AIFF/komprimovaně. 8 jazyků rozhraní. V localStorage se ukládají pouze vlastní předvolby; žádné síťové požadavky kromě volitelných odchozích odkazů. Licence MIT.

## Viz také: související aplikace (nesloučené)

Tyto aplikace se účelem překrývají (klidný zvuk pro relaxaci a spánek), ale fungují odlišně a **nebyly sloučeny**. **CalmWaves** je generativní ambientní kompozice (záměr, tónová paleta, hustota) s kódem varianty, syntetizovaným hlasem a vizualizacemi. Viz také: [ASMR](https://chiuta.github.io/ASMR/) — mixér zvukových scenérií a dotykových spouštěčů (ASMR), s časovanými scénami a časovačem spánku; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — skladatel originální hudby podle žánru a seedu (s exportem WAV/FLAC/MIDI a sdílitelnými kódy), s volitelnými relaxačními vrstvami; [Aurora](https://chiuta.github.io/Aurora/) — tóny čaker, binaurální rytmy a dechový průvodce pro meditaci. Vyberte podle potřeby: zvukové scenérie a spouštěče = ASMR; generovaná ambientní skladba = CalmWaves; hudba podle žánru/seedu = BorderlessMelodies; meditace s čakrami = Aurora.

## Režim Ambience (v2.1.0)

Nový panel „Ambience“ přináší do CalmWaves, **zkopírováním potřebné logiky** (aplikace nejsou propojeny): z ASMR 11 zvukových vrstev (déšť, oceán, oheň, vítr, noc, bílý/růžový/hnědý šum, potok, ventilátor, vzdálená bouře), sdílitelný odkaz na mix (`#amb=…`; nikdy se nespustí sám), časovač zastavení s konfigurovatelným zeslabením (10 s / 30 s / 2 min / 5 min) a opožděný start „jemné probuzení“ s pomalým nárůstem hlasitosti; z Aurory frekvenční tón a binaurální rytmy; z BorderlessMelodies melodii řízenou seedem s volbou stupnice a tóniny (tóniky). Melodie je **zjednodušený generátor**: nevytváří stejnou skladbu jako BorderlessMelodies.

Panel má vlastní limiter (kompresor + tvrdé oříznutí + strop v dB, výchozí −6 dB, zapamatovaný) a před prvním zvukem žádá o potvrzení ochrany sluchu. ASMR, Aurora, BorderlessMelodies a generator-frecvente zůstávají dostupné, beze změn, na vlastních adresách.

**Omezení.** Opožděný start funguje, jen dokud zůstane stránka otevřená a zařízení nepozastaví ani neblokuje zvuk: není to spolehlivý budík (použijte i budík zařízení). Názvy/účinky tónů „solfeggio“/frekvencí čaker nemají vědeckou validaci. Nové texty byly napsány v rumunštině a angličtině; překlady FR/IT/ES/PT/DE/HU jsou strojové překlady, neověřené rodilými mluvčími.

## Historie / Seznam změn
- **2.1.0 — 2026-10-27:** režim „Ambience“ (vrstvy, sdílitelný mix, časovač + zeslabení, opožděný jemný start, frekvenční tón, binaurální rytmy, melodie ze seedu se stupnicí a tóninou) s vlastním limiterem a potvrzením ochrany sluchu; nový testovací soubor; CHANGELOG.md (předchozí: v2.0.1).
- **2.0.1 — 2026-10-27:** poznámka „viz také“ (ASMR, BorderlessMelodies, Aurora) vysvětlující, jak se aplikace liší, bez sloučení; řádky Stav/Offline; CHANGELOG.md (předchozí: v2.0.0).

- 1.2.7 — 2026-10-23: audit parity i18n: klíč `sevaLink` je přítomen ve všech 8 jazycích (doplňuje se za běhu), zdokumentováno jako výjimka v `fff.config.json` (kontrola fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: dotykové plochy a minimální velikost textu
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu
- 1.2.3 — 2026-10-22: vylepšení pro mobily a přístupnost: text alespoň 12 px a dotykové plochy alespoň 24 px.
- **1.2.2 — 2026-10-22:** popisek přístupnosti pole s kódem aktuální varianty je nyní přeložen do všech jazyků (zůstal v rumunštině).
- 1.2.1 — 2026-10-22: **oprava**: statické lékařské upozornění, štítky ARIA a popisky jsou nyní přeloženy do každého jazyka; dokončeny maďarské řetězce rozhraní (hlasové vedení, QR, odkaz SEVA).
- 1.1.1 — 2026-10-19: **oprava**: parametr `?v=<kód varianty>` v adrese se již při načtení nepřepisuje výchozí variantou (zpráva „Varianta načtena“ byla nepravdivá); informativní odkaz na SEVA (spánek, relaxace, meditace).
- 1.1.0 — 2026-10-14: QR kód varianty, hlasové vedení, konfigurovatelné zeslabení, kit „trade-free“. Testy: `tests/fff-r8.test.mjs`.

### 12. října 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: verze a datum poslední aktualizace se zobrazují v aplikaci

### 11. října 2026
- Export zobrazuje průběh (v procentech) během renderování; přípona v závěrečné zprávě odpovídá zvolenému formátu. Pokud se zvuk nespustí (pozastavený kontext), objeví se po ~2,5 s viditelná poznámka (7 jazyků).
- Automatické zastavení zobrazuje zbývající čas (7 jazyků) a v posledních 20 s postupně snižuje hlasitost místo náhlého zastavení. CSP: `script-src` na hash SHA-256, bez `'unsafe-inline'` pro skripty.
- Přidána restriktivní Content-Security-Policy (meta); export WAV/AIFF a přehrávání ověřeny pod CSP.
- Sekce „Co říká výzkum“ má výslovnou poznámku (7 jazyků), že shrnutí nebylo nezávisle znovu ověřeno.
- Kontroly axe (1280 a 360 px): 0 porušení; žádné horizontální přetékání.

Zdroje ověřené 11.10.2026: vyhledávání na webu metaanalýz o binaurálních rytmech a o ultrazvukových odpuzovačích nepřineslo žádná přesvědčivá potvrzení, proto zůstávají tvrzení označena jako neověřená
