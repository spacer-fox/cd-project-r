# Lista poprawek: P1_Hilger_Sujdak_Milc (ipynb → Rmd)

Pliki:

- `P1_Hilger_Sujdak_Milc.Rmd`: poprawiona wersja.
- `P1_Hilger_Sujdak_Milc.html`: wynik knitowania.

Wszystkie liczby w tekście Rmd są wstawiane kodem (inline R), więc po ponownym
uruchomieniu zawsze zgadzają się z wynikami.

## A. Błędy w kodzie

| # | Komórka | Problem | Poprawka |
|---|---|---|---|
| A1 | 8–9 | **Niedopasowanie okresów stóp zwrotu.** Stopy zwrotu USD/PLN były liczone na pełnym szeregu walutowym (1550 dni), a dopiero potem łączone z CDR (1501 dni). Forex notowany jest także w dni wolne na GPW (np. 6 stycznia, Wielki Piątek), więc w **46 dniach** stopa zwrotu CDR obejmowała dwa dni, a stopa zwrotu USD tylko jeden (np. 2020-01-07: CDR liczony od 03.01, USD od 06.01). | Najpierw `inner_join` cen zamknięcia, potem liczenie obu stóp zwrotu. Wyniki zmieniły się nieznacznie (np. współczynnik USD z −0,334 na −0,342). Kontrola: stopy zwrotu CDR identyczne jak wcześniej. |
| A2 | 9 | `Data` była tekstem, porównywanym z `as.Date(...)`. Działa tylko dzięki niejawnej konwersji w nowszych wersjach R; w starszych zmienna `wydarzenia` byłaby cała zerowa, bez żadnego błędu. | `Data` zamieniana na `Date` od razu po wczytaniu; dodana kontrola `sum(wydarzenia) == 4`. |
| A3 | 9 | `left_join` całej tabeli USD tworzył zbędne kolumny `.x`/`.y`. | Z tabeli USD wybieramy tylko datę i cenę zamknięcia. |
| A4 | 1, 2, 8, 9 | `View()` nie działa przy knitowaniu. | Zamienione na `head()`. |
| A5 | 4, 7 | `install.packages()` w treści dokumentu instalowałby pakiety przy każdym uruchomieniu. | Osobny fragment z `eval = FALSE`; wszystkie `library()` na początku dokumentu. |
| A6 | 19 | Przedział 95% liczony z kwantylem 1,96 (rozkład normalny), choć model zakłada rozkład t-Studenta. | Kwantyl z `qdist("std", 0.975, shape)`. Pokrycie bez zmian (18/19). |
| A7 | 19 | Zapisany wydruk („MDA (Trafność kierunku)”) nie pasował do kodu (`"MDA: "`), czyli wyniki pochodziły z wcześniejszej wersji kodu. | Ujednolicone. |
| A8 | 12, 17 | `fit_vals` nieużywane; podwójne `library(forecast)`. | Usunięte. |

## B. Błędy w interpretacji

