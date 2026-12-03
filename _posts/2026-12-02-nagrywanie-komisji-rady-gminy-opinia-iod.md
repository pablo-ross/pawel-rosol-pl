---
title: "Czy rada gminy powinna publikować nagrania z komisji? Opinia IOD po sesji w Dopiewie"
date: 2026-12-02T18:00:00.00Z
categories:
  - Jednostki samorządu terytorialnego
tags:
  - Jednostki samorządu terytorialnego
  - Jawność i informacja publiczna
  - Anonimizacja i pseudonimizacja
  - Administrator danych
  - Dane szczególnej kategorii
  - RODO
  - Automatyzacja
description: "Rada Gminy Dopiewo nie uwzględniła petycji o nagrywanie i publikowanie posiedzeń komisji. Jako IOD oceniam, co prawo pozwala, kto odpowiadałby za źle zanonimizowane nagranie, co powiedzieli radni na sesji i dlaczego pełne stenogramy są lepszym pierwszym krokiem. Na końcu opisuję, jak zrobiłem transkrypcję sesji lokalnie, bez wysyłania nagrania do chmury."
legal: true
legal_status_date: 2026-12-02
faq:
  - question: "Czy gmina musi nagrywać posiedzenia komisji rady gminy?"
    answer: "Nie. Obowiązek transmisji i utrwalania obrazu i dźwięku z art. 20 ust. 1b ustawy o samorządzie gminnym dotyczy obrad rady gminy, czyli sesji. Dla komisji art. 19 ustawy o dostępie do informacji publicznej przewiduje protokół albo stenogram, a zamiast nich pełne nagranie obrad. Nagrywanie i publikowanie nagrań z komisji jest więc wyborem rady, a szczegółowe zasady może określić statut gminy."
  - question: "Czy do nagrywania komisji rady potrzebna jest zgoda mieszkańców, którzy zabierają głos?"
    answer: "Nie. Według poradnika UODO o transmisji i nagrywaniu obrad organów JST przetwarzanie danych wszystkich uczestników obrad nie wymaga zgody, bo podstawą jest art. 6 ust. 1 lit. e RODO. Brak wymogu zgody nie zwalnia jednak z reszty RODO: z minimalizacji danych, z anonimizacji danych osób prywatnych przy publikacji i z określenia okresu przechowywania nagrań."
  - question: "Kto odpowiada, jeśli w opublikowanym nagraniu z komisji zostaną dane o zdrowiu mieszkańca?"
    answer: "Wobec mieszkańca odpowiada gmina. Rada gminy nie ma osobowości prawnej, więc roszczenie o odszkodowanie i zadośćuczynienie z art. 82 RODO (z odesłaniem do Kodeksu cywilnego w art. 92 ustawy o ochronie danych osobowych) i z art. 24 i 448 k.c. kieruje się do gminy, która odpowiada za winę swojego organu (art. 416 k.c.). Prezes UODO może nałożyć na gminę karę do 100 000 zł (art. 102 ust. 1 u.o.d.o.). Pracownik, który przeoczył fragment, nie odpowiada wobec mieszkańca (art. 120 § 1 k.p.), a wobec gminy najwyżej do trzykrotności miesięcznego wynagrodzenia (art. 119 k.p.)."
  - question: "Czy transkrypcję posiedzenia można przygotować automatycznie bez wysyłania nagrania do chmury?"
    answer: "Tak. Model Whisper w implementacji faster-whisper działa na zwykłym komputerze, także bez karty graficznej. Model pobiera się raz, a potem nagranie nie opuszcza komputera. Dwudziestominutowy fragment sesji przepisał w około 12 minut. Wynik wymaga jednak korekty: model myli nazwiska i nie rozpoznaje, kto mówi."
