# Rejestr Wjazdów

### 👉 [Pobierz instalator Rejestr Wjazdów v1.0.0 (Windows x64)](../../releases/latest)

**Lokalny system ANPR/LPR do odczytu tablic rejestracyjnych z kamer IP**

Wersja dokumentacji: **1.0.0** · Platforma: **Windows 10/11 x64**

Rejestr Wjazdów służy do obserwacji wjazdów i wyjazdów, automatycznego wykrywania pojazdów oraz odczytywania numerów rejestracyjnych z obrazu kamer. Program uruchamia się na komputerze użytkownika, a obsługa odbywa się przez lokalny panel w przeglądarce.

Dostępny jest **bezpłatny, 7-dniowy okres testowy**, który pozwala sprawdzić działanie programu na własnym komputerze i z własnymi kamerami. Informacje o uruchomieniu testu znajdują się w sekcji „Aktywacja licencji”.

## Najważniejsze funkcje

- Obsługa strumieni wideo z kamer IP, przede wszystkim RTSP.
- Detekcja pojazdów i obszarów tablic rejestracyjnych oraz odczyt tekstu przez moduły OCR.
- Historia zdarzeń z datą, godziną, nazwą kamery, odczytanym numerem i informacją o wyniku rozpoznania.
- Zapisywanie wycinków tablic oraz pełnych klatek powiązanych ze zdarzeniami.
- Wyszukiwanie i przeglądanie historii oraz eksport danych i raportów do CSV.
- Biała i czarna lista numerów rejestracyjnych wraz z lokalnymi powiadomieniami o dopasowaniu.
- Powiadomienia na telefon za pomocą osobnego panelu mobilnego w lokalnej sieci Wi-Fi.
- Parowanie telefonu z komputerem za pomocą kodu QR.
- Możliwość ręcznego sterowania podłączonym szlabanem.
- Możliwość automatycznego sterowania szlabanem na podstawie skonfigurowanych reguł i rozpoznanych tablic.
- Obsługa różnych sposobów komunikacji ze sterownikami szlabanów.
- Konfiguracja kamer, ustawień działania i przechowywania danych z poziomu panelu.

Wynik OCR zależy m.in. od jakości obrazu, ostrości, oświetlenia, kąta ustawienia kamery, prędkości pojazdu i stanu tablicy. Odczyt automatyczny należy traktować jako pomoc dla operatora, a nie gwarancję bezbłędnej identyfikacji.

## Panel główny

### Widok panelu — kamery

![Panel Rejestru Wjazdów — widok kamer](assets/kamera.png)

### Widok panelu — sterowanie szlabanem

![Panel Rejestru Wjazdów — sterowanie szlabanem](assets/szlaban.png)

## Instalacja i pierwsze uruchomienie

1. Pobierz instalator `REJESTR_WJAZDOW_Setup.exe` z sekcji wydań projektu.
2. Uruchom instalator i przejdź przez kolejne kroki konfiguratora.
3. Po instalacji uruchom program ze skrótu w menu Start lub z pulpitu.
4. Program otworzy lokalny panel w przeglądarce. Domyślny adres to:

`http://127.0.0.1:8765`

### Informacja o Windows SmartScreen

Jeżeli podczas uruchamiania instalatora Windows wyświetli komunikat Microsoft Defender SmartScreen, nie musi to oznaczać, że program zawiera zagrożenie.

Rejestr Wjazdów jest niezależnym projektem, a instalator nie posiada obecnie płatnego certyfikatu podpisu cyfrowego. Dlatego Windows może wyświetlać informację o nieznanym wydawcy lub braku rozpoznanej reputacji pliku. Jest to możliwe w przypadku nowych i mniej rozpowszechnionych programów.

Instalator został dodatkowo przeskanowany przez serwisy VirusTotal i Jotti. W przedstawionych wynikach nie odnotowano wykryć. Zrzuty ekranu z wynikami znajdują się w dalszej części dokumentacji.

Program został przygotowany z myślą o lokalnym działaniu na komputerze użytkownika. Instalator pobieraj z oficjalnego repozytorium projektu i zawsze sprawdzaj, czy pobierasz właściwe wydanie.

## Wyniki skanowania instalatora

Instalator `REJESTR_WJAZDOW_Setup.exe` został przeskanowany przez dwa serwisy antywirusowe. W chwili wykonania skanowania nie odnotowano wykryć.

**VirusTotal — 0/47 wykryć**

![Wynik skanowania instalatora w VirusTotal — 0/47](assets/wirisek%202.png)

**Jotti — 0/13 wykryć**

![Wynik skanowania instalatora w Jotti — 0/13](assets/wirysek1.png)

*Wyniki dotyczą konkretnego pliku i stanu baz skanerów w dniu 4 grudnia 2026 r. Wyniki skanowania mogą się zmieniać wraz z aktualizacją baz antywirusowych.*

## Konfiguracja kamer IP

