# 📚 Aplikacje Mobilne — projekty z zajęć

Repozytorium zbiera **projekty z kolejnych zajęć** (Android Studio / XML / Kotlin-Java).
Zasada porządkowa: **jeden projekt = jeden katalog** w głównym katalogu repo.

## 🗂️ Projekty

| # | Projekt | Temat | Dokumentacja |
|---|---------|-------|--------------|
| 1 | [`WalidacjaFormularza/`](WalidacjaFormularza) | Podstawowa aplikacja z walidacją formularza (Java) | [README](WalidacjaFormularza/README.md) · [layout](WalidacjaFormularza/app/src/main/res/layout/activity_main.xml) |
| 2 | [`LosowanieKostek/`](LosowanieKostek) | Aplikacja do losowania i sortowania kostek (Java + XML) | [README](LosowanieKostek/README.md) · [zrzut ekranu](LosowanieKostek/docs/screenshot.png) |
| 3 | [`PersonalizatorTekstu_Alexander_Adeagbo/`](PersonalizatorTekstu_Alexander_Adeagbo) | Personalizator tekstu — `LinearLayout`, karta, przyciski i tryb nocny w jednym pliku `activity_main.xml` | [layout](PersonalizatorTekstu_Alexander_Adeagbo/app/src/main/res/layout/activity_main.xml) |

## 🏗️ Struktura repozytorium

```
Aplikacje-Mobilne/
├── README.md                ← ten plik (spis projektów)
├── WalidacjaFormularza/     ← projekt 1: walidacja formularza
├── LosowanieKostek/         ← projekt 2: losowanie kostek
└── PersonalizatorTekstu_Alexander_Adeagbo/  ← projekt 3: personalizator tekstu
```

## 🚀 Jak uruchomić wybrany projekt

1. Sklonuj repo:
   ```bash
   git clone https://github.com/LuminousDeveloper/Aplikacje-Mobilne.git
   ```
2. W Android Studio: **File → Open…** i wybierz katalog *konkretnego projektu*, np. `LosowanieKostek`.
3. Projekt Gradle zsynchronizuje się automatycznie (w paczce jest własny wrapper Gradle).