sources:
  - name: "Petycja w sprawie nagrywania i publikowania jawnych posiedzeń komisji rady, BIP Gminy Dopiewo"
    url: https://bip.dopiewo.pl/kategorie/694--rok-2026/artykuly/4671-petycja-w-sprawie-nagrywania-i-publikowania-jawnych-posiedzen-komisji-rady-?lang=PL
  - name: "Protokół nr 9/26 z posiedzenia Komisji Skarg, Wniosków i Petycji Rady Gminy Dopiewo, BIP Gminy Dopiewo"
    url: https://bip.dopiewo.pl/kategorie/405-komisja-skarg-wnioskow-i-petycji-rady-gminy-dopiewo/artykuly/4822-p-r-o-t-o-k-o-l-nr-926-z-posiedzenia-komisji-skarg-wnioskow-i-petycji-z-dnia-17-pazdziernika-2026-r?lang=PL
  - name: "Nagranie XXXI sesji Rady Gminy Dopiewo z 30 listopada 2026 r."
    url: https://www.hdsystem.pl/fms/video/index.php?streamName=dopiewosesja
  - name: "UODO, „Projektowanie ochrony danych osobowych w związku z transmisją i nagrywaniem obrad kolegialnych organów jednostek samorządu terytorialnego”"
    url: https://uodo.gov.pl/pl/file/5899
  - name: "RPO, „Sprawa nagrywania posiedzeń komisji rady gminy. Marcin Wiącek wnosi do sejmowej komisji o zmianę przepisów. Odpowiedź Komisji”"
    url: https://bip.brpo.gov.pl/pl/content/rpo-komisje-rady-gminy-nagrywanie-sejm-odpowiedz
  - name: "Interpelacja nr 8635 w sprawie zmiany przepisów dotyczących nagrywania posiedzeń komisji rad gmin i rad powiatów, odpowiedź MSWiA z 2 kwietnia 2025 r."
    url: https://www.sejm.gov.pl/sejm10.nsf/InterpelacjaTresc.xsp?key=DFDHVA
  - name: "Interpelacja nr 20992 w sprawie dostępu do nagrań posiedzeń komisji rad gmin oraz zasad ich przechowywania, odpowiedź MSWiA z 30 listopada 2026 r."
    url: https://sejm.gov.pl/sejm10.nsf/InterpelacjaTresc.xsp?key=E2CKK2
  - name: "Obwieszczenie Marszałka Sejmu - tekst jednolity ustawy o samorządzie gminnym (Dz.U. 2026 poz. 662)"
    url: https://eli.gov.pl/eli/DU/2026/662/ogl
  - name: "Obwieszczenie Marszałka Sejmu - tekst jednolity ustawy o dostępie do informacji publicznej (Dz.U. 2022 poz. 902)"
    url: https://eli.gov.pl/eli/DU/2022/902/ogl
  - name: "Obwieszczenie Marszałka Sejmu - tekst jednolity ustawy o ochronie danych osobowych (Dz.U. 2019 poz. 1781)"
    url: https://eli.gov.pl/eli/DU/2019/1781/ogl
  - name: "Obwieszczenie Marszałka Sejmu - tekst jednolity Kodeksu cywilnego (Dz.U. 2026 poz. 795)"
    url: https://eli.gov.pl/eli/DU/2026/795/ogl
  - name: "Obwieszczenie Marszałka Sejmu - tekst jednolity Kodeksu pracy (Dz.U. 2026 poz. 1245)"
    url: https://eli.gov.pl/eli/DU/2026/1245/ogl
  - name: "Obwieszczenie Marszałka Sejmu - tekst jednolity ustawy o petycjach (Dz.U. 2018 poz. 870)"
    url: https://eli.gov.pl/eli/DU/2018/870/ogl
  - name: "Obwieszczenie Marszałka Sejmu - tekst jednolity ustawy o dostępności cyfrowej stron internetowych i aplikacji mobilnych podmiotów publicznych (Dz.U. 2023 poz. 1440)"
    url: https://eli.gov.pl/eli/DU/2023/1440/ogl
  - name: "Rozporządzenie (UE) 2016/679 (RODO)"
    url: https://eur-lex.europa.eu/eli/reg/2016/679/oj
---

**30 listopada 2026 r. Rada Gminy Dopiewo nie uwzględniła petycji w sprawie nagrywania i publikowania jawnych posiedzeń komisji. Za nieuwzględnieniem głosowało 17 radnych, 2 było przeciw, 2 się wstrzymało. Jestem zwolennikiem jawności i chciałbym, żeby z każdej komisji dało się przeczytać, kto co powiedział, a nie tylko skrót w protokole. Jako inspektor ochrony danych muszę jednak zważyć jawność z tym, co stanie się z danymi mieszkańców, którzy na komisję przychodzą ze swoimi sprawami. Moja ocena: odrzucenie petycji w tej postaci da się obronić, część argumentów z sesji była nietrafna, a najlepszym następnym krokiem są pełne, zatwierdzane przez komisję stenogramy ze wszystkich komisji i imienne głosowania.**

## Co prawo nakazuje, a co tylko pozwala?

Przy sesjach rozstrzygnął ustawodawca. Art. 20 ust. 1b ustawy o samorządzie gminnym (u.s.g.) stanowi, że obrady rady gminy są transmitowane i utrwalane za pomocą urządzeń rejestrujących obraz i dźwięk, a nagrania udostępnia się w BIP i na stronie gminy. Imienne wykazy głosowań z sesji gmina publikuje na podstawie art. 14 ust. 4. Ustawodawca zważył tu interes publiczny z prywatnością mówców i wziął to rozstrzygnięcie na siebie.

Przy komisjach takiego rozstrzygnięcia nie ma. Art. 11b ust. 2 u.s.g. daje każdemu prawo wstępu na posiedzenia komisji i dostępu do ich protokołów. Art. 19 ustawy o dostępie do informacji publicznej (u.d.i.p.) mówi, że kolegialne organy, także pomocnicze, sporządzają i udostępniają protokoły lub stenogramy swoich obrad, „chyba że sporządzą i udostępnią materiały audiowizualne lub teleinformatyczne rejestrujące w pełni te obrady”. Ustawa zna więc stenogram i pełne nagranie jako formy dokumentowania obrad komisji, ale żadnej z nich nie narzuca.

| | Sesja rady gminy | Posiedzenie komisji |
|---|---|---|
| Jawność i prawo wstępu | art. 11b ust. 1 i 2 u.s.g. | art. 11b ust. 1 i 2 u.s.g. |
| Transmisja i nagranie obrazu i dźwięku | obowiązek, art. 20 ust. 1b u.s.g. | brak obowiązku |
| Publikacja nagrania w BIP | obowiązek, art. 20 ust. 1b u.s.g. | brak obowiązku |
| Imienny wykaz głosowań | obowiązek, art. 14 ust. 2 i 4 u.s.g. | brak obowiązku, może go wprowadzić statut |
| Dokumentowanie przebiegu | protokół | protokół lub stenogram, zamiast nich pełne nagranie (art. 19 u.d.i.p.) |
| Podstawa przetwarzania danych | art. 6 ust. 1 lit. c RODO | art. 6 ust. 1 lit. e RODO |

