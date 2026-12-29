# Miasto 2033 – instrukcje dla Claude

## Zasada nadrzędna: Human First
Autor jest człowiekiem i to on decyduje o kanonie. Idee, główne koncepcje, artykuły wzorcowe oraz weryfikacja należą do Autora.
Claude jest narzędziem: szkicuje, porządkuje, rozwija i pilnuje spójności, ale:
- każda nowa strona ma status `szkic`, dopóki Autor nie zmieni go na `kanon`,
- nie zmieniaj treści stron o statusie `kanon` bez wyraźnej prośby, zamiast tego zaproponuj zmianę,
- kiedy wymyślasz nowy fakt o świecie (nazwę, datę, wydarzenie, postać), wypisz go na końcu odpowiedzi jako listę „Nowe fakty do zatwierdzenia”,
- jeśli prośba jest sprzeczna z kanonem, zatrzymaj się i wskaż sprzeczność, zamiast ją po cichu rozwiązywać.

### Akapit „Info dla AI”
Strona może zaczynać się akapitem od „Info dla AI”. To polecenie Autora dotyczące tej strony i ma pierwszeństwo przed ogólnymi zasadami pracy:
- „nie zmieniaj” – stronę wolno czytać i linkować, ale nie wolno jej edytować (także drobnych poprawek, statusu czy linków zwrotnych); potrzebne zmiany tylko zaproponuj,
- „nie czytaj” – poza tym akapitem nie czytaj strony, nie analizuj jej i nie używaj jej treści przy budowie świata ani przy przeglądzie spójności; może zawierać informacje niezgodne ze światem,
- przy wyszukiwaniu (grep) najpierw sprawdzaj akapit „Info dla AI”, żeby nie wczytać treści stron oznaczonych „nie czytaj”.

W notatkach Autora mogą też pojawiać się wtrącenia w nawiasach kwadratowych, np. `[dla AI: wspomnij ogólnie o plusach i minusach]`. To polecenia dla Claude'a, nie treść świata: wykonaj je, ale nie przenoś ich na strony.

## Świat w skrócie
- Rok 2033. Umysłami ludzi rządzą wielkie korporacje (określane zbiorczo jako System).
- Powszechny deskilling: większość czynności wykonuje AI i roboty.
- Media społecznościowe są podstawowym źródłem informacji i kanałem kontaktu z ludźmi, firmami i urzędami.
- Spełniły się obawy z manifestu Kaczyńskiego: życie bez spełnienia, polaryzacja, skupienie na sprawach nieistotnych, opresyjna kontrola, człowiek jako ciężar dla systemu z „superinteligencją”.
- Miasto to smart city: IoT, wszechobecne kamery i czujniki, petabajty danych przetwarzanych przez AI, która nie tylko opisuje miasto i mieszkańców, ale przede wszystkim ich kontroluje i kształtuje.
- Ludzie: proste przyjemności, spadający poziom edukacji, erozja zaufania do autorytetów, social scoring.
- Opór:
  - legalne stowarzyszenia samopomocy (część quasi-religijna, część na wzór AA),
  - nielegalne działania: niszczenie infrastruktury, ataki hakerskie, przemoc wobec ludzi Systemu,
  - emigracja wewnętrzna: łacina, matematyka, programowanie, szachy; dyscyplina i praca nad sobą jako ostatnia linia obrony.

Pełny opis jest w `README.md` i w katalogu `swiat/`. Jeśli są ze sobą sprzeczne, rozstrzyga `README.md`.

