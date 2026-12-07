# Omni-Mask — wymagania sprzętowe i systemowe

**Język:** Polski | [English](REQUIREMENTS.md)

Dokument opisuje dwie konfiguracje uruchomieniowe aplikacji desktopowej Omni-Mask:

- **A — bez modelu PII:** maskowanie regułowe FastMasker.
- **B — z modelem PII:** FastMasker oraz lokalna detekcja encji przez `radlab/pii-pl-v1.0` z pakietu `radlab-pii-classification` (repozytorium `anonymizer-model`).

> **Status wymagań:** sposób działania i zależności zweryfikowano w kodzie. Wartości CPU, RAM i miejsca na dysku poniżej są **zaleceniami planistycznymi, nie wynikami benchmarków ani gwarantowanym minimum producenta**. Nie wykonano instalacji testowej ani pomiarów wydajności. Zapas pamięci zależy szczególnie od długości tekstu przekazywanego do modelu i wielkości arkuszy.

## 1. Szybkie porównanie

| Parametr | A — bez modelu PII | B — z modelem PII |
|---|---|---|
| Zastosowanie | Maskowanie danych rozpoznawanych regułami | Reguły oraz rozpoznawanie encji w kontekście |
| CPU — konfiguracja startowa do małych plików | 2 rdzenie, procesor 64-bitowy | 4 rdzenie, procesor 64-bitowy |
| CPU — zalecane | 4 lub więcej rdzeni | 8 lub więcej wydajnych rdzeni |
| RAM — konfiguracja startowa | 4 GB | 16 GB, dla krótkich fragmentów i małych plików |
| RAM — zalecane | 8 GB; 16 GB dla dużych arkuszy/PDF | 32 GB; dla długich sekwencji może być potrzebne więcej |
| Wolne miejsce — budżet na środowisko i cache | 2–4 GB | 8–12 GB przy instalacji CPU |
| Dodatkowe miejsce na dane | Wejście, wyniki, klucze mapowania i raporty | Jak w A |
| GPU / VRAM | Niewymagane | Niewymagane; obecna implementacja wykonuje inferencję na CPU |
| Internet podczas przetwarzania | Niewymagany po instalacji zależności | Niewymagany po instalacji i pobraniu kompletnego modelu/tokenizera |
| Pierwsze pobranie modelu | Brak | Około 1,78 GB wag i tokenizera |

Budżet dyskowy nie obejmuje danych użytkownika, wielu środowisk wirtualnych, cache instalatora, kompilacji aplikacji ani przypadkowo zainstalowanych bibliotek CUDA. Samo wyłączenie PII nie zmniejsza już zainstalowanego środowiska.

## 2. Co różni oba warianty?

### A — maskowanie regułowe, bez używania modelu

Kod Omni-Mask udostępnia reguły dla:

- PESEL, NIP/VAT-UE, REGON i KRS;
- numerów telefonów, adresów e-mail i URL;
- numerów kont bankowych IBAN/NRB;
- numerów dowodu osobistego i paszportu;
- kodów pocztowych.

**Reguła „Adres” w tej wersji odpowiada kodowi pocztowemu, a nie pełnemu adresowi.** Nie należy utożsamiać listy wszystkich reguł dostępnych w bibliotece FastMasker z regułami faktycznie podłączonymi do GUI Omni-Mask.

Wariant nie zapewnia kontekstowego rozpoznawania nazwisk, organizacji czy lokalizacji. Do jego działania nie są potrzebne wagi modelu ani sprawna inferencja PyTorch.

### B — maskowanie regułowe oraz model PII

Po regułach uruchamiany jest model rozpoznający w GUI następujące kategorie:

- `PERSON` — osoby;
- `LOCATION` — lokalizacje;
- `ORGANIZATION` — organizacje;
- `FACILITY` — obiekty;
- `PRODUCT` — produkty;
- `EVENT` — wydarzenia.

