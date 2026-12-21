Proponuję zacząć od **dynamicznego modelu ARDL estymowanego klasyczną metodą najmniejszych kwadratów (OLS)**. Na tym etapie nie budowałbym jeszcze modelu ECM.

Naszym celem jest oszacowanie, jaka powinna być stopa oszczędności przy obecnych fundamentach makroekonomicznych, gdyby gospodarstwa domowe zachowywały się zgodnie z zależnościami sprzed pandemii.

# 1. Specyfikacja modelu

Zaproponowałbym następującą postać równania:

\[
\begin{aligned}
SR_t =\;& \alpha+\rho SR_{t-1}\\
&+\beta_1 INC_t\\
&+\beta_2 RIR_t\\
&+\beta_3 CPI_t\\
&+\beta_4 UNEMP_t\\
&+\beta_5 UNC_t\\
&+\beta_6 WEALTH_{t-1}\\
&+\beta_7 CREDIT_t\\
&+\varepsilon_t
\end{aligned}
\]

| Zmienna | Opis | Oczekiwany znak |
|---|---|:---:|
| SR | Stopa oszczędności GD | Zmienna objaśniana |
| SR(-1) | Opóźniona stopa oszczędności | + |
| INC | Dynamika realnych dochodów do dyspozycji | + |
| RIR | Realna stopa procentowa depozytów | +/− |
| CPI | Inflacja | +/− |
| UNEMP | Stopa bezrobocia | +/− |
| UNC | Oczekiwania dotyczące bezrobocia | + |
| WEALTH | Majątek finansowy netto do dochodów | − |
| CREDIT | Zaostrzenie kryteriów kredytowych | + |

**Częstotliwość danych:** kwartalna.

**Docelowy zakres danych:** 1q00–2q26, przy czym w praktyce dostępność oprocentowania depozytów i ankiet kredytowych może ograniczyć początek wspólnej próby do okolic 2005–2006.

# 2. Dane do modelu – źródła i przekształcenia

## 2.1. SR – stopa oszczędności gospodarstw domowych

