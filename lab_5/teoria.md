# Lab 5 – SIFT: teoria i pełne opisy

Pełne opisy metod, legendy rysunków i wnioski do `Lab5.1_zadanie.ipynb` (zadania 1–3) i `Lab5.2_zadanie.ipynb` (zszywanie zdjęć). W notatnikach zostały krótkie wersje.

## Zadanie 1 – parametry detektora (`contrastThreshold`, `edgeThreshold`)

### Jak działają progi i funkcje

SIFT szuka ekstremów piramidy DoG w oknie 3×3×3 (położenie × skala), dopasowuje ich położenie z dokładnością podpikselową, a potem odsiewa kandydatów dwoma progami:
- **`contrastThreshold`** odrzuca punkty o małym kontraście. Punkt zostaje, gdy |DoG| w ekstremum (`KeyPoint.response`, jasność w skali 0–1) ≥ `contrastThreshold / nOctaveLayers`, czyli domyślnie 0.04 / 3. Większa wartość → **mniej** punktów.
- **`edgeThreshold`** (r) odrzuca punkty na krawędziach. Na krawędzi DoG zmienia się mocno w poprzek i słabo wzdłuż, więc położenie punktu wzdłuż krawędzi jest słabo określone, a punkty z różnych miejsc krawędzi mają prawie takie same deskryptory i źle się parują. Punkt odpada, gdy stosunek krzywizn głównych (wartości własnych hesjanu DoG) wynosi co najmniej r, tj. tr(H)²/det(H) ≥ (r + 1)²/r. Większa wartość → **więcej** punktów; przy r = 1 nie zostaje nic.

Oba progi tylko odsiewają gotowych kandydatów: nie przesuwają punktów i nie zmieniają ich rozmiaru, tylko decydują, *które* punkty zostają (sprawdzam to w badaniu 3). Rozmiar punktu (`KeyPoint.size`) to 2σ skali, w której znaleziono ekstremum. Punkt z kilkoma dominującymi orientacjami SIFT zwraca kilka razy (przy ustawieniach domyślnych `cells` ma 705 punktów w 546 miejscach) i liczby punktów poniżej obejmują te kopie.

- `wykryj` – `SIFT_create(**parametry).detect` (obraz BGR SIFT sam zamienia na szary).
- `badaj_sift` – jak `badaj_slic` z lab 3: każdy zestaw parametrów to osobny obrazek (maks. 3 w wierszu), punkty rysowane `drawKeypoints` z flagą `DRAW_RICH_KEYPOINTS` (średnica okręgu = rozmiar, promień = orientacja). Zielone są punkty wspólne z ustawieniami domyślnymi, purpurowe – punkty dodane przez łagodniejszy próg (na `cells` odpowiednio czerwone i ciemnozielone, bo jasnozielony słabo widać na tle komórek). Punktów odrzuconych przez ostrzejszy próg nie rysuję: ten próg daje podzbiór punktów domyślnych (badanie 3), więc odrzucone widać na panelu z wartością domyślną, a ich liczbę w tytule. W tytule liczba punktów (w nawiasie zmiana względem domyślnych) i mediana rozmiaru; przy zbliżeniu liczby dotyczą całego obrazu.
- `statystyki_sift` – liczba punktów w funkcji parametru i rozkład rozmiaru dla kilku wartości. Jeden przedział histogramu to jedna warstwa piramidy DoG (σ rośnie co 2^(1/3)).

### Dobór wartości parametrów

- **`contrastThreshold`** to próg na wartości DoG, czyli na kontraście (różnicy jasności), więc krok ×2 oznacza dwa razy większy wymagany kontrast; każdy krok zabiera mniej więcej połowę punktów lub więcej. Powyżej 0.08 krok to +0.04, bo wszystkie punkty znikają przy 3 × największe `response` (0.25 dla `cells`, 0.22 dla `lena`), więc 0.32 dałoby pusty panel. Poniżej 0.01 panel byłby nieczytelny (przy 0.005 `cells` ma 10 606 punktów); ten zakres pokazuje tylko wykres liczby punktów.
- **`edgeThreshold`** (r) to stosunek krzywizn głównych DoG. Krzywizna plamy jest w przybliżeniu odwrotnie proporcjonalna do kwadratu jej szerokości w danym kierunku, więc dla wydłużonej plamy r ≈ (długość / szerokość)². Tak jak `n_segments` w lab 3 (pole superpiksela ∝ 1/n, bok ∝ 1/√n), parametr jest kwadratem wielkości widocznej na obrazie: krok ×2 w r to ok. ×1.4 w wydłużeniu, a ×4 – plama dwa razy bardziej wydłużona. Wybrałem ×2 wokół domyślnej 10 (1.25, 2.5, 5, 10, 20, 40), bo cała zmiana zachodzi między r = 1 a ok. 20 i krok ×4 dałby w tym zakresie tylko 3 panele. Powyżej r ≈ 30 liczba punktów `cells` już się nie zmienia (748 także przy r = 10⁶, czyli bez testu krawędzi).

### Wnioski

- Oba progi tylko wybierają punkty spośród tych samych kandydatów: każdy zbiór jest podzbiorem zbioru przy łagodniejszym progu, a najmniejsze `response` przy ustawieniach domyślnych to dokładnie 0.04 / 3. Lokalizacja i rozmiar zmieniają się więc tylko przez to, które punkty zostają.
- **`contrastThreshold`** (większy → mniej punktów):
  - liczba punktów spada prawie wykładniczo: `cells` 2262 → 705 → 51, `lena` 2116 → 1112 → 26 (0.01 / 0.04 / 0.16). Poniżej 0.01 `cells` ma lawinowo więcej punktów (ponad 10 000 przy 0.005, `lena` ok. 2500), bo rozmyte zdjęcie komórek ma dużo słabych ekstremów szumu;
  - najpierw odpadają punkty w tle, na bladych jądrach i na fakturze kapelusza. Przy 0.12–0.16 zostają małe, ciemne jądra i brązowa komórka (`cells`) oraz oczy, ozdoba kapelusza, ciemne fragmenty pióra i brzeg ronda (`lena`);
  - rozmiar: na `cells` niski próg dokłada drobne punkty szumu (przy 0.01 ok. 30% punktów ma < 4 px), a wysoki zostawia głównie punkty ok. 20 px, czyli rozmiaru małych jąder (mediana 8.0 → 19.6 → 21.3 px dla 0.01 / 0.04 / 0.12). Na `lena` przeważają drobne punkty z pióra i włosów (mediana 2.5–2.6 px aż do 0.08), dopiero przy 0.12 rośnie udział większych (mediana 3.9 px).