Model jest ładowany przy pierwszym użyciu PII i pozostaje w pamięci procesu. Wyłączenie pól PII po wcześniejszym użyciu modelu nie zwalnia automatycznie jego pamięci — aby wrócić do lżejszej sesji, należy ponownie uruchomić aplikację.

## 3. Wymagania systemowe

### System operacyjny i architektura

Docelowo należy używać systemu 64-bitowego z działającym środowiskiem graficznym i Pythonem/Tk:

| Platforma | Zalecenie wdrożeniowe | Zastrzeżenia |
|---|---|---|
| Linux x86_64 | Wspierana dystrybucja, np. Ubuntu 22.04/24.04 LTS | Zwykle trzeba doinstalować Tkinter i pakiet `venv`; potrzebna sesja graficzna |
| Windows x86_64 | Windows 11, Python z obsługą Tcl/Tk | Uruchamianie przez `python main.py`; `run.sh` jest skryptem Bash |
| macOS Apple Silicon | Wspierany macOS, natywny Python arm64 i działające Tcl/Tk | Repozytorium zawiera skrypt budowania `.app` |
| macOS Intel | Środowisko x86_64 z dostępnymi zgodnymi pakietami | Dla PII dobór wersji PyTorch/Pythona jest szczególnie istotny; zobacz `BUILD-PL.md` |

To proponowane platformy wdrożeniowe, **nie macierz oficjalnie przetestowanej kompatybilności**. Repozytorium nie ustala wspólnej minimalnej wersji systemu. Na innych architekturach dostępność pakietów binarnych wymaga osobnej weryfikacji.

### Python i biblioteki

- **Zalecany punkt wyjścia: Python 3.11 lub 3.12** w osobnym środowisku wirtualnym.
- Samo `omni-mask` nie deklaruje `requires-python`; analizowany pakiet pluginów wymaga Python ≥ 3.10. Zależności pobierane bez ograniczenia wersji mogą podnieść ten próg.
- Wymagany **Tkinter/Tcl-Tk** — nie instaluje się go standardowo przez `pip`.
- Podstawowe zależności zadeklarowane w `requirements.txt`:

| Pakiet | Deklaracja w repozytorium | Rola |
|---|---|---|
| `pandas` | `>=2.2.0` | Mapowania i eksport danych |
| `openpyxl` | `>=3.1.2` | Arkusze XLSX i klucze mapowania |
| `python-docx` | `>=1.1.2` | Dokumenty DOCX |
| `PyMuPDF` | `>=1.24.0` | Odczyt i redakcja PDF |
| `radlab-llm-router-plugins` | Bez przypiętej wersji | FastMasker i reguły |
| `radlab-pii-classification` | Bez przypiętej wersji | Integracja z modelem PII |

Dla wariantu B wymagane są także działające, wzajemnie zgodne **PyTorch, Transformers i zależności tokenizera**. Analizowany `AnonPredictor` importuje `torch` i `transformers` bezpośrednio, choć w metadanych pakietu są one wymienione w opcjonalnym zestawie `train`. Nie należy zakładać, że sama instalacja bazowego pakietu zawsze wystarczy.

Nie są potrzebne: Microsoft Office, LibreOffice, zewnętrzny serwer LLM, baza danych, Docker ani serwer HTTP. Aktualny interfejs jest aplikacją Tkinter, a nie aplikacją webową.

## 4. Jak uruchomić wariant bez modelu PII

### Istotne ograniczenie obecnego repozytorium

**„Bez modelu” oznacza przede wszystkim brak pobierania wag i brak inferencji, a nie gwarantowany brak pakietów ML w środowisku.**

- `requirements.txt` zawiera pakiet PII również dla osób korzystających wyłącznie z reguł.
- Analizowany `radlab-llm-router-plugins` sam zależy od `radlab-pii-classification`. Usunięcie jednej linii z `requirements.txt` nie wystarcza więc do uzyskania instalacji bez tego pakietu.
- Omni-Mask przy starcie próbuje zaimportować `AnonPredictor`, ale przechwytuje błąd importu. Sam model jest ładowany dopiero przy użyciu PII.
- Wszystkie kategorie PII w GUI są **domyślnie zaznaczone**.

