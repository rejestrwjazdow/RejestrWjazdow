Licencje i informacje o komponentach zewnętrznych
Projekt: Rejestr Wjazdów  
Wersja dokumentu: 1.0.0  
Data przeglądu: 6 grudnia 2026 r.
Ten dokument opisuje rozpoznane biblioteki i modele zewnętrzne używane lub wskazane w skrypcie budowania Rejestru Wjazdów. Nie zastępuje oryginalnych plików licencji ani not dołączonych przez ich autorów.
1. Model detekcji tablic — `plate_detector.onnx`
Pole	Informacja
Nazwa w Rejestrze Wjazdów	`modele/plate_detector.onnx`
Oryginalny plik w repozytorium źródłowym	`plate_yolox_tiny_640.onnx`
Źródło	faisalthaheem/open-lpr-models
Licencja zadeklarowana przez projekt źródłowy	Apache License 2.0 (`Apache-2.0`)
SHA-256 lokalnego pliku	`e5350bb2152eb44fa129b2438d1e39bbbf3c27accfe51cd893ce6e17d028d0b9`
Status identyfikacji	Skrót podany przez właściciela pliku jest zgodny z opublikowanym skrótem wskazanego artefaktu.
Repozytorium źródłowe opisuje `plate_yolox_tiny_640.onnx` jako detektor YOLOX-tiny wytrenowany w ramach tego projektu i deklaruje Apache-2.0 dla kodu oraz wag detektora. Lokalna nazwa `plate_detector.onnx` jest nazwą używaną w Rejestrze Wjazdów; zgodność SHA-256 wskazuje na te same bajty modelu.
Ważna informacja o pochodzeniu danych: upstreamowy plik `NOTICE` informuje, że obrazy treningowe obejmowały zdjęcia pojazdów, tablic i twarzy przesłane przez społeczność, a zgoda na ich publikację nie została uzyskana. Wagi detektora są oznaczone przez repozytorium źródłowe jako Apache-2.0, ale ta licencja nie rozstrzyga automatycznie wszystkich możliwych praw do danych treningowych ani zgodności każdego zastosowania z przepisami o prywatności. Oryginalna nota jest dołączona w `LICENSES/NOTICE-open-lpr.txt`.
2. Model detekcji pojazdów — `vehicle_yolox_s.onnx`
Pole	Informacja
Plik	`modele/vehicle_yolox_s.onnx`
Projekt źródłowy wskazany w skrypcie budowania	Megvii-BaseDetection/YOLOX
Licencja projektu	Apache License 2.0 (`Apache-2.0`)
Skrypt budowania projektu wskazuje oficjalny artefakt YOLOX-S. Przy redystrybucji należy zachować licencję i informacje o pochodzeniu z projektu YOLOX. Przed każdym wydaniem należy upewnić się, że plik modelu dołączony do paczki pochodzi z deklarowanego źródła; sam wpis w skrypcie budowania nie jest kontrolą sumy konkretnego pliku.
2A. Model OCR tablic — `plate_ocr_ppocrv5_mobile.onnx` i `plate_ocr_dict.json`

Nota upstreamowa `LICENSES/NOTICE-open-lpr.txt` wskazuje, że te dwa pliki nie zostały wyprodukowane przez projekt open-lpr, lecz są konwersjami modelu rozpoznawania z PaddleOCR. W nocie zadeklarowano Apache-2.0 na poziomie projektu PaddleOCR, ale konkretnego wydania źródłowego nie udało się ustalić na podstawie zachowanych artefaktów. Nie należy przedstawiać tego jako potwierdzenia konkretnej wersji źródłowej.

Model ONNX i plik słownika są parą i muszą być używane razem. Zastąpienie tylko jednego z nich może powodować nieprawidłowe dekodowanie tekstu bez jednoznacznego błędu. Przy publikacji kolejnego wydania należy zachować notę upstreamową i ponownie zweryfikować pochodzenie obu plików.