- **`edgeThreshold`** (większy → więcej punktów):
  - liczba punktów rośnie i się nasyca: `cells` 41 → 705 → 748, `lena` 21 → 1112 → 1498 (r = 1.25 / 10 / 40). Przy domyślnym r = 10 test krawędzi odrzuca 6% punktów `cells` i 27% punktów `lena` (względem r = 100, gdzie jest ich 748 i 1529). `cells` nasyca się już przy r = 20 (743), `lena` rośnie jeszcze między 20 a 40 (1398 → 1498);
  - odrzucane punkty leżą na krawędziach: pionowa listwa i łuk w tle, brzegi ronda, pasma włosów (`lena`), wydłużone jądra (`cells`). Przy r = 1.25 zostają tylko najbardziej okrągłe plamy: 41 punktów `cells` (brązowa komórka i okrągłe ciemne jądra) i 21 punktów `lena` (pojedyncze punkty, m.in. w oczach);
  - rozkład rozmiaru prawie się nie zmienia (mediana `cells` 20.6 → 19.3 px, `lena` 2.5–2.6 px dla r = 2.5 → 40).
- Wpływ zależy od obrazu. `cells` to głównie okrągłe plamy podobnej wielkości, więc liczbę punktów ustala `contrastThreshold`, a test krawędzi prawie ich nie rusza (najsilniejsze punkty, przy 0.16, przechodzą go już przy r = 5). `lena` ma dużo krawędzi i drobnej tekstury, więc test krawędzi przy r = 5 odrzuca ok. połowę punktów przy każdym kontraście.

## Zadanie 2 – stabilność i niezmienniczość

### Metoda i funkcje

Sprawdzam dwie rzeczy:
- **ekwiwariancję detektora** – punkty powinny przekształcać się razem z obrazem: punkt oryginału po przekształceniu M ma położenie M·p, rozmiar × skala i orientację obróconą o kąt obrotu;
- **niezmienniczość deskryptora** – para odpowiadających sobie punktów powinna mieć (prawie) taki sam wektor cech.

Przekształcenie jest znane, więc punktów nie paruję deskryptorami (to zadanie 3), tylko geometrią: rzutuję punkty oryginału przez M i szukam ich na obrazie przekształconym. Punkt jest **powtórzony**, gdy na obrazie przekształconym jest punkt odległy od rzutu o mniej niż `EPS` = 0.5 × rozmiar (czyli wewnątrz rysowanego okręgu), o rozmiarze różniącym się mniej niż o jedną warstwę piramidy (2^(1/3)). Spośród kilku takich (kopie punktu o innych orientacjach) wybieram ten o orientacji najbliższej oczekiwanej. Próg `EPS` leży w pustej przerwie rozkładu błędu położenia (badanie 2).

Trzy szczegóły:
- obraz przekształcony ma ten sam kadr co oryginał (`warpAffine` z M wokół środka obrazu, interpolacja dwusześcienna): to, co wypada poza kadr, jest ucinane (przy skali 2 zostaje środkowa ćwiartka oryginału), a puste miejsca są czarne (przy skali 0.5 – 75% kadru). Pomniejszenie nie ma filtra antyaliasingowego (`cells` przy skali 0.5 to dokładnie co drugi piksel), ale rozmycie Gaussa σ = 0.5–1 przed nim prawie nie zmienia wyniku (`lena` 20% → 22%, `cells` 81% → 78–81% powtórzonych punktów);
- porównuję tylko punkty z części wspólnej obu obrazów, leżące dalej od jej brzegu niż wynosi ich rozmiar, bo czarne marginesy po przesunięciu, obrocie i pomniejszeniu tworzą sztuczne krawędzie;
- OpenCV podwaja obraz przed detekcją i podaje współrzędne przesunięte o 0.25 px w każdej osi (`POPRAWKA`). Bez tej poprawki przy obrocie o 90° punkty `lena` leżą ok. 0.5 px od swoich rzutów zamiast 0 px.

Funkcje:
- `przeksztalc` – jak `rotate`, ale zwraca też macierz M, pozwala przesunąć obraz i zachowuje kształt obrazu niekwadratowego (`lena` ma 512×514 px).
- `porownaj` – SIFT z ustawieniami domyślnymi na obu obrazach, rzut punktów, część wspólna, pary oraz błędy położenia i orientacji i odległości deskryptorów.
- `pokaz_stabilnosc` – jak `badaj_sift`: oryginał i każdy obraz przekształcony z punktami; zielone – pary, purpurowe – punkty bez pary. Zbliżenie na obrazie przekształconym pokazuje ten sam fragment oryginału (przesuwa się razem z obrazem).

Przekształcenia wybrałem ręcznie (`przeksztalcenia`): przesunięcia o 1 px i o 1/4 szerokości obrazu (`cells` 307 px, `lena` 128 px), obroty o 45° i 90°, skale 0.5 i 2 oraz obrót o 45° ze skalą 0.9 z przykładu wyżej. Obrót o 90° to samo przestawienie pikseli, a 45° wymaga interpolacji.

### Badania

**Badanie 1: punkty na przekształconych obrazach** – zielone: pary (rzut punktu oryginału i punkt wykryty; przy dobrej zgodności okręgi i promienie orientacji się pokrywają), purpurowe: punkty bez pary, czyli rzut zgubionego punktu oryginału albo punkt nowy. Szary okrąg to zielony i purpurowy w tym samym miejscu: przy parze pojawiła się nowa kopia punktu o innej orientacji. `cells` w zbliżeniu 500×500 px wokół środka (punktu stałego obrotu i skali), a przy przesunięciu zbliżenie przesuwa się razem z obrazem, więc zawsze pokazuje ten sam fragment oryginału; liczby w tytułach dotyczą całej części wspólnej.