Sprawa była już w Sejmie. Rzecznik Praw Obywatelskich w listopadzie 2024 r. zwrócił się do sejmowej Komisji Samorządu Terytorialnego i Polityki Regionalnej o rozważenie ustawowego obowiązku nagrywania komisji. Komisja odpowiedziała w lipcu 2025 r., że obecne przepisy dają możliwość transmisji i publikowania nagrań z komisji i że nie planuje inicjatywy ustawodawczej. MSWiA w odpowiedzi na interpelację nr 8635 z 2 kwietnia 2025 r. wskazało, że zasady działania komisji określa rada w statucie, i zgodnie z zasadą pomocniczości zostawiło tę kwestię samorządom. W odpowiedzi na interpelację nr 20992 z 30 listopada 2026 r., czyli z dnia sesji w Dopiewie, potwierdziło, że nie planuje zmian w ustawach ustrojowych ani wytycznych.

Wniosek dla gminy jest praktyczny. Jeżeli rada chce nagrywać i publikować posiedzenia komisji, zasady powinien określić statut, który według art. 22 ust. 1 u.s.g. ustala tryb pracy organów gminy. Art. 6 ust. 3 RODO przewiduje, że taka podstawa prawna może określić rodzaj danych, osoby, których dane dotyczą, odbiorców, okresy przechowywania i procedury przetwarzania, a art. 4 pkt 7 RODO pozwala w niej wskazać administratora. Uchwała o uwzględnieniu petycji niczego z tego nie załatwia.

Zgoda mieszkańców nie jest potrzebna. Poradnik UODO o transmisji i nagrywaniu obrad organów JST mówi wprost, że przetwarzanie danych wszystkich uczestników obrad, także osób prywatnych, „nie wymaga pozyskania ich zgody”, bo podstawą jest art. 6 ust. 1 lit. e RODO. Ten sam poradnik dodaje, że administrator musi przy tym spełnić pozostałe zasady z art. 5 ust. 1 RODO, a te są tu najtrudniejsze.

## Kto byłby administratorem i kto zapłaci za błąd?

To pytanie zadałem w publicznej dyskusji o petycji i nie usłyszałem odpowiedzi ani na komisji, ani na sesji.

O tym, czy komisje są nagrywane i co dzieje się z nagraniami, decydowałaby rada gminy. To ona ustalałaby cele i sposoby przetwarzania, więc w rozumieniu art. 4 pkt 7 RODO byłaby administratorem. Urząd wykonywałby resztę: nagrywał, odsłuchiwał, anonimizował i publikował. Jeżeli statut tego podziału nie zapisze, przy pierwszym incydencie odpowiedzialność rozejdzie się między radę, przewodniczącego komisji, biuro rady i wójta.

Weźmy mieszkańca, którego choroba albo sytuacja rodzinna została w opublikowanym nagraniu. Może złożyć skargę do Prezesa UODO (art. 77 RODO), a ten może nałożyć na gminę, jako jednostkę sektora finansów publicznych, karę do 100 000 zł (art. 102 ust. 1 ustawy o ochronie danych osobowych). Może pozwać o odszkodowanie i zadośćuczynienie z art. 82 RODO, do którego w sprawach nieuregulowanych stosuje się Kodeks cywilny (art. 92 u.o.d.o.), oraz z art. 24 i 448 k.c. za naruszenie dóbr osobistych, w tym wizerunku. Pozwaną będzie gmina, bo rada nie ma osobowości prawnej, a osoba prawna odpowiada za szkodę wyrządzoną z winy swojego organu (art. 416 k.c.). Przetwarzanie danych o zdrowiu bez podstawy jest też przestępstwem z art. 107 ust. 2 u.o.d.o., zagrożonym karą do 3 lat pozbawienia wolności.

Pracownik, który przeoczył fragment przy anonimizacji, nie odpowiada wobec mieszkańca. Za szkodę wyrządzoną osobie trzeciej przy wykonywaniu obowiązków pracowniczych odpowiada wyłącznie pracodawca (art. 120 § 1 k.p.), a od pracownika gmina może potem odzyskać najwyżej trzykrotność jego miesięcznego wynagrodzenia (art. 119 k.p.). Radni, którzy zatwierdzili publikację, odpowiadają politycznie. Decyzję o zakresie publikacji podejmują więc konkretni ludzie, a skutki finansowe ponoszą podatnicy. Dlatego procedura musi zostawiać ślad, kto i co zatwierdził.

## Dlaczego komisja to nie sesja?

Na komisjach częściej niż na sesji mówią mieszkańcy, wnioskodawcy i skarżący, i mówią o sobie. Wniosek o zmianę planu miejscowego uzasadniany sytuacją rodzinną, sprawa socjalna, skarga na sąsiada: to typowe tematy komisji. Na sesję trafia już sprawa przygotowana i zwykle uogólniona.

