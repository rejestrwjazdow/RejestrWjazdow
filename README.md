# Rejestr Wjazdów

**Lokalny system ANPR/LPR do odczytu tablic rejestracyjnych z kamer IP**  
Wersja dokumentacji: **1.0.0** · Platforma: **Windows 10/11 x64**

Rejestr Wjazdów służy do obserwacji wjazdów i wyjazdów, automatycznego wykrywania pojazdów oraz odczytywania numerów rejestracyjnych z obrazu kamer. Program uruchamia się na komputerze użytkownika, a obsługa odbywa się przez lokalny panel w przeglądarce.

## Najważniejsze funkcje

- Obsługa strumieni wideo z kamer IP, przede wszystkim RTSP.
- Detekcja pojazdów i obszarów tablic rejestracyjnych oraz odczyt tekstu przez moduły OCR.
- Historia zdarzeń z datą, godziną, nazwą kamery, odczytanym numerem i informacją o wyniku rozpoznania.
- Zapisywanie wycinków tablic oraz pełnych klatek powiązanych ze zdarzeniami.
- Wyszukiwanie i przeglądanie historii oraz eksport danych i raportów do CSV.
- Biała i czarna lista numerów rejestracyjnych wraz z lokalnymi powiadomieniami o dopasowaniu.
- Konfiguracja kamer, ustawień działania i przechowywania danych z poziomu panelu.

Wynik OCR zależy m.in. od jakości obrazu, ostrości, oświetlenia, kąta ustawienia kamery, prędkości pojazdu i stanu tablicy. Odczyt automatyczny należy traktować jako pomoc dla operatora, a nie gwarancję bezbłędnej identyfikacji.

## Instalacja i pierwsze uruchomienie

1. Pobierz instalator `REJESTR_WJAZDOW_Setup.exe` z sekcji wydań projektu lub z oficjalnego miejsca publikacji projektu.
2. Uruchom instalator i przejdź przez kolejne kroki konfiguratora.
3. Po instalacji uruchom program ze skrótu w menu Start lub z pulpitu.
4. Program otworzy lokalny panel w przeglądarce. Domyślny adres to:

   `http://127.0.0.1:8765`

Jeżeli system Windows wyświetli ostrzeżenie SmartScreen, uruchamiaj instalator tylko wtedy, gdy został pobrany z zaufanego, oficjalnego źródła i masz pewność, że plik jest właściwym wydaniem. Ostrzeżenie może pojawić się, gdy instalator nie ma certyfikatu podpisu wydawcy o rozpoznanej reputacji. Nie wyłączaj programu antywirusowego ani zabezpieczeń systemu.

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

1. Przy pierwszym uruchomieniu przejdź do ekranu aktywacji.
2. Użyj przycisku **KOPIUJ MÓJ IDENTYFIKATOR**, aby skopiować identyfikator komputera wyświetlony przez program.
3. Przekaż identyfikator wydawcy lub osobie obsługującej licencje, korzystając z oficjalnego kanału kontaktu.
4. Po otrzymaniu pliku `licencja.oko` zapisz go na komputerze.
5. Wróć do programu, wybierz otrzymany plik i naciśnij **AKTYWUJ LICENCJĘ**.
6. Po poprawnej weryfikacji programu uruchomi kamery i analizę AI.

Licencja jest podpisana cyfrowo i przypisana do identyfikatora komputera. Może określać okres ważności oraz maksymalną liczbę aktywnych kamer. Nie edytuj pliku licencji ręcznie — zmiana jego zawartości unieważnia podpis. W razie wymiany komputera lub problemów z aktywacją napisz na adres kontaktowy podany w sekcji **Kontakt**.

## Panel sterowania

Panel jest uruchamiany lokalnie na komputerze, na którym działa aplikacja. Domyślnie dostępny jest pod adresem `http://127.0.0.1:8765`. Adres `127.0.0.1` oznacza ten sam komputer — panel nie jest wystawiany automatycznie do sieci lokalnej ani do internetu.

W panelu można:

- przeglądać podgląd i status skonfigurowanych kamer;
- dodawać, edytować i wyłączać źródła obrazu;
- przeglądać historię zdarzeń i powiązane obrazy;
- wyszukiwać wpisy oraz pobierać dane i raporty CSV;
- zarządzać białą i czarną listą tablic;
- przeglądać powiadomienia o rozpoznanych numerach znajdujących się na listach.

