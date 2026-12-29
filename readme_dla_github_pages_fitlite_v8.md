# FitLite v8 — Licznik Kalorii, Wagi i Cykli

Lekka, jednoplikowa aplikacja webowa (PWA) w stylu **Editorial Wellness** do codziennego śledzenia kalorii, makroskładników, nawodnienia, pomiarów wagi oraz cykli redukcji. Wszystkie dane są zapisywane lokalnie w przeglądarce (`localStorage`) — bez logowania, bez serwera i bez zbędnych reklam.

---

## Najważniejsze funkcje

### Dziennik i makroskładniki
- **Przesuwany pasek dni** z szybkim przełączaniem daty oraz przyciskiem **„Dziś”**.
- **Podsumowanie dnia (KPI)** — cel kaloryczny, zjedzone kalorie, pozostały bilans oraz ilość wypitej wody.
- **Śledzenie makroskładników** (białko, węglowodany, tłuszcz) z paskami postępu oraz edytowalnym podziałem procentowym (standardowy `30/40/30` lub własny, manualny podział).
- **4 sekcje posiłków** — Śniadanie, II Śniadanie, Obiad i Kolacja z szybkim dodawaniem z bazy.
- **Inteligentne podświetlanie makro (Obiad i Kolacja)** — po dodaniu wcześniejszych posiłków aplikacja analizuje pozostałe kalorie i najbardziej brakujący makroskładnik:
  - **zielony** — idealne domknięcie brakującego makro w limicie kcal,
  - **niebieski** — dobre podbicie brakującego makro,
  - **czerwony** — danie przekroczy dzienny limit kalorii.

### Baza 280 posiłków + własne wpisy
- **280 gotowych propozycji** podzielonych równo na 4 kategorie (**po 70 wariantów**: Śniadanie, II Śniadanie, Obiad, Kolacja), z pełną gramaturą, kaloriami i makroskładnikami.
- **Wyszukiwarka i filtry kategorii** z automatycznym zliczaniem pozycji.
- **Zakładka „Różne”** — możliwość dodawania i usuwania własnych dań lub pojedynczych składników (dostępnych później także w oknie dodawania posiłku w Dzienniku).

### Ulepszony skaner kodów kreskowych (Open Food Facts)
Skaner pozwala błyskawicznie wczytywać wartości odżywcze (na 100 g) prosto z opakowań do formularza własnego dania:
- **Wymuszone formaty sklepowe** (`EAN-13`, `EAN-8`, `UPC-A`, `UPC-E`) — znacznie szybszy odczyt z kamery.
- **Przycisk „Zrób zdjęcie kodu / z galerii”** — wykorzystuje natywny aparat telefonu (najlepsza ostrość na iPhonie / Safari).
- **Wsparcie sprzętowego `BarcodeDetector`** (tam, gdzie przeglądarka go obsługuje) z automatycznym fallbackiem do `html5-qrcode`.
- **Wibracja potwierdzająca odczyt** oraz opcja **ręcznego wpisania kodu** kreskowego.

### Waga, tempo redukcji, TDEE i historia
- **Edytowalna waga startowa i docelowa** z automatycznym obliczaniem zmiany oraz różnicy „Do celu”.
- **Interaktywne wykresy (Chart.js)** — wykres wagi oraz wykres **tempa zbijania wagi (kg / tydzień)** ze średnią dla całego cyklu.
- **Kalkulator TDEE / CPM** — wyliczanie zapotrzebowania na podstawie płci, wieku, wzrostu, aktywności i wybranego deficytu (w tym mocna redukcja `-1000 kcal / ~1,0 kg/tydz.`), plus pole do ręcznej edycji własnego celu kcal.
- **Historia cykli** — archiwizowanie zakończonych okresów redukcji wraz z pomiarami.
- **Eksport HTML** — przycisk w nagłówku pozwala jednym kliknięciem pobrać aktualny plik `index.html`.

---

## Jak opublikować na GitHub Pages

1. Utwórz nowe repozytorium na GitHubie (np. `fitlite`).
2. Wgraj do głównego folderu repozytorium pliki `index.html` oraz `README.md`.
3. Wejdź w **Settings → Pages → Build and deployment**.
4. Wybierz źródło **Deploy from a branch**, gałąź `main` oraz folder `/ (root)`, a następnie kliknij **Save**.
5. Po około minucie aplikacja będzie dostępna pod adresem:
   ```text
   https://<twoja-nazwa-uzytkownika>.github.io/<nazwa-repozytorium>/
   ```

> **Wskazówka:** Podgląd kamery na żywo w skanerze kodów wymaga połączenia **HTTPS** (GitHub Pages zapewnia je automatycznie) oraz zgody przeglądarki na dostęp do aparatu.

---

## Instalacja na iPhonie (Safari)

1. Otwórz link z GitHub Pages w przeglądarce **Safari**.
2. Stuknij ikonę **Udostępnij** (kwadrat ze strzałką w górę).
3. Wybierz **Do ekranu początkowego** i potwierdź przyciskiem **Dodaj**.

Aplikacja uruchomi się w trybie pełnoekranowym jak natywna apka, zachowując wszystkie dane lokalnie na urządzeniu.

---

## Prywatność i dane

- Brak konta, brak chmury i brak śledzenia — wszystko zapisuje się w `localStorage` Twojej przeglądarki.
- Zewnętrzne zapytanie sieciowe wykonywane jest wyłącznie podczas wyszukiwania kodu kreskowego w otwartej bazie **Open Food Facts**.