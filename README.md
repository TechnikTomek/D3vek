# D3vek

![macOS 11+](https://img.shields.io/badge/macOS-11%2B-0A84FF)
![Swift](https://img.shields.io/badge/Swift-AppKit-F05138)
![Zależności](https://img.shields.io/badge/zależności-brak-brightgreen)
![Licencja](https://img.shields.io/badge/licencja-MIT-blue)

**Przyjazna maskotka na pulpit macOS.** D3vek mieszka w rogu Twojego ekranu, podąża wzrokiem za kursorem, reaguje na najechanie i kliknięcia, a gdy odejdziesz od komputera, zasypia.

Natywny Swift i AppKit. Jeden plik źródłowy, zero zależności, bez dostępu do sieci.

[English](README.md)

## Funkcje

- **Patrzy za kursorem.** Jego oczy śledzą wskaźnik, a gdy nic nie robisz, rozglądają się same.
- **Reaguje na Ciebie.** Najechanie sprawia, że podskakuje, rumieni się i uśmiecha. Kliknięcie, dwuklik i szybkie klikanie wywołują różne reakcje.
- **Ma nastroje.** Mruga (czasem dwa razy), cieszy się, kręci mu się w głowie, a po 45 sekundach bez ruchu myszy zasypia.
- **Można go przeciągać.** Złap go i przenieś, gdzie chcesz. Przechyla się zgodnie z ruchem.
- **Gada.** Dymki z powitaniami i okazjonalnymi przypomnieniami o przerwie, wodzie albo prostych plecach.
- **Menu kontekstowe.** Prawy przycisk: pogłaskaj, powiedz coś, salto, uśpij, wróć do rogu, zakończ.
- **Nie przeszkadza.** Bez ikony w Docku, widoczny na wszystkich pulpitach, a kliknięcia poza D3vkiem trafiają do aplikacji pod spodem.
- **Prywatny.** Brak dostępu do sieci i niczego nie zapisuje na dysku.

## Instalacja

### Opcja 1: Instalator

1. Pobierz `D3vek.dmg` z [najnowszego wydania](../../releases/latest).
2. Otwórz plik i przeciągnij **D3vek** do **Aplikacji**.
3. Uruchom D3vka z Launchpada.

D3vek nie jest notaryzowany przez Apple, więc przy pierwszym uruchomieniu macOS poprosi o potwierdzenie. Wejdź w **Ustawienia systemowe → Prywatność i ochrona** i wybierz **Otwórz mimo to**, albo wpisz:

```sh
xattr -dr com.apple.quarantine /Applications/D3vek.app
```

### Opcja 2: Budowanie ze źródeł

Wymaga macOS 11 lub nowszego i narzędzi Xcode Command Line Tools (`xcode-select --install`).

```sh
git clone https://github.com/<twoja-nazwa-uzytkownika>/D3vek.git
cd D3vek
./zainstaluj-d3vka.command
```

Skrypt buduje `D3vek.app`, kopiuje go do `/Applications` i uruchamia. Aplikacja zbudowana na Twoim komputerze nie jest blokowana przez Gatekeepera.

Żeby zbudować obraz instalatora z własnym układem okna:

```sh
./zbuduj-dmg.command
```

Żeby skompilować i uruchomić sam plik binarny:

```sh
swiftc -O d3vek.swift -o D3vek && ./D3vek
```

> `swift d3vek.swift` (tryb interpretera) może zgłaszać błędy linkowania symboli AppKit. Użyj `swiftc`.

## Obsługa

| Akcja | Efekt |
| --- | --- |
| Ruch kursora | Oczy podążają za nim |
| Najechanie na D3vka | Podskakuje, uśmiecha się i wypuszcza serca |
| Kliknięcie | Skok i krótkie zdanie |
| Dwuklik | Salto |
| Sześć szybkich kliknięć | Kręci mu się w głowie |
| Przeciąganie | Przenosi go; przechyla się razem z ręką |
| 45 s bez ruchu myszy | Zasypia |
| Prawy przycisk | Menu kontekstowe |

Żeby D3vek startował z systemem, dodaj `D3vek.app` w **Ustawienia systemowe → Ogólne → Rzeczy otwierane przy logowaniu**.

## Jak to działa

- Bezramkowe, przezroczyste `NSWindow` na poziomie floating, widoczne na wszystkich pulpitach (Spaces).
- Okno ignoruje zdarzenia myszy wszędzie poza ciałem D3vka, więc nigdy nie blokuje aplikacji pod spodem.
- Cały rysunek powstaje ręcznie w `NSView.draw(_:)` przez Core Graphics, napędzany timerem 60 FPS.
- Ruch opiera się na prostym modelu sprężyny (squash and stretch) oraz płynnych animacjach mrugania, spojrzenia i obrotu.
- Aplikacja działa z polityką aktywacji `.accessory`, więc nie ma ikony w Docku.

## Struktura projektu

```
d3vek.swift                 Kod aplikacji (AppKit)
D3vek.icns                  Ikona aplikacji
background.png              Tło okna instalatora (1x)
background@2x.png           Tło okna instalatora (2x)
build-app.sh                Kompiluje i składa D3vek.app
zainstaluj-d3vka.command    Buduje i instaluje aplikację lokalnie
zbuduj-dmg.command          Buduje instalator D3vek.dmg
docs/index.html             Strona projektu
```

## Podpis i notaryzacja

Żeby zbudować podpisany i notaryzowany instalator z kontem Apple Developer:

```sh
D3VEK_SIGN_ID="Developer ID Application: Imię Nazwisko (TEAMID)" \
D3VEK_NOTARY_PROFILE="d3vek" \
./zbuduj-dmg.command
```

## Współtworzenie

Zgłoszenia i pull requesty są mile widziane. Przy większych zmianach najpierw otwórz issue, żeby omówić pomysł.

## Licencja

Udostępniane na licencji [MIT](LICENSE).
