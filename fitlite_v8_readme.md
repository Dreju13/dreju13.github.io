# FitLite v8 — Editorial Wellness (Single-File HTML / PWA)

**FitLite v8** to lekka aplikacja webowa (single-file HTML / PWA) do śledzenia kalorii, makroskładników, nawodnienia, wagi oraz cykli redukcyjnych. Zaprojektowana w estetyce **Editorial Wellness** (typografia *Fraunces* + *Inter*, ciepłe tła, wysoki kontrast i czytelne KPI).

Cała aplikacja działa w całości po stronie przeglądarki bez backendu — wszystkie dane użytkownika zapisywane są lokalnie w `localStorage` pod kluczem:

```text
fitlite_v8_editorial_clean_v1
```

---

## Główne funkcje

### 1. Dziennik dzienny (`Dziennik`)
- Przesuwany pasek dni oraz szybki wybór daty kalendarzem (`Dziś`).
- Kafelki KPI: **Cel dzienny**, **Zjedzono**, **Pozostało (kcal)** oraz **Woda (ml)**.
- Pasek postępu realizacji celu kalorycznego oraz paski makroskładników (**Białko / Węgle / Tłuszcz**).
- Szybkie przyciski nawodnienia (`−250`, `+250 ml`, `+500 ml`).
- 4 sekcje posiłków: **Śniadanie**, **II Śniadanie**, **Obiad**, **Kolacja**.
- **Inteligentne podpowiedzi makro** dla *Obiadu* i *Kolacji* — automatycznie oznaczają dania najlepiej domykające brakujące makro (np. *Idealne makro*, *Dobre podbicie*) lub ostrzegają przed przekroczeniem celu kcal.

### 2. Baza 460 posiłków (`Baza`)
Pogrupowana w logiczne podkategorie (wysokobiałkowe wytrawne/na słodko, ryby, drób i mięso, na ciepło, sałatki itd.):
- **Śniadanie**: 130 dań
- **II Śniadanie**: 110 dań
- **Obiad**: 110 dań
- **Kolacja**: 110 dań
- **Różne**: zakładka na własne wpisy oraz produkty zeskanowane skanerem kodów kreskowych.

### 3. Edytor gramatury / porcji (`Dostosuj gramaturę`)
- Przy dodawaniu dowolnego dania z bazy lub własnego wpisu otwiera się modal wyboru porcji.
- Automatycznie szacuje bazową gramaturę na podstawie opisu składników (`g`, `ml`, sztuki jaj po `55 g`) lub ustawia `100 g` dla produktów z bazy *Open Food Facts*.
- Szybkie mnożniki porcji: **50% / 75% / 100% / 125% / 150%** oraz dokładny wpis w gramach.
- Podgląd przeliczonych wartości **Kcal / B / W / T** na żywo oraz proporcjonalne skalowanie opisu składników w dzienniku.

### 4. Skaner kodów kreskowych
Integracja z API **Open Food Facts** (`EAN-13`, `EAN-8`, `UPC-A`, `UPC-E`):
- Kamera na żywo (`html5-qrcode` + natywny `BarcodeDetector`, jeśli wspierany).
- Przycisk **„Zrób zdjęcie kodu / z galerii”** (wygodny na telefonach z iOS/Android).
- Ręczne wpisanie kodu kreskowego.

### 5. Waga, makroskładniki i kalkulator TDEE (`Waga`)
- Śledzenie wagi startowej, obecnej, docelowej oraz zmiany i dystansu do celu.
- Interaktywny **wykres wagi** oraz **wykres tempa zbijania wagi (kg/tydz.)** (*Chart.js*).
- Dwie tabele podziału makroskładników: **standardowy (30/40/30)** oraz **manualny (%)** z walidacją sumy 100%.
- Kalkulator **TDEE / CPM** (wzór *Mifflina-St Jeora*) oraz możliwość ręcznego ustawienia własnego celu kcal.

### 6. Historia cykli i eksport HTML (`Historia`)
- Archiwizowanie zakończonych cykli redukcyjnych i rozpoczynanie nowych od zera.
- Przycisk **Eksport HTML** pobierający aktualny plik `index.html`.

---

## Struktura projektu

- `index.html` — kompletny, samodzielny plik aplikacji (HTML, CSS/Tailwind CDN, JS, baza 460 dań).
- `README.md` — dokumentacja projektu i instrukcja wdrożenia.
- `baza_posilkow_fitlite.md` — zestawienie bazy 460 dań w formacie Markdown.

---

## Technologie

- **Tailwind CSS** (CDN)
- **Chart.js** (wykresy wagi i tempa)
- **html5-qrcode** + natywny `BarcodeDetector` (skaner kodów kreskowych)
- **Open Food Facts API** (`https://world.openfoodfacts.org/api/v2/product/{code}.json`)
- **Google Fonts**: *Fraunces* & *Inter*

---

## Wdrożenie na GitHub Pages

1. Utwórz nowe repozytorium na GitHubie (np. `fitlite-v8`).
2. Wgraj do głównego katalogu repozytorium pliki:
   - `index.html`
   - `README.md`
   - (opcjonalnie) `baza_posilkow_fitlite.md`
3. Wejdź w **Settings → Pages**.
4. W sekcji **Build and deployment → Source** wybierz **Deploy from a branch**.
5. Jako gałąź ustaw `main` oraz folder `/ (root)`, a następnie kliknij **Save**.
6. Po chwili aplikacja będzie dostępna pod adresem:
   ```text
   https://<twoja-nazwa-uzytkownika>.github.io/<nazwa-repozytorium>/
   ```

> **Wskazówka (PWA na telefonie):** GitHub Pages automatycznie serwuje stronę po **HTTPS**, dzięki czemu kamera w skanerze kodów kreskowych działa poprawnie, a aplikację możesz dodać do ekranu głównego (Safari: *Udostępnij → Do ekranu początkowego*; Chrome: *Zainstaluj / Dodaj do ekranu głównego*).