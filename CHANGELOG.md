# Jurnal de modificări — CalmWaves

Format: [SemVer](https://semver.org/lang/ro/) MAJOR.MINOR.PATCH.

## Nepublicat — 2026-11-29

- Siguranță auditivă: volumul implicit este acum 50 % (era 70 %); nicio redare nu pornește singură la încărcare (verificat prin test: niciun AudioContext creat la deschidere); cursorul de volum se poate folosi de la tastatură. Test nou `tests/volum-implicit.test.mjs`. Sumele de control din `app.json` și din pagină au fost recalculate cu `fff-kit build.mjs apply`. Cronometrul de oprire, linkul `#mix=` și comenzile de la tastatură existau deja și nu au fost modificate.

## 2.2.3 — 2026-11-20

- fff-kit 1.8.1: când `localStorage`/`sessionStorage` aruncă sau lipsesc (cookie-uri și date de site blocate, WebView fără stocare, `<iframe sandbox>`), kitul pune în loc o stocare în memorie, iar pagina pornește în loc să se oprească; datele nu se păstrează după închiderea paginii
- fff-kit 1.8.1: ghidajul care mărește controalele mici la 44 px măsoară acum și lățimea corpului paginii și a părintelui, deci un rând de butoane nu mai poate ieși din ecran (grupul rămâne neatins când mărirea l-ar depăși)

## 2.2.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.2.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.2.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.1.10 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.1.3 — 2026-11-03

Peisaj sonor comun (FFF): mixer Web Audio cu straturi de zgomot/ploaie/valuri/vânt/drone/ton, profile dormit/studiu/preparat (presetări, fără afirmații de efect), oprire automată, export/import sound/profile și randare WAV; local, fără server.

## 2.1.1 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.1.1 — 2026-10-31

Doar interfață (accesibilitate pe telefon, 360×740): casetele de bifare (13 px) → 24 px; textul „history-empty” 11,5 → 12 px. Fără alte schimbări de comportament.

## 2.1.0 — 2026-10-27 (anterior: v2.0.1)

Stare: stabil · Offline: complet

Aplicat în tura 2 a recenziei din 2026-10-27 (funcții noi → versiune minoră).

### Adăugat
- **Modul „Ambianță”** (panou nou, în ambele moduri Simplu/Complet): reunește în CalmWaves, prin copierea logicii necesare (nu prin legături către alte aplicații), funcții din:
  - **ASMR**: 11 straturi sonore sintetizate local (ploaie, ocean, foc, vânt, noapte, zgomot alb/roz/brun, pârâu, ventilator, tunet îndepărtat); mix partajabil prin link `#amb=…` (validat strict; nu pornește sunetul singur, doar oferă „Aplică mixul din link”); temporizator de oprire (15–90 min) cu estompare configurabilă (10 s / 30 s / 2 min / 5 min, păstrată în `calmwaves_amb_fade`).
  - **Aurora**: ton de frecvență (frecvențe uzuale sau 40–1200 Hz) și bătăi binaurale (delta/theta/alpha/beta).
  - **BorderlessMelodies**: melodie generată dintr-un seed (PRNG mulberry32), alegerea gamei (8 game) și a tonalității (automată din seed sau 12 tonici); schimbarea tonalității transpune aceeași melodie. Generatorul este SIMPLIFICAT (acorduri diatonice + linie melodică rară) și NU produce aceeași piesă ca BorderlessMelodies.
  - **Trezire blândă** (era „Neimplementat” în README): pornire întârziată (15 min–8 h) cu creștere lentă a volumului (1–15 min), programată pe axa de timp a contextului audio.
- **Protecția auzului** în Ambianță: limitator propriu (compresor + tăiere la ±1 + plafon în dB, −30…0, implicit −6 dB, păstrat în `calmwaves_amb_cap`) și bifă de confirmare înainte de primul sunet (sesiune: `calmwaves_amb_ack`). Vârful măsurat cu AnalyserNode rămâne sub plafon (test).
- Pornirea Ambianței pune CalmWaves în pauză, iar pornirea CalmWaves oprește Ambianța (sunetele nu se suprapun).
- Texte noi scrise în română și engleză; traduceri fr/it/es/pt/de/hu adăugate ulterior — traducere automată, nevalidată de vorbitori nativi.
- Test nou `tests/ambience-v21.test.mjs` (52 de verificări: determinism și transpunere, cod de mix, plafon, protecția auzului, temporizator/estompare, trezire blândă, 8 limbi, axe, fără rețea).
- README (8 limbi): secțiune „Modul Ambianță”, istoric, versiune.

### Neimplementat
- Aplicațiile NU au fost fuzionate sau retrase: ASMR, Aurora, BorderlessMelodies și generator-frecvente rămân funcționale la adresele lor.
- Melodia nu reproduce motorul complet BorderlessMelodies (genuri, instrumente, voce, export audio/MIDI).
- Din Aurora nu s-au copiat chakrele, respirația ghidată, jurnalul și sesiunile (doar partea de frecvență/ambianță).
- Pornirea întârziată nu poate trezi dispozitivul și nu e un ceas deșteptător de încredere (pagina trebuie să rămână deschisă; browserul poate suspenda sunetul).

## 2.0.1 — 2026-10-27 (anterior: v2.0.0)

Stare: stabil · Offline: complet

Aplicat după mini-recenzia din 2026-10-27.

### Adăugat / modificat
- Nota „vezi și” în README (8 limbi) cu diferența dintre CalmWaves (compoziție ambientală generativă cu cod de variantă), ASMR (mixer de peisaje și declanșatoare), BorderlessMelodies (muzică după gen/seed) și Aurora (chakre). Aplicațiile NU au fost fuzionate.
- README (8 limbi): linii „Stare: stabil”, „Offline: complet”; istoric.
- Nicio modificare de cod funcțional; versiune 2.0.1 (index.html, sw.js, app.json, README, teste; hash CSP + `data-fff-hash`/`sha256` recalculate).

### Neimplementat
- Recenzia sugera o singură aplicație „Ambianță” cu moduri (unificare CalmWaves + ASMR + Aurora + BorderlessMelodies): omisă intenționat, conform regulilor lotului (nu se șterge conținut, nu se fuzionează aplicații). Doar notă „vezi și”.

## 2.0.0
- Versiunea anterioară (vezi istoricul din README).
