---
title: "Mój warsztat IOD: rejestry w Drupalu, dokumentacja w Sphinksie, Zammad i agent na lokalnym modelu"
date: 2026-12-04T09:00:00.00Z
categories:
  - Narzędzia
tags:
  - Narzędzia IOD
  - Dokumentacja RODO
  - Upoważnienia do przetwarzania
  - Sztuczna inteligencja
  - LLM
  - Automatyzacja
  - IOD
description: "Z czego składa się mój warsztat inspektora ochrony danych pod koniec 2026 r.: rejestry i API w Drupalu 11, dokumentacja klientów generowana w Sphinksie do wersji online i PDF, zgłoszenia w Zammad oraz agent Hermes pracujący na lokalnym modelu językowym. Wszystko na otwartym oprogramowaniu."
mermaid: true
faq:
  - question: "Z jakich narzędzi składa się warsztat IOD opisany we wpisie?"
    answer: "Z czterech elementów. Rejestry (upoważnienia, czynności przetwarzania, systemy, incydenty, ankiety procesorów i inne) prowadzę w systemie zbudowanym na Drupalu 11, który udostępnia je przez API. Dokumentację klientów generuje Sphinx: wersję online i PDF do druku. Korespondencja z klientami przechodzi przez Zammad. Czwarty element to repozytorium spraw, w którym pracuje agent Hermes połączony z modelem językowym na moim własnym serwerze."
  - question: "Czy lokalny model językowy wystarcza do codziennej pracy IOD?"
    answer: "Do pracy rutynowej tak: aktualizacja rejestrów, wnioski o upoważnienia, szkice odpowiedzi na zgłoszenia i szukanie w starszych sprawach idą sprawnie. Model odpowiada z szybkością około 65-75 tokenów na sekundę, czyli stronę tekstu pisze w kilkanaście sekund, i mieści w kontekście około 262 tys. tokenów. Długie umowy i analizy prawne sprawdzam po nim dokładniej, a czasem sięgam po większy model."
  - question: "Czy agent AI sam wysyła odpowiedzi do klientów albo zmienia rejestry?"
    answer: "Nie. Odpowiedź przygotowana przez agenta trafia do Zammad jako szkic, który czytam, poprawiam i wysyłam sam. Zmiana w rejestrze przechodzi najpierw próbę na sucho, którą oglądam przed zapisem, a API nie pozwala niczego usunąć. Propozycje zakresu upoważnienia, które podsuwa model, zatwierdzam ręcznie."
---

W 2019 r. opisałem tu dwa narzędzia, na których opierałem pracę inspektora: [Zammad do obsługi zgłoszeń]({% post_url 2019-02-17-obsluga-zgloszen-zammad %}) i [Sphinx do generowania dokumentacji]({% post_url 2019-04-08-generator-dokumentacji-sphinx %}). Oba działają u mnie do dziś. Zmieniło się to, co je łączy, więc po siedmiu latach pora na aktualizację.

Dzisiaj mój warsztat ma cztery części: system rejestrów na Drupalu 11, dokumentację w Sphinksie, zgłoszenia w Zammad i repozytorium spraw, w którym pracuje agent AI. Każda z nich to otwarte oprogramowanie uruchomione na mojej infrastrukturze. Żadnej nie kupiłem jako gotowego „systemu RODO”. Nie znam gotowego rozwiązania, które spełniałoby moje konkretne potrzeby.

## Jak to się łączy?

Najprościej pokazać to na drodze jednej sprawy. Klient pisze z pytaniem albo przysyła umowę do zaopiniowania. Wiadomość staje się zgłoszeniem w Zammad, a ja zakładam dla niej sprawę w repozytorium. Agent czyta dokumenty, sprawdza rejestry i dokumentację tego administratora, przygotowuje szkic. Szkic wraca do Zammad, gdzie go czytam, poprawiam i wysyłam. Jeśli po drodze zmieniło się coś w rejestrach, przy najbliższym przebudowaniu trafia to do dokumentacji klienta.

