W Twoich wynikach najbardziej interesująca jest wyraźna zmiana względnego znaczenia pracy i kapitału w procesie produkcji w Polsce po 2022. Do 2022 rosła oszacowana elastyczność PKB względem zatrudnienia, natomiast od tego momentu szybko rośnie elastyczność PKB względem kapitału, przy spadającej elastyczności względem pracy.

Zakładam, że KSR oznacza elastyczność produkcji względem kapitału, a równanie estymujesz na logarytmach poziomów, bez narzucania stałych korzyści skali.

### 1\. Zmiany parametrów funkcji produkcji

### Elastyczność PKB względem czynników produkcji w Polsce

Estymacja w ruchomym oknie 40 kwartałów

Elastyczność względem pracy

Elastyczność względem kapitału

| Okres | Praca (β) | Kapitał (α) | Relacja α/β |
| ----- | --------- | ----------- | ----------- |
| 4q13  | 1,05      | 0,55        | 0,52        |
| 2q16  | 0,51      | 0,65        | 1,28        |
| 4q19  | 1,74      | 0,51        | 0,29        |
| 2q22  | 2,21      | 0,38        | 0,17        |
| 4q23  | 0,89      | 0,77        | 0,86        |
| 4q24  | 0,86      | 0,79        | 0,91        |
| 2q26  | 0,70      | 0,81        | 1,16        |

Można wyróżnić trzy główne fazy.

### 2014–2016 – wzrost względnego znaczenia kapitału

W tym okresie elastyczność względem pracy spada, a względem kapitału rośnie. Potencjalnie można to wiązać z modernizacją gospodarki, inwestycjami infrastrukturalnymi oraz zwiększaniem technicznego uzbrojenia pracy.

### 2017–2022 – wzrost względnego znaczenia pracy

Elastyczność względem zatrudnienia rośnie z około 0,5 do ponad 2,2, podczas gdy elastyczność względem kapitału spada do 0,38.

Ekonomicznie można postawić hipotezę, że w tym okresie wzrost gospodarczy był silnie związany z dostępnością zasobów pracy, wspieraną m.in. przez:

* napływ pracowników zagranicznych,

* wzrost aktywności zawodowej,

* ekspansję sektora usług,

* relatywnie słabą aktywność inwestycyjną,

* wykorzystanie wcześniej zgromadzonego kapitału.

Sama estymacja nie pozwala jednak potwierdzić tych mechanizmów.

### 2023–2026 – ponowny wzrost względnego znaczenia kapitału

To najciekawszy okres z perspektywy bieżących zmian strukturalnych.

Elastyczność względem kapitału

### +114%

Zmiana od 2q22: 0,38 → 0,81

Elastyczność względem pracy

### −68%

Zmiana od 2q22: 2,21 → 0,70

Może to sugerować stopniowe przechodzenie polskiej gospodarki w kierunku modelu wzrostu, w którym większą rolę odgrywa akumulacja kapitału. Byłoby to spójne z rosnącymi kosztami pracy, ograniczoną dostępnością pracowników, niekorzystnymi trendami demograficznymi oraz bodźcami do automatyzacji procesów produkcyjnych.

### 2\. Powiązanie z wcześniejszymi danymi o produktywności

Z Twoich wcześniejszych danych oraz obecnej estymacji wynika, że od połowy 2022:

| Wskaźnik                                 | Kierunek zmiany |
| ---------------------------------------- | --------------- |
| Produktywność pracy (Y/L)                | ↑               |
| Produktywność kapitału (Y/K)             | ↓               |
| Techniczne uzbrojenie pracy (K/L)        | ↑               |
| Elastyczność produkcji względem kapitału | ↑               |
| Elastyczność produkcji względem pracy    | ↓               |

Taki zestaw zmian jest zgodny z hipotezą substytucji pracy kapitałem. Gospodarka staje się coraz bardziej kapitałochłonna, pracownicy dysponują większym zasobem kapitału i wytwarzają więcej, a oszacowana wrażliwość PKB na zwiększanie zasobu kapitału rośnie.

Co istotne, można również wyliczyć implikowaną krańcową produktywność obu czynników:

