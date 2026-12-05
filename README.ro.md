# Calm Waves

[English](README.md) · **Română** · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiune:** 2.2.4 · **Ultima actualizare:** 2026-11-30

**Stare:** stabil · **Offline:** complet

Limbile interfeței: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Compoziție ambientală generativă, personalizabilă, pentru relaxare, somn, concentrare și meditație.

**Live:** https://chiuta.github.io/CalmWaves/

![Captura de ecran](screenshot.ro.png)

## Ce este

Calm Waves este o aplicație single-file (`index.html`) care generează algoritmic, în browser, piese ambientale calme (Web Audio API). Alegi intenția, paleta tonală, densitatea, durata, textura de fundal și ritmul, iar aplicația generează o „variantă” identificabilă printr-un cod pe care îl poți copia și reîncărca. Include vizualizări animate și export audio.

## Funcții

- Două moduri: **Simplu** și **Complet** (acesta din urmă afișează controalele avansate).
- Presetări rapide (Relaxare clasică, Somn adânc, Focus rapid, Meditație serală) și preseturi personalizate (maximum 12, salvate local).
- Parametri: intenție (Relaxare profundă, Somn, Concentrare calmă, Meditație), paletă tonală (Caldă, Nocturnă, Eterică, Adâncă), densitate (Minimală, Echilibrată, Bogată), durată (5–60 min), textură de fond (Neutră, Ploaie, Ocean, Vânt), ritm (Lent, Natural, Activ).
- Unde binaurale (necesită căști), voce sintetizată prin filtre formant (nu voce umană înregistrată) cu profiluri de voce, gong la început și scoică la final (și butoane manuale 🔔 / 🐚).
- Redare continuă (variante noi la nesfârșit) și oprire automată (15–90 min) cu timp rămas afișat și coborâre treptată a volumului în ultimele 20 s.
- Egalizator (grav/mediu/înalt) și lățime stereo; volum.
- Cod de variantă: copiere (📋), variantă nouă (🔀), „Încarcă” pentru a reda un cod; istoric al variantelor recente.
- Vizualizări: Elegantă, Cartoon, 3D, Undă, Mandala; ecran complet, resetare vizualizare, deplasare/zoom cu mouse sau atingere.
- Export: WAV, AIFF și „Exportă comprimat” (WebM/Ogg/M4A, în funcție de ce suportă browserul, prin MediaRecorder).
- Menține ecranul activ în timpul redării, dacă browserul suportă Wake Lock.
- Interfață în 8 limbi: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Secțiuni explicative: „Cum funcționează, tehnic” și „Ce spune cercetarea, de fapt”.

## Funcții noi (v2.0.0)

- **Sesiune ghidată de somn**: o curbă de relaxare programată pe durata piesei (formă liniară, rapidă, lentă sau netedă): volumul coboară de la o valoare de început la una de final, muzica se rărește (până la ×3, fără a schimba notele alese de sămânță) și ghidul vizual de respirație încetinește (inspirație/expirație interpolate). Exportul WAV/AIFF include curba de volum. Informativ; nu e dispozitiv medical.
- **Jurnal personal de somn**: la sfârșitul unei sesiuni de cel puțin un minut se adaugă automat o intrare (data, durata, curba); poți nota starea (1–5) și o scurtă notă, apoi exporta CSV. Rămâne doar în browser (maximum 60 de intrări).
- **Mod ecran stins**: strat negru peste pagină, cu sunetul în continuare; atingere sau Esc pentru revenire.
- Alarma blândă cu creștere lentă: implementată în 2.1.0, în modul „Ambianță” (pornire întârziată + creștere lentă a volumului), cu limita că funcționează doar cât pagina rămâne deschisă și dispozitivul nu suspendă sunetul.

## Funcții noi (v1.1.0)

- **Cod QR pentru variantă**: din „Cod variantă” se generează un QR (cu adresă web și `?v=cod`, sau doar codul dacă nu există adresă); „Citește imagine QR” încarcă varianta; cod invalid sau imagine fără QR dau mesaj, fără modificări.
- **Ghidaj vocal scurt** (opt-in, oprit implicit, `FFF.tts`): rostește la început intenția aleasă și un mesaj scurt la final; oprirea sesiunii taie vocea; fără voce în limba interfeței sau fără sinteză apare un mesaj clar și nu se rostește nimic.
- **Estompare configurabilă la oprirea automată** (20 s implicit, 1 min, 5 min): volumul coboară doar în intervalul ales, verificat în timp real în teste.
- **Kit**: Transparență și copie `.fff.json` (preferința de voce este indexată), `core, label, bundle, qr, tts`.
- **Limbi și traduceri**: Textele noi sunt în cele 8 limbi ale aplicației (RO, EN, FR, IT, ES, PT, DE, HU). Traducerile FR/IT/ES/PT/DE/HU sunt automate și **neverificate de vorbitori nativi**; dialogul kitului are 8 limbi.

