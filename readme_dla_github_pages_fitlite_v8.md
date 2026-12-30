# FitLite v8 — Licznik Kalorii, Wagi i Cykli (Editorial Wellness)

Nowoczesna, lekka aplikacja webowa (single-file HTML / PWA) do codziennego śledzenia kalorii, makroskładników, nawodnienia, wagi oraz cykli redukcyjnych. Zaprojektowana w estetyce **Editorial Wellness**, z naciskiem na szybkość działania na telefonach (iOS / Android) oraz pełną prywatność — wszystkie dane zapisywane są lokalnie w przeglądarce (`localStorage`).

---

## ✨ Główne funkcje

### 1. Dziennik dzienny (Dashboard)
- **Przesuwany pasek dni** oraz wybór dowolnej daty z kalendarza.
- **Podsumowanie KPI**: cel dzienny kcal, zjedzone kcal, pozostałe kcal oraz dzienne nawodnienie.
- **Wizualne paski postępu** dla kalorii oraz makroskładników (**Białko / Węglowodany / Tłuszcze**).
- **4 sekcje posiłków**: Śniadanie, II Śniadanie, Obiad, Kolacja — z szybkim dodawaniem i usuwaniem wpisów.
- **Moduł nawodnienia** z przyciskami szybkiego dodawania/odejmowania (`−250`, `+250 ml`, `+500 ml`).
- **Inteligentne podpowiedzi makro** przy dodawaniu Obiadu i Kolacji (wyróżnianie dań najlepiej uzupełniających brakujące makroskładniki bez przekraczania limitu kcal).

### 2. Baza 420 posiłków + własne wpisy
- **420 gotowych propozycji** z pełną gramaturą, kaloriami i makroskładnikami:
  - **Śniadanie (130 dań)** — w tym 20 wysokobiałkowych wytrawnych oraz 40 wysokobiałkowych na słodko (**bez odżywki WPC i bez samych białek jaj** — oparte wyłącznie na naturalnych źródłach białka: skyr, twaróg, serek wiejski, całe jajka, ricotta light, jogurt grecki light, kefir).
  - **II Śniadanie (110 dań)** — w tym 20 wytrawnych wysokobiałkowych oraz 20 na słodko wysokobiałkowych.
  - **Obiad (90 dań)** — w tym 20 wysokobiałkowych.
  - **Kolacja (90 dań)** — w tym 20 wysokobiałkowych.
- **Wyszukiwarka i filtry kategorii** z dynamicznym licznikiem pozycji.
- **Zakładka „Różne”** — miejsce na własne dania i składniki dodawane ręcznie lub przez skaner.

### 3. Ulepszony skaner kodów kreskowych
- Integracja z darmowym API **Open Food Facts** (automatyczne pobieranie nazwy, kcal i makro na 100 g).
- Obsługa formatów **EAN-13, EAN-8, UPC-A, UPC-E**.
- **Hybrydowe działanie**:
  1. Natywny sprzętowy silnik `BarcodeDetector` (tam, gdzie jest wspierany).
  2. Podgląd z kamery na żywo (`html5-qrcode`) z ciągłym autofokusem.
  3. Przycisk **„Zrób zdjęcie kodu / z galerii”** (najwyższa niezawodność na iOS Safari).
  4. Ręczne wpisanie kodu kreskowego.
- Delikatna wibracja (haptic feedback) po poprawnym odczycie kodu.

### 4. Waga, tempo redukcji i kalkulator TDEE / CPM
- Edytowalna **waga startowa** oraz **waga docelowa** z automatycznym wyliczaniem zmiany i dystansu do celu.
- **Interaktywne wykresy (Chart.js)**:
  - Wykres zmian wagi w czasie.
  - Wykres **tempa zbijania wagi (kg / tydzień)** ze średnią dla całego okresu.
- **Podział makroskładników** — dwie tabele:
  - Standardowy (**30% B / 40% W / 30% T**).
  - Manualny (własny podział procentowy z walidacją sumy 100%).
- **Kalkulator TDEE / CPM** (wzór Mifflin-St Jeor) uwzględniający płeć, wiek, wzrost, poziom aktywności i wybrane tempo redukcji.
- Możliwość **ręcznego nadpisania** dziennego celu kalorycznego.

### 5. Historia cykli i eksport
- **Archiwizacja cykli** — możliwość zapisania zakończonego etapu redukcji i rozpoczęcia nowego z czystym kontem.
- **Eksport HTML** — wbudowany przycisk pozwalający jednym kliknięciem pobrać aktualny plik `index.html` gotowy do hostingu.

---

## 🚀 Jak uruchomić na GitHub Pages?

1. Utwórz nowe repozytorium na GitHubie (np. `fitlite`).
2. Wgraj plik `index.html` (oraz opcjonalnie `README.md`) do głównego katalogu repozytorium.
3. Przejdź do **Settings → Pages**.
4. W sekcji **Build and deployment** wybierz:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` / `(root)`
5. Zapisz zmiany. Po chwili aplikacja będzie dostępna pod adresem:
   `https://<twoja-nazwa>.github.io/<nazwa-repozytorium>/`

> **Wskazówka dla iOS (iPhone):** Otwórz stronę w Safari, kliknij ikonę **Udostępnij** i wybierz **„Do ekranu początkowego”** — aplikacja uruchomi się na pełnym ekranie jak natywna aplikacja.

---

## 🛠️ Wykorzystane technologie

- **HTML5 + Vanilla JavaScript** (architektura jednego pliku `index.html`, bez konieczności budowania / bundlowania)
- **Tailwind CSS** (CDN)
- **Chart.js** — wykresy postępów wagi i tempa redukcji
- **html5-qrcode** + natywne API `BarcodeDetector` — skanowanie kodów kreskowych
- **Open Food Facts API** — baza produktów spożywczych
- **Google Fonts** (`Fraunces` + `Inter`)
- **localStorage** — trwałe przechowywanie danych użytkownika po stronie przeglądarki

---

## 🔒 Prywatność i dane

Aplikacja nie wymaga zakładania konta i nie wysyła Twoich pomiarów ani dziennika posiłków na żaden serwer. Jedyne połączenie zewnętrzne wykonywane jest w momencie użycia skanera kodów kreskowych (zapytanie o dany kod EAN do publicznej bazy Open Food Facts).