Poradnik UODO zwraca uwagę na tę samą różnicę z drugiej strony. Ponieważ posiedzenia organów pomocniczych nie podlegają obowiązkowej rejestracji, sprawy z danymi szczególnych kategorii, np. o stanie zdrowia albo karalności, „mogą być rozpatrywane na posiedzeniach kolegialnych organów pomocniczych”. Komisje są więc dziś miejscem, do którego wrażliwe sprawy trafiają właśnie dlatego, że nikt ich tam nie nagrywa. Publikacja nagrań odwraca to założenie.

Do opublikowania informacji o zdrowiu mieszkańca „dla jawności” nie pasuje żadna przesłanka z art. 9 ust. 2 RODO, więc takie fragmenty trzeba wyciąć zawsze. Poradnik przywołuje wyrok NSA z 14 marca 2013 r. (I OSK 620/12): usunięcie personaliów osób prywatnych z dokumentu publikowanego w BIP nie odbiera mu wartości informacyjnej, a cel jawności zostaje osiągnięty. Z dokumentem tekstowym to proste. W kilkugodzinnym nagraniu trzeba najpierw usłyszeć, że ktoś mówi o swojej chorobie, a to wymaga odsłuchu całości przez osobę, która zna kontekst sprawy.

Jest też efekt mrożący. Mieszkaniec, który dziś przychodzi na komisję, wie, że jego wypowiedź trafi w skrócie do protokołu przyjmowanego przez komisję. Nie spodziewa się, że gmina opublikuje w internecie jego głos. Najlepiej opisał to na sesji radny Piotr Strażyński, o czym niżej.

Posiedzenia komisji są jawne, więc obecni na sali co do zasady mogą je nagrywać sami. Tyle że nagranie prywatne a nagranie, które gmina sporządza i publikuje jako oficjalne, to dwie różne sytuacje. Od obserwatora z telefonem nikt nie wymaga anonimizacji, a od gminy tak, bo to ona jest administratorem i do niej trafi roszczenie.

## Czy radnych chroni to samo co mieszkańców?

Nie. Radny, który zabiera głos na komisji, wykonuje funkcję publiczną, a prawo do informacji o osobach pełniących funkcje publiczne, mającej związek z pełnieniem tych funkcji, nie podlega ograniczeniu ze względu na prywatność (art. 5 ust. 2 u.d.i.p.). Publikowanie wypowiedzi radnych z komisji i imiennych wyników ich głosowań nie budzi wątpliwości na gruncie ochrony danych. Wszystkie trudności, które opisałem wyżej, dotyczą osób trzecich.

Argument o ochronie głosu i wizerunku, który padł na sesji, jest więc trafny wobec mieszkańców, ale słaby wobec radnych. Ich głos i wizerunek z sesji gmina i tak publikuje na podstawie ustawy.

## Co powiedzieli radni na sesji 30 listopada?

Dyskusja nad uchwałą trwała od 01:04:40 do 01:24:56 nagrania XXXI sesji. Radni wypowiadali się jawnie, pod nazwiskiem i w związku z pełnioną funkcją, więc cytuję ich z imienia i nazwiska. Cytaty przepisałem z transkrypcji (jak ją zrobiłem, opisuję w ostatniej części), poprawiając tylko oczywiste błędy rozpoznawania mowy. Pominięte fragmenty oznaczam „[…]”, a godziny odnoszą się do pełnego nagrania sesji.

### Krzysztof Kołodziejczyk (za nieuwzględnieniem)

> „Dziś technologia pozwala na wiele. Jeżeli mamy obraz, mamy dźwięk, możemy użyć tego w celach niekoniecznie jawnościowych, ale w celach manipulacyjnych.” (01:05:44)

> „Druga moja obawa dotyczy tego, że komisje mogą się zamienić w takie trochę show medialne. […] Będzie więcej myślenia o tym, jak moja wypowiedź wpłynie na moją popularność, niż na rozwiązywanie problemów, które są.” (01:06:19)

> „[…] żeby zamiast publikowania nagrań faktycznie przeanalizować kwestie możliwości rozszerzenia tych transkrypcji. […] I nie tylko na Komisji Wspólnej, ale w ogóle na komisjach merytorycznych.” (01:07:32)

> „[…] nagrywanie to w jakichś tam celach archiwizacyjnych może tak, ale żeby to krążyło gdzieś w sieci, to ja jestem zdecydowanie przeciwny.” (01:09:36)

Argument o manipulacji dotyczy w praktyce mieszkańców, bo radnych i tak nagrywa się na sesjach. Obawa przed „show” dotyczy kultury politycznej, nie danych osobowych. Najważniejsze jest ostatnie zdanie: nagranie robocze, z którego powstaje stenogram, to coś innego niż nagranie opublikowane w sieci. Na posiedzeniu Komisji Skarg, Wniosków i Petycji 17 listopada radny mówił, że „stenogram jest absolutnie wystarczający, bo zawiera pełny przekaz” (protokół nr 9/26). Propozycję pełnych transkrypcji ze wszystkich komisji merytorycznych popieram bez zastrzeżeń.

### Przemysław Wieczorek (za nieuwzględnieniem)

