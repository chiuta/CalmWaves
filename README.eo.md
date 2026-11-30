# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.2.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila · **Senrete:** plena

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Agordebla generativa ĉirkaŭsona komponaĵo por malstreĉiĝo, dormo, koncentriĝo kaj meditado.

**Retejo de la aplikaĵo:** https://chiuta.github.io/CalmWaves/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Calm Waves estas unudosiera aplikaĵo (`index.html`), kiu algoritme generas trankvilajn ĉirkaŭsonajn pecojn en la retumilo (Web Audio API). Vi elektas la intencon, tonan paletron, densecon, daŭron, fonan teksturon kaj ritmon, kaj la aplikaĵo generas «variaĵon» identigeblan per kodo, kiun vi povas kopii kaj reŝargi. Ĝi inkluzivas animaciitajn bildigojn kaj sonan eksporton.

## Funkcioj

- Du reĝimoj: **Simpla** kaj **Plena** (la dua montras la altnivelajn regilojn).
- Rapidaj antaŭagordoj (Klasika malstreĉiĝo, Profunda dormo, Rapida koncentriĝo, Vespera meditado) kaj propraj antaŭagordoj (ĝis 12, konservitaj loke).
- Parametroj: intenco (Profunda malstreĉiĝo, Dormo, Trankvila koncentriĝo, Meditado), tona paletro (Varma, Nokta, Etera, Profunda), denseco (Minimuma, Ekvilibra, Riĉa), daŭro (5–60 min), fona teksturo (Neŭtrala, Pluvo, Oceano, Vento), ritmo (Malrapida, Natura, Aktiva).
- Duorelaj batoj (necesas kapaŭskultiloj), voĉo sintezita per formantaj filtriloj (ne registrita homa voĉo) kun voĉaj profiloj, gongo ĉe la komenco kaj konko ĉe la fino (kaj manaj butonoj 🔔 / 🐚).
- Daŭra ludado (senfine novaj variaĵoj) kaj aŭtomata halto (15–90 min) kun montrado de la restanta tempo kaj iom-post-ioma malaltigo de la laŭteco dum la lastaj 20 s.
- Egaligilo (basoj/mezo/diskantoj) kaj stereo-larĝo; laŭteco.
- Kodo de variaĵo: kopii (📋), nova variaĵo (🔀), «Ŝargi» por ludi kodon; historio de lastaj variaĵoj.
- Bildigoj: Eleganta, Bildstria, 3D, Ondo, Mandalo; plenekrano, restarigo de la vido, ŝovo/zomo per muso aŭ tuŝo.
- Eksporto: WAV, AIFF kaj «Eksporti densigite» (WebM/Ogg/M4A, laŭ tio, kion la retumilo subtenas, per MediaRecorder).
- Konservas la ekranon ŝaltita dum ludado, se la retumilo subtenas Wake Lock.
- Interfaco en 8 lingvoj: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Klarigaj sekcioj: «Kiel ĝi funkcias, teknike» kaj «Kion la esploroj efektive diras».

## Novaj funkcioj (v1.1.0)

- **QR-kodo por variaĵo**: de «Kodo de variaĵo» estas generata QR (kun retadreso kaj `?v=code`, aŭ nur la kodo se ne ekzistas adreso); «Legi QR-bildon» ŝargas la variaĵon; nevalida kodo aŭ bildo sen QR donas mesaĝon, sen ŝanĝoj.
- **Mallonga voĉa gvidado** (laŭvola, defaŭlte malŝaltita, `FFF.tts`): parolas la elektitan intencon komence kaj mallongan mesaĝon fine; haltigo de la seanco fortranĉas la voĉon; se mankas voĉo en la lingvo de la interfaco aŭ parolsintezo, aperas klara mesaĝo kaj nenio estas parolata.
- **Agordebla paliĝo ĉe aŭtomata halto** (defaŭlte 20 s, 1 min, 5 min): la laŭteco falas nur ene de la elektita intervalo, kontrolite en reala tempo en la testoj.
- **Kit (Kit)**: Travidebleco kaj sekurkopio `.fff.json` (la voĉa prefero estas indeksita), `core, label, bundle, qr, tts`.
- **Lingvoj kaj tradukoj**: La novaj tekstoj ekzistas en la 8 lingvoj de la aplikaĵo (RO, EN, FR, IT, ES, PT, DE, HU). La tradukoj FR/IT/ES/PT/DE/HU estas aŭtomataj kaj **ne kontrolitaj de denaskaj parolantoj**; la dialogo de la kit havas 8 lingvojn.