```mermaid
flowchart TD
    K1(["Klient: pytanie, wniosek, dokument"]) --> Z["Zammad<br>zgłoszenie z numerem"]
    Z --> S["Repozytorium spraw<br>dokumenty, notatki, szkice"]
    S <--> A["Agent Hermes<br>+ lokalny model językowy"]
    F(["Formularze online<br>nowy pracownik, ankieta procesora"]) --> D
    A <--> D[("Rejestry w Drupalu 11<br>centralne API")]
    A --> W["Szkic odpowiedzi w Zammad"]
    W --> J["IOD: czytam, poprawiam, wysyłam"]
    D --> X["Sphinx<br>teksty + rejestry z API"]
    X --> P["Dokumentacja online i PDF"]
    J --> K2(["Klient"])
    P --> K2
```

Diagram pokazuje dwie drogi do klienta. Pierwsza to odpowiedź na zgłoszenie, zawsze przez moje ręce. Druga to dokumentacja, która buduje się z rejestrów i z plików tekstowych. Obie korzystają z tego samego źródła danych, czyli z rejestrów w Drupalu.

## Co robi silnik na Drupalu 11?

To środek całego układu. Prowadzę w nim rejestry wielu administratorów: upoważnienia do przetwarzania, czynności przetwarzania, systemy informatyczne, analizę ryzyka, incydenty, kategorie podmiotów przetwarzających, lokalizacje, zbiory danych, strony internetowe, szkolenia i ankiety. Do listopada tego roku ten sam system działał na Drupalu 7, który dawno stracił wsparcie. Przepisałem go na Drupala 11 z zachowaniem numeracji dokumentów, bo sygnatury upoważnień są w obiegu u klientów i nie mogły się zmienić.

Od strony klienta widać z tego dwa formularze. Pierwszym kadry zgłaszają nowego pracownika albo zmianę zakresu obowiązków. Ze zgłoszenia powstaje szkic upoważnienia, który przeglądam, uzupełniam o czynności i systemy, a po akceptacji system generuje PDF i wysyła go e-mailem. Drugim formularzem podmioty przetwarzające wypełniają ankietę, którą potem oceniam.

Ważniejsza zmiana jest pod spodem. Stary system wypluwał pliki tekstowe, które kopiowałem dalej. Nowy ma API do odczytu i zapisu, i to z niego korzysta reszta narzędzi. Kilka decyzji, które przy nim podjąłem:

- każdy program, który łączy się z API, ma własne konto i własny zakres uprawnień: generator dokumentacji tylko czyta, agent może też zapisywać, a osobny automat może jedynie podsuwać propozycje do mojej akceptacji;
- token dostępu żyje 15 minut;
- zapis odbywa się planem zmian, który najpierw przechodzi próbę na sucho. Oglądam jej wynik i dopiero wtedy zatwierdzam. Usunąć wpisu przez API się nie da;
- każda zmiana tworzy nową rewizję wpisu z notatką, kto i w związku z jaką sprawą ją wprowadził.

Ostatni punkt to dla mnie rozliczalność w praktyce. Po czasie da się z historii wpisu odczytać, dlaczego ktoś ma dostęp do danego systemu i z którego zgłoszenia to wynikło.

## Skąd bierze się dokumentacja dla klientów?

Ze Sphinksa, tak jak od 2019 r. Polityki, instrukcje, klauzule informacyjne i wzory umów to pliki tekstowe w repozytorium git, osobny katalog dla każdego administratora. Różnica polega na tym, że rejestrów nie przepisuję już do dokumentacji ręcznie. Przy każdym budowaniu Sphinx pobiera je z API Drupala i wstawia do odpowiednich rozdziałów.

