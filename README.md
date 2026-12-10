# Rejestr Wjazdów

👉 **[Pobierz instalator Rejestr Wjazdów v1.0.0 (Windows x64)](https://github.com/rejestrwjazdow/RejestrWjazdow/releases/download/v1.0.0/REJESTR_WJAZDOW_Setup.exe)**

🎬 **Prezentacja programu:**  
https://youtu.be/w3gRdfqReO4

💻 **Repozytorium projektu:**  
https://github.com/rejestrwjazdow

**Lokalny system ANPR/LPR do odczytu tablic rejestracyjnych, ewidencji pojazdów i obsługi wjazdów z kamer IP.**

Wersja dokumentacji: **1.0.0** · Platforma: **Windows 10/11 x64**

Rejestr Wjazdów służy do obserwacji wjazdów i wyjazdów, automatycznego wykrywania pojazdów oraz odczytywania numerów rejestracyjnych z obrazu kamer. Program uruchamia się na komputerze użytkownika, a obsługa odbywa się przez lokalny panel w przeglądarce.

Nie wymaga zewnętrznej platformy chmurowej ani osobnego serwera bazodanowego. Obrazy, historia zdarzeń i dane programu są przechowywane lokalnie.

Dostępny jest bezpłatny, **7-dniowy okres testowy**, który pozwala sprawdzić działanie programu na własnym komputerze i z własnymi kamerami. Czas okresu próbnego zaczyna być liczony dopiero po kliknięciu przez użytkownika przycisku aktywacji. Informacje o uruchomieniu testu znajdują się w sekcji „Aktywacja licencji”.

---

## Najważniejsze funkcje

- **Obsługa kamer IP** – odczyt obrazu ze strumieni RTSP oraz kompatybilnych źródeł HLS/M3U8 - ciągły strumień.
- **Automatyczna detekcja pojazdów i tablic** – lokalizowanie pojazdów, wyszukiwanie tablic oraz odczytywanie numerów.
- **Wielosilnikowe rozpoznawanie OCR** – porównywanie wyników kilku silników, łączenie odczytów z kolejnych klatek i weryfikowanie zgodności znaków.
- **Tablice zagraniczne** – obsługa wielu europejskich formatów rejestracyjnych, z możliwością ustawienia kraju priorytetowego.
- **Tablice dwurzędowe** – dodatkowe warianty analizy górnego i dolnego wiersza, przydatne m.in. dla motocykli i tablic o nietypowym układzie.
- **Historia przejazdów** – zapisywanie daty, godziny, nazwy kamery, odczytanego numeru i informacji o rozpoznaniu.
- **Zdjęcia dokumentujące zdarzenia** – zapisywanie wycinków tablic oraz pełnych klatek z kamery w oryginalnej rozdzielczości.
- **Biała i czarna lista** – oznaczanie wybranych numerów oraz lokalne powiadomienia o ich rozpoznaniu.
- **Reguły obowiązywania wpisów** – możliwość ustawienia dat, dni tygodnia, przedziałów godzinowych i limitów jednorazowego wykorzystania.
- **Baza danych SQLite** – dodatkowy lokalny magazyn historii, sugestii OCR, harmonogramów i konfiguracji parkingów.
- **Parkingi** – tworzenie obiektów, określanie liczby miejsc i przypisywanie kamer wjazdowych oraz wyjazdowych.
- **Raporty i eksport danych** – przeglądanie historii oraz eksportowanie danych do plików CSV.
- **Powiadomienia na telefon** – osobny panel mobilny dostępny w lokalnej sieci Wi-Fi.
- **Parowanie telefonu kodem QR** – wygodne i zabezpieczone połączenie telefonu z komputerem.
- **Sterowanie szlabanami i bramami** – obsługa ręcznego i automatycznego wydawania poleceń kompatybilnym sterownikom.
- **Obsługa wielu sterowników** – możliwość skonfigurowania kilku urządzeń niezależnie od siebie.
- **Konfiguracja programu** – zarządzanie kamerami, priorytetem kraju, archiwizacją, trybem pracy AI i pozostałymi ustawieniami z panelu.
- **Autostart** – możliwość automatycznego uruchamiania programu po zalogowaniu do Windows.

Wynik OCR zależy m.in. od jakości obrazu, ostrości, oświetlenia, kąta ustawienia kamery, prędkości pojazdu i stanu tablicy. Program wykorzystuje kilka mechanizmów weryfikacji, ale odczyt automatyczny należy traktować jako pomoc dla operatora, a nie gwarancję bezbłędnej identyfikacji.

## Rozpoznawanie tablic rejestracyjnych

Silnik AI wykorzystuje detektor tablic oraz kilka silników OCR, których wyniki są porównywane i łączone w celu uzyskania bardziej wiarygodnego odczytu.

### Polska i tablice zagraniczne

Program rozpoznaje polskie formaty rejestracyjne oraz formaty ponad 40 innych państw objętych aktualnymi wzorcami.

Wśród obsługiwanych oznaczeń znajdują się m.in.:

- Polska (PL)
- Niemcy (DE)
- Czechy (CZ)
- Szwajcaria (CH)
- Ukraina (UA)
- Francja (FR)
- Wielka Brytania (UK)
- Austria (AT)
- Holandia (NL)
- Włochy (IT)
- Hiszpania (ES)
- Portugalia (PT)

Lista obejmuje również inne państwa europejskie.

W panelu można wybrać kraj priorytetowy. Nie wyłącza to pozostałych krajów – wszystkie obsługiwane formaty są nadal analizowane. Priorytet pomaga rozstrzygać niejednoznaczne odczyty.

### Tablice dwurzędowe

Dla tablic składających się z dwóch wierszy stosowane są osobne warianty analizy górnej i dolnej części oraz dodatkowy wariant łączący obie części w jeden obraz.

Pozwala to zwiększyć możliwości odczytu tablic, których znaki są rozmieszczone inaczej niż w standardowych tablicach jednorzędowych.

---

## Panel główny

Panel Rejestru Wjazdów pozwala zarządzać całym programem z poziomu przeglądarki internetowej.

### Widok panelu – kamery

Panel Rejestru Wjazdów – podgląd kamer, status połączeń i bieżące działanie systemu.

### Widok panelu – historia i raporty

Przeglądanie rozpoznanych numerów, zdjęć, danych zdarzeń i zestawień.

### Widok panelu – sterowanie szlabanami

Konfiguracja urządzeń, reguł działania oraz ręczne wydawanie poleceń.

### Widok panelu – baza SQLite

Status lokalnej bazy danych, potwierdzone odczyty i niepotwierdzone sugestie OCR.

---

## Instalacja i pierwsze uruchomienie

1. Pobierz instalator `REJESTR_WJAZDOW_Setup.exe` z sekcji wydań projektu.
2. Uruchom instalator i przejdź przez kolejne kroki konfiguratora.
3. Po instalacji uruchom program ze skrótu w menu Start lub z pulpitu.
4. Program otworzy lokalny panel w przeglądarce. Domyślny adres to:

   `http://127.0.0.1:8765`

5. Przejdź do aktywacji licencji, a następnie dodaj swoje kamery w panelu.

## Informacja o Windows SmartScreen

Jeżeli podczas uruchamiania instalatora Windows wyświetli komunikat Microsoft Defender SmartScreen, nie musi to oznaczać, że program zawiera zagrożenie.

Rejestr Wjazdów jest niezależnym projektem, a instalator nie posiada obecnie płatnego certyfikatu podpisu cyfrowego. Dlatego Windows może wyświetlać informację o nieznanym wydawcy lub braku rozpoznanej reputacji pliku. Jest to możliwe w przypadku nowych i mniej rozpowszechnionych programów.

Instalator został dodatkowo przeskanowany przez serwisy VirusTotal i Jotti. W przedstawionych wynikach nie odnotowano wykryć.

Program został przygotowany z myślą o lokalnym działaniu na komputerze użytkownika. Instalator pobieraj z oficjalnego repozytorium projektu i zawsze sprawdzaj, czy pobierasz właściwe wydanie.

## Wyniki skanowania instalatora

Instalator `REJESTR_WJAZDOW_Setup.exe` został przeskanowany przez dwa serwisy antywirusowe. Na przedstawionych zrzutach nie odnotowano wykryć.

**VirusTotal – 0/49 wykryć**

![Wynik skanowania instalatora w VirusTotal](assets/virus22.png)

Zrzut przedstawia wynik VirusTotal dla pliku `REJESTR_WJAZDOW_Setup.exe`: 0 z 49 silników oznaczyło plik jako złośliwy.

**Jotti – 0/13 wykryć**

![Wynik skanowania instalatora w Jotti](assets/virus11.png)

Zrzut przedstawia raport Jotti dla tego samego instalatora: 0 z 13 skanerów wykryło infekcję.

Wyniki dotyczą konkretnego pliku i stanu baz skanerów z dnia 6 grudnia 2026 r.

---

## Konfiguracja kamer IP

Do dodania kamery potrzebny jest adres strumienia wideo, a nie tylko adres strony WWW służącej do konfiguracji kamery.

Przykładowy ogólny format RTSP:

```text
rtsp://UŻYTKOWNIK:HASŁO@ADRES_IP:554/ŚCIEŻKA_STRUMIENIA
```

Przykład pokazuje jedynie układ adresu. Dokładna ścieżka strumienia zależy od producenta, modelu i konfiguracji kamery. Dane logowania oraz adres IP należy zastąpić własnymi wartościami.

Program może również obsługiwać kompatybilne adresy HLS/M3U8 oraz wybrane źródła transmisji internetowych.

Przed dodaniem kamery sprawdź, czy komputer z programem ma dostęp do jej strumienia w sieci lokalnej, czy RTSP jest włączony oraz czy używasz poprawnej nazwy użytkownika i hasła. Adres panelu WWW kamery, np. `http://192.168.1.50`, zwykle nie jest adresem RTSP.


### Przygotowanie kamery do odczytu tablic

Sama poprawna konfiguracja adresu RTSP nie wystarczy. Przed uruchomieniem rozpoznawania ustaw kamerę tak, aby tablice były wyraźne w miejscu, w którym pojazd wjeżdża lub wyjeżdża.

1. **Ustawienie i kąt kamery** – skieruj kamerę na konkretny pas lub tor przejazdu. W miarę możliwości ustaw ją możliwie na wprost tablicy. Unikaj dużego kąta z boku oraz bardzo wysokiego montażu, ponieważ perspektywa może zniekształcać znaki.
2. **Kadr i odległość** – nie obejmuj zbyt szerokiego obszaru. Tablica powinna być odpowiednio duża i czytelna na obrazie. Jako praktyczny punkt odniesienia warto dążyć do około 100–150 pikseli szerokości tablicy w obrazie; nie jest to gwarancja odczytu, ponieważ znaczenie mają również ostrość, kompresja i oświetlenie.
3. **Migawka / czas ekspozycji** – przy ruchu pojazdów skróć czas migawki, aby ograniczyć rozmycie. Jako ustawienie początkowe można sprawdzić 1/500 s, a przy szybszym ruchu 1/1000 s. Po skróceniu migawki skontroluj jasność obrazu – w razie potrzeby popraw oświetlenie lub doświetlenie, zamiast pozwalać kamerze na mocne rozmywanie obrazu.
4. **Ostrość** – ustaw ostrość na obszarze przejazdu, w którym tablica będzie najczęściej widoczna. Po zmianie położenia kamery lub zoomu sprawdź ostrość ponownie.
5. **Rozdzielczość i strumień** – do analizy wybierz strumień o wystarczającej rozdzielczości. Jeżeli kamera udostępnia strumień główny i pomocniczy, sprawdź, który daje wyraźniejszą tablicę. Unikaj nadmiernej kompresji.
6. **Dzień i noc** – sprawdź obraz zarówno w dzień, jak i po zmroku. Zwróć uwagę na odbicia od tablic, prześwietlenia, reflektory pojazdów i działanie oświetlacza IR. Ustaw ekspozycję tak, aby znaki na tablicy nie były całkowicie białą plamą.
7. **Test przed uruchomieniem** – wykonaj kilka próbnych przejazdów z różną prędkością i sprawdź zapisane pełne klatki oraz wycinki tablic. Dopiero po takim teście dobierz końcowe ustawienia kamery.

Nazwy i dostępność ustawień migawki, ekspozycji, WDR, IR oraz strumienia zależą od producenta i modelu kamery. Podane czasy migawki są wartościami startowymi do testów, a nie uniwersalnym ustawieniem dla każdej instalacji.

## Aktywacja licencji

Aktywacja odbywa się za pomocą pliku licencji i nie wymaga stałego połączenia z internetowym serwerem licencyjnym.

Przed zakupem można skorzystać z bezpłatnego 7-dniowego okresu testowego. Aby go uruchomić, skontaktuj się z wydawcą i poproś o plik licencji testowej. Test jest aktywowany w taki sam sposób jak standardowa licencja.

1. Przy pierwszym uruchomieniu przejdź do ekranu aktywacji.
2. Użyj przycisku **KOPIUJ MÓJ IDENTYFIKATOR**, aby skopiować identyfikator komputera wyświetlony przez program.
3. Przekaż identyfikator wydawcy, korzystając z oficjalnego kanału kontaktu.
4. Otrzymasz plik licencji z rozszerzeniem `.licencjaRW` – testowy albo standardowy. Zapisz go na komputerze.
5. Wróć do programu, wybierz otrzymany plik i naciśnij **AKTYWUJ LICENCJĘ**.
6. Po poprawnej weryfikacji program uruchomi kamery i analizę AI.

### Czas aktywacji i ważności

Czas licencji zaczyna być liczony dopiero w chwili, gdy użytkownik kliknie **AKTYWUJ LICENCJĘ** w programie. Samo wystawienie lub pobranie pliku nie rozpoczyna okresu ważności.

Wydawca może określić czas licencji w minutach, godzinach lub dniach — minimalny okres może wynosić 1 minutę — albo ustawić licencję bezterminową. Plik może mieć również opcjonalny termin, do którego można go aktywować. Domyślnie taki limit nie jest ustawiony.

Przed aktywacją program informuje, że po rozpoczęciu liczenia czasu nie można go zatrzymać. Po aktywacji wyświetla przyznany okres oraz datę i godzinę wygaśnięcia.

Ponowna próba aktywacji tego samego pliku, usunięcie danych programu ani użycie innego konta Windows nie rozpoczynają okresu od nowa. Stan czasu licencji jest zapisywany i weryfikowany w kilku miejscach. Cofnięcie daty lub czasu systemowego może spowodować zablokowanie licencji.

### Wygaśnięcie licencji

Po wygaśnięciu licencji program przechodzi ponownie do ekranu aktywacji i wyświetla komunikat **„Licencja wygasła”** oraz możliwość wskazania kolejnego pliku licencji. Aplikacja nie zamyka się całkowicie.

Do czasu aktywowania nowego, prawidłowego pliku kamery i analiza AI pozostają wyłączone. Po poprawnej aktywacji nowej licencji ich działanie jest automatycznie wznawiane.

### Format pliku i zgodność

Nowe pliki licencji mają rozszerzenie `.licencjaRW`. Wcześniejsze pliki `.oko` pozostają obsługiwane przez aktualny mechanizm licencji, więc istniejące licencje nie tracą ważności wyłącznie z powodu zmiany rozszerzenia.

Licencja jest podpisana cyfrowo i przypisana do identyfikatora komputera. Może określać okres ważności, termin aktywacji oraz maksymalną liczbę aktywnych kamer. Nie edytuj pliku licencji ręcznie – zmiana jego zawartości unieważnia podpis.

W razie wymiany komputera lub problemów z aktywacją napisz na adres kontaktowy podany w sekcji Kontakt.

## Panel sterowania

Panel jest uruchamiany lokalnie na komputerze, na którym działa aplikacja. Domyślnie dostępny jest pod adresem `http://127.0.0.1:8765`. Adres 127.0.0.1 oznacza ten sam komputer – panel nie jest wystawiany automatycznie do sieci lokalnej ani do internetu.

W panelu można:

- przeglądać podgląd i status skonfigurowanych kamer;
- dodawać, edytować i wyłączać źródła obrazu;
- ustawić kraj priorytetowy dla rozpoznawania tablic;
- wybrać tryb pracy silnika AI;
- przeglądać historię zdarzeń i powiązane obrazy;
- wyszukiwać wpisy oraz pobierać dane i raporty CSV;
- zarządzać białą i czarną listą tablic;
- tworzyć harmonogramy obowiązywania wpisów;
- przeglądać powiadomienia o rozpoznanych numerach;
- konfigurować i obsługiwać sterowniki szlabanów;
- zarządzać parkingami i przypisanymi do nich kamerami;
- sprawdzać stan bazy SQLite oraz przeglądać niepotwierdzone propozycje OCR;
- ustawić okres przechowywania danych;
- włączyć automatyczne uruchamianie programu wraz z Windows;
- zmieniać język interfejsu.

Biała lista i czarna lista służą do oznaczania numerów, które mają wywoływać powiadomienia po rozpoznaniu. Dla wpisów można dodatkowo skonfigurować terminy obowiązywania, konkretne dni tygodnia, godziny i limity jednorazowego wykorzystania.

Listy nie są samodzielnym systemem kontroli dostępu – działanie automatycznego sterowania szlabanem zależy od konfiguracji reguł i podłączonego sterownika.

## Powiadomienia na telefon

Rejestr Wjazdów umożliwia korzystanie z osobnego panelu powiadomień na telefonie. Dzięki temu można sprawdzać informacje o pojazdach rozpoznanych na białej i czarnej liście bez konieczności otwierania głównego panelu na komputerze.

Połączenie odbywa się w lokalnej sieci Wi-Fi lub LAN. Telefon i komputer muszą być podłączone do tej samej sieci.

### Pierwsze połączenie telefonu

1. Uruchom Rejestr Wjazdów na komputerze.
2. Przejdź do funkcji powiadomień Wi-Fi.
3. Włącz usługę i wygeneruj kod QR.
4. Zeskanuj kod telefonem.
5. Wprowadź hasło administratora i dokończ parowanie.

Kod QR jest jednorazowy i wygasa po 120 sekundach. Po sparowaniu telefon może ponownie otwierać panel bez każdorazowego skanowania kodu, o ile nie zostaną usunięte zapisane dane witryny lub cofnięte uprawnienia urządzenia.

### Jak działają powiadomienia?

- Telefon wyświetla informacje o dopasowaniach z białej i czarnej listy.
- Można korzystać z obu rodzajów powiadomień zgodnie z konfiguracją.
- Połączenie przeznaczone jest do prywatnej sieci lokalnej, a nie do publicznego internetu.
- Lista zdarzeń odświeża się co kilka sekund, gdy panel jest otwarty na pierwszym planie.
- Nie są to systemowe powiadomienia push.
- Po zamknięciu strony lub przejściu przeglądarki w tło aktualizowanie może zostać wstrzymane.
- Panel mobilny służy do powiadomień i nie udostępnia pełnego panelu komputerowego, kamer, archiwum ani sterowania szlabanem.

Do korzystania z funkcji zalecana jest zaufana, zabezpieczona sieć Wi-Fi.

## Sterowanie szlabanem

Rejestr Wjazdów posiada moduł umożliwiający integrację z kompatybilnymi sterownikami szlabanów i bram.

W zależności od zastosowanego urządzenia i konfiguracji możliwe jest:

- ręczne wydawanie polecenia otwarcia;
- automatyczne sterowanie na podstawie skonfigurowanych reguł;
- wykorzystanie rozpoznanych numerów rejestracyjnych w logice sterowania;
- obsługa kilku urządzeń sterujących;
- osobna konfiguracja komunikacji dla poszczególnych sterowników;
- sprawdzanie historii wykonanych poleceń.

Moduł obsługuje następujące sposoby komunikacji:

- HTTP;
- TCP;
- UDP;
- Modbus TCP;
- port szeregowy USB/COM.

Dostępny jest również tryb symulacji, pozwalający sprawdzić reguły działania bez podłączania rzeczywistego urządzenia.

Do działania tej funkcji wymagany jest kompatybilny sterownik lub moduł przekaźnikowy, prawidłowe podłączenie i odpowiednia konfiguracja. Sam program nie zawiera fizycznego sterownika szlabanu.

Ważne: dostępność i sposób działania sterowania zależą od konkretnego urządzenia, jego możliwości oraz konfiguracji. Przed podłączeniem rzeczywistego szlabanu należy sprawdzić działanie poleceń w bezpiecznych warunkach. Nie należy traktować samego rozpoznania tablicy jako gwarancji, że szlaban może bezpiecznie otworzyć przejazd.

## Parkingi

Program zawiera dodatkowy moduł zarządzania parkingami, który można skonfigurować bez konieczności korzystania z tej funkcji.

Możliwe jest:

- tworzenie kilku niezależnych parkingów;
- nadawanie im własnych nazw;
- określanie liczby dostępnych miejsc;
- przypisywanie wybranych kamer do konkretnych parkingów;
- określanie roli kamery jako wjazdowej lub wyjazdowej;
- rejestrowanie zdarzeń wjazdu i wyjazdu;
- wyświetlanie informacji o zajętości oraz wolnych miejscach;
- eksportowanie danych parkingowych do CSV.

Licznik zajętości wymaga prawidłowo przypisanych kamer i zdarzeń z rozpoznanym kierunkiem. Samo dodanie kamery nie oznacza jeszcze automatycznego naliczania wjazdów i wyjazdów.

Moduł parkingów jest opcjonalny – program może działać normalnie bez tworzenia jakiegokolwiek parkingu.

## Baza danych SQLite

Rejestr Wjazdów wykorzystuje lokalną bazę SQLite do przechowywania dodatkowych danych programu.

SQLite jest wbudowaną bazą danych. Nie wymaga instalowania osobnego serwera ani utrzymywania połączenia z internetem.

Baza tworzona jest automatycznie w katalogu danych programu pod nazwą:

`rejestr_danych.sqlite3`

W bazie przechowywane są:

- kopie potwierdzonych odczytów;
- niepotwierdzone propozycje rozpoznania OCR;
- dodatkowe informacje o odczytach, kamerach i zgodności silników;
- konfiguracje parkingów i zdarzenia parkingowe;
- harmonogramy białej i czarnej listy;
- limity jednorazowego wykorzystania wpisów.

Przy uruchomieniu program może zaimportować dotychczasowe rekordy historii CSV do SQLite. Oryginalny plik CSV pozostaje zachowany.

### Niepotwierdzone sugestie OCR

Program może zapisywać sensowne kandydatury rozpoznania, które nie przeszły pełnego progu potwierdzenia.

Takie propozycje trafiają do oddzielnego zestawienia. Nie są traktowane jako potwierdzone tablice, nie uruchamiają powiadomień i nie sterują szlabanem.

Dzięki temu można sprawdzić część przypadków, w których OCR zebrał kilka zgodnych wskazań, ale nie uzyskał wystarczającej pewności do automatycznego zatwierdzenia.

### Eksport i kopia zapasowa

W panelu dostępne są osobne eksporty:

- historii SQLite;
- niepotwierdzonych sugestii OCR;
- danych parkingowych.

SQLite działa obecnie równolegle z dotychczasowym zapisem CSV. Główny ekran „Historia tablic” nadal korzysta z istniejącej historii CSV, a SQLite przechowuje dodatkową kopię potwierdzonych odczytów i dane rozszerzonych modułów.

Przed ręcznym kopiowaniem pliku bazy zatrzymaj program i skopiuj `rejestr_danych.sqlite3` razem z ewentualnymi plikami `-wal` i `-shm`. Nie usuwaj ani nie edytuj pliku bazy podczas pracy programu.

## Dane użytkownika i aktualizacje

Program zapisuje ustawienia, konfigurację kamer, historię, listy tablic, powiadomienia, obrazy, logi, plik aktywnej licencji i dane dodatkowych modułów w katalogu danych użytkownika.

W standardowej instalacji dane użytkownika są przechowywane w katalogu:

`%LOCALAPPDATA%\Rejestr Wjazdów\Dane`

Przed aktualizacją, reinstalacją systemu Windows lub przeniesieniem programu na inny komputer wykonaj kopię zapasową całego katalogu danych.

Nie usuwaj go ręcznie, jeżeli chcesz zachować historię i konfigurację.

### Aktualizacja do nowszej wersji

Aby zaktualizować program, pobierz i uruchom nowszy instalator Rejestru Wjazdów. Nie trzeba wcześniej odinstalowywać poprzedniej wersji. Instalator aktualizuje pliki programu w dotychczasowej lokalizacji instalacji.

Przed uruchomieniem instalatora zamknij Rejestr Wjazdów. Jeżeli instalator poprosi o wskazanie folderu, wybierz dotychczasową lokalizację programu, aby uniknąć utworzenia drugiej instalacji.

Dane użytkownika są przechowywane poza katalogiem instalacyjnym, dlatego standardowa aktualizacja nie powinna usuwać licencji, ustawień, konfiguracji kamer, historii, bazy SQLite ani zapisanych obrazów. Mimo to przed aktualizacją zalecane jest wykonanie kopii zapasowej katalogu danych.

## Wymagania i wykorzystanie GPU

- Windows 10 lub Windows 11, system 64-bitowy.
- Komputer z dostępem sieciowym do kamer IP.
- Wystarczająca ilość pamięci RAM i wolnego miejsca na dysku – zapotrzebowanie rośnie wraz z liczbą kamer, rozdzielczością i ilością zapisywanych obrazów.
- Sterownik karty graficznej zgodny z DirectX 12/DirectML, jeśli ma być używana akceleracja detekcji.

Detekcja oparta na modelach ONNX może korzystać z DirectML, jeżeli odpowiedni dostawca jest dostępny w systemie. Gdy akceleracja nie jest dostępna, program może użyć CPU.

Rozpoznawanie tekstu OCR w aktualnej konfiguracji jest wykonywane na CPU, dlatego sama karta graficzna nie eliminuje obciążenia procesora.

Rzeczywista wydajność zależy od komputera, sterowników, liczby kamer, rozdzielczości strumieni, liczby klatek i warunków obrazu. Nie ma jednej gwarantowanej liczby obsługiwanych kamer dla każdego komputera.

## Prywatność i bezpieczeństwo

Panel aplikacji działa lokalnie i nasłuchuje na interfejsie `127.0.0.1`. Obraz z kamer jest pobierany ze skonfigurowanych źródeł, a zdarzenia i pliki wynikowe są zapisywane w katalogu danych użytkownika.

Dane historii i baza SQLite pozostają na komputerze użytkownika. Program nie wymaga zewnętrznego serwera bazodanowego ani chmurowego magazynu danych.

Dostęp do komputera, folderu danych i haseł do kamer powinien być ograniczony do upoważnionych osób.

Funkcja powiadomień na telefon jest przeznaczona do pracy w lokalnej sieci użytkownika. Nie oznacza automatycznego udostępnienia głównego panelu w internecie.

Użytkownik odpowiada za posiadanie odpowiednich uprawnień do obsługiwanych kamer i za zgodne z prawem korzystanie z obrazu oraz danych rejestracyjnych. Nie publikuj identyfikatorów komputerów, plików licencji, haseł do kamer, zrzutów z monitoringu ani logów zawierających dane klientów w publicznych zgłoszeniach.

## Komponenty zewnętrzne i licencje

Program wykorzystuje własne rozwiązania oraz biblioteki i modele udostępniane przez inne projekty.

Każdy zewnętrzny komponent zachowuje swoją oryginalną licencję, informacje o autorach i wymagane noty. Nie oznacza to automatycznie, że cały Rejestr Wjazdów jest udostępniany na licencji wykorzystywanej przez jedną z bibliotek.

Najważniejsze komponenty:

| Komponent | Licencja / zakres |
|---|---|
| Model detekcji tablic `plate_detector.onnx` | Apache License 2.0 zadeklarowana przez projekt źródłowy; dołączona jest również jego nota NOTICE |
| Model detekcji pojazdów `vehicle_yolox_s.onnx` | Projekt YOLOX – Apache License 2.0; pochodzenie konkretnego pliku należy sprawdzić przy każdym wydaniu |
| RapidOCR | Apache-2.0 dla biblioteki; modele OCR mają własne noty |
| fast-plate-ocr | MIT dla biblioteki; licencję dołączonego modelu należy sprawdzać oddzielnie |
| ONNX Runtime | MIT |
| OpenCV | Apache-2.0 od wersji 4.5.0; starsze wersje mają inne warunki |
| NumPy | BSD-3-Clause dla głównego projektu; pakiety binarne mogą zawierać dodatkowe komponenty |
| cryptography | Apache-2.0 lub BSD-3-Clause |
| CFFI | MIT No Attribution / MIT, zależnie od wydania |
| PyInstaller | GPL-2.0 z wyjątkiem pozwalającym na pakowanie aplikacji; wybrane pliki mają osobne warunki |

Licencje modeli OCR i dodatkowych wag mogą różnić się od licencji samych bibliotek. Dotyczy to również innych bibliotek pomocniczych i zależności przechodnich używanych przez program.

Ważna uwaga dotycząca modeli OCR: nota `LICENSES/NOTICE-open-lpr.txt` opisuje również pliki `plate_ocr_ppocrv5_mobile.onnx` i `plate_ocr_dict.json` jako konwersje modelu PaddleOCR. W nocie wskazano, że dokładnego wydania źródłowego nie udało się ustalić. Plik modelu i słownik stanowią parę i powinny być używane razem. Deklaracja Apache-2.0 na poziomie projektu nie zastępuje weryfikacji pochodzenia konkretnego wydania.

Szczegółowy wykaz rozpoznanych komponentów, źródeł, wersji i warunków licencyjnych znajduje się w:

- `THIRD_PARTY_LICENSES.md` – wykaz rozpoznanych bibliotek, modeli, źródeł i ich licencji.
- `LICENSES/Apache-2.0.txt` – tekst licencji Apache License 2.0.
- `LICENSES/NOTICE-open-lpr.txt` – oryginalna nota projektu open-lpr dotycząca pochodzenia detektora tablic i artefaktów OCR.

W aktualnym repozytorium nie ma osobnego pliku `LICENSE` określającego warunki korzystania z całego programu. Warunki korzystania z Rejestru Wjazdów są przekazywane odrębnie przez wydawcę. Nie należy traktować licencji bibliotek ani modeli jako licencji na cały program.

Dla modelu `plate_detector.onnx` zachowywana jest także oryginalna nota upstream dotycząca pochodzenia modelu i danych treningowych.

Licencje Apache-2.0, MIT i BSD-3-Clause dopuszczają określone formy wykorzystania i redystrybucji komponentów również w projektach komercyjnych, przy zachowaniu wymaganych informacji o autorach, licencjach i notach.

**Warunki korzystania z samego programu Rejestr Wjazdów są określane odrębną licencją wydawcy.** Dostępne okresy aktywacji, zakres korzystania z programu, limity urządzeń, aktualizacje i warunki zastosowania komercyjnego określa licencja przekazywana użytkownikowi.

Samo udostępnienie repozytorium do wglądu nie oznacza automatycznego udzielenia prawa do kopiowania, modyfikowania, dalszego rozpowszechniania lub odsprzedaży oryginalnego programu.

Licencje komponentów zewnętrznych nie zastępują licencji użytkownika Rejestru Wjazdów.

## Kontakt

**Projekt:** Rejestr Wjazdów

**E-mail:** rejestrwjazdow@gmail.com

**Zgłaszanie problemów:** napisz na powyższy adres. W wiadomości podaj wersję programu i opisz problem. Przed wysłaniem logów lub zrzutów ekranu usuń z nich hasła, identyfikatory licencji i inne dane wrażliwe.
