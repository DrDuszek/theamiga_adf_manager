
<p align="center">
  <img src="./disk.png" width="500" alt="TheAmiga ADF Manager">
</p>

<h1 align="center">TheAmiga ADF Manager</h1>

<p align="center">
  THEA500 Mini & THEA1200
</p>


![Platform](https://img.shields.io/badge/Platform-Windows-blue)
![Version](https://img.shields.io/badge/Version-v1.0.2-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![Language](https://img.shields.io/badge/Language-Delphi-red)
![Amiga](https://img.shields.io/badge/AMIGA-Retro%20Gaming-purple)

## 📖 O programie

**TheAmiga ADF Manager** to niezależny program stworzony
dla miłośników komputerów Amiga i gier retro.

Program umożliwia zarządzanie kolekcją dyskietek ADF,
identyfikację gier, weryfikację kompletności dyskietek
oraz generowanie playlist M3U dla gier wielodyskietkowych.

Został zaprojektowany z myślą o użytkownikach:

- THEA500 Mini
- THEA1200
- Emulatorów Amiga

Celem projektu jest ułatwienie zarządzania dużymi
kolekcjami gier oraz uporządkowanie plików ADF.

## 🚀 Najważniejsze funkcje

- Skanowanie folderów i podfolderów.
- Automatyczne wykrywanie plików ADF.
- Wyświetlanie listy gier i dyskietek.
- Import bazy danych XML DAT.
- Weryfikacja kompletności dyskietek.
- Tworzenie playlist M3U.
- Podgląd playlist przed zapisaniem.
- Wyszukiwanie i filtrowanie gier.
- Generowanie raportów.
- Pasek postępu skanowania.
- Obsługa gier wielodyskietkowych.
- Skróty klawiaturowe.

## 💻 Wymagania systemowe

- Komputer z systemem Windows.
- Kolekcja plików ADF.
- Opcjonalnie baza danych XML DAT.
- Pendrive do przenoszenia gier na urządzenie Amiga.

## 📥 Pobieranie i instalacja

1. Przejdź do sekcji [Releases](https://github.com/DrDuszek/theamiga_adf_manager/releases).
2. Pobierz najnowszą dostępną wersję programu.
3. Jeżeli program znajduje się w archiwum ZIP,
   rozpakuj je do wybranego folderu.
4. Uruchom pobrany program EXE.
5. Wybierz folder zawierający kolekcję gier Amiga.

## 📚 Instrukcja obsługi

### 1. Wybór folderu ADF

Wybierz folder zawierający pliki ADF.
Program przeskanuje kolekcję oraz jej podfoldery.

Postęp skanowania jest widoczny na pasku
w dolnej części okna programu.

### 2. Lista gier

Po zakończeniu skanowania zostanie wyświetlona
lista wykrytych gier.

Kliknij obraz w tabeli, aby zobaczyć listę
dyskietek należących do wybranej gry.

### 3. Import bazy danych XML DAT

Zaimportuj plik XML DAT, aby ułatwić identyfikację
gier i weryfikację dyskietek.

Import bazy można uruchomić skrótem Ctrl + I.
## 📥 Baza danych TOSEC

Oficjalne bazy danych TOSEC można pobrać ze strony:

🔗 [TOSEC – The Old School Emulation Center](https://www.tosecdev.org/)

Baza TOSEC pomaga identyfikować obrazy dyskietek ADF,
porządkować gry wielodyskietkowe i tworzyć playlisty M3U.

### 4. Weryfikacja dyskietek

Naciśnij F6, aby rozpocząć weryfikację kolekcji.

Sprawdź, czy wszystkie wymagane dyskietki
są dostępne i znajdują się we właściwej kolejności.

### 5. Tworzenie playlist M3U

Naciśnij Ctrl + G, aby otworzyć podgląd M3U.

Przed zapisaniem playlisty sprawdź nazwy plików
oraz prawidłową kolejność dyskietek.

### 6. Generowanie raportu

Naciśnij F7, aby wygenerować raport
dotyczący kolekcji.

### 7. Przenoszenie gier na USB

Skopiuj pliki ADF wraz z utworzonymi playlistami
M3U na pendrive.

Podłącz pendrive do THEA500 Mini lub THEA1200.

Kompatybilność zależy od urządzenia,
wersji firmware oraz konkretnej gry.

## ⌨️ Skróty klawiaturowe

| Skrót | Funkcja |
|---|---|
| Ctrl + O | Otwórz folder |
| Ctrl + I | Import XML DAT |
| Ctrl + F | Wyszukaj |
| Ctrl + G | Podgląd i zapis M3U |
| F5 | Odśwież listę |
| F6 | Weryfikacja |
| F7 | Raport |
| Enter | Zastosuj filtr |

## 💾 Obsługiwane formaty plików

| Format | Opis |
|---|---|
| ADF | Amiga Disk File – obraz dyskietki |
| M3U | Playlista gier wielodyskietkowych |
| XML DAT | Baza danych do identyfikacji dyskietek |

## 📂 Przykładowa organizacja gry

    Games/
    └── Beneath a Steel Sky/
        ├── Disk 01.adf
        ├── Disk 02.adf
        ├── Disk 03.adf
        └── Beneath a Steel Sky.m3u

Przykładowa zawartość playlisty M3U:

    Disk 01.adf
    Disk 02.adf
    Disk 03.adf

## ⚠️ Ważne informacje

- Wykonaj kopię zapasową swojej kolekcji.
- Nie usuwaj plików ADF po utworzeniu M3U.
- Nie zmieniaj nazw dyskietek bez aktualizacji playlist.
- Sprawdź kompletność wszystkich dyskietek.
- Program jest w fazie rozwoju i może zawierać błędy.
- Program nie zawiera gier, plików ROM ani Kickstart.

## 🆕 Historia wersji

### Version 0 – Development

Pierwsza wersja rozwojowa projektu.

- Obsługa kolekcji ADF.
- Import bazy XML DAT.
- Weryfikacja dyskietek.
- Generowanie i podgląd M3U.
- Wyszukiwanie gier.
- Generowanie raportów.

## 🔮 Plany rozwoju

- Obsługa wielu języków.
- Rozbudowana baza danych gier Amiga.
- Wykrywanie duplikatów.
- Ulepszone sortowanie kolekcji.
- Organizowanie folderów A–Z.
- Rozbudowane raporty.
- Optymalizacja wydajności.
- Dalsze ulepszenia interfejsu.

## 🐛 Zgłaszanie błędów

Jeżeli znajdziesz błąd lub masz pomysł na nową funkcję,
skorzystaj z sekcji:

[GitHub Issues](https://github.com/DrDuszek/theamiga_adf_manager/issues)

Każda opinia i sugestia są mile widziane!


## 👨‍💻 O autorze

**DrDuszek**

Jestem niezależnym głuchym programistą z Polski
oraz pasjonatem komputerów Amiga, gier retro
i programowania w Delphi.

Projekt rozwijam prywatnie, jako hobby,
z myślą o społeczności miłośników Amigi.

## 📜 Informacje prawne

TheAmiga ADF Manager jest niezależnym projektem
i nie jest oficjalnym produktem firmy Retro Games Ltd.

Copyright © 2026 DrDuszek

---

**Made with ❤️ in Poland 🇵🇱**

**Keep the Amiga alive!**