MP_K=\\alpha\\frac{Y}{K}MP_L=\\beta\\frac{Y}{L}

### Implikowana krańcowa produktywność czynników produkcji

2q22 = 100, obliczenia na podstawie obu dostarczonych zestawów danych

Kapitał

### 208,6

Praca

### 35,5

Wyniki warunkowe względem oszacowanych parametrów funkcji produkcji.

Przy dosłownej interpretacji parametrów oznaczałoby to, że krańcowa produktywność kapitału wzrosła ponad dwukrotnie, podczas gdy krańcowa produktywność pracy spadła o około 64%. Są to jednak na tyle duże zmiany, że bardziej skłaniają mnie do weryfikacji specyfikacji modelu niż do przyjęcia ich jako rzeczywistych zmian technologicznych.

### 3\. Istotny problem – bardzo duże rosnące korzyści skali

Największe zastrzeżenie do Twojej estymacji budzi suma parametrów przy pracy i kapitale:

\\gamma=\\alpha+\\beta

### Oszacowane korzyści skali

Suma oszacowanych elastyczności produkcji względem pracy i kapitału.

W 2q22 suma parametrów wynosiła aż 2,59, a obecnie wynosi 1,51.

Gdyby traktować te wyniki jako strukturalne parametry funkcji produkcji, oznaczałoby to, że jednoczesne zwiększenie zasobu pracy i kapitału o 1% prowadziłoby w 2022 do wzrostu PKB o około 2,6%. Na poziomie całej gospodarki jest to bardzo silne i mało realistyczne założenie o rosnących korzyściach skali.

Podejrzewam, że Twoje parametry w znacznym stopniu absorbują wpływ pominiętej TFP. Dodatkowo, jeżeli wykorzystujesz wygładzone szeregi kapitału, zatrudnienia i PKB, bardzo silna współliniowość zmiennych może powodować duże wahania parametrów w kolejnych oknach estymacji.

### 4\. Co zrobiłbym w dalszej analizie?

Przeprowadziłbym trzy dodatkowe estymacje rolowane:

* Z trendem czasowym – aby uwzględnić przynajmniej deterministyczny komponent wzrostu TFP.

* Z narzuconymi stałymi korzyściami skali – aby suma parametrów wynosiła 1.

* Na dynamikach logarytmicznych – aby ograniczyć ryzyko regresji pozornej wynikającej ze wspólnych trendów.

Dodatkowo sprawdziłbym przedziały ufności parametrów oraz współliniowość zmiennych w każdym oknie.

Jeżeli we wszystkich wariantach nadal będzie widoczny wzrost elastyczności względem kapitału po 2022, teza o zmianie strukturalnej zyska znacznie mocniejsze podstawy. Pamiętaj też, że parametry z 2q26 odnoszą się do całego dziesięcioletniego okna kończącego się w tym kwartale, a nie wyłącznie do technologii produkcji w 2026.

### 5\. Proponowana interpretacja do raportu ekonomicznego

> Wyniki rolowanej estymacji funkcji produkcji wskazują na stopniowy wzrost względnego znaczenia kapitału jako czynnika produkcji w polskiej gospodarce. Od 2022 rosnącej elastyczności PKB względem zasobu kapitału towarzyszy spadek jego elastyczności względem zatrudnienia. W połączeniu z rosnącą produktywnością pracy i zwiększającą się kapitałochłonnością gospodarki może to sugerować stopniowe przesuwanie się modelu wzrostu gospodarczego w kierunku większego wykorzystania kapitału. Proces ten byłby naturalną odpowiedzią na rosnące koszty pracy i niekorzystne trendy demograficzne, zwiększające bodźce do automatyzacji i modernizacji technologicznej. W dłuższym horyzoncie może to zwiększać znaczenie inwestycji dla utrzymania wysokiego tempa wzrostu gospodarczego.

Na obecnym etapie traktowałbym to jako obiecującą hipotezę badawczą, a nie rozstrzygający dowód zmiany modelu wzrostu polskiej gospodarki. Najważniejsza będzie jej odporność na uwzględnienie TFP i zmianę specyfikacji ekonometrycznej.