| # | Komórka | Było | Jest / dlaczego |
|---|---|---|---|
| B1 | 2 | „zwykłe stopy zwrotu” | To **logarytmiczne** stopy zwrotu. |
| B2 | 2 | `slice` „usuwa pierwszą kolumnę” | Usuwa pierwszy **wiersz**. |
| B3 | 4 | Kurtoza 6,91 bez kontekstu | `moments::kurtosis` zwraca kurtozę surową (rozkład normalny = 3), więc kurtoza nadwyżkowa to 3,91. |
| B4 | 6 | Box.test: „p-value = 0.6995 … są niezależne” | Wydruk: 0,6999. Domyślny `Box.test` bada **tylko 1. opóźnienie**; dodany Ljung-Box dla 10 opóźnień (p = 0,657). Brak autokorelacji ≠ niezależność (dalej wychodzi efekt ARCH). |
| B5 | 6 vs 11 | Komórka 6: istotne tylko opóźnienie 14 w PACF; komórka 11: „PACF wskazuje na p={1,14}” | Opóźnienie 1 w PACF jest nieistotne (−0,010). Istotne jest tylko 14, najpewniej szum. Wstępnie p = 0. |
| B6 | 7 | ADF: „-0.6977 > 1.95” i „-28.0544 > 1.95” | Błędny znak wartości krytycznej (powinno być −1,95), a liczby nie zgadzały się z wydrukiem (−0,7108; −28,0696). Dla różnic znak nierówności był odwrotny: −28,07 **<** −1,95, więc odrzucamy H0. Wniosek był dobry, uzasadnienie błędne. |
| B7 | 7 | ADF: „p-value 0.486” i „p-value <2e-16” | P-value z regresji ADF nie ma sensu (statystyka ma rozkład Dickeya-Fullera, nie t). Decyzja tylko przez porównanie z wartością krytyczną. |
| B8 | 7 | Test „stacjonarność wokół trendu” na **różnicach**; „wyraz wolny p=0.397, trend p=0.367” | Liczby nie zgadzały się z wydrukiem (0,429 i 0,393). Test trendu ma sens dla **poziomu** cen. Zastąpione: ADF z trendem dla log-cen (τ3 = −1,19 > −3,41, niestacjonarne) i ADF z dryfem dla stóp zwrotu (τ2 = −27,93 < −2,86, stacjonarne). Testowany jest teraz szereg, który faktycznie modelujemy (log-stopy, nie różnice cen w zł). |
| B9 | 11 | ARIMA(2,0,3) przyjęty bez zastrzeżeń | ar2 ≈ −0,95 i ma2 ≈ +0,96 (oraz ar1 ≈ −ma1) to niemal znoszące się pierwiastki, czyli przeparametryzowanie. Wysoka istotność tych parametrów jest pozorna. |
| B10 | 11 | Wydarzenia: „stopa zwrotu była **minimalnie** niższa” (−0,0332) | −3,3 p.p. to więcej niż jedno dzienne odchylenie standardowe (2,9%), więc efekt jest duży. Wynika z 2 z 4 dni (Cyberpunk −8,9%, Phantom Liberty −5,7%). „Realizacja zysków” oznaczona jako hipoteza. |
| B11 | 11 | „kurs i daty istotne statystyczne” | „istotne statystycznie”; dodano uwagę, że ujemny znak przy USD/PLN jest odwrotny do intuicji „eksportera” (możliwe wyjaśnienie: awersja do ryzyka). |
| B12 | 12 | Dwie wersje Ljung-Boxa (p = 0,047 i 0,341) bez rozstrzygnięcia | Poprawna jest wersja z `fitdf = p+q` (`checkresiduals`), więc na poziomie 5% jest autokorelacja (granicznie). |
| B13 | 16 | „model nie jest stabilny, brak odwracalności” | **Nieprawda.** Odwrotności pierwiastków AR (0,44) i MA (0,42) leżą wewnątrz koła jednostkowego, więc model jest stacjonarny i odwracalny. Faktyczny problem to znoszenie się pierwiastków AR i MA (nieidentyfikowalność; błędy standardowe większe od oszacowań). |
| B14 | 17 | „bierzemy ARIMA(1,0,1)” | ar1 = −0,004 i ma1 = −0,005 z błędami standardowymi `NaN`, a ARIMA(0,0,0) ma niższe AICc i BIC. Dodane porównanie; wybór ARMA(1,1) uzasadniony dopiero porównaniem w modelu GARCH-t (AIC za ARMA(1,1), BIC za ARMA(0,0)). |
| B15 | 18 | „ARCH LM - p-value >0.5” | Literówka: powinno być > 0,05 (jedno z p-value wynosi 0,487 < 0,5). |
| B16 | 18 | „b1 – wysoka pamięć”, „α+β<1” | α+β = 0,84, okres połowicznego wygasania ≈ 4,1 dnia. To **umiarkowana** trwałość (typowo 0,95–0,99). |
| B17 | 18 | Brak komentarza do testu Nybloma | Statystyka łączna 3,86 > 3,05 (1%): **parametry niestabilne w czasie** (omega, alpha1, beta1, shape). Ważne zastrzeżenie, wcześniej pominięte. |
| B18 | 18 | Brak komentarza do sign bias, Pearsona, vxreg1 | Dodane: brak asymetrii (sGARCH wystarcza), rozkład t pasuje, wydarzenia nie zwiększają zmienności. |
| B19 | 18 | shape „4” | 4,33; dodano uwagę, że kurtoza rozkładu t jest skończona dopiero przy liczbie stopni swobody > 4. |
| B20 | 19 | „RMSE 2,244% … całkiem niezły wynik” | Bez punktu odniesienia nic nie wiadomo. Prognoza naiwna (0) ma RMSE 2,284%, więc model jest lepszy tylko o ≈1,7%. |
| B21 | 19 | MDA 57,89% „lepiej niż losowo” | To 11 z 19 dni; test dwumianowy p = 0,32, czyli **nie różni się istotnie od losowego**. |
| B22 | 19 | Pokrycie 94,74% „model prawidłowo dostosowuje pasmo” | To 18 z 19 dni; zbyt mało, żeby to stwierdzić (wstępny sygnał). |
| B23 | 19 | (brak) | **Ważne zastrzeżenie:** prognoza na dzień t używa stopy zwrotu USD/PLN z dnia t, nieznanej w chwili prognozy. Jest to więc prognoza warunkowa, nie ex ante. USD/PLN z dnia poprzedniego jest nieistotny (p = 0,24). |

