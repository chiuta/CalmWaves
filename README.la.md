# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.2.3 · **Ultima renovatio:** 2026-11-22

**Status:** stabilis · **Sine retiaculo:** plene

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Compositio ambiens generativa, ad arbitrium conformabilis, ad requiem, somnum, intentionem animi et meditationem.

**Applicatio viva:** https://chiuta.github.io/CalmWaves/

![Imago screenshot](screenshot.en.png)

## Quid sit

Calm Waves est applicatio in uno fasciculo (`index.html`) quae in navigatro (Web Audio API) algorithmice carmina ambientia tranquilla generat. Eligis propositum, paletam tonalem, densitatem, durationem, textum subiacentem et gradum, et applicatio "variantem" generat, quae codice agnoscitur quem exscribere et iterum onerare potes. Visualizationes animatas et exportationem soni continet.

## Facultates

- Duo modi: **Simplex** et **Plenus** (hic regimina provecta ostendit).
- Praeparata celeria (Requies classica, Somnus profundus, Intentio celeris, Meditatio vespertina) et praeparata propria (usque ad 12, localiter servata).
- Parametri: propositum (Requies profunda, Somnus, Intentio tranquilla, Meditatio), palette tonalis (Calida, Nocturna, Aetherea, Profunda), densitas (Minima, Aequata, Dives), duratio (5–60 min), textus subiacens (Neuter, Pluvia, Oceanus, Ventus), gradus (Lentus, Naturalis, Alacer).
- Pulsus binaurales (cassides requiruntur), vox per filtra formantium synthetice facta (non vox humana recitata) cum profilis vocis, tamtam in initio et concha marina in fine (et bottones manuales 🔔 / 🐚).
- Lusio continua (variantes novae sine fine) et auto-cessatio (15–90 min) cum tempore reliquo ostenso et gradatim diminuto volumine per ultimas 20 s.
- Aequator (graves/medii/acuti) et latitudo stereophonica; volumen.
- Codex variantis: exscribere (📋), nova variante (🔀), "Onerare" ad codicem ludendum; historia variantium recentium.
- Visualizationes: Elegans, Pictura animata, 3D, Unda, Mandala; plenum velum, restitutio visus, motus/zoom mure vel tactu.
- Exportatio: WAV, AIFF et "Exportare compressum" (WebM/Ogg/M4A, prout navigatrum sustinet, per MediaRecorder).
- Velum vigilans servat per lusionem, si navigatrum Wake Lock sustinet.
- Interfacies in 8 linguis: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Sectiones explicativae: "Quomodo technice operetur" et "Quid investigatio revera dicat".

## Facultates novae (v1.1.0)

- **Codex QR pro variante**: ex "Codice variantis" QR generatur (cum inscriptione interretiali et `?v=code`, vel solo codice si inscriptio deest); "Legere imaginem QR" variantem onerat; codex invalidus vel imago sine QR nuntium affert, nulla mutatione facta.
- **Brevis ductus vocalis** (ad libitum, defalta exstincta, `FFF.tts`): propositum electum in initio et brevem nuntium in fine pronuntiat; sessione cessata, vox intercipitur; si vox in lingua interfaciei vel synthesis loquellae deest, nuntius clarus apparet et nihil pronuntiatur.
- **Decrescentia configurabilis in auto-cessatione** (defalta 20 s, 1 min, 5 min): volumen tantum intra intervallum electum decrescit, quod in probationibus tempore reali verificatum est.
- **Kit**: Perspicuitas et copia subsidiaria `.fff.json` (praeferentia vocis indicatur), `core, label, bundle, qr, tts`.
- **Linguae et translationes**: Textus novi in 8 linguis applicationis exstant (RO, EN, FR, IT, ES, PT, DE, HU). Translationes FR/IT/ES/PT/DE/HU automaticae sunt et **a locutoribus nativis non verificatae**; dialogus kit 8 linguas habet.

## Manuale usus

1. Linguam ex selectore linguarum in capite elige.
2. Modum **Simplicem** vel **Plenum** elige.
3. Praeparatum celere elige, vel propositum, paletam, densitatem, durationem, textum et gradum manu constitue.
4. ▶ (Audire) preme ut incipias. Claves: **Spatium** = lusio/pausa, **↑ / ↓** = volumen (±5). Claves non agunt cum focus in campo, bottone vel indice est.
5. Visualizationem muta (Elegans / Pictura animata / 3D / Unda / Mandala); trahe ad movendum, volve vel digitis contrahe ad zoom, bis clica ad restituendum.
6. Ad carmen recreandum: "Codicem variantis" exscribe (📋), et postea insere et "Onerare" preme. 🔀 novam variantem generat.
7. Pro praeparato proprio (modus Plenus): nomen in "Nomen novi praeparati" scribe et "+ Addere praeparatum currens" preme (vel Enter).
8. "Auto-cessationem" constitue si ad cubitum audis.
9. Exportatio: "Exportare ut WAV", "AIFF" vel "Exportare compressum" (cum "Cancellare" ad sistendum).