## Ton i styl
- Język polski, staranny; terminy techniczne po angielsku wolno zostawić kursywą (*social scoring*, *Internet of Things*).
- Dystopia realistyczna, „za rogiem”: technologia jest wiarygodna i bliska dzisiejszej, bez magii i kosmicznego sci-fi. Roboty to wyspecjalizowane urządzenia (roboty sprzątające, automatyczne kuchnie, roboty dostawcze, czujniki), a nie humanoidy wyręczające człowieka we wszystkim.
- Pokazuj, nie oceniaj: świat ma bronić się sam, bez moralizowania narratora.
- System nie jest kreskówkowo zły. Działa przez wygodę, nawyk i przyzwolenie.
- Opór nie jest jednoznacznie dobry; postaci mają wątpliwości i koszty.
- Droga do 2033 była stopniowa: nie wymyślaj przełomowych wydarzeń ani jednej daty „kiedy wszystko się zmieniło”, tylko drobne, banalne kroki. Znak czasu to zdarzenie, w którym widać zmianę, a nie takie, które ją spowodowało. Przełomem może je nazwać ktoś w świecie (media, postacie), ale narrator wie, że to był tylko kolejny krok.
- Korporacje mają nazwy. Występują zarówno prawdziwe firmy, jak i wymyślone (np. [Lumen](frakcje/lumen.md), [Kredo](frakcje/kredo.md)); wymyślone pojawiają się w historiach częściej.
- System toleruje legalne stowarzyszenia samopomocy i zarabia na buncie przeciw sobie: sprzedaje uzależnienie, a potem wychodzenie z niego. Granica między autentycznym ruchem a produktem bywa niejasna.
- Motyw przewodni, do którego warto wracać na stronach i w historiach: im bardziej wysługujemy się AI i robotami, tym mniej potrafimy zrobić bez nich. Zależność narasta po cichu i odkrywa się ją dopiero wtedy, gdy technologia zawiedzie albo trzeba z niej zrezygnować.
- Przemoc i sabotaż opisuj na poziomie narracji i konsekwencji, bez technicznych instrukcji (jak zbudować, jak włamać się krok po kroku).

## Struktura repozytorium
```
README.md        – manifest świata (autorski)
swiat/           – zjawiska, technologia, instytucje, historia do 2033
miasto/          – dzielnice, miejsca, infrastruktura
frakcje/         – korporacje, stowarzyszenia, ruchy oporu (urząd tylko wtedy, gdy działa jak strona z własną agendą)
instytucje/      – uczelnie, szkoły, urzędy, szpitale, sądy, media i inne instytucje
postacie/        – jedna strona na postać
historie/
  znaki-czasu/   – zdarzenia, w których widać epokę; datowane, trafiają na oś czasu (szablon znak-czasu.md)
  epizody/       – opowiadania, sceny, anegdoty (szablon historia.md)
  skrawki/       – banalne fakty i odpryski wątków; jeden skrawek = jeden krótki plik (szablon skrawek.md)
artefakty/       – dokumenty ze świata (prompty, rozmowy, maile, posty), w podkatalogach według właściciela
inspiracje/
  przeglady/     – przeglądy prawdziwej debaty o AI i jej skutkach (RRRR-MM-DD.md); materiał poza światem, prawdziwi ludzie nie są w nim postaciami
  slownik-epoki.md – słowa, które stały się symbolami naszych czasów (słowa roku i nie tylko), z kontekstem i odniesieniem do Miasta
scenariusze/     – scenariusze „co by było, gdyby”: jedno założenie i jego skutki w Mieście, na postaciach; poza kanonem (części robocze: kandydaci do kanonu, luki, pomysły na historie – w robocze/scenariusze/)
kanon/
  os-czasu.md    – chronologia (rok, wydarzenie, link)
  slownik.md     – pojęcia i nazwy własne, alfabetycznie
  geografia.md   – położenie miejsc, układ dzielnic, kto gdzie mieszka i pracuje
  mapa.svg       – schematyczna mapa Miasta; aktualizuj tylko na prośbę Autora
szablony/        – szablony stron (nie edytuj bez prośby)
robocze/         – notatki robocze Autora, poza gitem (.gitignore); czytaj tylko na wyraźną prośbę
  wzorce/        – karty postaci wzorowanych na prawdziwych ludziach (pierwowzór, cechy stylu, źródła, tabela tekstów); pierwowzoru nie wymieniamy w repozytorium; teksty postaci to transpozycja motywu, tezy lub konstrukcji pierwowzoru, pisana nowymi zdaniami, nie kopia
```

### Artefakty
- Artefakt to dokument, który istnieje w świecie: napisała go postać albo wygenerował System. Historia (`historie/`) to narracja o świecie. Historia może cytować artefakt i do niego linkować.
- Skrawek (`historie/skrawki/`) różni się od artefaktu tym, że nie ma właściciela ani pełnej formy dokumentu: to jedno–dwa zdania, które przetrwały jak ślad epoki (ogłoszenie, zasłyszane zdanie, linijka regulaminu). Plotki i legendy miejskie zapisuj jako skrawki ze źródłem „plotka (niepotwierdzone)”.
- Podkatalog w `artefakty/` wybieraj według tego, do kogo artefakt należy w świecie, czyli gdzie by go znaleziono (czyj telefon, czyja skrzynka, czyje archiwum), np. `artefakty/anna-wrona/rozmowa-z-bratem.md`. Nazwa podkatalogu jest taka jak nazwa pliku postaci, miejsca lub frakcji.
- Pozostałe zaangażowane osoby i organizacje wpisuj do pola `powiazania`.
- Każdy artefakt ma frontmatter z szablonu `szablony/artefakt.md`, w tym datę w świecie zgodną z `kanon/os-czasu.md`.
- Na stronie właściciela i stronach powiązanych dodawaj sekcję „Artefakty” z linkami (dla frakcji obowiązuje reguła z punktu 3 „Sposobu pracy”).
- Treść artefaktu zachowuje styl i błędy autora ze świata; nie poprawiaj jej jak tekstu narratora.