**Źródło:** [Eurostat – Household saving rate (teina500)](https://ec.europa.eu/eurostat/databrowser/view/teina500/default/table?lang=en)

Pobierasz gotowy szereg.

| Parametr | Wybór |
|---|---|
| Kraj | Poland |
| Sector | S14_S15 |
| Seasonal adjustment | Seasonally and calendar adjusted data |
| Indicator | Gross household saving rate |
| Unit | Percentage |
| Frequency | Quarterly |

Eurostat oblicza stopę oszczędności według wzoru:

\[
SR_t=100\frac{B8G_t}{B6G_t+D8NET_t}
\]

gdzie B8G oznacza oszczędności brutto, B6G dochód do dyspozycji brutto, a D8NET korektę z tytułu zmian uprawnień emerytalnych. [ec.europa.eu](https://ec.europa.eu/eurostat/databrowser/view/teina500/default/table?lang=en\&utm_source=chatgpt.com)

**Do modelu:** poziom w procentach, bez dodatkowych przekształceń.

---

## 2.2. INC – realne dochody do dyspozycji gospodarstw domowych

Potrzebujemy dwóch szeregów.

### A. Nominalne dochody do dyspozycji

**Źródło:** [Eurostat – Non-financial transactions (nasq_10_nf_tr)](https://ec.europa.eu/eurostat/databrowser/view/nasq_10_nf_tr/default/table?lang=en)

| Parametr | Wybór |
|---|---|
| Kraj | Poland |
| Sector | S14_S15 – Households and NPISH |
| National accounts indicator | B6G – Gross disposable income |
| Direction of flow | RECV – Received |
| Unit | CP_MNAC – Current prices, million units of national currency |
| Seasonal adjustment | SCA, jeśli dostępne |
| Frequency | Quarterly |

Jeżeli dla Polski dostępne będą wyłącznie dane niewyrównane sezonowo, wykorzystamy dynamikę r/r lub samodzielnie odsezonujemy szereg. [quarterly data](https://ec.europa.eu/eurostat/databrowser/product/view/nasq_10_nf_tr?utm_source=chatgpt.com)

### B. Deflator konsumpcji prywatnej

**Źródło:** [Eurostat – GDP and main components (namq_10_gdp)](https://ec.europa.eu/eurostat/databrowser/view/namq_10_gdp/default/table?lang=en)

| Parametr | Wybór |
|---|---|
| Kraj | Poland |
| National accounts indicator | P31_S14_S15 – Final consumption expenditure of households and NPISH |
| Unit | PD20_NAC – Price index, implicit deflator, 2020=100 |
| Seasonal adjustment | SCA |
| Frequency | Quarterly |

Eurostat udostępnia deflatory w formie indeksów opartych na relacji wartości nominalnych do wolumenów. [quarterly data (namq_10_gdp)](https://ec.europa.eu/eurostat/cache/metadata/en/namq_10_gdp_esms.htm?utm_source=chatgpt.com)

### Przekształcenie

\[
Y_t^{real}=\frac{Y_t^{nom}}{DEF_t}\times100
\]

Następnie:

\[
INC_t=100\left(\frac{Y_t^{real}}{Y_{t-4}^{real}}-1\right)
\]

**Do modelu bazowego:** dynamika realnych dochodów r/r.

Dodatkowo przetestowałbym dynamikę q/q sa, która powinna lepiej wychwytywać krótkookresowe dostosowania konsumpcji.

**Uzasadnienie ekonomiczne:** przy szybkim wzroście dochodów gospodarstwa domowe mogą zwiększać konsumpcję z opóźnieniem, co tymczasowo podnosi stopę oszczędności.

---

## 2.3. RIR – realna stopa procentowa

Tutaj wykorzystałbym przede wszystkim oprocentowanie nowych depozytów gospodarstw domowych.

### A. Nominalne oprocentowanie depozytów

**Źródło 1:** [NBP – Statystyka stóp procentowych](https://nbp.pl/statystyka-i-sprawozdawczosc/statystyka-monetarna-i-finansowa/statystyka-stop-procentowych/)

**Źródło 2:** [ECB Data Portal – oprocentowanie nowych depozytów GD w Polsce](https://data.ecb.europa.eu/data/datasets/MIR/MIR.M.PL.B.L22.F.R.A.2250.PLN.N)

**[Bezpośrednie pobranie danych CSV przez API EBC](https://data-api.ecb.europa.eu/service/data/MIR/M.PL.B.L22.F.R.A.2250.PLN.N?format=csvdata)**

Kod serii EBC:

```text
MIR.M.PL.B.L22.F.R.A.2250.PLN.N
```

| Parametr | Wybór |
|---|---|
| Rodzaj umów | Nowe umowy |
| Sektor | Gospodarstwa domowe i instytucje niekomercyjne |
| Waluta | PLN |
| Termin zapadalności | Do 1 roku |
| Jednostka | % w skali roku |
| Częstotliwość | Miesięczna |

Kod serii i jej parametry potwierdziłem w katalogu EBC. [ECB Data Portal](https://data.ecb.europa.eu/data/data-categories/financial-markets-and-interest-rates/bank-interest-rates/interest-rates/deposits?filterType=basic\&filtersReset=false\&layerType=AL\&page=4\&pageNum=10\&pageSize=10\&searchTerm=\&selectedAdvTab=\&showDatasetModal=false\&sort=relevance\&utm_source=chatgpt.com)

Przeliczenie na dane kwartalne poprzez średnią arytmetyczną z trzech miesięcy.

### B. Realna stopa procentowa

Proponuję przetestować trzy warianty.

| Wariant | Wzór | Zastosowanie |
|---|---|---|
| RIR1 | Oprocentowanie depozytów − bieżąca CPI r/r | Model bazowy |
| RIR2 | Oprocentowanie depozytów − oczekiwana inflacja za 12 miesięcy | Model rozszerzony |
| RIR3 | Stopa referencyjna NBP − bieżąca CPI r/r | Test odporności |

Źródło oczekiwań inflacyjnych – [Ankieta Makroekonomiczna NBP](https://amakro.nbp.pl/), zakładka „Zbiory danych”, prognoza CPI na cztery kwartały do przodu.

Są to oczekiwania profesjonalnych prognostów, więc stanowią przybliżenie oczekiwań gospodarstw domowych. [amakro.nbp.pl](https://amakro.nbp.pl/?utm_source=chatgpt.com)

**Do pierwszej estymacji wykorzystałbym RIR1**, ze względu na dostępność długiego szeregu.

Warto później uwzględnić również oprocentowanie po opodatkowaniu odsetek.

---

## 2.4. CPI – inflacja

**Źródło:** [GUS – kwartalne wskaźniki cen towarów i usług konsumpcyjnych od 1995](https://stat.gov.pl/obszary-tematyczne/ceny-handel/wskazniki-cen/wskazniki-cen-towarow-i-uslug-konsumpcyjnych-pot-inflacja-/kwartalne-wskazniki-cen-towarow-i-uslug-konsumpcyjnych-od-1995-roku/)

Pod tabelą dostępne są pliki XLSX i CSV. [stat.gov.pl](https://stat.gov.pl/obszary-tematyczne/ceny-handel/wskazniki-cen/wskazniki-cen-towarow-i-uslug-konsumpcyjnych-pot-inflacja-/kwartalne-wskazniki-cen-towarow-i-uslug-konsumpcyjnych-od-1995-roku/?utm_source=chatgpt.com)

Wybierasz kolumnę „analogiczny kwartał roku poprzedniego = 100”.

\[
CPI_t=Indeks_t-100
\]

**Do modelu:** CPI r/r w procentach.

### Czy uwzględniać CPI, jeżeli już mamy realną stopę procentową?

Tak, ale porównałbym kilka specyfikacji.

Inflacja oddziałuje na gospodarstwa domowe również poprzez:

- utratę realnej wartości zgromadzonych oszczędności,
- wzrost niepewności,
- konieczność zwiększenia wydatków na dobra podstawowe,
- potrzebę odbudowy poduszki finansowej.

Trzeba jednak pamiętać, że uwzględnienie jednocześnie RIR1 i CPI jest algebraicznie równoważne uwzględnieniu nominalnego oprocentowania i CPI. Warto sprawdzić współliniowość zmiennych.

---

## 2.5. UNEMP – stopa bezrobocia

**Źródło:** [Eurostat – Unemployment by sex and age (une_rt_q)](https://ec.europa.eu/eurostat/databrowser/view/une_rt_q/default/table?lang=en)

| Parametr | Wybór |
|---|---|
| Kraj | Poland |
| Sex | Total |
| Age | 15–74 years |
| Unit | Percentage of active population |
| Seasonal adjustment | Seasonally adjusted |
| Frequency | Quarterly |

Jest to harmonizowana stopa bezrobocia oparta na badaniu aktywności ekonomicznej ludności. [quarterly data](https://ec.europa.eu/eurostat/databrowser/view/UNE_RT_Q/default/table?lang=en\&utm_source=chatgpt.com)

Przetestowałbym dwie postacie:

\[
UNEMP_t=U_t
\]

oraz

\[
DUNEMP_t=U_t-U_{t-4}
\]

**Do modelu bazowego wybrałbym zmianę stopy bezrobocia r/r w pp.**

W Polsce występował długookresowy trend spadkowy bezrobocia, który może zaburzać estymację modelu w poziomach.

---

## 2.6. UNC – niepewność dotycząca przyszłej sytuacji ekonomicznej

To moim zdaniem jedna z najważniejszych zmiennych w całej analizie.

**Źródło:** [Komisja Europejska – Business and Consumer Surveys, Time Series](https://economy-finance.ec.europa.eu/economic-forecast-and-surveys/business-and-consumer-surveys/download-business-and-consumer-survey-data/time-series_en)

Na stronie wybierasz:

**Consumers → Seasonally Adjusted Data (total sector) → ZIP**

[Bezpośredni ZIP z danymi – wydanie z listopada 2026](https://ec.europa.eu/economy_finance/db_indicators/surveys/documents/series/nace2_ecfin_2611/consumer_total_sa_nace2.zip)

Komisja Europejska udostępnia te szeregi również w nowej przeglądarce danych. [European Commission](https://economy-finance.ec.europa.eu/economic-forecast-and-surveys/business-and-consumer-surveys/download-business-and-consumer-survey-data/time-series_en?utm_source=chatgpt.com)

Z tego zbioru pobrałbym od razu kilka zmiennych.

| Kod | Zmienna | Zastosowanie |
|---|---|---|
| CONS_002 | Oczekiwana sytuacja finansowa GD | Alternatywna miara niepewności |
| CONS_004 | Oczekiwana sytuacja gospodarcza | Alternatywna miara niepewności |
| CONS_006 | Oczekiwania inflacyjne | Test odporności |
| **CONS_007** | **Oczekiwany poziom bezrobocia w kolejnych 12 miesiącach** | **Model bazowy** |
| CONS_010 | Ocena obecnego momentu na oszczędzanie | Weryfikacja wyników |
| CONS_011 | Możliwość oszczędzania w kolejnych 12 miesiącach | Weryfikacja wyników |
| CONS_012 | Obecna sytuacja finansowa gospodarstwa | Weryfikacja wyników |

[Dokumentacja zmiennych Komisji Europejskiej](https://economy-finance.ec.europa.eu/economic-forecast-and-surveys/business-and-consumer-surveys/methodology-business-and-consumer-surveys/methodological-concepts_en). [European Commission](https://economy-finance.ec.europa.eu/economic-forecast-and-surveys/business-and-consumer-surveys/methodology-business-and-consumer-surveys/methodological-concepts_en?utm_source=chatgpt.com)

Dane miesięczne przeliczasz na średnie kwartalne.

**Do modelu:** CONS_007 w poziomach, w punktach salda odpowiedzi. Im wyższa wartość, tym większe obawy przed wzrostem bezrobocia.

Celowo nie wprowadzałbym do regresji zmiennych bezpośrednio dotyczących oszczędzania. Będą bardzo przydatne do niezależnego zweryfikowania wyników modelu.

---

## 2.7. WEALTH – majątek finansowy netto gospodarstw domowych

**Źródło:** [Eurostat – Financial balance sheets (nasq_10_f_bs)](https://ec.europa.eu/eurostat/databrowser/view/nasq_10_f_bs/default/table?lang=en)

Potrzebujemy dwóch szeregów przedstawiających stany na koniec kwartału.

| Parametr | Szereg 1 | Szereg 2 |
|---|---|---|
| Sector | S14_S15 | S14_S15 |
| Financial position | Assets | Liabilities |
| Instrument | Total financial assets/liabilities | Total financial assets/liabilities |
| Unit | Million units of national currency | Million units of national currency |
| Frequency | Quarterly | Quarterly |

Jeżeli sektory S14 i S15 będą dostępne oddzielnie, należy je zsumować.

Eurostat udostępnia kwartalne bilanse finansowe obejmujące aktywa i zobowiązania według instrumentów finansowych. [ec.europa.eu](https://ec.europa.eu/eurostat/cache/metadata/en/nasq_10_f_esms.htm?utm_source=chatgpt.com)

### Przekształcenie

Najpierw liczymy majątek finansowy netto:

\[
NW_t=Assets_t-Liabilities_t
\]

Następnie odnosimy go do nominalnych dochodów do dyspozycji z ostatnich czterech kwartałów.

\[
WEALTH_t=
100\frac{NW_t}
{\sum_{i=0}^{3}Y_{t-i}^{nom}}
\]

Do regresji wprowadzamy wartość opóźnioną o jeden kwartał, aby ograniczyć problem równoczesnego wpływu bieżących oszczędności na majątek.

### Dodatkowy wariant, który szczególnie polecam dla Polski

Z tej samej bazy pobrałbym również dane o aktywach płynnych.

| Kod | Instrument |
|---|---|
| F2 | Gotówka i depozyty |
| F3 | Dłużne papiery wartościowe |
| F5 | Udziały kapitałowe i jednostki funduszy |
| F6 | Systemy ubezpieczeniowe i emerytalne |

W szczególności policzyłbym:

\[
LIQUID_t=
100\frac{F2_t}{\sum_{i=0}^{3}Y_{t-i}^{nom}}
\]

To może być lepsza miara poduszki finansowej niż całkowity majątek finansowy netto. Można ją też później wykorzystać przy kalibracji Twojego modelu HANK.

---

## 2.8. CREDIT – dostępność kredytu

**Źródło:** [NBP – Sytuacja na rynku kredytowym](https://nbp.pl/system-finansowy/sytuacja-na-rynku-kredytowym/)

[Przykładowy raport za 4q26 – PDF](https://static.nbp.pl/dane/rynek-kredytowy/ASRK_IV_2026_Publikacja_PL.pdf)

Interesuje nas ankieta do przewodniczących komitetów kredytowych.

Wybrałbym dwa szeregi:

- zmiana kryteriów udzielania kredytów konsumpcyjnych,
- zmiana kryteriów udzielania kredytów mieszkaniowych.

Do pierwszego modelu wykorzystałbym kredyty konsumpcyjne.

NBP stosuje konwencję, w której dodatnie wartości procentu netto oznaczają łagodzenie kryteriów, a ujemne ich zaostrzanie. [static.nbp.pl](https://static.nbp.pl/dane/rynek-kredytowy/ASRK_IV_2026_Publikacja_PL.pdf?utm_source=chatgpt.com#page=17)

Dlatego proponuję odwrócić znak:

\[
CREDIT_t=-Kryteria^{NBP}_t
\]

Dzięki temu wyższa wartość oznacza trudniejszy dostęp do kredytu.

**Uwaga:** wykorzystujemy faktyczną zmianę kryteriów w minionym kwartale. Przykładowo raport z 4q26 opisuje zrealizowane zmiany w 3q26.

Nie udało mi się potwierdzić bezpośredniego linku do zbiorczego pliku historycznego XLSX ze względu na problem z dostępem do strony NBP. Dlatego potraktowałbym tę zmienną jako rozszerzenie modelu.

# 3. Jak przygotować plik z danymi?

Najlepiej przygotować jeden arkusz Excela z surowymi szeregami kwartalnymi. Wszystkie przekształcenia możemy później wykonać w Pythonie.

| Kolumna | Nazwa | Dane wejściowe | Jednostka |
|---|---|---|---|
| A | DATE | Data początku kwartału | YYYY-MM-DD |
| B | SR | Stopa oszczędności sa | % |
| C | INCOME | Nominalne dochody do dyspozycji | mln PLN |
| D | DEFLATOR | Deflator konsumpcji | 2020=100 |
| E | DEPOSIT | Oprocentowanie nowych depozytów | % |
| F | CPI | Inflacja | % r/r |
| G | UNEMP | Stopa bezrobocia sa | % |
| H | UNC | Oczekiwania dotyczące bezrobocia | pkt |
| I | ASSETS | Aktywa finansowe | mln PLN |
| J | LIABILITIES | Zobowiązania finansowe | mln PLN |
| K | LIQUID | Gotówka i depozyty | mln PLN |
| L | CREDIT | Kryteria udzielania kredytów konsumpcyjnych | procent netto NBP |
| M | SAV_NOW | Obecny moment na oszczędzanie | pkt |
| N | SAV_FUTURE | Możliwość oszczędzania w przyszłości | pkt |
| O | FIN_FUTURE | Przyszła sytuacja finansowa | pkt |
| P | ECON_FUTURE | Przyszła sytuacja gospodarcza | pkt |

Dane miesięczne agregujemy do kwartalnych średnią. W przypadku stanów aktywów i zobowiązań przyjmujemy stan na koniec kwartału.

# 4. Dlaczego ARDL estymowany OLS, a nie ECM?

Warto rozróżnić metodę estymacji od specyfikacji modelu. Zarówno ARDL, jak i jednorównaniowy ECM można estymować za pomocą OLS.

| Cecha | Statyczny OLS | Dynamiczny ARDL | ECM |
|---|---|---|---|
| Uwzględnienie inercji oszczędności | Nie | Tak | Tak |
| Uwzględnienie opóźnionych reakcji | Ograniczone | Tak | Tak |
| Modelowanie relacji długookresowej między zmiennymi I(1) | Ryzyko regresji pozornej | Wymaga weryfikacji | Tak, przy kointegracji |
| Prostota interpretacji | Wysoka | Wysoka | Średnia |
| Przydatność do naszej analizy | Średnia | **Bardzo wysoka** | Zależna od własności danych |

Większość naszych zmiennych jest już wyrażona jako stopy, dynamiki lub salda odpowiedzi ankietowych. Istnieje więc duża szansa, że po odpowiednich przekształceniach będą stacjonarne.

Największe wątpliwości dotyczą majątku do dochodów oraz samej stopy oszczędności.

### Kolejność postępowania

1. Testy stacjonarności ADF, KPSS i PP.
2. Analiza korelacji oraz VIF.
3. Estymacja dynamicznego modelu ARDL za pomocą OLS.
4. Dobór opóźnień na podstawie BIC i AIC.
5. Test Breuscha-Godfreya na autokorelację reszt.
6. Testy stabilności parametrów.
7. W przypadku niestacjonarności odpowiednich zmiennych – test kointegracji ARDL Bounds Test i ewentualne przejście do ECM.

ARDL można estymować metodą OLS, a jego reprezentację ECM wykorzystać do badania relacji długookresowej. [statsmodels 0.16.0 (+3288)](https://www.statsmodels.org/dev/tsa.html?utm_source=chatgpt.com)

# 5. Jakie modele konkretnie estymować?

Nie zaczynałbym od wszystkich zmiennych jednocześnie. Przy estymacji na okresie 2005–2019 mamy zaledwie 60 obserwacji kwartalnych przed uwzględnieniem opóźnień.

Przygotowałbym pięć specyfikacji.

| Zmienna | Model 1 | Model 2 | Model 3 | Model 4 | Model 5 |
|---|:---:|:---:|:---:|:---:|:---:|
| SR(-1) | ✓ | ✓ | ✓ | ✓ | ✓ |
| INC | ✓ | ✓ | ✓ | ✓ | ✓ |
| RIR | ✓ | ✓ | ✓ | ✓ | ✓ |
| CPI | | ✓ | ✓ | ✓ | ✓ |
| DUNEMP | | ✓ | ✓ | ✓ | ✓ |
| UNC | | | ✓ | ✓ | ✓ |
| WEALTH(-1) | | | | ✓ | |
| LIQUID(-1) | | | | | ✓ |
| CREDIT | | | | | ✓ |

**Jako model bazowy wybrałbym Model 3**, a modele 4 i 5 wykorzystał do sprawdzenia, czy uwzględnienie sytuacji majątkowej gospodarstw domowych zmienia wyniki.

# 6. Jak ostatecznie wyznaczyć zmianę skłonności do oszczędzania?

To najważniejszy element całej analizy.

### Krok 1. Estymacja parametrów do 4q19

Estymujemy model na danych sprzed pandemii.

### Krok 2. Dynamiczna prognoza warunkowa od 1q20

Wprowadzamy do modelu rzeczywiście zaobserwowane wartości dochodów, stóp procentowych, inflacji, bezrobocia itd., zachowując parametry sprzed pandemii.

W przypadku opóźnionej stopy oszczędności wykorzystujemy poprzednią wartość prognozowaną.

### Krok 3. Obliczenie fundamentalnej stopy oszczędności

\[
SR_t^{fund}=\hat{\alpha}+
\hat{\rho}SR_{t-1}^{fund}+
\hat{\beta}'X_t
\]

### Krok 4. Wyznaczenie luki

\[
\boxed{SAVING\ GAP_t=SR_t^{actual}-SR_t^{fund}}
\]

### Krok 5. Wygładzenie luki

\[
PROPENSITY_t=
\frac{1}{4}\sum_{i=0}^{3} SAVING\ GAP_{t-i}
\]

Czterokwartalna średnia ograniczy wpływ krótkookresowych wahań.

Dodatkowo wykonałbym drugą prognozę, rozpoczynając ją w 1q24 i przyjmując faktyczną stopę oszczędności z 4q23 jako warunek początkowy. Pozwoli to sprawdzić, czy wynik zależy od wyjątkowego przebiegu pandemii.

# 7. Jakie wykresy będą najważniejsze?

Docelowo przygotowałbym cztery podstawowe wykresy.

| Wykres | Prezentowane dane |
|---|---|
| **Fundamentalna stopa oszczędności** | Faktyczna i modelowa stopa oszczędności wraz z 95% przedziałem predykcji |
| **Zmiana skłonności do oszczędzania** | Luka stopy oszczędności i jej średnia czterokwartalna |
| **Dekompozycja stopy oszczędności** | Wkłady dochodów, stóp procentowych, inflacji, rynku pracy, majątku i komponentu niewyjaśnionego |
| **Weryfikacja behawioralna** | Luka stopy oszczędności na tle deklarowanej skłonności do oszczędzania z badań koniunktury konsumenckiej |

**Najważniejszy będzie trzeci wykres.** Pozwoli odpowiedzieć, jaka część wzrostu stopy oszczędności względem okresu przedpandemicznego wynika z poprawy dochodów, realnych stóp procentowych, niepewności i odbudowy majątku, a jaka pozostaje niewyjaśniona.

Jeżeli ten ostatni komponent będzie trwale dodatni, istotny statystycznie i odporny na zmianę specyfikacji modelu, uzyskamy mocną przesłankę przemawiającą za strukturalnym wzrostem skłonności Polaków do oszczędzania. Sama dodatnia reszta modelu jeszcze tego nie przesądza.
