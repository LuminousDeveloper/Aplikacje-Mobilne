<div align="center">

# 🎨 Zmiana wyglądu

**Projekt interfejsu Android w czystym XML — cały ekran w jednym pliku `activity_main.xml`.**

[![Android](https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![XML](https://img.shields.io/badge/UI-XML-FF6F00)](app/src/main/res/layout/activity_main.xml)
[![Gradle](https://img.shields.io/badge/Gradle-8.13-02303A?logo=gradle&logoColor=white)](https://gradle.org)

</div>

---

## 📖 Opis

Projekt zaliczeniowy z przedmiotu **Aplikacje Mobilne**, skupiony na warstwie wizualnej
aplikacji Android. Cały interfejs — tło, karta, tekst, przyciski i przełącznik — znajduje się
w **jednym pliku** [`activity_main.xml`](app/src/main/res/layout/activity_main.xml).
Layout nie jest dzielony na fragmenty ani dodatkowe pliki `include`.

Ekran składa się z wyśrodkowanej karty na gradientowym tle. Karta zawiera tytuł,
trzy przyciski oraz przełącznik trybu nocnego. Kolory i tło są wydzielone do zasobów,
dzięki czemu można je łatwo zmieniać bez modyfikowania samego layoutu.

> **Zakres projektu:** to etap samego interfejsu XML. Przyciski i przełącznik są
> przygotowane wizualnie; podłączenie logiki Java może być kolejnym etapem.

## 🧩 Elementy interfejsu

| Element | Rola |
|---|---|
| `rootLayout` | główny kontener ekranu z gradientowym tłem `@drawable/tlo1` |
| `cardLayou` | biała karta z zawartością, wyśrodkowana na ekranie |
| `tvText` | tytuł karty, pogrubiony tekst 26sp |
| `btnChangeText` | przycisk „Zmień tekst” |
| `btnChangeColor` | przycisk „Zmień kolor tekstu” |
| `btnChangeBg` | przycisk „Zmień tło” |
| `switchNight` | przełącznik „Tryb nocny” (`SwitchCompat`) |

## 🖼️ Podgląd układu

```text
┌──────────────────────────────────┐
│  tło: gradient @drawable/tlo1    │
│                                  │
│   ┌──────────────────────────┐   │
│   │      Tekst 26sp bold     │   │
│   │  [   Zmień tekst      ]  │   │
│   │  [ Zmień kolor tekstu ]  │   │
│   │  [    Zmień tło       ]  │   │
│   │  [ ] Tryb nocny          │   │
│   └──────────────────────────┘   │
│                                  │
└──────────────────────────────────┘
```

## 🛠️ Technologie

| Technologia | Wersja / szczegóły |
|---|---|
| Interfejs | XML — jeden plik `activity_main.xml` |
| Android SDK | compileSdk 36, targetSdk 36 |
| Minimalna wersja Androida | API 24 (Android 7.0) |
| Android Gradle Plugin | 8.12.3 |
| Gradle | 8.13 (wrapper) |
| Biblioteki | AndroidX AppCompat 1.6.1 |
| Motyw | `Theme.AppCompat.DayNight.NoActionBar` |

## ✅ Wymagania

- **Android Studio** (zalecana aktualna wersja) lub JDK 17+ i Android SDK.
- Zainstalowany **Android SDK Platform 36**.
- Emulator lub urządzenie z Androidem 7.0 (API 24) lub nowszym.

## 🚀 Uruchomienie

### Android Studio

1. Otwórz Android Studio i wybierz **File → Open…**.
2. Wskaż katalog `ZmianaWygladu` (nie katalog główny repozytorium).
3. Poczekaj na synchronizację Gradle.
4. Uruchom aplikację przyciskiem **Run ▶**.

### Wiersz poleceń

```bash
# Windows
gradlew.bat assembleDebug

# Linux / macOS
./gradlew assembleDebug
```

Plik APK znajdziesz w:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## 🗂️ Struktura projektu

```text
ZmianaWygladu/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/zmianawygladu/
│       │   └── MainActivity.java          ← minimalna aktywność uruchamiająca layout
│       └── res/
│           ├── layout/activity_main.xml   ← cały interfejs (jeden plik)
│           ├── drawable/tlo1.xml          ← gradient tła
│           ├── drawable-night/tlo1.xml    ← ciemny gradient
│           ├── values/colors.xml
│           ├── values/themes.xml
│           └── values/strings.xml
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew / gradlew.bat
```

## 🎨 Zasoby wizualne

- `@drawable/tlo1` — gradientowe tło ekranu (jasna wersja),
- `@drawable/tlo1` w `drawable-night` — ciemna wersja tła,
- `@color/card_bg` — tło karty (jasne / ciemne),
- `@color/text_color` — kolor tekstu (ciemny / jasny),
- `@color/primary`, `@color/primary_dark`, `@color/accent` — kolory motywu.

Nazwy identyfikatorów i zasobów (`tlo1`, `card_bg`, `text_color`) pochodzą
z dostarczonego layoutu i zostały zachowane bez zmian.

## 🗺️ Kolejne kroki

- [ ] Podłączenie przycisków do zmiany tekstu, koloru i tła.
- [ ] Obsługa przełącznika trybu nocnego.
- [ ] Zapis wybranych ustawień po restarcie aplikacji.
- [ ] Animacje przejść między kolorami.

---

<div align="center">

Projekt edukacyjny — **Aplikacje Mobilne** · [Repozytorium](https://github.com/LuminousDeveloper/Aplikacje-Mobilne)

</div>
