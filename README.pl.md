# Kodvo

[English](README.md) · **Polski**

Środowisko programistyczne, w którym zlecasz zadania agentom AI i decydujesz
o każdej zmianie. Edytor, debuger, Git, bazy danych, testy i AI w jednym oknie.

[Strona](https://kodvo.io/pl/) ·
[Ilustrowany przewodnik](https://kodvo.io/pl/guide.html) ·
[Pobierz](https://github.com/rafalbedkowski/kodvo-releases/releases/latest) ·
[Co nowego](https://github.com/rafalbedkowski/kodvo-releases/releases)

![Debuger Kodvo zatrzymany w pliku JavaScript, z wartościami obok kodu](images/debugger.webp)

## Co potrafi

- **Model do każdego rodzaju pracy.** Plany, edycje, recenzje i opisy commitów
  mają własne listy modeli. Gdy jeden nie odpowiada, Kodvo pyta następny.
- **Twoje modele i klucze.** Anthropic, OpenAI, Google Gemini, Ollama, LM Studio
  albo model z pliku na Twoim komputerze. Zapytania idą prosto do dostawcy.
- **Warunki przed startem.** Zanim agent zacznie, widzisz pliki, model,
  polecenia, dostęp do sieci i limit kosztów.
- **Każda zmiana czeka na Ciebie.** Przyjmujesz ją lub odrzucasz w całym pliku
  albo w wybranym miejscu.
- **Zapis tego, co zostało wysłane** do modeli poza Twoim komputerem.
- **Działa też bez AI:** debuger, Git, testy, bazy danych, klient API, kontenery
  i notatniki Jupyter.

![Okno, które przed startem zadania pokazuje, co dostanie AI i co mu wolno](images/hand-over.webp)

## Pobieranie

| System | Najnowsze wydanie |
| --- | --- |
| Linux, 64-bitowy Intel lub AMD (x86_64), glibc 2.35 lub nowszy, na przykład Ubuntu 22.04 | [0.2.3](https://github.com/rafalbedkowski/kodvo-releases/releases/latest) |
| macOS, procesor Apple | [0.2.4](https://github.com/rafalbedkowski/kodvo-releases/releases/latest) |
| Windows, x64 | Jeszcze niewydane |

### Instalacja na Macu

Pobierz `kodvo-setup-…-macos-aarch64.zip`, otwórz go, a potem otwórz
**Install Kodvo** i wybierz języki oraz narzędzia. Aplikacja jest podpisana
i sprawdzona przez Apple.

Jeśli chcesz sam program, pobierz `kodvo-…-macos-aarch64.zip`, otwórz go
i przenieś **Kodvo** do folderu **Aplikacje**.

### Instalacja na Linuksie

**Instalatorem**, w którym wybierasz języki i narzędzia: pobierz
`kodvo-setup-…-linux-x86_64.tar.gz` i w folderze z tym plikiem uruchom

```sh
tar -xzf kodvo-setup-*-linux-x86_64.tar.gz
./kodvo-setup-*/kodvo-setup
```

**W Debianie i Ubuntu**, jako pakiet: pobierz `kodvo_…_amd64.deb` i uruchom

```sh
sudo apt install ./kodvo_*_amd64.deb
```

**Jeśli okno się nie otwiera**, może brakować biblioteki systemu okien.
W Debianie i Ubuntu zainstaluje je to polecenie:

```sh
sudo apt install libwayland-client0 libx11-6 libx11-xcb1 libxcursor1 libxi6 libxkbcommon0 libxkbcommon-x11-0 libvulkan1
```

### Sprawdzenie pobranego pliku

Każde wydanie ma plik z sumami SHA-256 swoich paczek. Zapisz go obok pobranej
paczki i uruchom

```sh
sha256sum --check --ignore-missing SHA256SUMS-linux-x86_64
```

Na Macu:

```sh
shasum -a 256 --check --ignore-missing SHA256SUMS-macos-aarch64
```

## Zgłaszanie problemów

W programie wybierz **Pomoc → Zgłoś problem…**. Przed wysłaniem widzisz całą
treść i możesz pominąć każdą jej część. Jeśli Kodvo się nie uruchamia, dodaj
[zgłoszenie](https://github.com/rafalbedkowski/kodvo-releases/issues) tutaj.
Zgłoszenia są publiczne: nie wpisuj w nich haseł, kluczy ani prywatnego kodu.

## Licencja

Osoby fizyczne używają Kodvo bezpłatnie, także w pracy zarobkowej. Organizacje
używają bezpłatnie wydań testowych, czyli tych przed 1.0, a od wersji 1.0
potrzebują płatnej licencji. Obowiązuje pełny tekst:
[polski](LICENCE.pl.md), [angielski](LICENCE.md).

To wydania testowe. Trzymaj swoje projekty w Gicie. W tym repozytorium są
instalatory; kod źródłowy Kodvo nie jest publiczny.