Do dodania kamery potrzebny jest **adres strumienia wideo**, a nie tylko adres strony WWW służącej do konfiguracji kamery.

Przykładowy ogólny format RTSP:

```text
rtsp://UŻYTKOWNIK:HASŁO@ADRES_IP:554/ŚCIEŻKA_STRUMIENIA
```

Przykład pokazuje jedynie układ adresu. Dokładna ścieżka strumienia zależy od producenta, modelu i konfiguracji kamery. Dane logowania oraz adres IP należy zastąpić własnymi wartościami. Jeżeli hasło zawiera znaki specjalne, może wymagać kodowania zgodnego z formatem URL.

Przed dodaniem kamery sprawdź, czy komputer z programem ma dostęp do jej strumienia w sieci lokalnej, czy RTSP jest włączony oraz czy używasz poprawnej nazwy użytkownika i hasła. Adres panelu WWW kamery, np. `http://192.168.1.50`, zwykle nie jest adresem RTSP.

## Aktywacja licencji

Aktywacja odbywa się za pomocą pliku licencji i nie wymaga stałego połączenia z internetowym serwerem licencyjnym.

Przed zakupem można skorzystać z **bezpłatnego 7-dniowego okresu testowego**. Aby go uruchomić, skontaktuj się z wydawcą i poproś o plik licencji testowej. Test jest aktywowany w taki sam sposób jak standardowa licencja.

1. Przy pierwszym uruchomieniu przejdź do ekranu aktywacji.
2. Użyj przycisku **KOPIUJ MÓJ IDENTYFIKATOR**, aby skopiować identyfikator komputera wyświetlony przez program.
3. Przekaż identyfikator wydawcy, korzystając z oficjalnego kanału kontaktu.
4. Otrzymasz plik `licencja.oko` — testowy albo standardowy. Zapisz go na komputerze.
5. Wróć do programu, wybierz otrzymany plik i naciśnij **AKTYWUJ LICENCJĘ**.
6. Po poprawnej weryfikacji program uruchomi kamery i analizę AI.

Licencja jest podpisana cyfrowo i przypisana do identyfikatora komputera. Może określać okres ważności oraz maksymalną liczbę aktywnych kamer. Nie edytuj pliku licencji ręcznie — zmiana jego zawartości unieważnia podpis. W razie wymiany komputera lub problemów z aktywacją napisz na adres kontaktowy podany w sekcji **Kontakt**.

## Panel sterowania

Panel jest uruchamiany lokalnie na komputerze, na którym działa aplikacja. Domyślnie dostępny jest pod adresem `http://127.0.0.1:8765`. Adres `127.0.0.1` oznacza ten sam komputer — panel nie jest wystawiany automatycznie do sieci lokalnej ani do internetu.

W panelu można:

- przeglądać podgląd i status skonfigurowanych kamer;
- dodawać, edytować i wyłączać źródła obrazu;
- przeglądać historię zdarzeń i powiązane obrazy;
- wyszukiwać wpisy oraz pobierać dane i raporty CSV;
- zarządzać białą i czarną listą tablic;
- przeglądać powiadomienia o rozpoznanych numerach znajdujących się na listach;
- konfigurować i obsługiwać moduł sterowania szlabanem;
- ręcznie wydawać polecenia otwarcia szlabanu, jeśli sterownik jest podłączony i skonfigurowany.

**Biała lista** i **czarna lista** służą do oznaczania numerów, które mają wywoływać powiadomienia po rozpoznaniu. Jeżeli ten sam numer znajduje się na obu listach, program tworzy wspólne powiadomienie. Listy nie są samodzielnym systemem kontroli dostępu — działanie automatycznego sterowania szlabanem zależy od konfiguracji reguł i podłączonego sterownika.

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
- Połączenie przeznaczone jest do prywatnej sieci lokalnej, a nie do publicznego internetu.
- Lista zdarzeń odświeża się co kilka sekund, gdy panel jest otwarty na pierwszym planie.
- Nie są to systemowe powiadomienia push.
- Po zamknięciu strony lub przejściu przeglądarki w tło aktualizowanie może zostać wstrzymane.
- Panel mobilny służy do powiadomień i nie udostępnia pełnego panelu komputerowego ani sterowania szlabanem.

Do korzystania z funkcji zalecana jest zaufana, zabezpieczona sieć Wi-Fi.

## Sterowanie szlabanem

Rejestr Wjazdów posiada moduł umożliwiający integrację z kompatybilnym sterownikiem szlabanu.

W zależności od zastosowanego urządzenia i konfiguracji możliwe jest:

- ręczne wydawanie polecenia otwarcia;
- automatyczne sterowanie na podstawie skonfigurowanych reguł;
- wykorzystanie rozpoznanych numerów rejestracyjnych w logice sterowania;
- komunikacja ze sterownikiem za pomocą obsługiwanych interfejsów.

Moduł przewiduje różne sposoby komunikacji ze sterownikami, w tym:

- HTTP;
- TCP;
- UDP;
- Modbus TCP;
- port szeregowy USB/COM.

Do działania tej funkcji wymagany jest kompatybilny sterownik lub moduł przekaźnikowy, prawidłowe podłączenie i odpowiednia konfiguracja. Sam program nie zawiera fizycznego sterownika szlabanu.

**Ważne:** dostępność i sposób działania sterowania zależą od konkretnego urządzenia, jego możliwości oraz konfiguracji. Przed podłączeniem rzeczywistego szlabanu należy sprawdzić działanie poleceń w bezpiecznych warunkach. Nie należy traktować samego rozpoznania tablicy jako gwarancji, że szlaban może bezpiecznie otworzyć przejazd.

## Dane użytkownika i aktualizacje

Program zapisuje ustawienia, konfigurację kamer, historię, listy tablic, powiadomienia, obrazy i logi w katalogu danych użytkownika.

W standardowej instalacji dane użytkownika są przechowywane w katalogu:

`%LOCALAPPDATA%\Rejestr Wjazdów\Dane`

Przed aktualizacją, reinstalacją systemu Windows lub przeniesieniem programu na inny komputer wykonaj kopię zapasową całego katalogu danych. Nie usuwaj go ręcznie, jeżeli chcesz zachować historię i konfigurację. Aktualizację wykonuj instalatorem po zamknięciu programu.

## Wymagania i wykorzystanie GPU

- Windows 10 lub Windows 11, system 64-bitowy.
- Komputer z dostępem sieciowym do kamer IP.
- Wystarczająca ilość pamięci RAM i wolnego miejsca na dysku — zapotrzebowanie rośnie wraz z liczbą kamer, rozdzielczością i ilością zapisywanych obrazów.
- Sterownik karty graficznej zgodny z DirectX 12/DirectML, jeśli ma być używana akceleracja detekcji.

Detekcja oparta na modelach ONNX może korzystać z DirectML, jeżeli odpowiedni dostawca jest dostępny w systemie. Gdy akceleracja nie jest dostępna, program może użyć CPU. W aktualnej konfiguracji rozpoznawanie tekstu OCR jest wykonywane na CPU, dlatego sama karta graficzna nie eliminuje obciążenia procesora.

Rzeczywista wydajność zależy od komputera, sterowników, liczby kamer, rozdzielczości strumieni, liczby klatek i warunków obrazu. Nie ma jednej gwarantowanej liczby obsługiwanych kamer dla każdego komputera.

## Prywatność i bezpieczeństwo

Panel aplikacji działa lokalnie i nasłuchuje na interfejsie `127.0.0.1`. Obraz z kamer jest pobierany ze skonfigurowanych źródeł, a zdarzenia i pliki wynikowe są zapisywane w katalogu danych użytkownika.

Dostęp do komputera, folderu danych i haseł do kamer powinien być ograniczony do upoważnionych osób.

Funkcja powiadomień na telefon jest przeznaczona do pracy w lokalnej sieci użytkownika. Nie oznacza automatycznego udostępnienia głównego panelu w internecie.

Użytkownik odpowiada za posiadanie odpowiednich uprawnień do obsługiwanych kamer i za zgodne z prawem korzystanie z obrazu oraz danych rejestracyjnych. Nie publikuj identyfikatorów komputerów, plików licencji, haseł do kamer, zrzutów z monitoringu ani logów zawierających dane klientów w publicznych zgłoszeniach. Do diagnostyki przekazuj tylko informacje potrzebne do rozwiązania problemu i usuń z nich dane wrażliwe.

## Komponenty zewnętrzne i licencje

Program wykorzystuje biblioteki i modele zewnętrzne. Ich warunki licencyjne dotyczą konkretnych komponentów i nie oznaczają automatycznie, że cały program Rejestr Wjazdów jest udostępniany na tej samej licencji.

Wykaz rozpoznanych komponentów, źródeł, identyfikatorów licencji i informacji o wymaganych notach znajduje się w pliku [`THIRD_PARTY_LICENSES.md`](THIRD_PARTY_LICENSES.md). Teksty licencji i nota dotycząca modelu detekcji tablic są w katalogu [`LICENSES`](LICENSES/).

Warunki korzystania z samego programu Rejestr Wjazdów, dostępne okresy aktywacji i limity kamer są określane w odrębnej licencji wydawanej użytkownikowi. Licencje komponentów zewnętrznych nie zastępują tej licencji.

## Kontakt

- **Projekt:** Rejestr Wjazdów
- **E-mail:** [rejestrwjazdow@gmail.com](mailto:rejestrwjazdow@gmail.com)
- **Zgłaszanie problemów:** napisz na powyższy adres. W wiadomości podaj wersję programu i opisz problem. Przed wysłaniem logów lub zrzutów ekranu usuń z nich hasła, identyfikatory licencji i inne dane wrażliwe.