> „[…] stenogramy, które są prezentowane nam do akceptacji za każdym razem po odbyciu się komisji, odzwierciedlają rzeczywistość i każdy z nas weryfikuje to i po prostu uważam, że taka transparentność jest w zupełności wystarczająca […]” (01:10:31)

Z komisji stałych w Dopiewie sporządza się dziś protokoły, nie stenogramy, a protokół jest redagowanym skrótem, co dobrze widać w protokole nr 9/26. Ważny jest za to mechanizm, który radny opisał: radni dostają zapis każdej komisji do weryfikacji i go akceptują. Ten sam mechanizm może objąć zatwierdzanie stenogramu razem z zakresem anonimizacji.

### Piotr Strażyński (za nieuwzględnieniem)

> „[…] te protokoły nie odzwierciedlają imiennego głosowania radnych. I uważam, że to jest problem, nad którym należałoby się pochylić […]. W zasadzie jak weźmiemy sobie protokół, to nie ustalimy, jak dany radny głosował pół roku temu w danej sprawie.” (01:11:32)

> „[…] na przykład na komisji rolnictwa, gdzie są wnioski mieszkańców, które nie znajdują naszej akceptacji. One w tej komisji zostają odrzucone, one dalej nigdzie nie idą.” (01:17:32)

> „[…] dla mieszkańców, którzy nie są na co dzień przyzwyczajeni do przemówień publicznych, do mówienia do mikrofonu, jest to pewien dyskomfort. I to jest duży dyskomfort. […] Uważam, że to byłoby niepotrzebne jeszcze skalowanie takiego stresu dla tych mieszkańców, którzy przychodzą do nas jako do radnych ze swoimi problemami.” (01:18:59)

> „Nie możemy porównać komisji tej roboczej naszej do sesji.” (01:23:31)

To moim zdaniem najcenniejsze wypowiedzi tej dyskusji. Pierwsza pokazuje, że część decyzji, np. o odrzuceniu wniosku mieszkańca, zapada tylko na komisji i nigdy nie trafia na sesję, więc jedynym śladem stanowiska radnych byłoby imienne głosowanie w komisji. Takie głosowanie nie budzi żadnych wątpliwości na gruncie RODO i nie wymaga specjalnego systemu, bo w komisji liczącej kilka osób wystarczy wyczytać nazwiska. Druga to opis efektu mrożącego z doświadczenia radnego, który na tych komisjach siedzi, a nie z teorii.

### Klemens Krzywosądzki (wstrzymał się)

> „[…] jestem radnym gminy Dopiewo, więc nie za bardzo wiem, dlaczego miałbym układać życie innych gmin […]. W jaką grę, w jaką grę gra?” (01:13:44)

> „[…] najlepiej, jeżeli ta petycja trafiłaby do Sejmu Polskiego i żeby tutaj ustawodawca to załatwił, tak samo, jak to zostało zrobione z sesjami.” (01:15:52)

Ustawa o petycjach nie wymaga, żeby wnoszący był mieszkańcem gminy (art. 2 ust. 1), a przedmiot petycji, czyli tryb pracy komisji, mieści się w kompetencjach rady. Sejm i MSWiA już odpowiedzieli, że to sprawa statutów, więc odesłanie do ustawodawcy niczego nie rozwiązuje.

### Justin Nnorom (za nieuwzględnieniem)

> „[…] zastanawiam się, czy komisje tematyczne mogą być z głosowaniem imiennym […]. Radny ma prawo zmienić […] pogląd i głosowanie na sesji i na komisji niekoniecznie muszą być jednakowe.” (01:16:29)

Art. 14 u.s.g. reguluje imienne głosowania na sesjach. Dla komisji ustawa ich nie nakazuje ani nie zakazuje, więc może je wprowadzić statut. Zmiana zdania między komisją a sesją jest naturalna, a imienny wykaz jej nie zabrania. Pokazuje tylko mieszkańcom, że do niej doszło.

### Sławomir Kempka (za nieuwzględnieniem)

> „Pamiętajcie, na tych naszych komisjach często są mieszkańcy. Chcą po prostu zabrać głos […]. I nie wiem, czy to dobry pomysł, żeby […] będzie nagrywana ta cała nasza komisja, czy ci mieszkańcy wyrażą zgodę na nagrywanie swoich zdań.” (01:18:04)

Obok uwagi radnego Strażyńskiego to najważniejszy argument przeciwko petycji z punktu widzenia ochrony danych. Trzeba tylko sprostować jego podstawę: zgoda mieszkańców nie jest wymagana, bo podstawą jest art. 6 ust. 1 lit. e RODO. Problem polega na tym, czy gmina potrafi ochronić mieszkańców przy publikacji, a nie na tym, czy oni się zgodzą.

### Przemysław Miler (przeciw nieuwzględnieniu)

> „Na manipulację narażamy się już podczas startowania w wyborach i wrzucania do sieci społecznościowych […] własnych materiałów, nagrań […]. A w tej chwili też jesteśmy nagrywani […].” (01:20:20)

> „[…] publikowanie i nagrywanie oczywiście z odtworzeniem, ze względu na to, żeby te dane, dane wrażliwe można by było […] zanonimizować.” (01:21:31)

> „Ja myślę, że ta petycja powinna być skierowana do ustawodawcy, a nie do samorządów. Ale mimo wszystko jestem za tym, aby tę petycję poprzeć.” (01:22:29)

