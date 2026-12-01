# Nama Sushi – rozliczenia

Aplikacja do zainstalowania na telefonie, tablecie i komputerze. Otwiera na pełnym ekranie
formularz rozliczenia kelnerskiego i panel administratora z Google Apps Script.

Ta strona **nie przechowuje żadnych danych**. Wszystkie rozliczenia zapisują się w arkuszu Google.

## Adresy (po włączeniu GitHub Pages)

| Co | Adres |
|---|---|
| Strona startowa | `https://LOGIN.github.io/NAZWA-REPO/` |
| Formularz kelnera | `https://LOGIN.github.io/NAZWA-REPO/rozliczenie/` |
| Panel administratora | `https://LOGIN.github.io/NAZWA-REPO/panel/` |

`LOGIN` to Twoja nazwa użytkownika GitHub, a `NAZWA-REPO` to nazwa tego repozytorium.

## Pliki

- `adres.js` – link `/exec` do aplikacji Apps Script. Zmieniasz go tylko przy zupełnie **nowym** wdrożeniu
  (przy „Nowa wersja” link się nie zmienia).
- `rozliczenie/` – aplikacja „Rozliczenie” (formularz kelnera)
- `panel/` – aplikacja „Panel” (panel administratora)
- `ikony/` – ikony i logo
- `index.html` – strona startowa z wyborem aplikacji

## Instalacja

- **iPhone / iPad (Safari):** otwórz adres, „Udostępnij” → „Do ekranu początkowego”.
- **Android (Chrome):** menu ⋮ → „Zainstaluj aplikację”.
- **Komputer (Chrome / Edge):** ikona instalacji na końcu paska adresu.

## Wymagania po stronie Apps Script

Funkcja `doGet` w `Kod.gs` ustawia `setXFrameOptionsMode(ALLOWALL)`, a wdrożenie ma dostęp
„Każdy”. Bez tego aplikacja nie otworzy formularza w swoim oknie.
