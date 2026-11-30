# Calm Waves

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.2.3 · **Ostatnia aktualizacja:** 2026-11-22

**Status:** stabilna · **Offline:** pełny

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Konfigurowalna generatywna kompozycja ambient do relaksu, snu, koncentracji i medytacji.

**Aplikacja online:** https://chiuta.github.io/CalmWaves/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Calm Waves to aplikacja w jednym pliku (`index.html`), która algorytmicznie generuje w przeglądarce spokojne utwory ambient (Web Audio API). Wybierasz intencję, paletę tonalną, gęstość, czas trwania, teksturę tła i tempo, a aplikacja generuje „wariant", który można rozpoznać po kodzie, możliwym do skopiowania i ponownego wczytania. Zawiera animowane wizualizacje oraz eksport dźwięku.

## Funkcje

- Dwa tryby: **Prosty** i **Pełny** (ten drugi pokazuje zaawansowane elementy sterujące).
- Szybkie ustawienia wstępne (Klasyczny relaks, Głęboki sen, Szybka koncentracja, Wieczorna medytacja) oraz własne ustawienia (do 12, zapisywane lokalnie).
- Parametry: intencja (Głęboki relaks, Sen, Spokojna koncentracja, Medytacja), paleta tonalna (Ciepła, Nocna, Eteryczna, Głęboka), gęstość (Minimalna, Wyważona, Bogata), czas trwania (5–60 min), tekstura tła (Neutralna, Deszcz, Ocean, Wiatr), tempo (Wolne, Naturalne, Żywe).
- Dudnienia dwuuszne (wymagane słuchawki), głos syntetyzowany za pomocą filtrów formantowych (nie jest to nagrany głos człowieka) z profilami głosu, gong na początku i muszla trytona na końcu (oraz ręczne przyciski 🔔 / 🐚).
- Odtwarzanie ciągłe (nieskończenie wiele nowych wariantów) i automatyczne zatrzymanie (15–90 min) z wyświetlaniem pozostałego czasu i stopniowym wyciszaniem głośności w ostatnich 20 s.
- Korektor (basy/środek/soprany) i szerokość stereo; głośność.
- Kod wariantu: kopiowanie (📋), nowy wariant (🔀), „Wczytaj" do odtworzenia kodu; historia ostatnich wariantów.
- Wizualizacje: Elegancka, Kreskówkowa, 3D, Fala, Mandala; pełny ekran, reset widoku, przesuwanie/powiększanie myszą lub dotykiem.
- Eksport: WAV, AIFF i „Eksportuj skompresowany" (WebM/Ogg/M4A, w zależności od obsługi przeglądarki, przez MediaRecorder).
- Utrzymuje ekran włączony podczas odtwarzania, jeśli przeglądarka obsługuje Wake Lock.
- Interfejs w 8 językach: English, Română, Français, Italiano, Español, Português, Deutsch, Magyar.
- Sekcje objaśniające: „Jak to działa od strony technicznej" i „Co naprawdę mówią badania".

## Nowe funkcje (v1.1.0)

- **Kod QR wariantu**: z poziomu „Kod wariantu" generowany jest kod QR (z adresem internetowym i `?v=code` albo samym kodem, jeśli nie ma adresu); „Wczytaj obraz QR" wczytuje wariant; nieprawidłowy kod lub obraz bez kodu QR daje komunikat, bez żadnych zmian.
- **Krótkie wskazówki głosowe** (opcjonalne, domyślnie wyłączone, `FFF.tts`): na początku wypowiadają wybraną intencję, a na końcu krótki komunikat; zatrzymanie sesji ucina głos; gdy brak głosu w języku interfejsu lub syntezy mowy, pojawia się wyraźny komunikat i nic nie jest wypowiadane.
- **Konfigurowalne wyciszanie przy automatycznym zatrzymaniu** (domyślnie 20 s, 1 min, 5 min): głośność spada tylko w wybranym przedziale, co zweryfikowano w czasie rzeczywistym w testach.
- **Zestaw (Kit)**: Przejrzystość i kopia zapasowa `.fff.json` (preferencja głosu jest indeksowana), `core, label, bundle, qr, tts`.
- **Języki i tłumaczenia**: Nowe teksty są dostępne w 8 językach aplikacji (RO, EN, FR, IT, ES, PT, DE, HU). Tłumaczenia FR/IT/ES/PT/DE/HU są automatyczne i **nie zostały zweryfikowane przez rodzimych użytkowników języka**; okno zestawu ma 8 języków.