## Manual de utilizare

1. Alege limba din selectorul de limbă din antet.
2. Alege modul **Simplu** sau **Complet**.
3. Alege un preset rapid sau setează manual intenția, paleta, densitatea, durata, textura și ritmul.
4. Apasă ▶ (Ascultă) pentru a porni. Taste: **Spațiu** = redare/pauză, **↑ / ↓** = volum (±5). Tastele nu acționează când focusul e pe un câmp, buton sau listă.
5. Schimbă vizualizarea (Elegantă / Cartoon / 3D / Undă / Mandala); trage pentru a muta, scroll sau pensare pentru zoom, dublu-clic pentru resetare.
6. Pentru a reface o piesă: copiază „Cod variantă” (📋), iar mai târziu lipește-l și apasă „Încarcă”. 🔀 generează o variantă nouă.
7. Pentru preset propriu (mod Complet): scrie un nume în „Nume preset nou” și apasă „+ Adaugă preset curent” (sau Enter).
8. Setează „Oprire automată” dacă asculți la culcare.
9. Export: „Exportă ca WAV”, „AIFF” sau „Exportă comprimat” (cu „Anulează” pentru oprire).

## Confidențialitate și rețea

- Kitul „fără frontiere” (`fff-kit`, modulele `core, label, bundle, qr, tts`) este lipit în `index.html`: nu face cereri de rețea. Dialogul „Transparență” (clic pe versiune) arată rețeaua declarată (0 cereri externe), cheile din `localStorage`, SHA-256 al fișierului și oferă copie de siguranță `.fff.json` (opțional criptată cu parolă, AES-GCM). Codurile QR se generează și se citesc local; citirea se face doar dintr-o imagine aleasă de utilizator, fără cameră.

- **Stocare locală:** doar presetările personalizate, în `localStorage` (cheia `calmWavesCustomPresets`). Nu am găsit în cod alte chei persistente.
- **Rețea:** codul nu face apeluri `fetch`/XHR și nu încarcă scripturi, fonturi sau resurse externe; audio și grafica sunt generate local. Singurele adrese externe sunt linkuri de navigare deschise la click: trade-free.org, Buy Me a Coffee (butonul ♥).
- Subsolul aplicației declară: Apache-2.0, trade-free, 100% offline, fără telemetrie.

## Limitări și disclaimer

Conținut informativ și de relaxare; nu este dispozitiv medical și nu înlocuiește sfatul medical sau tratamentul. Secțiunea „Ce spune cercetarea, de fapt” rezumă afirmații despre studii (ex. unde binaurale și anxietate) care nu au fost verificate independent (la 11.10.2026 verificarea prin căutare web a rămas neconcludentă; aplicația afișează acum o notă în acest sens, în toate cele 8 limbi) și nu trebuie luate ca promisiune terapeutică. Cine are epilepsie sau afecțiuni neurologice ar trebui să ceară sfatul unui medic înainte de a folosi unde binaurale. Pagina are acum un Content-Security-Policy strict (`default-src 'none'`, fără conexiuni externe).

O notă scurtă (RO/EN) este afișată sub subsolul aplicației.

## Rulare locală / offline

Descarcă `index.html` și deschide-l în browser; nu necesită internet. Unele funcții depind de browser (Wake Lock, MediaRecorder pentru exportul comprimat).

## Licență

Apache-2.0 — vezi fișierul LICENSE

## Audit

Audit: 2026-10-10 — afirmațiile „fără rețea / fără telemetrie” corespund codului (fără `fetch`/XHR/CDN).

## Autor

Alexio — Alexandru-Ionuț Chiuță, contact: alexio@trom.tf.

## Rezumat

Calm Waves este o aplicație într-un singur fișier de muzică ambientală generativă (Web Audio API), cu controale pentru intenție, paletă, densitate, durată, textură și ritm, tonuri binaurale, voci formantice sintetizate, coduri de variante partajabile, cinci vizualizări și export WAV/AIFF/comprimat. 8 limbi de interfață. În localStorage se stochează doar presetările proprii; fără cereri de rețea în afara linkurilor externe opționale. Licență Apache-2.0.

## Vezi și: aplicații apropiate (nefuzionate)