## Uzgvido

1. Elektu la lingvon per la lingvoelektilo en la kapo.
2. Elektu la reĝimon **Simpla** aŭ **Plena**.
3. Elektu rapidan antaŭagordon aŭ mane agordu la intencon, paletron, densecon, daŭron, teksturon kaj ritmon.
4. Premu ▶ (Aŭskulti) por komenci. Klavoj: **Spaco** = ludi/paŭzi, **↑ / ↓** = laŭteco (±5). La klavoj ne efikas kiam la fokuso estas sur kampo, butono aŭ listo.
5. Ŝanĝu la bildigon (Eleganta / Bildstria / 3D / Ondo / Mandalo); trenu por movi, rulumu aŭ pinĉu por zomi, duoble alklaku por restarigi.
6. Por rekrei pecon: kopiu la «Kodon de variaĵo» (📋), kaj poste algluu ĝin kaj premu «Ŝargi». 🔀 generas novan variaĵon.
7. Por propra antaŭagordo (Plena reĝimo): tajpu nomon en «Nomo de nova antaŭagordo» kaj premu «+ Aldoni la nunan antaŭagordon» (aŭ Enter).
8. Agordu «Aŭtomatan halton» se vi aŭskultas antaŭ enlitiĝo.
9. Eksporto: «Eksporti kiel WAV», «AIFF» aŭ «Eksporti densigite» (kun «Nuligi» por ĉesigi).

## Privateco kaj reto

- La «trade-free» kit (`fff-kit`, moduloj `core, label, bundle, qr, tts`) estas enigita en `index.html`: ĝi faras neniun retan peton. La dialogo «Travidebleco» (alklaku la version) montras la deklaritan reton (0 eksteraj petoj), la ŝlosilojn de `localStorage`, la SHA-256 de la dosiero kaj proponas sekurkopion `.fff.json` (laŭvole ĉifritan per pasvorto, AES-GCM). QR-kodoj estas generataj kaj legataj loke; legado okazas nur el bildo elektita de la uzanto, sen fotilo.

- **Loka konservado:** nur propraj antaŭagordoj, en `localStorage` (ŝlosilo `calmWavesCustomPresets`). Mi trovis neniujn aliajn daŭrajn ŝlosilojn en la kodo.
- **Reto:** la kodo faras neniujn vokojn `fetch`/XHR kaj ne ŝargas eksterajn skriptojn, tiparojn aŭ rimedojn; sono kaj grafikaĵoj estas generataj loke. La solaj eksteraj adresoj estas navigaj ligiloj malfermataj per alklako: trade-free.org, Buy Me a Coffee (la butono ♥).
- La piedlinio de la aplikaĵo deklaras: MIT, trade-free, 100% senrete, sen telemetrio.

## Limigoj kaj malgarantio

Informa kaj malstreĉiga enhavo; ĝi ne estas medicina aparato kaj ne anstataŭas medicinan konsilon aŭ kuracadon. La sekcio «Kion la esploroj efektive diras» resumas aserojn pri studoj (ekz. duorelaj batoj kaj angoro), kiuj ne estis sendepende kontrolitaj (je 11.10.2026 kontrolo per reta serĉo restis nekonkluda; la aplikaĵo nun montras noton pri tio, en ĉiuj 8 lingvoj) kaj ne estas prenendaj kiel terapia promeso. Homoj kun epilepsio aŭ neŭrologiaj kondiĉoj konsultu kuraciston antaŭ ol uzi duorelajn batojn. La paĝo nun havas striktan Content-Security-Policy (`default-src 'none'`, sen eksteraj konektoj).