## Instrukcja obsługi

1. Wybierz język w selektorze języka w nagłówku.
2. Wybierz tryb **Prosty** lub **Pełny**.
3. Wybierz szybkie ustawienie wstępne albo ustaw ręcznie intencję, paletę, gęstość, czas trwania, teksturę i tempo.
4. Naciśnij ▶ (Słuchaj), aby rozpocząć. Klawisze: **Spacja** = odtwarzaj/wstrzymaj, **↑ / ↓** = głośność (±5). Klawisze nie działają, gdy fokus jest na polu, przycisku lub liście.
5. Zmień wizualizację (Elegancka / Kreskówkowa / 3D / Fala / Mandala); przeciągnij, aby przesunąć, przewiń lub ściągnij palce, aby powiększyć, kliknij dwukrotnie, aby zresetować.
6. Aby odtworzyć utwór: skopiuj „Kod wariantu" (📋), a później wklej go i naciśnij „Wczytaj". 🔀 generuje nowy wariant.
7. Aby utworzyć własne ustawienie (tryb Pełny): wpisz nazwę w polu „Nazwa nowego ustawienia" i naciśnij „+ Dodaj bieżące ustawienie" (lub Enter).
8. Ustaw „Automatyczne zatrzymanie", jeśli słuchasz przed snem.
9. Eksport: „Eksportuj jako WAV", „AIFF" lub „Eksportuj skompresowany" (z przyciskiem „Anuluj", aby przerwać).

## Prywatność i sieć

- Zestaw „trade-free" (`fff-kit`, moduły `core, label, bundle, qr, tts`) jest wbudowany w `index.html`: nie wysyła żadnych żądań sieciowych. Okno „Przejrzystość" (kliknięcie wersji) pokazuje zadeklarowaną sieć (0 żądań zewnętrznych), klucze `localStorage`, SHA-256 pliku i oferuje kopię zapasową `.fff.json` (opcjonalnie szyfrowaną hasłem, AES-GCM). Kody QR są generowane i odczytywane lokalnie; odczyt odbywa się wyłącznie z obrazu wybranego przez użytkownika, bez aparatu.

- **Pamięć lokalna:** tylko własne ustawienia, w `localStorage` (klucz `calmWavesCustomPresets`). Nie znalazłem w kodzie żadnych innych trwałych kluczy.
- **Sieć:** kod nie wykonuje wywołań `fetch`/XHR i nie ładuje zewnętrznych skryptów, czcionek ani zasobów; dźwięk i grafika są generowane lokalnie. Jedyne adresy zewnętrzne to łącza nawigacyjne otwierane po kliknięciu: trade-free.org, Buy Me a Coffee (przycisk ♥).
- Stopka aplikacji deklaruje: MIT, trade-free, 100% offline, bez telemetrii.

## Ograniczenia i zastrzeżenie

Treści informacyjne i relaksacyjne; to nie jest wyrób medyczny i nie zastępuje porady lekarskiej ani leczenia. Sekcja „Co naprawdę mówią badania" streszcza twierdzenia dotyczące badań (np. dudnień dwusznych i lęku), które nie zostały niezależnie zweryfikowane (w dniu 11.10.2026 weryfikacja przez wyszukiwanie w sieci nie przyniosła rozstrzygnięcia; aplikacja wyświetla teraz stosowną uwagę we wszystkich 8 językach) i nie należy ich traktować jako obietnicy terapeutycznej. Osoby z padaczką lub schorzeniami neurologicznymi powinny przed użyciem dudnień dwusznych zasięgnąć porady lekarza. Strona ma teraz ścisłą politykę Content-Security-Policy (`default-src 'none'`, bez połączeń zewnętrznych).

