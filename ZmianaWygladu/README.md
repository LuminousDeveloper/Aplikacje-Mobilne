<div align="center">

# 🎨 Zmiana wyglądu

**Prosty interfejs Android w XML — `FrameLayout`, przezroczysty panel i kilka podstawowych widoków.**

[![Android](https://img.shields.io/badge/Android-API%2024%2B-3DDC84?logo=android&logoColor=white)](https://developer.android.com)
[![XML](https://img.shields.io/badge/UI-XML-FF6F00)](app/src/main/res/layout/activity_main.xml)

</div>

---

## 📖 Opis

Projekt interfejsu Android wykonany wyłącznie na podstawie materiałów z zajęć:
`XML wstęp`, `XML_CZ2`, `FrameLayout` oraz `Przezroczystość w Androidzie`.

Cały układ znajduje się w jednym pliku
[`activity_main.xml`](app/src/main/res/layout/activity_main.xml). Tło jest obrazem,
a na nim leży półprzezroczysty panel z tekstem i trzema przyciskami.

## 📱 Zrzut ekranu

<p align="center">
  <img src="docs/screenshot.png" alt="Ekran aplikacji: tło i półprzezroczysty panel z przyciskami" width="300">
</p>

## 🧩 Wykorzystane elementy

| Element / atrybut | Zastosowanie |
|---|---|
| `FrameLayout` | nakłada panel na tło |
| `LinearLayout` | układa tekst i przyciski pionowo |
| `TextView` | nagłówek ekranu |
| `Button` | trzy przyciski do zmiany wyglądu |
| `android:background` | obraz tła oraz kolor panelu |
| `android:layout_gravity="center"` | wyśrodkowanie panelu w `FrameLayout` |
| `android:layout_margin` | odstęp panelu od krawędzi ekranu |
| `android:padding` | odstęp zawartości od krawędzi panelu |
| `android:textSize`, `textStyle`, `textColor` | wygląd tekstu |
| `android:id` | identyfikatory potrzebne później w Javie |
| `#AARRGGBB` | kolor panelu z kanałem alfa |

## 🔍 Przezroczystość panelu

Kolor panelu jest zapisany w `colors.xml` jako:

```xml
<color name="card_bg">#CC121212</color>
```

Format `#AARRGGBB` oznacza:

- `CC` — kanał alfa (około 80% krycia),
- `12 12 12` — kolor ciemnoszary.

Dzięki temu przez panel prześwituje obraz tła. Im mniejsza wartość alfa, tym bardziej
widoczne jest tło.

## 🗂️ Struktura projektu

```text
ZmianaWygladu/
├── app/src/main/
│   ├── java/com/example/zmianawygladu/
│   │   └── MainActivity.java          ← wyświetla layout
│   └── res/
│       ├── drawable/tlo1.png          ← obraz tła
│       ├── layout/activity_main.xml   ← cały interfejs (jeden plik)
│       └── values/
│           ├── colors.xml             ← kolor panelu i tekstu
│           └── strings.xml            ← nazwa aplikacji
├── build.gradle.kts
├── settings.gradle.kts
└── gradlew / gradlew.bat
```

## 🚀 Uruchomienie

1. W Android Studio wybierz **File → Open…**.
2. Wskaż katalog `ZmianaWygladu`.
3. Poczekaj na synchronizację Gradle.
4. Uruchom aplikację przyciskiem **Run ▶**.

Z terminala:

```bash
# Windows
gradlew.bat assembleDebug

# Linux / macOS
./gradlew assembleDebug
```

## ⚠️ Zakres projektu

To projekt **samego interfejsu XML**. Przyciski mają nadane `android:id`, ale nie mają
jeszcze podpiętej obsługi w Javie — może ona powstać w kolejnym etapie.

Celowo nie ma tu rozbudowanych motywów, trybu nocnego, `SwitchCompat`, gradientów ani
dodatkowych bibliotek. Wykorzystane są tylko podstawowe elementy i atrybuty z materiałów
z zajęć.

---

<div align="center">

Projekt edukacyjny — **Aplikacje Mobilne** · [Repozytorium](https://github.com/LuminousDeveloper/Aplikacje-Mobilne)

</div>
