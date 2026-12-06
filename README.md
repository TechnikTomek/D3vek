<div align="center">

<img src="d3vek.png" width="120" alt="D3vek">

# D3vek

**Mały przyjaciel w rogu ekranu. Za darmo na Maca i Windowsa.**

[**Pobierz na Maca**](https://github.com/TechnikTomek/D3vek/releases/latest/download/D3vek.dmg) · [**Pobierz na Windows**](https://github.com/TechnikTomek/D3vek/releases/latest/download/D3vek-Instalator.exe) · [Strona D3vka](https://techniktomek.github.io/D3vek/)

<img src="img/stan3.png" width="360" alt="D3vek w trybie imprezy"> <img src="img/stan2.png" width="360" alt="Śpiący D3vek w szlafmycy">

</div>

D3vek patrzy za kursorem, skacze, gdy go klikniesz, i zasypia, gdy odejdziesz od komputera.

## Co potrafi

- **Rozmawia.** AI działa bez klucza. Możesz też podłączyć Gemini albo własne AI (Ollama, LM Studio). Do wyboru jest 5 charakterów.
- **Pomaga.** Pomodoro, przypomnienia, ćwiczenie oddechowe, pogoda i pilnowanie baterii.
- **Bawi się.** Gra w gwiazdki, kamień, papier, nożyce, impreza, taniec i pościg za kursorem.
- **Ma szafę.** Za punkty kupisz mu kapelusze, kurtki, pelerynę albo koronę. Ma też 8 kolorów.

Menu otwiera się prawym przyciskiem myszy na D3vku.

## Instalacja

### Mac (macOS 11+, Apple Silicon)

1. Pobierz i otwórz `D3vek.dmg`.
2. Kliknij prawym przyciskiem „Zainstaluj D3vka” i wybierz **Otwórz**.
3. Ustaw imię, kolor, charakter i głos (posłuchasz próbek).

Jeśli macOS zablokuje aplikację, wejdź w **Ustawienia systemowe → Prywatność i ochrona** i kliknij **Otwórz mimo to**.

### Windows 10 i 11

1. Pobierz i uruchom `D3vek-Instalator.exe`.
2. Jeśli pojawi się ostrzeżenie, kliknij **Więcej informacji → Uruchom mimo to**.
3. Ustaw imię, kolor, charakter i głos (posłuchasz próbek).

Ostrzeżenia pojawiają się, bo D3vek nie ma płatnego certyfikatu Apple ani Microsoftu. Sumy SHA-256 plików są przy [wydaniu](https://github.com/TechnikTomek/D3vek/releases/latest).

## Prywatność

- Wiadomości do D3vka trafiają do wybranej usługi AI. Domyślnie jest to Pollinations.
- Odpowiedzi o pogodzie i faktach korzystają z Open-Meteo i Wikipedii.
- Z własnym AI (Ollama, LM Studio) model działa na Twoim komputerze.
- Ustawienia, punkty i ubrania są zapisywane na Twoim komputerze.
- Mikrofon działa tylko po skrócie Ctrl+Alt+D (Mac: ⌃⌥D). Na Windowsie mowę rozpoznaje Whisper na Twoim komputerze, na Macu rozpoznawanie mowy Apple.

## Nowe w wersji 1.2

- Naturalniejsze głosy: domyślny głos D3vka to „Jarvis”. Usunięte głosy ze sztucznie zmienianą wysokością.

## Nowe w wersji 1.1

- Domek: drzwi przy lewej krawędzi ekranu, a w środku łóżko, komputer, szafa, lodówka, radio, kwiatek i zegar.
- Szafa otwiera się kliknięciem w domku (zamiast w menu).
- Rozmowa głosem: 5 głosów do wyboru z próbkami w instalatorze, pytanie głosem przez Ctrl+Alt+D / ⌃⌥D.
- Kolorowe emotki na Windowsie.

## Licencja

[MIT](LICENSE)

Emotki na Windowsie: [Twemoji](https://github.com/jdecked/twemoji), © Twitter / X i współtwórcy, licencja [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Głosy: [Piper](https://github.com/rhasspy/piper) i modele z [rhasspy/piper-voices](https://huggingface.co/rhasspy/piper-voices). Głosy Jarvis i Justyna: [WitoldG/polish_piper_models](https://huggingface.co/WitoldG/polish_piper_models) (MIT). Rozpoznawanie mowy: [whisper.cpp](https://github.com/ggml-org/whisper.cpp).