## C. Język i nazewnictwo

- „CD Red Project(s)” → CD PROJEKT (spółka), CD PROJEKT RED to studio.
- Literówki: asmetrię, autokorelcji, korelcja, Zamnięcie, pierwszy 15 dni, nieistone,
  wszystkic opóźnienaich, wzzrost, KWadrat, sprawdz, wariacja (→ wariancja), dwoch,
  „(w tym przypadku_)”.
- Komentarze z kodu przeniesione do tekstu między fragmentami kodu; w kodzie zostały
  tylko krótkie objaśnienia.
- Złagodzone stwierdzenie „zasadnicza większość przychodów w USD” → „większość
  przychodów ze sprzedaży za granicą, w dużej mierze rozliczanej w USD”.

## D. Do Waszej decyzji (struktura modelu nie została zmieniona)

1. **Opóźniony kurs USD/PLN** w prognozie, jeśli prognoza ma być naprawdę ex ante.
   Kurs z dnia t−1 jest jednak nieistotny, więc w praktyce oznaczałoby to usunięcie go z
   modelu prognostycznego.
2. **ARMA(1,1) vs ARMA(0,0)** w równaniu średniej GARCH: AIC za (1,1), BIC za (0,0).
   Zostawiony Wasz wybór.
3. **Niestabilność parametrów (Nyblom):** można rozważyć krótsze okno estymacji
   (`refit.window = "moving"`) albo podział próby, np. przed i po 2021 r.
4. **Wyniki na Windows vs Linux:** ARIMA(2,0,2) daje nieco inne oszacowania niż w
   notatniku (płaska funkcja wiarygodności przy znoszących się pierwiastkach). To kolejny
   objaw nieidentyfikowalności tego modelu, a nie błąd.

## E. Wersja połączona: `P1_Hilger_Sujdak_Milc_v2.Rmd`

Wersja poprawiona (A–D) połączona z drugą wersją pliku (`P1_Hilger_Sujdak_Milc.rmd`,
od współautora). Plik ma inną nazwę, bo Windows nie odróżnia `.Rmd` od `.rmd` i nowa
wersja nadpisałaby poprzednią. Wynik: `P1_Hilger_Sujdak_Milc_v2.html`.

**Przejęte z drugiej wersji:**

- źródło danych (stooq.pl) i `range()` dat,
- wykres ceny zamknięcia i stóp zwrotu (w base R zamiast `patchwork`, więc bez
  dodatkowego pakietu), z linią w dniu premiery i opisem liczonym kodem,
- test Ljunga-Boxa dla 20 opóźnień,
- tabela odwrotności pierwiastków AR/MA z modułami (uzupełniona o błędy standardowe),
- dodatkowe wydarzenia: przesunięcie premiery ze stycznia 2020 i zwiastun *Wiedźmina 4*,
- zakres dat próby testowej,
- sekcja „Wnioski” (w drugiej wersji była pusta).

**Poprawione w danych o wydarzeniach (teraz 8 dni):**

| Druga wersja | Wersja połączona | Dlaczego |
|---|---|---|
| 2020-06-18 | **2020-06-19** | Komunikat po sesji: 18.06 stopa zwrotu −0,02% przy zwykłych obrotach; reakcja (obroty ×4,6) dopiero 19.06. |
| brak | **2020-10-28** | Trzecie przesunięcie premiery (komunikat 27.10 po sesji): −9,5%, 3,3 odchylenia standardowego. |
| 2024-12-13 | bez zmian | Zwiastun pokazany 12.12 wieczorem (The Game Awards), więc reakcja 13.12. |

Reguła jest zapisana w raporcie: zmienna oznacza **pierwszą sesję, na której rynek mógł
zareagować**. Dlatego 11.12.2020 (największy spadek w próbie, dzień po premierze) nie
jest oznaczony; raport mówi o tym wprost.

**Pominięte z drugiej wersji:** dwa testy ADF na różnicach cen w zł (powielają test na
stopach zwrotu), ADF na cenach bez logarytmu (zastąpiony testem na logarytmie cen),
`patchwork`, `fit_vals`, `library(lubridate)`, wyjście `pdf_document` (wymaga LaTeX-a,
którego nie ma na tym komputerze).