Mallonga noto (RO/EN) estas montrata sub la piedlinio de la aplikaĵo.

## Loka / senreta uzo

Elŝutu `index.html` kaj malfermu ĝin en retumilo; interreto ne necesas. Iuj funkcioj dependas de la retumilo (Wake Lock, MediaRecorder por densigita eksporto).

## Permesilo

MIT — vidu la dosieron LICENSE.

## Revizio

Revizio: 2026-10-10 — la asertoj «sen reto / sen telemetrio» kongruas kun la kodo (sen `fetch`/XHR/CDN).

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf.

## Resumo en la angla

Calm Waves estas unudosiera generativa ĉirkaŭsona muzika aplikaĵo (Web Audio API) kun regiloj por intenco, paletro, denseco, daŭro, teksturo kaj ritmo, duorelaj tonoj, sintezitaj formantaj voĉoj, kunhaveblaj variaĵkodoj, kvin bildigoj kaj eksporto WAV/AIFF/densigita. 8 interfacaj lingvoj. Nur propraj antaŭagordoj estas konservitaj en localStorage; neniuj retaj petoj krom laŭvolaj elirantaj ligiloj. Permesilo MIT.

## Vidu ankaŭ: rilataj aplikaĵoj (nefanditaj)

Tiuj ĉi aplikaĵoj interkovras laŭ celo (trankvila sono por malstreĉiĝo kaj dormo), sed funkcias alie kaj **ne estas fanditaj**. **CalmWaves** estas generativa ĉirkaŭsona komponaĵo (intenco, tona paletro, denseco) kun variaĵkodo, sintezita voĉo kaj bildigoj. Vidu ankaŭ: [ASMR](https://chiuta.github.io/ASMR/) — miksilo de sonpejzaĵoj kaj tuŝaj ekigiloj (ASMR), kun tempigitaj scenoj kaj dormtempigilo; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — komponilo de originala muziko laŭ ĝenro kaj greno (kun eksporto WAV/FLAC/MIDI kaj kunhaveblaj kodoj), kun laŭvolaj malstreĉigaj tavoloj; [Aurora](https://chiuta.github.io/Aurora/) — ĉakraj tonoj, duorelaj batoj kaj spiradgvidilo por meditado. Elektu laŭ bezono: sonpejzaĵoj kaj ekigiloj = ASMR; generita ĉirkaŭsona peco = CalmWaves; muziko laŭ ĝenro/greno = BorderlessMelodies; ĉakra meditado = Aurora.

## Reĝimo Ambience (v2.1.0)

Nova panelo «Ambience» alportas en CalmWaves, **kopiante la necesan logikon** (la aplikaĵoj ne estas ligitaj): el ASMR, 11 sontavolojn (pluvo, oceano, fajro, vento, nokto, blanka/rozkolora/bruna bruo, rivereto, ventolilo, malproksima tondro), kunhaveblan miksan ligilon (`#amb=…`; ĝi neniam ludas memstare), halttempigilon kun agordebla paliĝo (10 s / 30 s / 2 min / 5 min) kaj prokrastitan komencon «milda vekiĝo» kun malrapida kresko de laŭteco; el Aurora, frekvencan tonon kaj duorelajn batojn; el BorderlessMelodies, melodion gvidatan de greno, kun elekto de gamo kaj tonalo (tonika). La melodio estas **simpligita generilo**: ĝi ne produktas la saman pecon kiel BorderlessMelodies.

La panelo havas propran limigilon (kompresoro + malmola detranĉo + dB-plafono, defaŭlte −6 dB, memorata) kaj petas konfirmon pri aŭdoprotekto antaŭ la unua sono. ASMR, Aurora, BorderlessMelodies kaj generator-frecvente restas disponeblaj, neŝanĝitaj, ĉe siaj propraj adresoj.

**Limoj.** La prokrastita komenco funkcias nur dum la paĝo restas malfermita kaj la aparato ne dormiĝas aŭ blokas sonon: ĝi ne estas fidinda vekhorloĝo (uzu ankaŭ la vekon de la aparato). La nomoj/efikoj de la «solfeĝaj»/ĉakraj frekvencaj tonoj ne havas scienan validigon. Novaj tekstoj estis verkitaj en la rumana kaj angla; la tradukoj FR/IT/ES/PT/DE/HU estas maŝintradukoj, ne validigitaj de denaskaj parolantoj.

## Historio / Ŝanĝprotokolo
- **2.1.0 — 2026-10-27:** reĝimo «Ambience» (tavoloj, kunhavebla miksaĵo, tempigilo + paliĝo, prokrastita milda komenco, frekvenca tono, duorelaj batoj, melodio laŭ greno kun gamo kaj tonalo) kun propra limigilo kaj konfirmo pri aŭdoprotekto; nova testdosiero; CHANGELOG.md (antaŭa: v2.0.1).
- **2.0.1 — 2026-10-27:** noto «vidu ankaŭ» (ASMR, BorderlessMelodies, Aurora) klariganta kiel la aplikaĵoj diferencas, sen fando; linioj Status/Offline; CHANGELOG.md (antaŭa: v2.0.0).

- 1.2.7 — 2026-10-23: i18n-pariteco reviziita: la ŝlosilo `sevaLink` ĉeestas en ĉiuj 8 lingvoj (plenigata dum ruleco), dokumentita kiel escepto en `fff.config.json` (kontrolo de fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: tuŝcelaj areoj kaj minimuma teksta grando
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 kun 600 000 ripetoj, protekto kontraŭ clickjacking
- 1.2.3 — 2026-10-22: poluro por poŝaparatoj kaj alirebleco: teksto almenaŭ 12 px kaj tuŝceloj almenaŭ 24 px.
- **1.2.2 — 2026-10-22:** la alirebleca etikedo de la kampo de la nuna variaĵkodo nun estas tradukita en ĉiujn lingvojn (ĝi restis en la rumana).
- 1.2.1 — 2026-10-22: **korekto**: la senmova medicina malgarantio, ARIA-etikedoj kaj ilokonsiloj nun estas tradukitaj en ĉiun lingvon; la hungaraj interfacaj ĉenoj kompletigitaj (voĉa gvidado, QR, ligilo SEVA).
- 1.1.1 — 2026-10-19: **korekto**: la parametro `?v=<variant code>` en la adreso ne plu estas anstataŭata de la defaŭlta variaĵo dum ŝargado (la mesaĝo «Variaĵo ŝargita» estis malvera); informa ligilo al SEVA (dormo, malstreĉiĝo, meditado).
- 1.1.0 — 2026-10-14: QR-kodo por variaĵo, voĉa gvidado, agordebla paliĝo, «trade-free» kit. Testoj: `tests/fff-r8.test.mjs`.

### 12 oktobro 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo

### 11 oktobro 2026
- La eksporto montras progreson (procente) dum bildigado; la finaĵo en la fina mesaĝo kongruas kun la elektita formato. Se sono ne komenciĝas (suspendita kunteksto), videbla noto aperas post ~2,5 s (7 lingvoj).
- La aŭtomata halto montras la restantan tempon (7 lingvoj) kaj iom-post-ioma malaltigas la laŭtecon dum la lastaj 20 s, anstataŭ halti subite. CSP: `script-src` per haketo SHA-256, sen `'unsafe-inline'` por skriptoj.
- Aldonita limiga Content-Security-Policy (meta); eksporto WAV/AIFF kaj ludado kontrolitaj sub CSP.
- La sekcio «Kion diras la esploroj» havas eksplicitan noton (7 lingvoj), ke la resumo ne estis sendepende rekontrolita.
- axe-kontroloj (1280 kaj 360 px): 0 malobservoj; neniu horizontala superfluo.

Fontoj kontrolitaj je 11.10.2026: la reta serĉo de metaanalizoj pri duorelaj batoj kaj pri ultrasonaj forpelantoj ne donis konkludajn konfirmojn, tial la asertoj restas markitaj kiel nekontrolitaj