3. Biblioteki i narzędzia
Poniższa tabela opisuje licencje projektów bibliotek. Licencje dodatkowych wag, słowników, modeli, fontów i bibliotek natywnych dołączonych do konkretnego pakietu mogą być odrębne.
Komponent	Zastosowanie	Licencja / zakres	Źródło
RapidOCR	OCR	Apache-2.0 dla biblioteki; oficjalne modele z rejestru RapidOCR są objęte własnymi notami modelowymi	RapidOCR
fast-plate-ocr	OCR tablic	MIT dla biblioteki; osobno sprawdzić licencję każdego dołączanego modelu OCR	fast-plate-ocr
ONNX Runtime	Uruchamianie modeli ONNX	MIT	ONNX Runtime
OpenCV	Przetwarzanie obrazu	Apache-2.0 od wersji 4.5.0; BSD-3-Clause dla wersji 4.4.0 i starszych	OpenCV — License
NumPy	Operacje numeryczne	BSD-3-Clause dla głównego projektu; koła binarne mogą zawierać dodatkowe komponenty z własnymi licencjami	NumPy — License
cryptography	Funkcje kryptograficzne	Apache-2.0 lub BSD-3-Clause (licencja podwójna)	cryptography
CFFI	Interfejs do bibliotek C	MIT No Attribution / MIT, zależnie od wydania	CFFI
PyInstaller	Narzędzie budowania EXE	GPL-2.0 z wyjątkiem pozwalającym pakować aplikacje komercyjne; wybrane pliki są objęte Apache-2.0	PyInstaller — License
4. Co oznaczają te licencje dla zastosowań komercyjnych?
Apache-2.0, MIT i BSD-3-Clause co do zasady dopuszczają używanie i redystrybucję objętych nimi komponentów także w produktach komercyjnych, pod warunkiem przestrzegania odpowiednich wymogów, takich jak zachowanie tekstu licencji, not copyright i informacji NOTICE.
Nie oznacza to automatycznie, że każdy plik w folderze `modele`, każdy model pobierany przez bibliotekę lub każdy składnik binarny środowiska ma tę samą licencję. W szczególności nie wolno przenosić licencji samej biblioteki na wszystkie wagi i dane, które może ona wykorzystywać.
5. Wymagane pliki i noty
`LICENSES/Apache-2.0.txt` — pełny tekst Apache License 2.0.
`LICENSES/NOTICE-open-lpr.txt` — nota upstreamowa dotycząca modelu detekcji tablic `plate_detector.onnx`.
Przy dystrybucji modelu `plate_detector.onnx` należy przekazać odbiorcy kopię Apache License 2.0 i zachować odpowiednie informacje z upstreamowego NOTICE. Przy pozostałych komponentach należy dołączyć właściwe pliki `LICENSE`, `NOTICE` i attributions z konkretnych wersji faktycznie zawartych w wydaniu.
6. Kontrola przed wydaniem
Przed opublikowaniem instalatora lub paczki ZIP należy:
Sprawdzić zawartość gotowego katalogu `dist` i zanotować wszystkie dołączone biblioteki, modele i zasoby.
Zapisać dokładne wersje bibliotek z danego wydania.
Sprawdzić licencje wszystkich wag, słowników, modeli OCR i dodatkowych plików pobieranych przez biblioteki.
Zachować oryginalne pliki licencji i NOTICE z tych wersji.
Ponownie obliczyć SHA-256 `plate_detector.onnx` i `vehicle_yolox_s.onnx` dla finalnej paczki.
Ten dokument nie jest licencją na sam program Rejestr Wjazdów. Warunki korzystania z oryginalnego kodu, panelu i produktu są określane oddzielnie przez wydawcę. Nie należy oznaczać całego repozytorium jako Apache-2.0 tylko dlatego, że ten model i część bibliotek używają tej licencji.
---
Źródła projektów i licencji
open-lpr-models — karta modelu i deklaracja Apache-2.0
YOLOX — repozytorium i Apache-2.0
RapidOCR — repozytorium i Apache-2.0
fast-plate-ocr — PyPI i MIT
ONNX Runtime — MIT
OpenCV — warunki licencji zależne od wersji
NumPy — BSD-3-Clause
cryptography — Apache-2.0 OR BSD-3-Clause
CFFI — MIT No Attribution
PyInstaller — licencja i wyjątek