## Secretum et rete

- Kit "trade-free" (`fff-kit`, moduli `core, label, bundle, qr, tts`) in `index.html` inclusum est: nullas petitiones retis facit. Dialogus "Perspicuitas" (clica in versionem) rete declaratum (0 petitiones externae), claves `localStorage`, SHA-256 fasciculi ostendit et copiam subsidiariam `.fff.json` offert (optione cum tessera cryptata, AES-GCM). Codices QR localiter generantur et leguntur; lectio fit tantum ex imagine ab usore electa, sine camera.

- **Repositorium locale:** tantum praeparata propria, in `localStorage` (clavis `calmWavesCustomPresets`). Nullas alias claves persistentes in codice inveni.
- **Rete:** codex nullas vocationes `fetch`/XHR facit nec scripta, typos litterarum vel res externas onerat; sonus et graphica localiter generantur. Solae inscriptiones externae sunt nexus navigationis ad clicam aperti: trade-free.org, Buy Me a Coffee (bottonus ♥).
- Pes applicationis declarat: MIT, trade-free, 100% sine retiaculo, sine telemetria.

## Limitationes et exceptio responsabilitatis

Contentum informativum et ad requiem; non est instrumentum medicum nec consilium vel curationem medicam substituit. Sectio "Quid investigatio revera dicat" asserta de studiis (e.g. pulsus binaurales et anxietas) summatim refert quae independenter verificata non sunt (die 11.10.2026 verificatio per quaestionem interretialem inconclusa mansit; applicatio nunc notam ea de re ostendit, in omnibus 8 linguis) neque pro promissione therapeutica accipienda sunt. Qui epilepsiam vel condiciones neurologicas habent, medicum consulere debent antequam pulsibus binauralibus utantur. Pagina nunc Content-Security-Policy stricta habet (`default-src 'none'`, nullae conexiones externae).

Brevis nota (RO/EN) sub pede applicationis ostenditur.

## Usus localis / sine retiaculo

`index.html` descarrica et in navigatro aperi; nullum interrete requiritur. Quaedam facultates a navigatro pendent (Wake Lock, MediaRecorder pro exportatione compressa).

## Licentia

MIT — vide fasciculum LICENSE.

## Recognitio

Recognitio: 2026-10-10 — asserta "sine rete / sine telemetria" cum codice congruunt (nulla `fetch`/XHR/CDN).

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf.

## Summarium Anglicum

Calm Waves est applicatio musicae ambientis generativae in uno fasciculo (Web Audio API) cum regiminibus propositi, paletae, densitatis, durationis, textus et gradus, tonis binauralibus, vocibus formantium synthesis, codicibus variantium communicabilibus, quinque visualizationibus et exportatione WAV/AIFF/compressa. 8 linguae interfaciei. Solum praeparata propria in localStorage servantur; nullae petitiones retis praeter nexus externos optionales. Licentia MIT.

## Vide etiam: applicationes cognatae (non coniunctae)