**Badanie 2: liczby** – dla każdego przekształcenia: punkty oryginału w części wspólnej, odsetek powtórzonych, punkty nowe, mediany błędu położenia i orientacji par, odsetek par z błędem orientacji > 10°, mediany odległości deskryptorów pary i do najbliższego deskryptora punktu z innego miejsca (spoza okręgu rzutu) oraz odsetek par, w których deskryptor pary jest bliżej niż każdy inny. Na lewym wykresie pary mają błąd < 0.3 × rozmiar, a inne punkty zwykle > 0.9 × rozmiar; między 0.3 a 0.9 leży 17 z 4037 punktów `cells` i 8 z 7023 punktów `lena`, więc `EPS` = 0.5 leży w przerwie.

**Badanie 3: deskryptor typowej pary** – obrót o 45°, para o medianowej odległości deskryptorów spośród par o rozmiarze ≥ 10 px (mniejsze punkty są na zbliżeniu nieczytelne). Po lewej otoczenie punktu w oryginale i po obrocie, po prawej 128 składowych deskryptora pary i najbliższego deskryptora punktu z innego miejsca.

**Badanie 4: przesunięcie o całe piksele** – wyjaśnia, dlaczego przesunięcie o 1 px i obrót o 90°, które tylko przestawiają piksele, nie dają 100% powtórzonych punktów. W piramidzie SIFT każda oktawa powstaje z poprzedniej przez wzięcie co drugiego piksela, więc oktawa o działa na obrazie próbkowanym co 2^o px; oktawa −1 to obraz podwojony przed detekcją (krok 0.5 px). Numer oktawy punktu odczytuję z młodszego bajtu `KeyPoint.octave` (funkcja `oktawa`). Przesunięcie o d px nie zmienia próbkowania tych oktaw, których krok dzieli d. W pozostałych oktawa widzi inne piksele, więc zmieniają się wartości DoG, a z nimi punkty. Sprawdzam d = 1, 2 i 4 px. W tabeli wiersz to przesunięcie, kolumna to oktawa z krokiem próbkowania, a komórka to odsetek punktów tej oktawy, które się powtórzyły (w nawiasie liczba punktów w oktawie). Jeśli to wyjaśnienie jest dobre, oktawy, których krok dzieli d, powinny mieć ok. 100%, a spadek powinien przesuwać się o jedną kolumnę w prawo przy każdym podwojeniu d. W wysokich oktawach jest od kilku do kilkudziesięciu punktów, więc tamte procenty są niepewne (np. 67% dla `cells` w oktawie 4 przy d = 4 to 16 z 24 punktów).

### Czy pary to te same punkty – sprawdzenie reguły parowania

Policzone poza notatnikiem, tą samą regułą co w `porownaj`, dla wszystkich przekształceń razem.

Punkt SIFT nie ma identyfikatora: położenie, rozmiar i orientacja są wyliczane z wartości pikseli (położenie z paraboli dopasowanej do ekstremum DoG, orientacja ze szczytu histogramu gradientów). Błąd dokładnie 0 jest więc możliwy tylko przy identycznych pikselach: na `lena` po przesunięciu i obrocie o 90° ma go 2811 z 5346 par. Przy obrocie o 45° i zmianie skali `warpAffine` interpoluje piksele, wartości DoG lekko się zmieniają i ten sam punkt wychodzi przesunięty o ułamek piksela. Wymaganie błędu 0 mierzyłoby interpolację, a nie stabilność detektora (obrót o 45° dałby 0% par).

Że pary z błędem to te same punkty, a nie nowe punkty obok, sprawdzają trzy testy:

1. **Pary przypadkowe.** Rzuty punktów oryginału przesuwam o 30–50 px w złe miejsce (4 różne przesunięcia) i paruję tą samą regułą. „Parę” znajduje wtedy 3–9% punktów `cells` i 0.3–3% punktów `lena`, wobec 79–91% i 64–100% (skala 0.5: 20%) przy prawdziwym rzucie. Tyle wynosi szansa, że w miejscu zgubionego punktu przypadkiem leży inny punkt o podobnym rozmiarze.
2. **Deskryptor i orientacja**, których reguła parowania nie używa (orientacja służy tylko do wyboru, gdy kandydatów jest kilku):

   | mediana | prawdziwe pary | pary przypadkowe |
   |---|---|---|
   | odległość deskryptorów | `cells` 47, `lena` 0 | `cells` 496, `lena` 515 |
   | błąd orientacji | `cells` 0.9°, `lena` 0.0° | `cells` 47°, `lena` 67° |

   Przy losowej orientacji mediana błędu wynosiłaby 90°. Pary z jednym kandydatem mają błąd orientacji 0.8° i 0.0°, więc wybór spośród kandydatów nie zaniża tego błędu.
3. **Deskryptor a błąd położenia** – mediana odległości deskryptorów prawdziwych par w zależności od błędu położenia:

   | błąd położenia (× rozmiar) | < 0.001 | 0.001–0.01 | 0.01–0.03 | 0.03–0.1 | 0.1–0.3 | 0.3–0.5 |
   |---|---|---|---|---|---|---|
   | `cells` | 26 | 35 | 55 | 72 | 141 | 268 (8 par) |
   | `lena` | 0 | 46 | 57 | 68 | 114 | 190 (7 par) |

   Odległość rośnie z błędem płynnie, bez skoku, i nawet przy błędzie 0.1–0.3 × rozmiar jest kilka razy mniejsza niż dla par przypadkowych (~500). Niepewne są tylko pary z przerwy 0.3–0.5 na lewym wykresie badania 2: 15 z 8803.

Błąd położenia liczę względem rozmiaru, bo punkt o rozmiarze 20 px opisuje otoczenie o promieniu ok. 10 px i przesunięcie o 0.2 px prawie go nie zmienia, a dla punktu o rozmiarze 2 px przesunięcie o 1 px to już inne miejsce.

### Wnioski

