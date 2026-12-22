# install.packages(c("eurostat", "dplyr", "tidyr", "writexl"))

library(eurostat)
library(dplyr)
library(tidyr)
library(writexl)


# ============================================================
# 1. Państwa UE
# ============================================================

kraje_ue <- c(
  "AT", "BE", "BG", "HR", "CY", "CZ", "DK",
  "EE", "FI", "FR", "DE", "EL", "HU", "IE",
  "IT", "LV", "LT", "LU", "MT", "NL", "PL",
  "PT", "RO", "SK", "SI", "ES", "SE"
)


# ============================================================
# 2. Pobranie oszczędności brutto całej gospodarki
# ============================================================

oszczednosci <- get_eurostat(
  "nasa_10_nf_tr",
  filters = list(
    sector = "S1",
    na_item = "B8G",
    unit = "CP_MEUR"
  ),
  time_format = "raw"
)


oszczednosci <- oszczednosci %>%
  filter(geo %in% kraje_ue) %>%
  transmute(
    kraj = geo,
    rok = as.integer(TIME_PERIOD),
    oszczednosci = values
  ) %>%
  distinct()


# ============================================================
# 3. Pobranie PKB, konsumpcji i inwestycji
# ============================================================

pkb <- get_eurostat(
  "nama_10_gdp",
  filters = list(
    na_item = c("B1GQ", "P3", "P51G", "P5G"),
    unit = "CP_MEUR"
  ),
  time_format = "raw"
)


pkb <- pkb %>%
  filter(geo %in% kraje_ue) %>%
  select(geo, TIME_PERIOD, na_item, values) %>%
  pivot_wider(
    names_from = na_item,
    values_from = values
  ) %>%
  transmute(
    kraj = geo,
    rok = as.integer(TIME_PERIOD),
    PKB = B1GQ,
    konsumpcja = P3,
    inwestycje = P51G,
    akumulacja = P5G
  )


# ============================================================
# 4. Połączenie danych
# ============================================================

dane <- pkb %>%
  left_join(
    oszczednosci,
    by = c("kraj", "rok")
  ) %>%
  arrange(kraj, rok)


# ============================================================
# 5. Obliczenie stóp oszczędności i inwestycji
# ============================================================

dane <- dane %>%
  mutate(
    SR_national = 100 * oszczednosci / PKB,
    SR_domestic = 100 * (PKB - konsumpcja) / PKB,
    IR = 100 * inwestycje / PKB,
    IR_total = 100 * akumulacja / PKB,
    gap = SR_national - IR_total
  )


# ============================================================
# 6. Sprawdzenie wyników dla Polski
# ============================================================

dane %>%
  filter(kraj == "PL") %>%
  select(rok, SR_national, SR_domestic, IR, IR_total, gap) %>%
  print(n = 50)


# ============================================================
# 7. Eksport do Excela
# ============================================================

write_xlsx(
  dane,
  "Oszczednosci_inwestycje_UE.xlsx"
)



Czy oszczędności Polaków mogą sfinansować kolejną dekadę wzrostu gospodarczego?



Moim zdaniem w Polsce po pandemii mogło dojść do **strukturalnej zmiany zachowań gospodarstw domowych, związanej zarówno ze wzrostem zamożności społeczeństwa, jak i zmianą postrzegania bezpieczeństwa finansowego**. Co więcej, część tych zmian może mieć charakter długoterminowy, nawet jeżeli niepewność gospodarcza i geopolityczna się obniży.

Rozważyłbym kilka hipotez, które potencjalnie tłumaczą to zjawisko.

# 1. Polska przekroczyła pewien próg zamożności

**Moim zdaniem jest to jedna z najważniejszych i najbardziej niedocenianych hipotez.**

Wraz ze wzrostem dochodów gospodarstwa domowe zaspokajają coraz większą część swoich podstawowych potrzeb konsumpcyjnych. Kolejne przyrosty dochodów mogą być w coraz większym stopniu przeznaczane na akumulację majątku.