### Procedura

```bash
git clone https://github.com/radlab-dev-group/omni-mask.git
cd omni-mask
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python main.py
```

Na Windows zamiast `python3` użyj `python`, a środowisko aktywuj w PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Przed rozpoczęciem przetwarzania **odznacz wszystkie pola w sekcji „PII (AI) – co anonimizować”**. Pozostaw zaznaczone potrzebne reguły FastMasker. Nie ma obecnie udokumentowanego przełącznika CLI typu `--no-pii`.

Jeśli wymaganiem jest fizyczny brak `torch`, `transformers` i pakietu PII, potrzebne jest osobne przygotowanie i przetestowanie odchudzonego profilu zależności, a potencjalnie także zmiana zależności biblioteki pluginów. Nie zaleca się obchodzenia ich przez `pip --no-deps`.

## 5. Jak uruchomić wariant z modelem PII

1. Przygotuj środowisko jak w sekcji 4.
2. Zainstaluj odpowiednią dla systemu wersję PyTorch — do obecnego kodu wystarcza **wydanie CPU**. Instrukcję dobierz na [stronie PyTorch](https://pytorch.org/get-started/locally/), aby nie instalować niepotrzebnie bibliotek CUDA.
3. Zainstaluj Transformers, jeśli nie zostało zainstalowane z zależnościami:

```bash
python -m pip install transformers
python -m pip check
```

4. Zweryfikuj import integracji:

```bash
python -c "import torch, transformers; from pii_classification.inference.inference import AnonPredictor; print('Import PII: OK')"
```

5. Pobierz i załaduj model przed pracą offline. Ten krok wymaga dostępu do Hugging Face i odpowiedniego zapasu RAM:

```bash
python -c "from pii_classification.inference.inference import AnonPredictor; AnonPredictor('radlab/pii-pl-v1.0'); print('Model załadowany')"
```

6. Uruchom `python main.py`, pozostaw wybrane kategorie PII i wykonaj próbę na danych syntetycznych.

Powyższa procedura jest punktem wyjścia, nie przetestowanym lockfile'em. Repozytorium nie przypina pełnego zestawu wersji. Po potwierdzeniu działania zapisz wersje środowiska, np. `python -m pip freeze > requirements-lock.txt`, i zachowaj identyfikator rewizji modelu.

### GPU i kwantyzacja — co rzeczywiście robi kod?

Analizowany `AnonPredictor` ma parametr `device="cpu"`, ale implementacja zawiera `TODO` dotyczące przeniesienia modelu na wybrane urządzenie. Nie przenosi również tensorów wejściowych na CUDA/MPS. Omni-Mask wywołuje konstruktor tylko z identyfikatorem modelu.

W konsekwencji:

- zakup GPU nie daje automatycznie przyspieszenia w aktualnym kodzie;
- CUDA, cuDNN i pamięć VRAM nie są wymaganiami uruchomieniowymi;
- Apple Silicon nie oznacza automatycznego użycia MPS;
- opcja dynamicznej kwantyzacji istnieje w predyktorze, lecz Omni-Mask jej nie włącza — nie uwzględniono oszczędności INT8 w tabeli wymagań.

## 6. Model, pamięć i duże dokumenty

Model `radlab/pii-pl-v1.0` ma **441 849 865 parametrów FP32**. Plik `model.safetensors` zajmuje **1 767 447 700 bajtów**, czyli około **1,77 GB / 1,65 GiB**. Tokenizer i konfiguracje zwiększają pobranie do około 1,78 GB.

**Rozmiar wag nie jest wymaganiem RAM całej aplikacji.** Pamięci potrzebują również system, Python, biblioteki, struktury dokumentu, tokenizacja, tensory pośrednie i rejestr mapowań. Konfiguracja modelu pozwala na długie sekwencje (8194 pozycje, około 8192 tokenów treści); długie wejścia mogą istotnie zwiększać zużycie pamięci i czas inferencji, zależnie od użytego backendu attention.

W bieżącej implementacji:

- pliki w zadaniu GUI przetwarzane są kolejno, w wątku roboczym — nie jest to wieloprocesowa usługa inferencyjna;
- TXT/CSV wczytywane są w całości;
- tekst wszystkich stron PDF jest łączony do jednego wywołania anonimizacji;
- DOCX przekazuje mniejsze fragmenty, m.in. akapity, a XLSX przetwarza komórki;
- arkusze XLSX są otwierane w standardowym trybie `openpyxl`, bez trybu strumieniowego;
- rejestr mapowań rośnie wraz z liczbą różnych wykrytych wartości w sesji.

**Ważne ograniczenie jakościowe:** predyktor używa `truncation=True`, bez widocznego dzielenia długiego tekstu na nakładające się okna. Tekst poza zakresem tokenizacji jest dołączany jako `O`, czyli bez wykrywania PII przez model. Dotyczy to szczególnie długich TXT/CSV i wielostronicowych PDF. Większa ilość RAM nie usuwa tego ograniczenia — potrzebna jest zmiana sposobu przetwarzania.

Nie podano deklaracji „stron na minutę”: bez benchmarku na reprezentatywnych dokumentach byłaby niemiarodajna.

## 7. Praca offline i środowiska odizolowane

Po instalacji zależności i, w wariancie B, pobraniu pełnego modelu oraz tokenizera przetwarzanie może odbywać się lokalnie.

Dla instalacji odizolowanej należy wcześniej przygotować:

1. Interpreter z Tkinterem oraz paczki systemowe dla docelowego systemu.
2. Zgodne pakiety instalacyjne Python i zależności pośrednie.
3. Pełny cache modelu Hugging Face dostępny dla użytkownika uruchamiającego aplikację.
4. Uprawnienia odczytu wejścia oraz zapisu wyników, kluczy i cache.

Przykładowe ustawienia przed pobraniem modelu, a następnie przy pracy offline (Bash):

```bash
# Ustaw przed pobraniem i używaj tej samej lokalizacji przy uruchamianiu.
export HF_HOME="$HOME/.cache/omni-mask/huggingface"

# Włącz dopiero po przygotowaniu kompletnego cache.
export HF_HUB_OFFLINE=1
export TRANSFORMERS_OFFLINE=1
python main.py
```

Na Windows odpowiednikiem jest np. `$env:HF_HUB_OFFLINE = "1"`. Samo ustawienie trybu offline nie pobiera brakujących plików. W środowisku z restrykcyjną polityką sieciową wykonaj próbę przy zablokowanym ruchu wychodzącym.

## 8. Formaty plików i wymagania operacyjne

- **TXT/CSV:** odczyt jako UTF-8 z ignorowaniem błędów dekodowania; inne kodowanie warto wcześniej przekonwertować.
- **DOCX:** obsługiwany przez `python-docx`. Pomimo rozpoznawania rozszerzenia `.doc` w kodzie, nie ma konwertera starego formatu binarnego — wcześniej przekonwertuj do DOCX.
- **XLSX:** obsługiwany przez `openpyxl`. Stary `.xls` również wymaga wcześniejszej konwersji; samo rozpoznanie rozszerzenia nie oznacza obsługi.
- **PDF:** wymagany tekst możliwy do wydobycia przez PyMuPDF. Kod nie uruchamia OCR; skany wymagają osobnego przygotowania i walidacji. Odwracanie anonimizacji PDF nie jest zaimplementowane.
- Aplikacja wymaga sesji graficznej. Uruchomienie na serwerze bez ekranu nie jest gotowym, udokumentowanym trybem CLI przetwarzania plików.
- Dla dużych danych zalecany jest SSD, oddzielny katalog wynikowy oraz zapas miejsca na dokumenty i klucze. Rozmiar skompresowanego DOCX/XLSX nie odpowiada jego zapotrzebowaniu na RAM.

### Bezpieczeństwo

Klucze mapowania XLSX i raporty mogą zawierać **oryginalne dane wrażliwe**. Przechowuj je oddzielnie od udostępnianych wyników, z kontrolą dostępu i zgodnie z polityką szyfrowania organizacji. Nie dodawaj ich do Git ani nie wysyłaj do usług AI.

Proces z odwracalnym kluczem należy traktować jako **pseudonimizację**, a nie gwarantowaną nieodwracalną anonimizację. Wyłączenie PII ogranicza zakres wykrywania. Także model PII nie daje gwarancji wykrycia wszystkich danych. Błąd predykcji jest w kodzie przechwytywany i może pozostawić tekst bez maskowania modelowego — sam komunikat zakończenia zadania nie potwierdza kompletności ochrony.

## 9. Lista kontrolna przed wdrożeniem

- [ ] `python -m tkinter` otwiera okno testowe.
- [ ] `python -m pip check` nie zgłasza konfliktów.
- [ ] Wariant A: wszystkie pola PII są odznaczone; maskowanie działa bez pobranych wag i bez sieci.
- [ ] Wariant B: model ładuje się z lokalnego cache, a osoby i organizacje z próbki są rozpoznawane bez sieci.
- [ ] Sprawdzono reprezentatywne duże pliki: szczytowy RAM, czas przetwarzania, zużycie dysku i kompletność wyników.
- [ ] Zweryfikowano dane poza limitem tokenizacji; dla długich tekstów wdrożono segmentację lub ograniczono dopuszczalne wejście.
- [ ] Zweryfikowano logi błędów PII i przeprowadzono kontrolę wynikowych dokumentów.
- [ ] Zapisano wersje zależności, rewizję repozytorium i rewizję modelu.
- [ ] Klucze i raporty są chronione oraz wyłączone z kontroli wersji.

## 10. Podstawa opracowania

Analiza: **7 grudnia 2026 r.** Dokument opisuje wskazane rewizje, a nie dowolną przyszłą wersję pakietów z PyPI.

- Omni-Mask: [`cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e`](https://github.com/radlab-dev-group/omni-mask/tree/cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e):
  - [`requirements.txt`](https://github.com/radlab-dev-group/omni-mask/blob/cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e/requirements.txt), [`core/logic.py`](https://github.com/radlab-dev-group/omni-mask/blob/cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e/omni_mask/core/logic.py), [`gui/app.py`](https://github.com/radlab-dev-group/omni-mask/blob/cd0d1b8805dfcc7a0c4dd22e4cc046c23398899e/omni_mask/gui/app.py), katalog `loaders/`, `BUILD-PL.md`.
- Anonymizer-model: [`e4534cdb0173dea13bd30a46205cba87dd8d4a13`](https://github.com/radlab-dev-group/anonymizer-model/tree/e4534cdb0173dea13bd30a46205cba87dd8d4a13): `pyproject.toml` i [`inference.py`](https://github.com/radlab-dev-group/anonymizer-model/blob/e4534cdb0173dea13bd30a46205cba87dd8d4a13/pii_classification/inference/inference.py).
- LLM Router Plugins: [`e3a432ed2baaf6d582ae9a3cbb795d556d8b8b0e`](https://github.com/radlab-dev-group/llm-router-plugins/tree/e3a432ed2baaf6d582ae9a3cbb795d556d8b8b0e): `setup.py` i implementacja FastMasker.
- Model: [`radlab/pii-pl-v1.0`, rewizja `97ba763518491bb17dc10ab1870453d3abb4ef09`](https://huggingface.co/radlab/pii-pl-v1.0/tree/97ba763518491bb17dc10ab1870453d3abb4ef09), [metadane plików i parametrów](https://huggingface.co/api/models/radlab/pii-pl-v1.0?blobs=true) oraz [konfiguracja](https://huggingface.co/radlab/pii-pl-v1.0/blob/97ba763518491bb17dc10ab1870453d3abb4ef09/config.json).

> Uwaga o wersjach: analizowano kod repozytoriów zależności. Nie potwierdzono, że aktualne wydania PyPI zawierają identyczny kod. Przed wdrożeniem należy zweryfikować rzeczywiście zainstalowane wersje.