- **O stabilności i niezmienniczości świadczy to, że** punkt wykryty na obrazie przekształconym leży w miejscu rzutu punktu oryginału, ma rozmiar przemnożony przez skalę i orientację obróconą o kąt obrotu (zielone okręgi się pokrywają), a jego deskryptor jest prawie taki sam jak w oryginale. O ich braku świadczą punkty bez pary (zgubione i nowe), błędna orientacja i duża odległość deskryptorów pary.
- **Ekwiwariancja** punktów, które się powtórzyły, jest bardzo dobra: mediana błędu położenia ≤ 0.28 px, orientacji ≤ 2.6°. Przy przesunięciach i obrocie o 90° punkty `lena` trafiają w rzut dokładnie (0.00 px, 0.0°).
- **Powtarzalność** zależy od przekształcenia:
  - obrót o 45° – 82% na `cells` i 80% na `lena`; wymaga interpolacji, więc zmienia próbkowanie wszystkich oktaw;
  - przesunięcia i obrót o 90° to tylko przestawienie pikseli, a dają 88–100%, nie zawsze 100%. Powodem jest piramida: każda oktawa bierze co drugi piksel poprzedniej, więc przesunięcie zmienia próbkowanie oktaw, których krok (2^o px) nie dzieli przesunięcia. W badaniu 4 oktawy z niezmienionym próbkowaniem powtarzają się w 98–100%, a pierwsza oktawa ze zmienionym w 76–93%. Liczy się więc nie wielkość przesunięcia, tylko jego podzielność: `lena` przesunięta o 128 px = 2⁷ px nie zmienia próbkowania żadnej oktawy z punktami i powtarza 100% punktów, a `cells` przesunięta o 307 px (liczba nieparzysta) zachowuje się jak przy 1 px (88% wobec 91%). `cells` traci tu więcej niż `lena` (88–91% wobec 93–100%), bo wszystkie jej punkty leżą w oktawach ≥ 0, a większość punktów `lena` w oktawie −1;
  - skala – `cells` 81% przy 0.5 i 88% przy 2, a `lena` przy 0.5 tylko 20%: większość jej punktów ma 2–4 px (zadanie 1), więc po pomniejszeniu spada poniżej najmniejszej skali detektora (ok. 1.8 px). Przy powiększeniu 2× jest odwrotnie: 633 nowe, głównie drobne punkty na szczegółach, które w oryginale były poniżej tej skali. Niezmienniczość skali działa więc tylko w zakresie skal obecnych na obu obrazach; obrót o 45° ze skalą 0.9 daje `lena` już tylko 64%.
- **Niezmienniczość deskryptora:** mediana odległości deskryptorów pary to 0–79, a do najbliższego deskryptora z innego miejsca 302–333, i w 85–99% par deskryptor pary jest bliżej niż każdy inny. Wyjątek to pary ze źle wyznaczoną orientacją (0–13% par z błędem > 10°): deskryptor liczony jest w układzie orientacji punktu, więc ich odległość (mediana 426 / 481) jest taka jak dla różnych punktów.

## Zadanie 3a – parowanie i filtracja po odległości

### Metoda i funkcje

- Punkty i deskryptory: SIFT z ustawieniami domyślnymi – `coke` ma 116 punktów, `table` 295.
- Matcher: `cv2.BFMatcher` z normą L2 – porównuje każdy deskryptor z każdym; przy 295 × 116 deskryptorach przyspieszenie FLANN nie jest potrzebne.
- Tak jak w 3b `table` jest *query*, a `coke` *train*, więc każdy z 295 punktów `table` dostaje parę w `coke` – także punkty tła, które nie mają tam odpowiednika. Używam `knnMatch` z k = 2: pierwszy sąsiad to dokładnie wynik `match`, drugi przyda się w badaniu 3.
- Filtracja po dystansie: zostają pary o odległości deskryptorów (`DMatch.distance`) mniejszej niż próg.

Żeby policzyć poprawne pary, potrzebuję odniesienia. Wyznaczam je tak jak w 3b: homografia `H_ref` z `coke` do `table` (`findHomography`, RANSAC) z par przechodzących test stosunku 0.8 Lowe'a [1]. Para jest **poprawna**, gdy punkt `table` leży bliżej niż `BLAD_MAX` = 5 px od rzutu swojej pary z `coke`. Odniesienie prawie nie zależy od progu stosunku: homografie z progów 0.6–0.8 dają 27–28 poprawnych par.

Funkcje:
- `rysuj_pary` – `drawMatches` dla par z maski: błędne purpurowe, na nich poprawne zielone;
- `pokaz_pary` – jak `badaj_sift`: każdy filtr na osobnym panelu, w tytule liczba par i poprawnych;
- `alfa_blending` – `coke` przekształcony przez homografię i zmieszany z `table` (opis w 3b), tu do sprawdzenia odniesienia.

### Badania

**Sprawdzenie odniesienia** – po lewej `coke` przekształcony przez `H_ref` i zmieszany z `table` (`alfa_blending`, alfa 0.5; logo obu puszek się pokrywa), po prawej błąd rzutu wszystkich 295 par. 25 par ma błąd < 3 px, trzy 3–5 px (na logo), a następna 7.9 px, więc próg 5 px leży w przerwie; przy progu 3 lub 8 px poprawnych byłoby 25 lub 29.

**Badanie 1: przedziały odległości** – na każdym panelu tylko pary z jednego przedziału odległości deskryptorów: < 150, 150–200, 200–250, 250–300, 300–400 i ≥ 400. Próg t zostawia pary ze wszystkich przedziałów poniżej t, więc panel pokazuje, co dokłada podniesienie progu o jeden krok. Przy progach narastających wyższe panele zawierały też wszystkie pary z niższych i przy 300–400 parach linie zasłaniały się nawzajem.