Zależność między dochodami a konsumpcją może być nieliniowa.

Przykładowo:

| Miesięczny dochód GD | Konsumpcja | Oszczędności | Stopa oszczędności |
|---:|---:|---:|---:|
| 5 000 zł | 4 900 zł | 100 zł | 2% |
| 7 000 zł | 6 650 zł | 350 zł | 5% |
| 9 000 zł | 8 100 zł | 900 zł | 10% |
| 12 000 zł | 10 200 zł | 1 800 zł | 15% |
| 15 000 zł | 12 000 zł | 3 000 zł | 20% |

*Przykład ilustracyjny.*

W Polsce w ostatnich latach nastąpił bardzo silny wzrost realnych dochodów. Według badania budżetów gospodarstw domowych GUS w 2024 dochód rozporządzalny na osobę wzrósł realnie o **14,1%**, a w 2025 o kolejne **6,7%**, przy wzroście realnych wydatków w 2025 o 3,6%. [stat.gov.pl](https://stat.gov.pl/files/gfx/portalinformacyjny/pl/defaultaktualnosci/5486/9/23/1/budzety_gospodarstw_domowych_2024.pdf?utm_source=chatgpt.com#page=32)

Łącznie oznacza to wzrost realnych dochodów o blisko **22% w ciągu dwóch lat**.

Możliwe więc, że Polska weszła w nową fazę konwergencji gospodarczej, w której coraz większa część społeczeństwa może regularnie akumulować majątek finansowy.

### Co to oznacza dla naszego modelu?

Dotychczas proponowaliśmy uwzględnienie dynamiki realnych dochodów. Dodałbym również **poziom realnych dochodów per capita oraz jego nieliniową zależność ze stopą oszczędności**.

To pozwoliłoby zbadać, czy wraz ze wzrostem zamożności zmienia się krańcowa skłonność do konsumpcji. Przy wykorzystaniu poziomów dochodu konieczna będzie jednak dodatkowa weryfikacja stacjonarności i ewentualnej kointegracji.

# 2. Zmiana postrzegania ryzyka po serii kryzysów

W ciągu zaledwie kilku lat polskie gospodarstwa domowe doświadczyły szeregu wyjątkowo silnych szoków.

- Pandemii i administracyjnego zamknięcia części gospodarki.
- Wybuchu wojny w Ukrainie.
- Kryzysu energetycznego.
- Dwucyfrowej inflacji.
- Gwałtownego wzrostu rat kredytowych.
- Wzrostu niepewności geopolitycznej.

Takie doświadczenia mogą trwale zmienić subiektywną ocenę prawdopodobieństwa wystąpienia kolejnych kryzysów.

W ekonomii behawioralnej funkcjonuje pojęcie **experience effects** – wpływu osobistych doświadczeń na podejmowane w przyszłości decyzje ekonomiczne.

Gospodarstwo domowe, które przed pandemią uważało utratę dochodów za bardzo mało prawdopodobną, może obecnie przypisywać temu zdarzeniu większe prawdopodobieństwo, nawet przy identycznej sytuacji na rynku pracy.

Oznaczałoby to, że przy takim samym bezrobociu, wzroście PKB, dochodach i inflacji gospodarstwa domowe chcą oszczędzać więcej niż wcześniej.

**To jeden z mechanizmów, który rzeczywiście mógłby odpowiadać za wzrost autonomicznej skłonności do oszczędzania.**

# 3. Zwiększenie docelowej poduszki finansowej

To rozwinięcie poprzedniej hipotezy, ale z bardzo konkretnymi konsekwencjami makroekonomicznymi.

Przed pandemią gospodarstwa domowe mogły uważać za wystarczające posiadanie oszczędności odpowiadających trzymiesięcznym wydatkom. Obecnie mogą dążyć do zabezpieczenia się na sześć lub dziewięć miesięcy.

Przykładowo:

|  | Przed pandemią | Po pandemii |
|---|---:|---:|
| Miesięczne wydatki | 5 000 zł | 8 000 zł |
| Pożądany okres zabezpieczenia | 3 miesiące | 6 miesięcy |
| Docelowe oszczędności | 15 000 zł | 48 000 zł |
| Dodatkowe potrzebne oszczędności | | **33 000 zł** |

*Przykład ilustracyjny.*

Co ciekawe, NBP już w listopadowej projekcji z 2024 wskazywał na budowanie przez gospodarstwa domowe większych niż wcześniej buforów finansowych. [static.nbp.pl](https://static.nbp.pl/dane/projekcja-inflacji/necmod_listopad_2024.pdf?utm_source=chatgpt.com#page=13)

Warto tutaj rozróżnić trzy mechanizmy:

| Mechanizm | Charakter wpływu na stopę oszczędności |
|---|---|
| Odbudowa utraconych oszczędności | Przejściowy |
| Zwiększenie docelowej poduszki finansowej | Średniookresowy, potencjalnie wieloletni |
| Trwały wzrost preferencji przyszłej konsumpcji | Długookresowy |

Co istotne, nawet trwałe zwiększenie docelowego majątku nie musi oznaczać trwałego wzrostu stopy oszczędności. Po osiągnięciu nowego celu tempo akumulacji majątku może się obniżyć.

# 4. Inflacja zniszczyła część realnego majątku finansowego

Wysoka inflacja z lat 2022–2023 szczególnie silnie oddziaływała na gospodarstwa domowe, które zgromadziły oszczędności w gotówce i nisko oprocentowanych depozytach.

Można sobie wyobrazić gospodarstwo, które posiadało przed szokiem inflacyjnym 100 tys. zł oszczędności.

Przy skumulowanym wzroście cen o 40% potrzebuje już 140 tys. zł, aby zachować wcześniejszą siłę nabywczą majątku, pomijając dochody odsetkowe.

Co więcej, jeżeli w tym samym czasie wzrosły jego dochody i standard życia, docelowa wartość oszczędności może być jeszcze wyższa.

Powstają więc dwa efekty:

- odbudowa realnej wartości zgromadzonego majątku,
- dostosowanie majątku do wyższego poziomu dochodów i wydatków.

To może tłumaczyć, dlaczego odbudowa stopy oszczędności nastąpiła przede wszystkim od 2023, po okresie bardzo niskich oszczędności w 2022. [Makrognosis](https://makrognosis.robomacro.com/data/poland/household-gross-saving-rate?utm_source=chatgpt.com)

# 5. Rosnąca świadomość emerytalna Polaków

To potencjalnie jeden z najbardziej trwałych czynników.

Wraz ze starzeniem się społeczeństwa i rosnącą świadomością przyszłej sytuacji systemu emerytalnego coraz więcej gospodarstw domowych może uznawać samodzielne gromadzenie kapitału za konieczność.

Widać już pewne sygnały potwierdzające tę hipotezę.

Według badania BIG InfoMonitor odsetek osób posiadających oszczędności, które odkładają pieniądze z myślą o emeryturze, systematycznie rośnie.

| Rok | Oszczędzający na emeryturę |
|---|---:|
| 2023 | 14% |
| 2024 | 17% |
| 2025 | 18% |
| 2026 | **21%** | :chatgpt-content-reference{index="3"}


Jeszcze ciekawsze są wyniki badania Banku Millennium „Finanse Polaków 2026”.

| Cel oszczędzania | 2025 | 2026 | Zmiana |
|---|---:|---:|---:|
| Na czarną godzinę | 64% | 55% | −9 pp |
| Nieprzewidziane wydatki | 51% | 51% | 0 pp |
| Wakacje | 41% | 35% | −6 pp |
| Emerytura i przyszłość | 23% | 29% | **+6 pp** | :chatgpt-content-reference{index="4"}


**Może to sugerować stopniową zmianę charakteru oszczędzania w Polsce – od zabezpieczenia przed bieżącymi ryzykami w kierunku długoterminowej akumulacji majątku.**

Byłby to szczególnie istotny wniosek w kontekście rozwoju krajowego rynku kapitałowego.

# 6. Zmiana struktury demograficznej

Warto również rozważyć hipotezę cyklu życia (*Life Cycle Hypothesis*).

W uproszczeniu:

- młode gospodarstwa domowe zaciągają kredyty i finansują wyposażenie mieszkań,
- gospodarstwa w wieku średnim osiągają relatywnie wysokie dochody i akumulują majątek,
- gospodarstwa emeryckie mogą stopniowo wykorzystywać zgromadzone oszczędności.

Polskie pokolenie wyżu demograficznego z przełomu lat 70. i 80. znajduje się obecnie w wieku około 40–50 lat.

Może to oznaczać jednoczesne wystąpienie kilku zjawisk:

- zbliżania się do szczytu dochodów w cyklu życia,
- zakończenia części największych wydatków związanych z wyposażeniem mieszkania,
- stopniowej spłaty kredytów hipotecznych,
- wzrostu zainteresowania zabezpieczeniem emerytalnym.

Możliwe więc, że **Polska znajduje się w demograficznym okresie sprzyjającym akumulacji kapitału finansowego przez gospodarstwa domowe**.

Efekt ten może się odwrócić w kolejnych dekadach wraz z przechodzeniem tych roczników na emeryturę. Jego siłę należałoby zweryfikować na danych mikroekonomicznych.

# 7. Zmiana struktury dochodów i ich rozkładu

Agregatowa stopa oszczędności może wzrosnąć nawet wtedy, gdy żadna grupa gospodarstw domowych nie zmieni indywidualnej skłonności do oszczędzania.

Wystarczy, że większa część dochodów przypadnie gospodarstwom, które tradycyjnie oszczędzają więcej.

Przykładowo:

| Grupa | Stopa oszczędności | Udział w dochodach przed zmianą | Udział po zmianie |
|---|---:|---:|---:|
| Niskie dochody | 0% | 30% | 20% |
| Średnie dochody | 8% | 50% | 50% |
| Wysokie dochody | 25% | 20% | 30% |
| **Łączna stopa oszczędności** | | **9,0%** | **11,5%** |

*Przykład ilustracyjny.*

W badaniu NBP z 2024 zwiększenie oszczędności deklarowało:

- **6%** gospodarstw z dochodami do 4 tys. zł,
- **12%** gospodarstw z dochodami 4–10 tys. zł,
- **22%** gospodarstw z dochodami powyżej 10 tys. zł. [static.nbp.pl](https://static.nbp.pl/dane/projekcja-inflacji/necmod_listopad_2024.pdf?utm_source=chatgpt.com#page=13)

Warto więc sprawdzić, czy wzrosły również udziały w dochodach gospodarstw domowych takich kategorii jak:

- dochody z własności,
- odsetki,
- dywidendy,
- dochody z działalności gospodarczej.

Każda z nich może charakteryzować się inną krańcową skłonnością do konsumpcji.

# 8. Zmiana kultury oszczędzania i rozwój rynku finansowego

Po pandemii dodatkowym czynnikiem mogło być upowszechnienie się produktów oszczędnościowych oraz inwestycyjnych.

- PPK i automatyczny zapis.
- Rosnąca popularność detalicznych obligacji skarbowych.
- IKE i IKZE.
- Rozwój aplikacji inwestycyjnych.
- Łatwiejszy dostęp do funduszy inwestycyjnych i ETF.
- Upowszechnienie automatycznych mechanizmów regularnego oszczędzania.
- Rosnąca dostępność edukacji finansowej.

Według raportu PKO BP dotyczącego potrzeb inwestycyjnych Polaków w latach 2023–2025 odsetek badanych korzystających z IKE i IKZE wzrósł o 9 pp, a z funduszy inwestycyjnych z 3% do 9%. [pkobp.pl](https://www.pkobp.pl/api/public/a5aca185-8025-4adf-bc44-5b8e0779ca30.pdf?content-disposition=filename%3DRaport_-_Potrzeby_inwestycyjne_Polak%C3%B3w_oraz_potencja%C5%82_OKI.pdf\&utm_source=chatgpt.com#page=65)

Ekonomia behawioralna wskazuje na znaczenie automatyzacji i tworzenia nawyków. Gospodarstwo, które zaczęło regularnie odkładać pieniądze w okresie wysokich stóp procentowych, może kontynuować ten zwyczaj również po spadku oprocentowania.

Oczywiście trzeba odróżnić powstawanie nowych oszczędności od przesuwania istniejącego majątku pomiędzy instrumentami finansowymi.

# 9. Pogorszenie dostępności mieszkań

Potencjalnie istotny jest również kanał mieszkaniowy.

Jeżeli ceny mieszkań rosną szybciej niż dochody, gospodarstwa planujące zakup nieruchomości muszą zgromadzić większy wkład własny.

|  | Przykład 1 | Przykład 2 |
|---|---:|---:|
| Cena mieszkania | 400 tys. zł | 800 tys. zł |
| Wymagany wkład własny | 20% | 20% |
| Potrzebne oszczędności | 80 tys. zł | 160 tys. zł |

Jednocześnie pogorszenie zdolności kredytowej może skłaniać do zgromadzenia jeszcze większego wkładu własnego.

Wpływ tego kanału jest jednak niejednoznaczny. Część gospodarstw może całkowicie zrezygnować z planów zakupu mieszkania i zwiększyć konsumpcję.

# 10. Utrwalenie nawyków konsumpcyjnych po szoku inflacyjnym

To jeszcze jedna hipoteza, którą uważam za interesującą.

W okresie wysokiej inflacji gospodarstwa domowe mogły nauczyć się funkcjonować przy niższym poziomie realnych wydatków poprzez:

- większą wrażliwość na ceny,
- zmianę miejsc dokonywania zakupów,
- wybieranie tańszych substytutów,
- ograniczenie zakupów impulsywnych,
- wydłużenie okresu użytkowania dóbr trwałych.

Po odbudowie realnych dochodów część tych nawyków mogła pozostać.

W efekcie gospodarstwa domowe mogą osiągać zbliżony poziom użyteczności przy relatywnie niższych wydatkach, a dodatkowy dochód przeznaczać na oszczędności.

W modelach makroekonomicznych można byłoby to częściowo uchwycić poprzez mechanizm *habit formation*, czyli inercji nawyków konsumpcyjnych.

---

# 11. Które czynniki są moim zdaniem najważniejsze?

Moja subiektywna ocena przed przeprowadzeniem estymacji wyglądałaby następująco.

| Czynnik | Potencjalna siła wpływu | Trwałość |
|---|---|---|
| Wzrost zamożności społeczeństwa | Bardzo wysoka | Długookresowa |
| Silny wzrost realnych dochodów w 2024–2025 | Bardzo wysoka | Przejściowa |
| Zwiększenie docelowej poduszki finansowej | Wysoka | Średniookresowa |
| Odbudowa majątku po inflacji | Wysoka | Przejściowa |
| Zmiana percepcji ryzyka | Wysoka | Potencjalnie długookresowa |
| Wzrost realnych stóp procentowych | Wysoka | Cykliczna |
| Rosnąca świadomość emerytalna | Średnia | Długookresowa |
| Struktura demograficzna | Średnia | Wieloletnia |
| Rozwój rynku finansowego | Średnia | Długookresowa |
| Zmiana struktury dochodów | Średnia | Zależna od źródła dochodów |
| Dostępność mieszkań | Umiarkowana | Średniookresowa |
| Utrwalenie nawyków konsumpcyjnych | Trudna do oceny | Potencjalnie długookresowa |

# 12. Jak rozszerzyłbym naszą analizę ekonometryczną?

Po estymacji podstawowego modelu ARDL sprawdziłbym, czy niewyjaśniony wzrost stopy oszczędności można przypisać zmianom strukturalnym.

| Hipoteza | Dodatkowa zmienna do modelu |
|---|---|
| Wzrost zamożności | Logarytm realnych dochodów per capita |
| Nieliniowość dochodowa | Kwadrat logarytmu realnych dochodów per capita |
| Odbudowa poduszki finansowej | Realna wartość depozytów względem konsumpcji |
| Zwiększenie awersji do ryzyka | Zmienność inflacji i dochodów z ostatnich 12–20 kwartałów |
| Pamięć kryzysów | Wygasający wskaźnik skumulowanych szoków gospodarczych |
| Demografia | Udział osób w wieku 40–59 lat w populacji dorosłych |
| Dochody kapitałowe | Udział dochodów z własności w dochodach GD |
| Zabezpieczenie emerytalne | Partycypacja w PPK, IKE i IKZE |
| Rynek mieszkaniowy | Relacja cen mieszkań do dochodów |
| Zmiana preferencji | Zmienny w czasie wyraz wolny – filtr Kalmana |

Szczególnie ciekawa byłaby analiza, czy gospodarstwa domowe reagują obecnie na wzrost dochodów inaczej niż przed pandemią. Można to zbadać przez dodanie interakcji:

\[
SR_t=\alpha+\beta INC_t+\gamma D_t+
\delta(D_t\times INC_t)+\theta'X_t+\varepsilon_t
\]

gdzie \(D_t\) przyjmuje wartość 1 od 2024.

- Dodatnie \(\gamma\) może wskazywać na przesunięcie bazowej stopy oszczędności.
- Dodatnie \(\delta\) może wskazywać na silniejszą reakcję oszczędności na wzrost dochodów.

Ze względu na krótką próbę po 2023 wynik traktowałbym jako wstępny.

---

## 13. Szersza teza makroekonomiczna dla Polski

W kontekście Twoich wcześniejszych analiz produktywności kapitału i rosnącego zapotrzebowania polskiej gospodarki na inwestycje widzę tutaj bardzo ciekawą, spójną historię ekonomiczną.

**Polska gospodarka może wchodzić w etap rozwoju, w którym jednocześnie rośnie zapotrzebowanie na kapitał oraz zdolność gospodarstw domowych do jego dostarczania.**

Z jednej strony:

- maleją zasoby pracy,
- wyczerpują się dotychczasowe przewagi kosztowe,
- rośnie potrzeba automatyzacji i robotyzacji,
- utrzymanie wysokiego wzrostu PKB wymaga większych inwestycji.

Z drugiej strony:

- rośnie zamożność gospodarstw domowych,
- zwiększa się ich zdolność do oszczędzania,
- rośnie potrzeba zabezpieczenia emerytalnego,
- zwiększa się potencjalna podaż krajowego kapitału finansowego.

W takim ujęciu wyższa stopa oszczędności może krótkookresowo ograniczać konsumpcję, a jednocześnie stwarzać warunki do zwiększenia potencjału wzrostowego gospodarki w dłuższym okresie. Kluczowe pozostaje to, w jakim stopniu dodatkowe oszczędności zostaną wykorzystane do finansowania produktywnych inwestycji krajowych, a w jakim do finansowania deficytu publicznego lub akumulacji aktywów zagranicznych.

**Najciekawszą hipotezą badawczą byłoby więc sprawdzenie, czy Polska przechodzi od modelu konwergencji opartego w dużej mierze na wzroście konsumpcji do modelu, w którym coraz większą rolę odgrywa akumulacja krajowego kapitału.**
