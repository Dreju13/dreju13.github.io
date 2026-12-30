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

### 2. Baza 460 posiłków (pogrupowana) + własne wpisy
- **460 gotowych propozycji** z pełną gramaturą, kaloriami i makroskładnikami, logicznie pogrupowanych w przejrzyste podkategorie:
  - **Śniadanie (130 dań)** — *Na słono*, *Na słodko*, *Wysokobiałkowe wytrawne*, *Wysokobiałkowe na słodko*.
  - **II Śniadanie (110 dań)** — *Sałatki, wrapy i kanapki*, *Słodkie przekąski i koktajle*, *Wysokobiałkowe wytrawne*, *Na słodko wysokobiałkowe*.
  - **Obiad (110 dań)** — *Drób i mięso*, *Ryby i owoce morza*, *Wegetariańskie i pozostałe*, *Wysokobiałkowe (40 dań)*.
  - **Kolacja (110 dań)** — *Sałatki, wrapy i kanapki*, *Na ciepło i zupy*, *Wysokobiałkowe (40 dań)*.
- Wszystkie wysokobiałkowe dania oparte są na **naturalnych źródłach białka** (bez odżywki WPC i bez samych białek jaj).
- **Wyszukiwarka i filtry kategorii** z dynamicznym licznikiem pozycji.
- **Zakładka „Różne”** — miejsce na własne dania i składniki dodawane ręcznie lub przez skaner.

### 3. Ulepszony skaner kodów kreskowych
- Integracja z darmowym API **Open Food Facts** (automatyczne pobieranie nazwy, kcal i makro na 100 g).
- Obsługa formatów **EAN-13, EAN-8, UPC-A, UPC-E**.
- **Hybrydowe działanie**: natywny silnik `BarcodeDetector`, kamera na żywo (`html5-qrcode`), przycisk **„Zrób zdjęcie kodu / z galerii”** (idealny dla iOS Safari) oraz ręczne wpisanie kodu.

### 4. Waga, tempo redukcji i kalkulator TDEE / CPM
- Edytowalna **waga startowa** oraz **waga docelowa** z automatycznym wyliczaniem zmiany i dystansu do celu.
- **Interaktywne wykresy (Chart.js)**: wykres zmian wagi w czasie oraz wykres **tempa zbijania wagi (kg / tydzień)**.
- **Podział makroskładników**: tabele standardowa (**30% B / 40% W / 30% T**) i manualna (własny podział %).
- **Kalkulator TDEE / CPM** (wzór Mifflin-St Jeor) oraz możliwość ręcznego nadpisania celu kcal.

### 5. Historia cykli i eksport
- **Archiwizacja cykli** oraz przycisk **Eksport HTML** (pobieranie gotowego pliku `index.html`).

---

## 🚀 Jak uruchomić na GitHub Pages?

1. Utwórz repozytorium na GitHubie (np. `fitlite`) i wgraj do niego plik `index.html` (oraz opcjonalnie `README.md`).
2. Przejdź do **Settings → Pages**.
3. W sekcji **Build and deployment** wybierz **Source**: `Deploy from a branch`, **Branch**: `main` / `(root)` i zapisz.