**Badanie 3: test stosunku zamiast progu bezwzględnego** – para zostaje, gdy jej odległość jest mniejsza niż r × odległość do drugiego najbliższego deskryptora `coke` (Lowe [1]). Panele: r = 0.6 i 0.8 (wartość z pracy Lowe'a). Na wykresie oba filtry: każdy punkt krzywej to inny próg, opisane punkty to progi z paneli.

### Wnioski

- **Zmiana progu odległości** to wybór między liczbą a jakością par: bez filtracji poprawnych jest 28 z 295 par (9%), przy progu 300 – 25 z 71 (35%), 200 – 10 z 14 (71%), 150 – 4 z 4 (100%). Każdy kolejny przedział dokłada więcej błędnych par: < 150 – 4 poprawne z 4, 150–200 – 6 z 10, 200–250 – 9 z 22, 250–300 – 6 z 35, 300–400 – 3 ze 139, ≥ 400 – żadnej z 85. Wysoki próg dokłada więc prawie same błędne pary, a niski odrzuca większość poprawnych. Punkty tła `table` (ludzie, trawa, obrus) dostają pary prawie tylko z odległością ≥ 300 (50 z 52 par tła), ale nawet tam większość par zaczyna się na puszce (174 z 224) – to punkty połączone z innym miejscem logo.
- **Błędne pary** to punkty tła (ludzie, trawa, obrus), które w `coke` nie mają odpowiednika, a mimo to dostają najbliższego sąsiada, oraz punkty puszki połączone z innym miejscem logo – litery i białe łuki się powtarzają, więc ich deskryptory są podobne.
- **Żaden próg nie oddziela par poprawnych od błędnych**, bo rozkłady odległości się nakładają: poprawne 66–370 (mediana 218), błędne 154–500 (mediana 379). Bez błędnych par zostają tylko 4 z 28 poprawnych, a zachowanie wszystkich 28 wymaga progu 370, przy którym poprawne to 20% zachowanych.
- **Wartość progu zależy od pary obrazów**: w zadaniu 2 (ten sam obraz po przekształceniu) mediana odległości pary to 0–79, tu 218, bo to inne zdjęcie innej puszki – inne oświetlenie, odblaski i rozdzielczość. Odległość do błędnego deskryptora jest w obu przypadkach podobna (ok. 300–380).
- **Test stosunku filtruje lepiej**, bo porównuje odległość z drugim kandydatem dla tego samego punktu, a nie ze stałą: przy 0.6 zostaje 12 par, wszystkie poprawne (próg odległości bez błędów zachowuje 4), przy 0.8 – 22 poprawne z 32 (69%), wobec 10 z 14 (71%) przy progu 200. Ostatnie 6 poprawnych par ma jednak stosunek 0.82–0.98 – drugi kandydat jest prawie tak samo bliski – więc żaden filtr nie zachowa ich bez dziesiątek błędnych par; dlatego w 3b potrzebny jest jeszcze RANSAC.

## Zadanie 3b – homografia i RANSAC

### Metoda i funkcje

- Transformacja: homografia (`cv2.findHomography`) – przód puszki jest w przybliżeniu płaski, a zdjęcia różnią się skalą i perspektywą.
- Wariant końcowy: pary z 3a po teście stosunku 0.8 (najlepszy filtr z 3a) i RANSAC z domyślnym progiem 3 px; `warpPerspective` przekształca `coke` do geometrii `table`. To ta sama homografia, która w 3a była odniesieniem `H_ref`.
- Poprawność pokazuję **alfa blendingiem**, a nie naklejeniem. Naklejony `coke` (alfa 1) zasłoniłby `table` pod spodem i nie byłoby widać, czy obrazy się pokrywają; przy mieszaniu z wagami widać oba, a źle dopasowane miejsca rozdwajają się. Mieszam tylko w obszarze `coke` po przekształceniu: tam piksel to alfa × `coke` + (1 – alfa) × `table`, a poza nim zostaje sam `table`. `addWeighted` na całym kadrze przyciemniłby resztę `table` o (1 – alfa), bo `warpPerspective` wypełnia ją czernią. Obszar `coke` to obraz z jedynek przekształcony tą samą homografią; na brzegu ma wartości między 0 a 1, tak jak `coke` jest tam przyciemniony interpolacją z czarnym tłem, więc brzeg wychodzi gładki.
- Punkty przekształcane **dobrze** to pary, w których rzut punktu `coke` leży bliżej niż próg RANSAC (3 px) od jego pary w `table` – czyli inliery RANSAC.
- Warianty w badaniach oceniam **odchyleniem ramki**: największym przesunięciem narożnika ramki puszki z `coke` (prostokąt wokół pikseli innych niż białe tło) względem jego położenia z odniesienia. Błąd na samych parach się nie nadaje, bo pary leżą tylko na logo, a zła homografia może trafiać logo i przekrzywiać resztę puszki (badania 2 i 5, próg 10 px).

Funkcje:
- `homografia` – cały proces (SIFT → `knnMatch` → filtracja → `findHomography`) z parametrami jako argumentami; wartości domyślne to wariant końcowy, więc w badaniach zmieniam po jednym;
- `rysuj_wynik` – `table` z ramką puszki po przekształceniu (żółta), ramką z odniesienia (biała przerywana) i końcami par: zielone – przekształcone dobrze, purpurowe – pozostałe;
- `pokaz_homografie` – jak `badaj_sift`: każdy wariant na osobnym panelu.

### Badania

**Badanie 1: znaleziona transformacja** – `coke` przekształcony do geometrii `table` obok `table` z ramką puszki oraz zbliżenie na puszkę: kółka to punkty `table`, krzyżyki – rzuty ich par z `coke`, purpurowe linie łączą pary przekształcone źle.

**Badanie 2: alfa blending** – `alfa_blending` z alfą 0.25, 0.5 i 0.75, w zbliżeniu na obszar `coke` (ten sam wycinek we wszystkich panelach). Górny wiersz to wariant końcowy. Dolny to dla porównania homografia z RANSAC z progiem 10 px z badania 5: ma jedną błędną parę wśród dobrze przekształconych i odchylenie ramki 54 px, więc pokazuje, jak na blendingu wygląda błąd. Alfy 0 i 1 pomijam, bo widać na nich tylko jeden obraz (1 to naklejenie).

**Badanie 5: RANSAC** – RANSAC losuje 4 pary (minimum dla homografii), wyznacza z nich homografię i liczy pary, których rzut wypada bliżej niż próg; po najwyżej `maxIters` losowaniach (domyślnie 2000) wybiera homografię zgodną z największą liczbą par i dopasowuje ją do nich wszystkich. Porównuję najmniejsze kwadraty na wszystkich parach (`metoda=0`), progi 1 i 10 px oraz pary bez filtracji przy 100 000 losowań. Pod rysunkiem: jak często losowanie trafia 4 poprawne pary.

### Wnioski

- **Transformacja jest poprawna**: ramka puszki z `coke` po przekształceniu obejmuje puszkę na stole, a na alfa blendingu logo obu puszek się pokrywa. Dobrze przekształconych jest 20 z 32 par – wszystkie leżą na logo i wszystkie są poprawne wg kryterium z 3a; z pozostałych 12 par 10 jest błędnych, a 2 poprawne mają błąd 3–5 px.
- **Alfa blending** (badanie 2): w wariancie końcowym litery logo pokrywają się przy każdej alfie, a rozdwajają się tylko wieczko, dno i boki puszki – puszka z `coke` po przekształceniu jest niższa i węższa niż puszka na stole. To nie błąd homografii: to inna puszka (bez znaczka „160 calories”), sfotografowana z góry, a homografia dopasowuje tylko płaszczyznę logo, na której leżą pary; puszka jest walcem, nie płaszczyzną. Przy złej homografii (54 px) rozdwaja się także górna część logo, a cała puszka z `coke` jest przekrzywiona. Rozdwojenie widać wyraźnie przy alfie 0.5 i 0.75; przy 0.25 `coke` jest tylko bladym cieniem i błąd łatwo przeoczyć. Porównanie alf pokazuje też, który kontur należy do którego obrazu: kontury `coke` wzmacniają się ze wzrostem alfy (przy 0.75 wyraźne jest wewnętrzne, niższe wieczko).
- **Filtracja** jest konieczna przy domyślnych ustawieniach RANSAC. Bez niej poprawnych jest 9% par, więc 4 poprawne trafiają się średnio raz na ok. 12 300 losowań, a szansa na to w 2000 losowaniach wynosi 15%; RANSAC wybiera wtedy homografię zgodną z 9 parami, w tym jedną błędną, i ramka odchyla się o 847 px. Test stosunku 0.8 podnosi odsetek poprawnych do 69% – 4 poprawne pary średnio co 4 losowania. Próg odległości też działa (250: 4 px), ale przy 400 RANSAC przyjmuje 2 błędne pary i ramka odchyla się o 51 px.
- **Jedna błędna para wśród dobrze przekształconych psuje wynik**: wszystkie pary leżą na logo, czyli na małym fragmencie puszki, więc homografia dopasowana także do błędnej pary nadal trafia w logo, ale przekrzywia resztę ramki. Warianty bez błędnych par mają odchylenie 4–9 px, a z jedną lub dwiema – ponad 50 px.
- **Liczba punktów kluczowych** prawie nie wpływa na wynik z filtracją: przy ct od 0.005 do 0.12 `table` ma od 1383 do 149 punktów, a poprawnych par jest stale 20–22 i ramka odchyla się o 4–9 px. Punkty dodane przy niskim progu dają same pary błędne (73 zamiast 32 par przy tej samej liczbie poprawnych), które odrzucają filtr i RANSAC. Za mało punktów psuje wynik: przy ct = 0.16 zostają 3 pary – za mało na homografię. Bez filtracji odsetek poprawnych par to 2–16% i RANSAC zawodzi przy każdym progu.
- **RANSAC** oddziela pary poprawne od błędnych. Najmniejsze kwadraty na tych samych 32 parach (10 błędnych) dają bezużyteczną homografię (1673 px), bo każda błędna para ciągnie wynik. Próg RANSAC musi być większy niż błąd par poprawnych (inna puszka i walec zamiast płaszczyzny – do 5 px w 3a), ale mniejszy niż błąd par błędnych: 1 px zostawia 16 zamiast 20 par (wynik nadal dobry, 7 px), a 10 px przyjmuje błędną parę (54 px). Bez filtracji RANSAC też znajduje poprawną homografię (26 par, 6 px), ale potrzebuje 100 000 losowań zamiast 2000 – filtracja przede wszystkim zmniejsza liczbę potrzebnych losowań.

## Lab 5.2 – zszywanie zdjęć

### Zdjęcia

- Scena to mata na biurku z nadrukiem ulic i domków: statyczna i płaska, czyli spełnia oba warunki podane przez prowadzącego. Homografia (macierz 3×3, 8 stopni swobody) dokładnie opisuje związek dwóch zdjęć tylko w dwóch przypadkach [2]: gdy scena jest płaska – przy dowolnym ruchu kamery – albo gdy kamera tylko obraca się wokół środka obiektywu – przy dowolnej scenie. Zadanie każe przesuwać i oddalać kamerę, więc potrzebna jest scena płaska. W pokoju przesunięcie kamery dałoby paralaksę: bliskie przedmioty przesuwają się bardziej niż dalekie, żadna homografia nie dopasowałaby całego kadru, a na zszytym obrazie część przedmiotów by się rozdwoiła.
- `base` i pięć zdjęć; wartości zmierzone z homografii w badaniu 1 (przesunięcie środka kadru w szerokościach `base`, obrót i skala w środku kadru, część wspólna jako ułamek kadru `base`):

  | zdjęcie | co pokazuje | przesunięcie | obrót | skala | część wspólna |
  |---|---|---|---|---|---|
  | `offset_1` | przesunięcie w lewo | 0.35 | 0° | 1.00 | 68% |
  | `offset_2` | przesunięcie w lewo (≈ 1/2) | 0.56 | 1° | 1.04 | 48% |
  | `offset_3` | przesunięcie w lewo (≈ 3/4) | 0.71 | 0° | 1.05 | 33% |
  | `offset_4` | obrót | 0.10 | 41° | 0.97 | 87% |
  | `offset_5` | oddalenie | 0.12 | 2° | 1.58 | cały `base` |

- Zdjęcia nie są łatwe, choć wszystkie pary się łączą: mata ma powtarzalny wzór (jednakowe domki, drzewka, pasy jezdni), więc po teście stosunku poprawnych jest tylko 23–62% par.
- Skala `offset_5` zawiera też różnicę rozdzielczości: zdjęcia zostały zmniejszone przy przesyłaniu do 1015–1177 px szerokości, a `offset_5` ma 1131 px wobec 1015 px `base`, więc jego kadr obejmuje 1.76 raza szerszy fragment maty.
- `offset_4` i `offset_5` pokazują też przedmioty poza płaszczyzną maty: klawiaturę, mysz, krawędź biurka i to, co jest pod nim. Leżą poza częścią wspólną z `base`, więc nie wpływają na homografię, ale na zszytym obrazie są przekształcone tak, jakby leżały na macie.
- Telefon skierowany w dół źle zgaduje orientację, więc `base` i `offset_1` zapisały się w pionie, a `offset_3` w pionie ze znacznikiem obrotu w EXIF. Wszystkie trzy są obrócone na stałe w pikselach, zgodnie z `offset_2` (obrót względem `base` 0–2°).

### Metoda i funkcje

- Proces z 3b bez zmian: SIFT z ustawieniami domyślnymi, `BFMatcher` L2 z `knnMatch` (k = 2), test stosunku 0.8 i `findHomography` z RANSAC (próg 3 px, 2000 losowań). `base` jest *query*, a `offset_i` *train* – jak `table` i `coke` w 3b – więc homografia przenosi `offset_i` do geometrii `base`. **Dobrze przekształcone** są pary, których rzut wypada bliżej niż 3 px od pary (inliery RANSAC).
- **Płótno**: narożniki `base` i `offset_i` po przekształceniu wyznaczają prostokąt, który mieści oba obrazy; przesunięcie T przenosi jego lewy górny narożnik do (0, 0). `warpPerspective` przenosi `base` przez T, a `offset_i` przez T·H, więc oba mieszczą się w całości (wymóg zadania). Zła homografia z badania 4 potrafi rzucić narożnik kilka tysięcy pikseli dalej, dlatego prostokąt ograniczam do pięciokrotności `base`.
- **Alfa blending** zamiast naklejenia, z tego samego powodu co w 3b. Każdy obraz ma na płótnie swój obszar: obraz z jedynek przekształcony tak samo jak on – m_b dla `base`, m_o dla `offset_i`. Piksel płótna to b·(1 – α·m_o) + o·(α·m_b + 1 – m_b), gdzie b i o to obrazy po przekształceniu (na brzegach przyciemnione tak jak ich obszary). W części wspólnej daje to α × `offset_i` + (1 – α) × `base`, tam, gdzie jest tylko jeden obraz – ten obraz, a poza oboma – czerń. To uogólnienie `alfa_blending` z 3a, gdzie `table` pokrywał całe płótno (m_b = 1).
- **Jakość** oceniam na trzech poziomach, bo każda miara widzi inną część kadru:
  1. **błąd na dobrze przekształconych parach** – dokładność tam, gdzie są pary. Pary skupiają się na kilku obiektach (kratka okien żółtego domu, wieża), więc ta miara nic nie mówi o reszcie kadru;
  2. **w części wspólnej – alfa blending i przesunięcie resztkowe**: przesunięcie między `base` a przekształconym `offset_i` w oknie 200 × 200 px zmierzone korelacją fazową (`cv2.phaseCorrelate` na obrazach w skali szarości, z oknem Hanninga). Nie korzysta z par, więc mierzy błąd dopasowania w dowolnym miejscu części wspólnej. Okna są dwa: przy parach (wokół mediany dobrze przekształconych punktów) i najdalej od par – okno w całości w części wspólnej, ze środkiem najdalej od dobrze przekształconego punktu (erozja obszaru części wspólnej kwadratem okna i transformata odległości od punktów). Rozmycie gaussowskie σ = 1.5 lub 3 przed korelacją – żeby usunąć fakturę materiału, wyraźną na `base`, a wygładzoną przez telefon na pozostałych zdjęciach – zmienia wynik najwyżej o 0.9 px, więc liczę bez rozmycia;
  3. **poza częścią wspólną** w `base` nie ma z czym porównać, więc sprawdzam zgodność z homografią złożoną przez trzecie zdjęcie: H(pośredni → `base`) · H(`offset_i` → pośredni), wyznaczoną z innych par. Pośrednim jest `offset_5`, który obejmuje `base` i prawie całe pozostałe zdjęcia, a dla samego `offset_5` – `offset_4`. To nie jest prawda absolutna: obie homografie są oszacowaniami, a różnica rzutów pokazuje, na ile się nie zgadzają – co najmniej jedna myli się o połowę tej różnicy.
- **Badanie 4**: para jest **poprawna** według reguły z 3a – błąd < 5 px względem homografii z pełnego `offset_3`. Próg leży w przerwie rozkładu: 71 par ma błąd poniżej 5 px (70 poniżej 3.2 px), a następna 8.3 px. **Błąd wyniku** to mediana odległości na parach odniesienia – 70 dobrze przekształconych parach pełnego zdjęcia, z rzeczywistymi położeniami w obu obrazach – także tych z odciętego pasa, więc mierzy też ekstrapolację. **Porażka** to błędna para wśród dobrze przekształconych; jak w 3b, jedna wystarcza, żeby zepsuć homografię. Szansa, że w 2000 losowaniach choć raz trafią się 4 poprawne pary, to 1 – (1 – w⁴)²⁰⁰⁰, gdzie w to odsetek poprawnych par.

Funkcje:
- `dopasuj` – cały proces z 3b (SIFT → `knnMatch` → test stosunku → `findHomography`) dla pary zdjęć; `szer` przycina zdjęcie (badanie 4), `maxIters` to liczba losowań RANSAC;
- `geometria` – część wspólna oraz przesunięcie, skala i obrót w środku kadru (z pochodnej homografii w tym punkcie);
- `zszyj` – płótno z alfa blendingiem;
- `okna` – dwa zbliżenia z badania 2;
- `przesuniecie_resztkowe` – korelacja fazowa w oknie;
- `rysuj_zszycie` – płótno z ramkami obu obrazów, dobrze przekształconymi punktami i oknami.

### Badania

**Badanie 1: zszyte pary** – każda para na płótnie z alfą 0.5: biała przerywana ramka – `base`, żółta – `offset_i` po przekształceniu, zielone punkty – dobrze przekształcone pary, kwadraty – okna z badania 2 (czerwony – przy parach, błękitny – najdalej od par). Ostatni panel – kadry wszystkich zdjęć w geometrii `base`. W tabeli: przesunięcie środka kadru, obrót, skala, część wspólna, pary po teście stosunku, dobrze przekształcone, mediana i maksimum ich błędu oraz rozmiar płótna.

**Badanie 2: alfa blending** – dla każdej pary okno przy parach z alfą 0.5 i okno najdalej od par z alfą 0.25, 0.5 i 0.75, w tytułach przesunięcie resztkowe. Przy parach błąd jest najmniejszy, więc wystarcza jedna alfa; rozdwojenie może się pojawić dopiero z dala od par i tam porównuję alfy. Alfy 0 i 1 pomijam jak w 3b.

**Badanie 3: sprawdzenie przez trzecie zdjęcie** – mapa odległości rzutów każdego piksela `offset_i` przez homografię wprost i złożoną (kolor i poziomice 2, 5, 10, 20, 50 px) na płótnie z badania 1. W tytułach: największa różnica w części wspólnej, jej mediana i największa różnica w całym kadrze.

**Badanie 4: granica części wspólnej** – `offset_3` (najmniejsza część wspólna, 33%) przycinam z prawej, czyli od strony `base`, co 20 px, aż część wspólna zniknie, i powtarzam cały proces, łącznie z SIFT na przyciętym zdjęciu – jak dla zdjęcia zrobionego z większym przesunięciem. Tabela i wykresy: pary poprawne i błędne, szansa trafienia 4 poprawnych, dobrze przekształcone (w tym błędne) i błąd wyniku przy 2000 i 100 000 losowaniach. Rysunki: ostatnie udane przycięcie przy 2000 losowaniach, pierwsze nieudane, to samo przy 100 000 losowaniach i ostatnie bez błędnych par przy 100 000.

### Wnioski

- **Czy każdą parę udało się połączyć? Tak, wszystkie pięć.** Dobrze przekształconych jest 70–381 par (23–62% par po teście stosunku), mediana ich błędu to 0.36–0.66 px, a maksimum nie przekracza progu RANSAC (3 px). Przy parach krawędzie na alfa blendingu są pojedyncze, a przesunięcie resztkowe wynosi 0.1–0.4 px. Łączy się też `offset_3` z 33% części wspólnej, obrót o 41° (`offset_4`) i oddalenie (`offset_5`): SIFT jest niezmienniczy względem obrotu i skali (zadanie 2), a scena jest płaska, więc homografia jest właściwym modelem.
- **Kiedy metoda zawodzi** (badanie 4): przy domyślnych 2000 losowaniach poniżej ok. 16% części wspólnej, czyli przy przesunięciu o ok. 0.85 szerokości kadru. Liczba błędnych par po teście stosunku prawie nie zależy od części wspólnej (ok. 210–260 przy przycinaniu `offset_3`; przy `offset_4` z 87% części wspólnej poza dobrze przekształconymi zostaje 234 par), a poprawnych ubywa razem z nią, więc ich odsetek spada: przy 17.9% części wspólnej to 12% par (szansa trafienia 4 poprawnych w 2000 losowaniach – 36%), przy 15.8% – 10% (17%). Przy 15.8% RANSAC wybiera homografię zgodną z 10 parami, w tym jedną błędną, i obraz się wykrzywia (błąd 24 px), a przy mniejszej części wspólnej – homografię z samych błędnych par (błąd rzędu kilkuset px). OpenCV losuje z ustalonym ziarnem, więc wynik jest powtarzalny, ale szansa 17–36% oznacza, że granica nie jest ostra – przy innych losowaniach mogłaby wypaść o przycięcie wcześniej lub później. To ten sam mechanizm co w 3b bez filtracji.
- **Więcej losowań przesuwa granicę, ale nie dowolnie daleko.** Przy 100 000 losowań RANSAC znajduje homografię bez błędnych par jeszcze przy 9.5% części wspólnej (12 poprawnych par). Jest ona jednak niedokładna – błąd 7–15 px – bo pary leżą w wąskim pasie, a reszta kadru to ekstrapolacja; na rysunku rozdwaja się czerwony dom przy lewym brzegu `base`. Przy 7.4% 100 000 losowań nie trafia 4 poprawnych par z 11, a od 5.3% poprawnych par (najwyżej 6) jest mniej niż błędnych par zgodnych z przypadkową homografią (7–9) – wtedy nie pomoże żadna liczba losowań.
- **Jaka była jakość dopasowania i na jakiej podstawie?** Bardzo dobra przy parach, gorsza z dala od nich:
  - błąd na dobrze przekształconych parach (mediana 0.4–0.7 px) opisuje tylko miejsca, w których są pary, a te skupiają się na kilku obiektach;
  - przesunięcie resztkowe w części wspólnej wynosi przy parach 0.1–0.4 px, w miejscu najdalej od par 0.4–1.8 px, a przy `offset_2` 5.0 px. Tam na alfa blendingu brzeg trawnika wyraźnie się rozdwaja – widać to przy każdej alfie, a przy 0.5 oba kontury są równie mocne. Pary `offset_2` leżą głównie na żółtym domu przy górnym brzegu `base`, a okno – 285 px od nich, w lewym dolnym rogu: homografia z par skupionych w jednym miejscu jest pewna tylko w ich pobliżu;
  - poza częścią wspólną homografia wprost i złożona przez trzecie zdjęcie zgadzają się do 5 px przy `offset_4` i `offset_5` (duża część wspólna), a przy przesuniętych `offset_1`–`3` różnią się na dalekim brzegu o 14, 26 i 39 px – im mniejsza część wspólna, tym mniej pewna daleka część kadru. W części wspólnej różnica sięga 2–12 px (mediana 0.4–1.8 px). Nie wiadomo z góry, która homografia jest lepsza: w najgorszym miejscu części wspólnej `offset_2` złożona daje na alfa blendingu pojedynczą krawędź, a wyznaczona wprost – rozdwojoną; przy `offset_1` i `offset_3` jest odwrotnie.

## Literatura

[1] D. G. Lowe, *Distinctive Image Features from Scale-Invariant Keypoints*, International Journal of Computer Vision 60(2), 2004.

[2] R. Hartley, A. Zisserman, *Multiple View Geometry in Computer Vision*, 2nd ed., Cambridge University Press, 2004.
