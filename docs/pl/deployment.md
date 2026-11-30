<p><a href="../deployment.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Wdrożenie: asciiTranslator

Autor: WR · [Powrót do README](../../README.pl.md)

## Wymagania i zależności

- Python 3.10 lub nowszy z Tkinter (`python3-tk` w Debianie/Ubuntu; w instalatorach z python.org dla Windows i macOS jest wbudowany).
- Pakiety Pythona z `requirements.txt`: `customtkinter` i `pillow`.
- Bez serwera, bazy danych i dostępu do sieci: aplikacja działa lokalnie na komputerze.

## Instalacja, konfiguracja, weryfikacja i rollback

```bash
git clone https://github.com/vviktooor/asciiTranslator.git
cd asciiTranslator
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python3 -m ascii_translator            # angielski
APP_LANG=pl python3 -m ascii_translator  # polski
```

Weryfikacja: okno się otwiera, `Hello` zamienia się na `72 101 108 108 111` i z powrotem.
Rollback: przełącz się na poprzedni tag lub commit i zainstaluj ponownie `requirements.txt`; aplikacja nie przechowuje danych, więc nic więcej nie trzeba przywracać.

## Zdrowie usług i diagnostyka

- `ModuleNotFoundError: No module named 'tkinter'`: zainstaluj `python3-tk` (Linux) albo użyj Pythona z python.org.
- `ModuleNotFoundError: customtkinter`: środowisko wirtualne nie jest aktywne albo pominięto `pip install -r requirements.txt`.
- Brak okna na serwerze bez ekranu: aplikacja potrzebuje sesji graficznej (do zrzutów w CI użyj `xvfb-run`).

---

Dokument jest aktualizowany przy każdym wydaniu.