Z jednego źródła powstają dwie postaci. Wersja online jest dla klienta dostępna zawsze, z wyszukiwarką i odnośnikami między rozdziałami, i po każdym przebudowaniu pokazuje bieżący stan rejestrów. Wersja PDF służy do druku, do podpisu i do segregatora, który ktoś kiedyś pokaże kontrolującemu. Całe środowisko budowania zamknąłem w jednym kontenerze, więc na nowym komputerze uruchamiam je jednym poleceniem.

Do repozytorium dołożyłem dwie rzeczy, których w 2019 r. nie miałem. Pierwsza to lokalna baza aktów prawnych, w której sprawdzam każdy przywołany przepis, zamiast cytować z pamięci. Druga to skrypt kontrolujący język: typografię, format cytowania przepisów i typowe ślady tekstu pisanego przez model.

## Gdzie jest w tym Zammad?

Tam, gdzie był: na styku z ludźmi. Zammad jest ze mną od 2019 r. i świetnie się sprawdza. Każde pytanie od klienta ma numer, status i historię, a ja nie szukam niczego w skrzynce pocztowej. Nowe jest powiązanie zgłoszeń ze sprawami. W repozytorium każda sprawa ma własny katalog (tylko w tym roku przybyło ich kilkaset) z dokumentami od klienta, notatkami i przygotowanymi tekstami, a w jej metadanych zapisany jest numer zgłoszenia z Zammad. Wątek korespondencji mogę jednym poleceniem pobrać do sprawy, a gotową odpowiedź odesłać do Zammad jako szkic.

Oryginały dokumentów zostają na dysku i nie trafiają do historii repozytorium. Wersjonowany jest tylko wyciąg tekstowy, który można przeszukiwać. Dzięki temu przed odpowiedzią na pytanie sprawdzam, czy ten sam kontrahent albo ten sam problem nie pojawił się już rok temu u innego administratora.

## Jak pracuje agent i lokalny model?

W czerwcu opisałem, [jak korzystam z Claude Code]({% post_url 2026-06-11-claude-code-w-pracy-iod %}). Nadal z niego korzystam, zamiennie z zestawem, który opisuję tutaj i który w całości jest otwarty.