To jedyna wypowiedź, w której padła propozycja, jak ograniczyć ryzyko dla danych: publikacja dopiero po anonimizacji danych wrażliwych. Na posiedzeniu Komisji Skarg, Wniosków i Petycji 17 listopada radny mówił podobnie: „należy później określone kwestie zanonimizować i opublikować po jakimś czasie” (protokół nr 9/26). Kierunek jest dobry. Brakuje w nim odpowiedzi, kto anonimizuje, według jakich kryteriów, kto zatwierdza, jak długo nagranie jest dostępne i kto odpowiada za błąd.

### Paweł Bączyk (przeciw nieuwzględnieniu)

> „[…] argument dotyczący manipulacji […] jest troszeczkę chybiony, dlatego że tak jak tutaj teraz siedzimy, to wszystko też jest nagrywane, jest przechowywane.” (01:22:53)

Wobec radnych to trafne. Pomija jednak różnicę, na którą chwilę później zwrócił uwagę radny Strażyński: na komisji głos częściej zabierają mieszkańcy we własnych sprawach.

### Czego zabrakło w dyskusji?

Uchwała nr XXXI/389/2026 o nieuwzględnieniu petycji (druk nr 389) przeszła przy obecności wszystkich 21 radnych: 17 głosowało za, 2 przeciw (Paweł Bączyk, Przemysław Miler), a 2 wstrzymało się od głosu (Klemens Krzywosądzki, Katarzyna Tomaszewska).

![Imienne wyniki głosowania nr 10 na XXXI sesji Rady Gminy Dopiewo nad projektem uchwały w sprawie petycji dotyczącej nagrywania i publikowania jawnych posiedzeń komisji (druk nr 389): 17 za, 2 przeciw, 2 wstrzymujące się](/media/2026-12-02/glosowanie-petycja-druk-389.webp)
_Imienne wyniki głosowania, kadr z nagrania XXXI sesji Rady Gminy Dopiewo_

 Ani na komisji, ani na sesji nikt nie przedstawił kosztów, nie wskazał administratora, kryteriów anonimizacji ani okresu przechowywania nagrań. Bez tego żadna ze stron nie mogła podjąć w pełni świadomej decyzji.