Aceste aplicații se suprapun ca scop (sunet calm pentru relaxare și somn), dar funcționează diferit și **nu au fost fuzionate**. **CalmWaves** este compoziție ambientală generativă (intenție, paletă tonală, densitate) cu cod de variantă, voce sintetizată și vizualizări. Vezi și: [ASMR](https://chiuta.github.io/ASMR/) — mixer de peisaje sonore și declanșatoare tactile (ASMR), cu scene în timp și temporizator de adormire; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — compozitor de muzică originală după gen și seed (cu export WAV/FLAC/MIDI și coduri partajabile), cu straturi opționale de relaxare; [Aurora](https://chiuta.github.io/Aurora/) — tonuri ale chakrelor, bătăi binaurale și ghid de respirație pentru meditație. Alege după nevoie: peisaje și declanșatoare = ASMR; piesă ambientală generată = CalmWaves; muzică după gen/seed = BorderlessMelodies; meditație pe chakre = Aurora.

## Modul Ambianță (v2.1.0)

Un panou nou „Ambianță” aduce în CalmWaves, **prin copierea logicii necesare** (aplicațiile nu sunt legate între ele): din ASMR, 11 straturi sonore (ploaie, ocean, foc, vânt, noapte, zgomot alb/roz/brun, pârâu, ventilator, tunet îndepărtat), un link de mix partajabil (`#amb=…`; nu pornește singur), un temporizator de oprire cu estompare configurabilă (10 s / 30 s / 2 min / 5 min) și o pornire întârziată de „trezire blândă”, cu creștere lentă a volumului; din Aurora, un ton de frecvență și bătăi binaurale; din BorderlessMelodies, o melodie condusă de un seed, cu alegerea gamei și a tonalității (tonicii). Melodia este un **generator simplificat**: nu produce aceeași piesă ca BorderlessMelodies.

Panoul are limitator propriu (compresor + tăiere + plafon în dB, implicit −6 dB, reținut) și cere o confirmare pentru protecția auzului înaintea primului sunet. ASMR, Aurora, BorderlessMelodies și generator-frecvente rămân disponibile, neschimbate, la adresele lor.

**Limite.** Pornirea întârziată funcționează doar cât pagina rămâne deschisă, iar dispozitivul nu suspendă sau blochează sunetul: nu este un ceas deșteptător de încredere (folosește și alarma dispozitivului). Numele și efectele atribuite frecvențelor „solfeggio”/ale chakrelor nu au validare științifică. Textele noi au fost scrise în română și engleză; traducerile FR/IT/ES/PT/DE/HU sunt automate, nevalidate de vorbitori nativi.

## Istoric / Changelog
- **2.1.0 — 2026-10-27:** modul „Ambianță” (straturi, mix partajabil, temporizator + estompare, pornire întârziată blândă, ton de frecvență, bătăi binaurale, melodie din seed cu gamă și tonalitate) cu limitator propriu și confirmare pentru protecția auzului; fișier nou de teste; CHANGELOG.md (anterior: v2.0.1).
- **2.0.1 — 2026-10-27:** notă „vezi și” (ASMR, BorderlessMelodies, Aurora) cu diferența dintre aplicații, fără fuziune; linii Stare/Offline; CHANGELOG.md (anterior: v2.0.0).

- 1.2.7 — 2026-10-23: Paritate i18n verificată: cheia `sevaLink` există în toate cele 8 limbi (completată la rulare), documentată ca excepție în `fff.config.json` (verificarea fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: ținte tactile și text minim
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iterații, protecție anti-clickjacking
- 1.2.3 — 2026-10-22: finisaje pentru mobil și accesibilitate: text de cel puțin 12 px și ținte tactile de cel puțin 24 px.
- **1.2.2 — 2026-10-22:** eticheta de accesibilitate a câmpului „Codul variantei curente” este acum tradusă în toate limbile.
- 1.2.1 — 2026-10-22: **remediere**: avertismentul medical static, etichetele ARIA și tooltip-urile sunt acum traduse în toate limbile; șirurile interfeței în maghiară completate (ghidaj vocal, QR, legătura SEVA).
- 1.1.1 — 2026-10-19: **corecție**: parametrul `?v=<cod variantă>` din adresă nu mai este suprascris de varianta implicită la încărcare (mesajul „Variantă încărcată” era fals); link informativ spre SEVA (somn, relaxare, meditație).
- 1.1.0 — 2026-10-14: cod QR pentru variantă, ghidaj vocal, estompare configurabilă, kit „fără frontiere”. Teste: `tests/fff-r8.test.mjs`.

### 12 octombrie 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versiunea și data ultimei actualizări sunt afișate în aplicație

### 11 octombrie 2026
- Exportul afișează progresul (procent) în timpul randării; extensia din mesajul final corespunde formatului ales. Dacă audio nu pornește (context suspendat), apare o notă vizibilă (7 limbi) după ~2,5 s.
- Oprirea automată afișează timpul rămas (7 limbi) și reduce volumul treptat în ultimele 20 s, în loc să se oprească brusc. CSP: `script-src` pe hash SHA-256, fără `'unsafe-inline'` pentru scripturi.
- Adăugat Content-Security-Policy (meta) restrictiv; exportul WAV/AIFF și redarea verificate sub CSP.
- Secțiunea „Ce spune cercetarea” are o notă explicită (7 limbi) că rezumatul nu a fost reverificat independent.
- Verificări axe (1280 și 360 px): 0 violări; fără depășire orizontală.

Surse verificate la 11.10.2026: căutarea web pentru meta-analizele despre unde binaurale și pentru repelentele ultrasonice nu a dat confirmări concludente, de aceea afirmațiile rămân marcate ca neverificate