**Jak zmieniły się wyniki po dodaniu wydarzeń (4 → 8 dni):**

- ARIMAX: efekt wydarzeń −3,6 p.p., silniej istotny (p < 0,001 zamiast 0,019).
- ARIMA(2,0,2): optymalizator znalazł inne rozwiązanie niż wcześniej (moduły
  pierwiastków 0,99 zamiast 0,44). AR i MA nadal się znoszą, co dodatkowo potwierdza
  nieidentyfikowalność tego modelu.
- GARCH: wydarzenia w średniej nadal nieistotne (p = 0,128). W wariancji są na granicy
  istotności (p = 0,053, wcześniej 0,255). Wszystkie pozostałe wnioski bez zmian.
- Prognoza: RMSE 2,248% vs 2,284% (prognoza naiwna), MDA 11/19, pokrycie 18/19, czyli
  praktycznie bez zmian.

## F. Indeks WIG i okres COVID (v2 przebudowana)

Nowe dane: `wig_d.csv` (stooq.pl). `P1_Hilger_Sujdak_Milc_v2.Rmd` przebudowano wokół
modelu z rynkiem.

**Nowy rozdział „Rynek, kurs USD/PLN i COVID”:**

- Regresja z odpornymi błędami (HC1). Sam USD/PLN: −0,31 (p = 0,014). USD/PLN + WIG:
  **+0,30** (p = 0,004). Ujemny wpływ kursu był efektem pominięcia rynku (korelacja
  USD/PLN z WIG −0,32). Dotychczasowe wyjaśnienie „ucieczką od ryzyka” było błędne.
- Te same regresje osobno dla 4 okresów. USD/PLN: +0,57 w szoku COVID, +0,91 w reszcie
  lat 2020–2021, ≈0 w latach 2022–2025. Beta wobec WIG od 0,83 do 1,12.
- COVID w dwie strony (wykres 2020 r. i tabela). Krach 20.02–23.03.2020: CDR −19,8%, WIG
  −32,4%. Cały szok 20.02–30.06.2020: CDR +19,4%, WIG −14,5%, czyli około 34 p.p. ponad
  rynek. Beta w szoku 1,08, taka jak w innych okresach.

**Zmiany w modelach:**

| | Przed (bez WIG) | Teraz (z WIG) |
|---|---|---|
| `auto.arima` | ARIMA(2,0,3), pierwiastki AR i MA się znoszą | **ARIMA(0,0,0)** |
| Równanie średniej GARCH | ARMA(1,1) | **ARMA(0,0)** (BIC; AIC praktycznie równy) |
| AIC / BIC GARCH | −4,457 / −4,421 | **−4,672 / −4,640** |
| USD/PLN w GARCH | −0,35 (p < 0,001) | **+0,13 (p = 0,098)** |
| Wydarzenia w średniej (GARCH) | nieistotne (p = 0,128) | **−3,1 p.p. (p = 0,018)** |
| Wydarzenia w wariancji | p = 0,053 | **p = 0,037** |
| Stopnie swobody rozkładu t | 4,40 | **4,02** (na granicy nieskończonej kurtozy) |
| Nybloma (łączna) | 3,78 | 4,23 (nadal niestabilne) |

- Sekwencja ARIMA(2,0,3) → (2,0,2) → (1,0,1) przeniesiona do punktu „Co się dzieje bez
  rynku”, z tabelą pierwiastków i porównaniem AICc/BIC.
- Dodano uwagę, że p-value z ARIMAX zakładają stałą wariancję, więc są zbyt optymistyczne.

**Prognoza krocząca:**

- Model warunkowy (WIG i USD/PLN z dnia t): RMSE 2,116% vs 2,284% (naiwna), MDA 13/19
  (p = 0,084). Raport mówi wprost, że poprawa wynika z wiedzy o rynku tego samego dnia.
- Dodano przedział **ex ante** (środek 0, szerokość z prognozy wariancji GARCH): 18/19.
- WIG i USD/PLN z dnia poprzedniego nieistotne (p = 0,13 i 0,65), więc model nie
  prognozuje kierunku ex ante.

**Wnioski** przepisane zgodnie z nowymi wynikami.

**Nadal otwarte:** niestabilność parametrów (osobne modele dla okresów albo okno
kroczące), rozdzielenie zmiennej wydarzeń na złe wiadomości i premiery, dłuższy okres
testowy z testami VaR, rozkład skośny t (`sstd`) przy liczbie stopni swobody ≈ 4.