**Biała lista** i **czarna lista** służą do oznaczania numerów, które mają wywoływać powiadomienia po rozpoznaniu. Jeżeli ten sam numer znajduje się na obu listach, program tworzy wspólne powiadomienie. Listy nie są samodzielnym systemem kontroli dostępu i nie sterują fizycznym szlabanem.

## Dane użytkownika i aktualizacje

W instalacji dla Windows dane użytkownika są przechowywane oddzielnie od plików programu, w katalogu:

```text
%LOCALAPPDATA%\Rejestr Wjazdów\Dane
```

W tym miejscu zapisywane są m.in. ustawienia, konfiguracja kamer, plik licencji, historia, listy tablic, powiadomienia, obrazy i logi. Dzięki oddzieleniu danych od katalogu programu aktualizacja może zastąpić pliki aplikacji bez konieczności ponownego konfigurowania kamer.

Przed aktualizacją, reinstalacją systemu Windows lub przeniesieniem programu na inny komputer wykonaj kopię zapasową całego folderu danych. Nie usuwaj go ręcznie, jeżeli chcesz zachować historię i konfigurację.

## Wymagania i wykorzystanie GPU

- Windows 10 lub Windows 11, system 64-bitowy.
- Komputer z dostępem sieciowym do kamer IP.
- Wystarczająca ilość pamięci RAM i wolnego miejsca na dysku — zapotrzebowanie rośnie wraz z liczbą kamer, rozdzielczością i ilością zapisywanych obrazów.
- Sterownik karty graficznej zgodny z DirectX 12/DirectML, jeśli ma być używana akceleracja detekcji.

Detekcja oparta na modelach ONNX może korzystać z DirectML, jeżeli odpowiedni dostawca jest dostępny w systemie. Gdy akceleracja nie jest dostępna, program może użyć CPU. W aktualnej konfiguracji rozpoznawanie tekstu OCR jest wykonywane na CPU, dlatego sama karta graficzna nie eliminuje obciążenia procesora.

Rzeczywista wydajność zależy od komputera, sterowników, liczby kamer, rozdzielczości strumieni, liczby klatek i warunków obrazu. Nie ma jednej gwarantowanej liczby obsługiwanych kamer dla każdego komputera.

## Prywatność i bezpieczeństwo

Panel aplikacji działa lokalnie i nasłuchuje na interfejsie `127.0.0.1`. Obraz z kamer jest pobierany ze skonfigurowanych źródeł, a zdarzenia i pliki wynikowe są zapisywane w katalogu danych użytkownika. Dostęp do komputera, folderu danych i haseł do kamer powinien być ograniczony do upoważnionych osób.

Nie publikuj identyfikatorów komputerów, plików licencji, haseł do kamer, zrzutów z monitoringu ani logów zawierających dane klientów w publicznych zgłoszeniach. Do diagnostyki przekazuj tylko informacje potrzebne do rozwiązania problemu i usuń z nich dane wrażliwe.

## Komponenty zewnętrzne i licencje

Program wykorzystuje biblioteki oraz modele zewnętrzne. Warunki licencyjne mogą być różne dla kodu bibliotek i dla poszczególnych plików modeli. Informacje i noty dotyczące komponentów dołączonych do konkretnego wydania należy zachować razem z tym wydaniem. Licencja biblioteki nie oznacza automatycznie, że każdy model, jego wagi lub dane treningowe mają identyczne warunki wykorzystania.

## Kontakt

- **Projekt:** Rejestr Wjazdów
- **E-mail:** [rejestrwjazdow@gmail.com](mailto:rejestrwjazdow@gmail.com)
- **Zgłaszanie problemów:** napisz na powyższy adres. W wiadomości podaj wersję programu i opisz problem. Przed wysłaniem logów lub zrzutów ekranu usuń z nich hasła, identyfikatory licencji i inne dane wrażliwe.

Warunki licencji, dostępne okresy aktywacji i limity kamer są przekazywane indywidualnie przez kontakt e-mail. W tym pliku nie są publikowane ceny ani indywidualne oferty.

<!--
**rejestrwjazdow/RejestrWjazdow** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