Hae applicationes in fine congruunt (sonus tranquillus ad requiem et somnum) sed diverse operantur et **non coniunctae sunt**. **CalmWaves** est compositio ambiens generativa (propositum, palette tonalis, densitas) cum codice variantis, voce synthetica et visualizationibus. Vide etiam: [ASMR](https://chiuta.github.io/ASMR/) — mixtor paesagiorum sonorum et excitatorum tactus (ASMR), cum scaenis temporatis et horologio somni; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — compositor musicae originalis secundum genus et semen (cum exportatione WAV/FLAC/MIDI et codicibus communicabilibus), cum stratis relaxationis optionalibus; [Aurora](https://chiuta.github.io/Aurora/) — toni chakrarum, pulsus binaurales et dux respirationis ad meditationem. Elige pro necessitate: paesagia sonora et excitatores = ASMR; carmen ambiens generatum = CalmWaves; musica secundum genus/semen = BorderlessMelodies; meditatio chakrarum = Aurora.

## Modus Ambientiae (v2.1.0)

Tabula nova "Ambientia" in CalmWaves affert, **logica necessaria exscripta** (applicationes non nectuntur): ex ASMR, 11 strata sonora (pluvia, oceanus, ignis, ventus, nox, sonus albus/roseus/brunneus, rivus, ventilabrum, tonitru remotum), nexum mixturae communicabilem (`#amb=…`; numquam sponte ludit), horologium cessationis cum decrescentia configurabili (10 s / 30 s / 2 min / 5 min) et initium dilatum "lenis excitatio" cum lento volumine crescente; ex Aurora, tonum frequentiae et pulsus binaurales; ex BorderlessMelodies, melodiam semine ductam, cum electione scalae et clavis (tonicae). Melodia est **generator simplificatus**: non idem carmen ac BorderlessMelodies producit.

Tabula limitatorem proprium habet (compressor + abscissio dura + limes dB, defalta −6 dB, memoriter servatus) et ante primum sonum confirmationem tutelae auditus petit. ASMR, Aurora, BorderlessMelodies et generator-frecvente inviolata ad inscriptiones suas manent.

**Limites.** Initium dilatum tantum operatur dum pagina aperta manet et instrumentum audio non suspendit nec impedit: non est horologium excitatorium fidum (horologio instrumenti etiam utere). Nomina/effectus tonorum frequentiarum "solfeggio"/chakrarum nullam validationem scientificam habent. Textus novi Romanice et Anglice scripti sunt; translationes FR/IT/ES/PT/DE/HU machina factae sunt, a locutoribus nativis non validatae.

## Historia / Acta mutationum
- **2.1.0 — 2026-10-27:** modus "Ambientiae" (strata, mixtura communicabilis, horologium + decrescentia, lenis initium dilatum, tonus frequentiae, pulsus binaurales, melodia seminalis cum scala et clave) cum limitatore proprio et confirmatione tutelae auditus; fasciculus probationum novus; CHANGELOG.md (prior: v2.0.1).
- **2.0.1 — 2026-10-27:** nota "vide etiam" (ASMR, BorderlessMelodies, Aurora) explicans quomodo applicationes differant, sine coniunctione; lineae Status/Sine retiaculo; CHANGELOG.md (prior: v2.0.0).

- 1.2.7 — 2026-10-23: paritas i18n recognita: clavis `sevaLink` in omnibus 8 linguis adest (tempore operandi impletur), ut exceptio in `fff.config.json` documentata (probatio fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: scopi tactus et magnitudo textus minima
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterationes, tutela contra clickjacking
- 1.2.3 — 2026-10-22: expolitio mobilis et accessibilitatis: textus saltem 12 px et scopi tactus saltem 24 px.
- **1.2.2 — 2026-10-22:** titulus accessibilitatis campi codicis variantis currentis nunc in omnes linguas translatus est (Romanice relictus erat).
- 1.2.1 — 2026-10-22: **correctio**: exceptio medica statica, tituli ARIA et indicia nunc in omnem linguam translata sunt; stringae interfaciei Hungaricae completae (ductus vocalis, QR, nexus SEVA).
- 1.1.1 — 2026-10-19: **correctio**: parametrum `?v=<codex variantis>` in inscriptione non iam variante defalta in onere supprimitur (nuntius "Variante onerata" falsus erat); nexus informativus ad SEVA (somnus, requies, meditatio).
- 1.1.0 — 2026-10-14: codex QR pro variante, ductus vocalis, decrescentia configurabilis, kit "trade-free". Probationes: `tests/fff-r8.test.mjs`.

### 12 Octobris 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur

### 11 Octobris 2026
- Exportatio progressum (percentum) per redditionem ostendit; extensio in nuntio finali cum forma electa congruit. Si sonus non incipit (contextus suspensus), nota visibilis (7 linguae) post ~2,5 s apparet.
- Auto-cessatio tempus reliquum ostendit (7 linguae) et volumen per ultimas 20 s gradatim minuit, loco cessationis abruptae. CSP: `script-src` in hash SHA-256, sine `'unsafe-inline'` pro scriptis.
- Content-Security-Policy restrictiva addita (meta); exportatio WAV/AIFF et lusio sub CSP verificatae.
- Sectio "Quid investigatio dicat" notam explicitam (7 linguae) habet summarium non independenter iterum verificatum esse.
- Probationes axe (1280 et 360 px): 0 violationes; nullum excessum horizontalem.

Fontes die 11.10.2026 inspecti: quaestio interretialis de meta-analysibus super pulsus binaurales et de repellentibus ultrasonicis nullas confirmationes conclusivas dedit, quare asserta ut non verificata notata manent