Agentem jest [Hermes Agent](https://github.com/NousResearch/hermes-agent), narzędzie uruchamiane w terminalu, rozwijane przez Nous Research na licencji MIT. Działa podobnie jak inne narzędzia tego typu: czyta pliki, uruchamia polecenia, korzysta z zapisanych instrukcji i umiejętności. Dla mnie liczy się to, że model wybieram sam. Hermes łączy się z dowolnym serwerem zgodnym z API OpenAI, więc wskazałem mu model językowy działający na moim własnym serwerze z kartą graficzną, w mojej sieci. Zapytanie, w którym są dane z rejestru albo treść zgłoszenia, nie wychodzi poza tę sieć.

Zasady pracy agent bierze z repozytorium: jak nazwać sprawę, gdzie szukać wzorów danego klienta, jak cytować przepisy, czego nie wolno mu zrobić bez pytania. Z rejestrami łączy się tym samym API co Sphinx, tylko z szerszym zakresem. Typowe zadanie brzmi: „kadry przysłały wniosek o upoważnienie dla nowej osoby na tym stanowisku, przygotuj zmianę w rejestrze i odpowiedź”. Agent sprawdza, jakie zakresy mają osoby na podobnych stanowiskach, układa plan zmian, pokazuje mi próbę na sucho i pisze szkic maila.

Z tego samego modelu korzysta też mały automat działający bez mojego udziału. Dla czekających szkiców upoważnień proponuje zakres czynności i systemów na podstawie stanowiska i opisu obowiązków. Imienia, nazwiska ani adresu e-mail osoby nie dostaje, a propozycję i tak akceptuję albo odrzucam sam.

## Czy lokalny model wystarcza do wygodnej pracy?

Zmierzyłem go przed napisaniem tego wpisu. Odpowiada z szybkością około 65-75 tokenów na sekundę: 1500 tokenów wzoru klauzuli informacyjnej, czyli mniej więcej półtorej strony, napisał w 20 sekund. Mieści w kontekście około 262 tys. tokenów, więc długa umowa razem z wzorcem i instrukcjami wchodzi bez dzielenia na kawałki. Przyjmuje też obraz, co przydaje się przy skanach.

W pracy rutynowej to wystarcza i nie mam poczucia, że na coś czekam. Rejestry, wnioski o upoważnienia, szkice odpowiedzi na zgłoszenia i szukanie w starszych sprawach idą sprawnie. Przy długich umowach i przy analizie prawnej jest inaczej. Model potrafi napisać zgrabny akapit z błędnym wnioskiem, więc to, co przygotuje, sprawdzam uważniej niż po dużym modelu, a czasem sięgam po większy. Sufit lokalnych modeli, o którym pisałem w czerwcu, nadal tu czuć.

## Co bym doradził komuś, kto chce zbudować coś podobnego?

Zacznij od rejestrów, a agenta zostaw na koniec. Agent jest tyle wart, ile dane, do których ma dostęp, i ile reguł mu spisałeś. U mnie najwięcej pracy poszło w nudne rzeczy: model danych, numerację, uprawnienia kont w API, próbę na sucho przed zapisem.

Druga rzecz: to nie jest rozwiązanie z pudełka. Cztery narzędzia to cztery aktualizacje, kopie zapasowe i serwer, którym ktoś musi się zajmować. Mnie się to opłaca, bo obsługuję wielu administratorów i lubię wiedzieć, gdzie leżą dane. Przy jednym kliencie i arkuszu z rejestrem czynności pewnie bym tego nie budował.

## Co chciałbym jeszcze dodać?

Ten opis to stan na grudzień 2026 r. System cały czas rozwijam, bo klienci przychodzą z nowymi potrzebami, a ja co jakiś czas znajduję kolejną czynność, którą da się zautomatyzować. Na liście mam teraz kilka pomysłów. Nie obiecuję, że wdrożę wszystkie.

- Rejestr umów powierzenia w Drupalu, połączony z ankietami podmiotów przetwarzających. Dziś umowy żyją w sprawach i w dokumentacji, a chciałbym jednym zapytaniem sprawdzić, z kim administrator ma umowę, do kiedy i kiedy ostatnio oceniałem tego procesora.
- Automatyczny przegląd stron internetowych klientów. Rejestr stron już prowadzę, ale wypełniam go ręcznie. Skrypt mógłby co miesiąc sprawdzać, czy na stronie jest aktualna klauzula informacyjna, jakie pliki cookie ustawia przed wyrażeniem zgody i czy formularze mają to, co powinny.
- Serwer MCP nad API rejestrów. Teraz każdy agent korzysta z mojego klienta w wierszu poleceń. Protokół MCP pozwoliłby podłączyć dowolnego agenta bez pisania dla niego osobnej warstwy, z tymi samymi zakresami uprawnień.
- Powiadomienia w komunikatorze. System wysyła dziś e-maile. Krótka wiadomość o tym, że czeka szkic upoważnienia albo wpłynęło zgłoszenie incydentu, dotarłaby do mnie szybciej niż poczta.
- Poranny przegląd przygotowany przez agenta: otwarte zgłoszenia, upoważnienia, które wkrótce wygasają, sprawy bez ruchu od dwóch tygodni. Hermes ma wbudowane zadania cykliczne, więc to kwestia jednego dobrze napisanego polecenia.
- Stały zestaw testowy dla lokalnego modelu. Zanim wymienię model na nowszy, chcę go przepuścić przez te same fikcyjne umowy i zgłoszenia i porównać wyniki, zamiast oceniać „na oko” po kilku rozmowach.

Za rok ten układ na pewno będzie wyglądał inaczej.

## Najczęściej zadawane pytania

{% include post-faq.html %}