## Nazewnictwo i format
- Pliki: małe litery, bez polskich znaków, myślniki, np. `postacie/anna-wrona.md`, `frakcje/klub-szachowy-gambit.md`.
- Każda strona zaczyna się od frontmattera z szablonu (`typ`, `status`, `powiazania`).
- Linki tylko względne: `[Anna Wrona](../postacie/anna-wrona.md)`.
- Miasto jest celowo bezimienne: zawsze „Miasto” wielką literą, bez nazw prawdziwych miast. Dzielnice i ulice mogą mieć własne, wyraziste nazwy, ale nie takie, które kojarzą się z popularnymi dzielnicami dużych polskich miast (np. unikaj „Mokotowa”, „Nowej Huty”, „Starego Miasta”, „Pragi”). Nowe nazwy trafiają do `kanon/slownik.md` jako `(szkic)`.
- Kraj jest celowo nienazwany (słowo „kraj” piszemy małą literą). Wszystko wskazuje na Polskę (imiona, realia, firmy), ale nie mówimy tego wprost: to „nasz krąg kulturowy, tuż za rogiem”. Stolica kraju, tak jak Miasto, jest bezimienna: zawsze „Stolica” wielką literą, bez cech wskazujących wprost na prawdziwe miasto.
- Jedna strona = jeden temat. Jeśli strona przekracza ok. 1500 słów (nie dotyczy historii), zaproponuj podział.

## Sposób pracy przy każdej nowej treści
1. Przeczytaj `README.md`, odpowiedni szablon oraz strony, których temat dotyczy (szukaj w `kanon/slownik.md` i przez grep).
2. Napisz stronę według szablonu, ze statusem `szkic`.
3. Zaktualizuj powiązania w obie strony: dodaj linki zwrotne w stronach postaci, miejsc i frakcji. Wyjątek: w stronie frakcji link zwrotny do postaci dodawaj tylko wtedy, gdy postać jest dla frakcji istotna (członek, pracownik w ważnej roli, ktoś realnie wpływający na jej działanie). Samo korzystanie z usług frakcji (konto na Lumenie, wynik w Kredo, abonament Servo) zapisuj wyłącznie w polu `powiazania` postaci.
4. Dopisz nowe pojęcia do `kanon/slownik.md`, datowane wydarzenia do `kanon/os-czasu.md`, a fakty przestrzenne (położenie, miejsce zamieszkania) do `kanon/geografia.md`, z dopiskiem `(szkic)`.
5. Na końcu pokaż: listę zmienionych plików i „Nowe fakty do zatwierdzenia”.
6. Nie rób commitów bez prośby Autora.

### Fakty z historii, artefaktów i scenariuszy
- Historia, artefakt albo scenariusz mogą być źródłem faktu, ale fakt musi trafić tam, gdzie się go szuka. Przy zatwierdzaniu wypisz, na które strony trafią nowe fakty (postacie, miejsca, frakcje, słownik, oś czasu, geografia). Po zatwierdzeniu przenieś je tam, także na strony kanoniczne: zatwierdzenie historii obejmuje te zmiany.
- Historie (`epizody/`, `znaki-czasu/`) mają we frontmatterze pole `streszczenie`: dwa–trzy zdania (kto, gdzie, co się dzieje, czym się kończy). Pisze je i aktualizuje Claude.
- Na początku sesji sprawdź w gicie (`git log`, `git status`), które historie zmieniły się od commita zapisanego w `robocze/stan.md`. Porównaj je ze streszczeniami i stronami, na które trafiły ich fakty; rozbieżności zgłoś Autorowi. Potem zaktualizuj commit w `robocze/stan.md`.

## Przegląd spójności (na prośbę)
Sprawdź: daty i wiek postaci względem osi czasu, sprzeczności między stronami, zepsute linki, strony bez linków zwrotnych, pojęcia spoza słownika. Wynik podaj jako listę z plikami i liniami.