Na komisji padł też argument, że nagrania z komisji publikuje około 1% samorządów. Ta liczba pochodzi z [raportu Sieci Obywatelskiej Watchdog Polska „(Nie)jawne komisje”](https://siecobywatelska.pl/niejawne-komisje-raport-z-monitoringu/) z 10 kwietnia 2026 r. i oznacza 22 z 2400 analizowanych jednostek, które spełniają standard pełnej jawności, czyli transmitują wszystkie posiedzenia komisji i archiwizują nagrania. Kolejne 24 urzędy deklarują transmisje, często wybiórcze. Z tej liczby nie da się więc wyczytać, ile samorządów publikuje jakiekolwiek nagrania z komisji.

## Co rada może zrobić już w 2027 r.?

Sekretarz Gminy zapowiedziała na komisji stenogramy ze wspólnych posiedzeń komisji od nowego roku. Uważam, że to dobry początek, ale za mały. Rekomenduję:

1. **Pełne stenogramy z jawnych posiedzeń wszystkich komisji, a nie tylko wspólnych.** To forma przewidziana wprost w art. 19 u.d.i.p. Tekst łatwiej i pewniej zanonimizować niż dźwięk, a mieszkańcowi łatwiej znaleźć w nim fragment o swojej sprawie. Na sesji mówił o tym radny Kołodziejczyk: w czterogodzinnym nagraniu trudno odszukać jedną wypowiedź.
2. **Zatwierdzanie stenogramu przez komisję na kolejnym posiedzeniu**, tak jak dziś protokołu, razem z decyzją o zakresie anonimizacji. Decyzja ma wtedy ślad i przypisanego autora.
3. **Imienne wyniki głosowań w komisjach**, wprowadzone w statucie, przez wyczytanie nazwisk.
4. **Informację dla osób zabierających głos** (art. 13 RODO), podawaną na początku posiedzenia, o tym, co stanie się z ich wypowiedzią.
5. **Okres przechowywania roboczego nagrania**, z którego powstaje stenogram (art. 5 ust. 1 lit. e RODO), np. do zatwierdzenia stenogramu.

Jeżeli rada zechce w przyszłości publikować same nagrania, minimum to: przepis statutu określający cel, zakres, administratora, termin publikacji i okres dostępności; ocena skutków dla ochrony danych z art. 35 RODO przed rozpoczęciem nagrywania; zapisany katalog treści, które zawsze się wycina (zdrowie, sytuacja rodzinna, majątkowa i socjalna osób trzecich, dane dzieci, adresy, numery działek przypisane do osób, zarzuty wobec osób prywatnych); publikacja dopiero po zatwierdzeniu przez komisję; możliwość wyłączenia nagrywania na czas wypowiedzi mieszkańca w jego sprawie osobistej, z kryteriami, żeby wyjątek nie stał się regułą; wyłączenie Komisji Rewizyjnej i Komisji Skarg, Wniosków i Petycji przynajmniej na czas pilotażu; policzenie kosztów, w tym tekstowej alternatywy, której ustawa o dostępności cyfrowej wymaga dla opublikowanego nagrania (art. 3 ust. 2 pkt 1 wyłącza tylko multimedia nadawane na żywo, a od wymogu uwalnia jedynie ocena nadmiernych kosztów z art. 8).

## Jak przygotowałem transkrypcję bez wysyłania nagrania do chmury?

Rekomendacja stenogramów opiera się na założeniu, że transkrypcję da się zautomatyzować tanio i bez wysyłania nagrań z komisji do zewnętrznego dostawcy. Sprawdziłem to na nagraniu sesji, z którego cytuję radnych. Nagranie sesji jest publiczne, ale nagranie z komisji z wypowiedziami mieszkańców już nie byłoby, więc testowałem od razu wariant, który urząd mógłby zastosować u siebie: wszystko lokalnie.

Odtwarzacz sesji na hdsystem.pl pobiera nagranie w formacie HLS przez adres z tokenem ważnym kilka minut. Adres playlisty skopiowałem z narzędzi deweloperskich przeglądarki (zakładka *Network*, filtr `m3u8`) i od razu wyciąłem z niej fragment z dyskusją, zapisując sam dźwięk w formacie, którego oczekuje Whisper:

```bash
ffmpeg -headers $'Referer: https://www.hdsystem.pl/\r\n' \
  -ss 01:04:40 -to 01:24:56 -i "ADRES_PLAYLISTY_M3U8" \
  -vn -ac 1 -ar 16000 -c:a pcm_s16le sesja31-petycja.wav
```

Do rozpoznawania mowy użyłem [faster-whisper](https://github.com/SYSTRAN/faster-whisper), czyli modelu Whisper large-v3 w implementacji CTranslate2, w osobnym środowisku Pythona:

```bash
python3 -m venv ~/venvs/asr
~/venvs/asr/bin/pip install faster-whisper
~/venvs/asr/bin/python transkrypcja.py sesja31-petycja.wav 3880
```

Skrypt jest krótki. Drugi argument to przesunięcie w sekundach (3880 s to 01:04:40), dzięki któremu godziny w transkrypcji odpowiadają godzinom w pełnym nagraniu sesji i cytat można od razu odszukać. Plik WAV wczytuję modułem `wave` zamiast przez wbudowany dekoder, bo w moim środowisku faster-whisper 1.2.1 nie współpracował z zainstalowaną wersją biblioteki PyAV.

```python
import sys, wave
import numpy as np
from faster_whisper import WhisperModel

wav = sys.argv[1]
offset = float(sys.argv[2]) if len(sys.argv) > 2 else 0.0

def ts(s):
    s = int(s + offset)
    return f"{s//3600:02d}:{s%3600//60:02d}:{s%60:02d}"

model = WhisperModel("large-v3", device="cpu", compute_type="int8")
with wave.open(wav) as w:  # 16 kHz mono PCM16
    audio = np.frombuffer(w.readframes(w.getnframes()), np.int16).astype(np.float32) / 32768.0
segments, info = model.transcribe(
    audio, language="pl", vad_filter=True, beam_size=5,
    initial_prompt="Sesja Rady Gminy Dopiewo. Petycja w sprawie nagrywania posiedzeń komisji. "
                   "Radni: Kołodziejczyk, Wieczorek, Strażyński, Krzywosądzki, Kempka, Miler, Bączyk, Tomaszewska.",
)
with open(wav.rsplit(".", 1)[0] + "_transkrypcja.md", "w", encoding="utf-8") as f:
    for seg in segments:
        f.write(f"[{ts(seg.start)}] {seg.text.strip()}\n")
```

Przy pierwszym uruchomieniu biblioteka pobiera model (około 3 GB) z serwisu Hugging Face. Później działa bez dostępu do sieci, a nagranie przez cały czas zostaje na dysku. Na komputerze z procesorem AMD Ryzen AI Max+ 395 i 64 GB RAM, bez karty graficznej NVIDIA, 20 minut nagrania przepisało się w około 12 minut, łącznie z pobraniem modelu.

Wynik był dobrym szkicem, ale nie stenogramem. Model:

- pomylił nazwiska mimo podpowiedzi w `initial_prompt`: radny Krzywosądzki został „Krzysztofem Olszewskim”, Kempka „Kępką”, Miler „Millerem”, a Justin Nnorom „Justinem Norinem”;
- nie rozpoznaje, kto mówi, więc wypowiedzi przypisałem ręcznie, głównie według zapowiedzi przewodniczącego.

To był pierwszy przebieg na ustawieniach domyślnych i ten mechanizm na pewno da się dopracować. Gmina ma do tego dobry materiał: protokoły komisji i sesji z wielu lat, nagrania sesji z BIP i listę radnych. Z protokołów można zbudować słownik języka, którym mówi się na komisjach w tej konkretnej gminie. Trafią do niego nazwiska radnych i pracowników, nazwy miejscowości i ulic (w Dopiewie choćby Palędzie czy Dopiewiec, które padają w protokole nr 9/26), oznaczenia planów miejscowych, nazwy jednostek i spółek gminnych oraz typowe pojęcia planistyczne. Taki słownik można podać modelowi jako podpowiedź przy rozpoznawaniu mowy, a potem wykorzystać w drugim kroku: lokalny model językowy porównuje transkrypcję ze słownikiem i z protokołami i zaznacza miejsca do sprawdzenia, w tym fragmenty, które prawdopodobnie wymagają anonimizacji. Protokoły są skrótem, a nie zapisem dosłownym, więc do uczenia samego rozpoznawania mowy lepiej nadają się pary nagranie sesji i jego poprawiona transkrypcja. Do słownika i do korekty nazw protokoły wystarczą. Wszystko to da się zrobić na sprzęcie w urzędzie, bez wysyłania czegokolwiek na zewnątrz.

Po dopracowaniu metody i skryptu można też dążyć do automatycznego przypisywania wypowiedzi do konkretnych osób. Lokalny model dzieli nagranie na mówców, a nazwiska przypisuje się na podstawie zapowiedzi przewodniczącego i porządku obrad. Wolę ten wariant od trwałej bazy wzorców głosu, bo taki wzorzec to już dane biometryczne z art. 9 RODO.

Dla urzędu wniosek jest taki: automat skraca pracę protokolanta z godzin do korekty, ale nie zdejmuje z nikogo odpowiedzialności. Ktoś musi przeczytać całość, poprawić nazwiska i zdecydować, co z wypowiedzi mieszkańców trzeba usunąć. Dlatego w rekomendacjach piszę o zatwierdzaniu stenogramu przez komisję, a nie o publikowaniu tego, co wyjdzie z modelu. Lokalne przetwarzanie ma też znaczenie prawne. Nagranie z komisji wysłane do chmurowej usługi transkrypcji oznacza przekazanie danych mieszkańców dostawcy, a więc umowę powierzenia z art. 28 RODO i ocenę, gdzie i jak dostawca je przetwarza. Model uruchomiony na komputerze w urzędzie tego problemu nie tworzy. O tym, jak używam modeli językowych w pracy IOD, pisałem szerzej we wpisie o [Claude Code w pracy IOD]({% post_url 2026-06-11-claude-code-w-pracy-iod %}), a o anonimizacji dokumentów udostępnianych przez JST we wpisie o [udostępnianiu dokumentów po incydencie]({% post_url 2025-10-21-udostepnianie-informacji %}).

> **Aktualizacja (3 grudnia 2026 r.):** petycja, którą rozpatrywało Dopiewo, trafiła w niemal identycznym brzmieniu do setek samorządów w całym kraju. Sprawdziłem w BIP-ach i mediach lokalnych, czy któraś rada uwzględniła ją choćby w części. W żadnym z 20 samorządów, w których udało się ustalić rozstrzygnięcie, tak się nie stało. W ośmiu przeczytałem treść uchwały: [Tychowo](https://bip.tychowo.pl/artykul/917/11525/petycja-nr-2-26-w-sprawie-nagrywania-i-publikowania-jawnych-posiedzen-komisji-rady), [Mirosławiec](https://bip.miroslawiec.pl/artykul/61/9380/petycja-w-sprawie-nagrywania-i-publikowania-jawnych-posiedzen-komisji-rady-w-gminie-miroslawiec), [Popów](https://www.gminapopow.4bip.pl/index.php?job=wiad&idg=4&id=764&x=0&y=1&n_id=6710), [Siemkowice](https://siemkowice.biuletyn.net/?bip=2&cid=659&id=4615), [Łączna](https://www.uglaczna.bip.doc.pl/index.php?wiad=149310), [Drawsko](https://bip.gminadrawsko.pl/petycja-w-sprawie-nagrywania-i-publikowania-posiedzen-komisji-rady.html), [Budry](https://bipbudry.warmia.mazury.pl/akty/2398/uchwala-w-sprawie-rozpatrzenia-petycji-dotyczacej-nagrywania-dzwieku-z-posiedzen-komisji-rady-i-publikowanie-nagran-po-zakonczeniu-posiedzenia..html) i [Chełmno](https://bip.chelmno.pl/uchwala/11857/uchwala-nr-xxxv-220-2026). Odmowę w dwunastu kolejnych samorządach znam z ich BIP-ów albo z mediów lokalnych, m.in. w [Gostyniu](https://gostynska.pl/wiadomosci/co-robia-radni-poza-kamerami-nie-chca-tego-ujawniac-w-internecie/HNde7RsWG3Iz1QNmgyCH), [Parczewie](https://www.slowopodlasia.pl/artykul/47873,parczew-czy-obrady-komisji-beda-nagrywane-radni-zadecydowali) i [Czechowicach-Dziedzicach](https://www.czecho.pl/wiadomosci/51640-petycja-o-nagrywanie-komisji-rady-miejskiej-odrzucona-radni-wskazuja-koszty-i-ochrone-danych). Uzasadnienia powtarzają argumenty z Dopiewa: ustawa nakazuje nagrywać tylko sesje, jawność komisji zapewniają otwarte posiedzenia i protokoły, a nagrania wymagałyby sprzętu i anonimizacji. To kilka procent adresatów petycji, a część gmin wciąż ją rozpatruje, więc nie wykluczam, że gdzieś zapadła uchwała pozytywna. Uchwała Rady Gminy Dopiewo mieści się jednak w dominującej praktyce, a moja rekomendacja pełnych, zatwierdzanych stenogramów pozostaje aktualna.

## Najczęściej zadawane pytania

{% include post-faq.html %}
