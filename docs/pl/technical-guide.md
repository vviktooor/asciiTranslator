<p><a href="../technical-guide.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Instrukcja techniczna: asciiTranslator

Autor: WR · [Powrót do README](../../README.pl.md)

## Architektura i zależności

| Moduł | Rola |
|---|---|
| `ascii_translator/convert.py` | `text_to_ascii()` i `ascii_to_text()`; czyste funkcje, bez importów GUI |
| `ascii_translator/gui.py` | Okno CustomTkinter z dwiema kartami i przełącznikiem EN/PL |
| `ascii_translator/i18n.py` | Wczytuje `locales/en.json` / `pl.json`; język: `APP_LANG`, potem ustawienia systemu, na końcu angielski |
| `ascii_translator/theme.py` | Tokeny kolorów i fontów WR |

Zależności: `customtkinter`, `pillow` (obraz logo), biblioteka standardowa Pythona.

## API, baza danych, integracje, bezpieczeństwo

- Brak API, bazy danych, sieci i integracji.
- `ascii_to_text()` zgłasza `ValueError(token)` dla kodu nienumerycznego lub spoza zakresu; GUI pokazuje przetłumaczony komunikat `error_code`.
- Bezpieczeństwo: dane wejściowe są tylko przeliczane w pamięci; nic nie jest wykonywane, zapisywane ani wysyłane.

## Testy, utrzymanie i diagnostyka

```bash
ruff check . && ruff format --check .
python3 -m unittest discover -s tests
python3 .github/wr/repo_check.py .
```

- `tests/test_convert.py`: oba kierunki, Unicode, błędne fragmenty.
- `tests/test_i18n.py`: `en.json` i `pl.json` mają te same klucze; wybór języka.
- Nowy tekst interfejsu: dodaj klucz do obu plików językowych, inaczej test kluczy nie przejdzie.

---

Dokument jest aktualizowany przy każdym wydaniu.