Krótka uwaga (RO/EN) jest wyświetlana pod stopką aplikacji.

## Użycie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; Internet nie jest potrzebny. Niektóre funkcje zależą od przeglądarki (Wake Lock, MediaRecorder do eksportu skompresowanego).

## Licencja

MIT — zob. plik LICENSE.

## Audyt

Audyt: 2026-10-10 — deklaracje „brak sieci / brak telemetrii" zgadzają się z kodem (brak `fetch`/XHR/CDN).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf.

## Podsumowanie po angielsku

Calm Waves to jednoplikowa generatywna aplikacja muzyki ambient (Web Audio API) z elementami sterującymi intencją, paletą, gęstością, czasem trwania, teksturą i tempem, tonami dwusznymi, syntezowanymi głosami formantowymi, kodami wariantów do udostępniania, pięcioma wizualizacjami i eksportem WAV/AIFF/skompresowanym. 8 języków interfejsu. W localStorage zapisywane są tylko własne ustawienia; brak żądań sieciowych poza opcjonalnymi łączami wychodzącymi. Licencja MIT.

## Zobacz także: powiązane aplikacje (niescalone)

Te aplikacje mają zbliżone przeznaczenie (spokojny dźwięk do relaksu i snu), ale działają inaczej i **nie zostały scalone**. **CalmWaves** to generatywna kompozycja ambient (intencja, paleta tonalna, gęstość) z kodem wariantu, głosem syntezowanym i wizualizacjami. Zobacz także: [ASMR](https://chiuta.github.io/ASMR/) — mikser pejzaży dźwiękowych i wyzwalaczy dotykowych (ASMR), ze scenami czasowymi i wyłącznikiem czasowym do snu; [BorderlessMelodies](https://chiuta.github.io/BorderlessMelodies/) — kompozytor oryginalnej muzyki według gatunku i ziarna (z eksportem WAV/FLAC/MIDI i kodami do udostępniania), z opcjonalnymi warstwami relaksacyjnymi; [Aurora](https://chiuta.github.io/Aurora/) — tony czakr, dudnienia dwuuszne i przewodnik oddechowy do medytacji. Wybieraj według potrzeby: pejzaże dźwiękowe i wyzwalacze = ASMR; wygenerowany utwór ambient = CalmWaves; muzyka według gatunku/ziarna = BorderlessMelodies; medytacja czakr = Aurora.

## Tryb Ambience (v2.1.0)

Nowy panel „Ambience" wprowadza do CalmWaves, przez **skopiowanie potrzebnej logiki** (aplikacje nie są ze sobą połączone): z ASMR — 11 warstw dźwiękowych (deszcz, ocean, ogień, wiatr, noc, szum biały/różowy/brązowy, strumień, wentylator, odległy grzmot), łącze do udostępniania miksu (`#amb=…`; nigdy nie odtwarza się samo), wyłącznik czasowy z konfigurowalnym wyciszaniem (10 s / 30 s / 2 min / 5 min) oraz opóźniony start „łagodnego budzenia" z powolnym wzrostem głośności; z Aurora — ton o zadanej częstotliwości i dudnienia dwuuszne; z BorderlessMelodies — melodię sterowaną ziarnem, z wyborem skali i tonacji (tonika). Melodia pochodzi z **uproszczonego generatora**: nie tworzy tego samego utworu co BorderlessMelodies.

Panel ma własny limiter (kompresor + twarde obcinanie + sufit w dB, domyślnie −6 dB, zapamiętywany) i przed pierwszym dźwiękiem prosi o potwierdzenie ochrony słuchu. ASMR, Aurora, BorderlessMelodies i generator-frecvente pozostają dostępne, bez zmian, pod własnymi adresami.

**Ograniczenia.** Opóźniony start działa tylko wtedy, gdy strona pozostaje otwarta, a urządzenie nie przechodzi w stan uśpienia ani nie blokuje dźwięku: nie jest to niezawodny budzik (użyj także budzika urządzenia). Nazwy i działanie tonów częstotliwości „solfeggio"/czakr nie mają naukowego potwierdzenia. Nowe teksty napisano po rumuńsku i angielsku; tłumaczenia FR/IT/ES/PT/DE/HU są tłumaczeniami maszynowymi, niezweryfikowanymi przez rodzimych użytkowników języka.

## Historia / Dziennik zmian
- **2.1.0 — 2026-10-27:** tryb „Ambience" (warstwy, miks do udostępniania, wyłącznik czasowy + wyciszanie, opóźniony łagodny start, ton o zadanej częstotliwości, dudnienia dwuuszne, melodia z ziarna ze skalą i tonacją) z własnym limiterem i potwierdzeniem ochrony słuchu; nowy plik testów; CHANGELOG.md (poprzednia: v2.0.1).
- **2.0.1 — 2026-10-27:** uwaga „zobacz także" (ASMR, BorderlessMelodies, Aurora) wyjaśniająca, czym aplikacje się różnią, bez scalania; wiersze Status/Offline; CHANGELOG.md (poprzednia: v2.0.0).

- 1.2.7 — 2026-10-23: sprawdzono zgodność i18n: klucz `sevaLink` występuje we wszystkich 8 językach (uzupełniany w czasie działania), udokumentowany jako wyjątek w `fff.config.json` (kontrola fff-kit 1.2.0)
- 1.2.5 — 2026-10-22: fff-kit 1.1.4: obszary dotykowe i minimalny rozmiar tekstu
- 1.2.4 — 2026-10-22: fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem
- 1.2.3 — 2026-10-22: dopracowanie mobilne i dostępności: tekst co najmniej 12 px i obszary dotykowe co najmniej 24 px.
- **1.2.2 — 2026-10-22:** etykieta dostępności pola bieżącego kodu wariantu jest teraz przetłumaczona na wszystkie języki (pozostawała po rumuńsku).
- 1.2.1 — 2026-10-22: **poprawka**: statyczne zastrzeżenie medyczne, etykiety ARIA i podpowiedzi są teraz przetłumaczone na każdy język; uzupełniono węgierskie teksty interfejsu (wskazówki głosowe, QR, łącze SEVA).
- 1.1.1 — 2026-10-19: **poprawka**: parametr `?v=<variant code>` w adresie nie jest już nadpisywany przez domyślny wariant przy wczytywaniu (komunikat „Wariant wczytany" był fałszywy); łącze informacyjne do SEVA (sen, relaks, medytacja).
- 1.1.0 — 2026-10-14: kod QR wariantu, wskazówki głosowe, konfigurowalne wyciszanie, zestaw „trade-free". Testy: `tests/fff-r8.test.mjs`.

### 12 października 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: w aplikacji wyświetlana jest wersja i data ostatniej aktualizacji

### 11 października 2026
- Eksport pokazuje postęp (w procentach) podczas renderowania; rozszerzenie w komunikacie końcowym odpowiada wybranemu formatowi. Jeśli dźwięk nie startuje (zawieszony kontekst), po ok. 2,5 s pojawia się widoczna uwaga (7 języków).
- Automatyczne zatrzymanie pokazuje pozostały czas (7 języków) i obniża głośność stopniowo w ostatnich 20 s, zamiast zatrzymywać się gwałtownie. CSP: `script-src` na podstawie skrótu SHA-256, bez `'unsafe-inline'` dla skryptów.
- Dodano restrykcyjną Content-Security-Policy (meta); eksport WAV/AIFF i odtwarzanie zweryfikowano pod CSP.
- Sekcja „Co mówią badania" zawiera wyraźną uwagę (7 języków), że streszczenie nie zostało niezależnie ponownie zweryfikowane.
- Kontrole axe (1280 i 360 px): 0 naruszeń; brak przepełnienia poziomego.

Źródła sprawdzone 11.10.2026: wyszukiwanie w sieci metaanaliz dotyczących dudnień dwusznych i odstraszaczy ultradźwiękowych nie dało rozstrzygających potwierdzeń, dlatego twierdzenia pozostają oznaczone jako niezweryfikowane