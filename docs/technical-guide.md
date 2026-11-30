<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/technical-guide.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# Technical guide: asciiTranslator

Author: WR · [Back to README](../README.md)

## Architecture and dependencies

| Module | Role |
|---|---|
| `ascii_translator/convert.py` | `text_to_ascii()` and `ascii_to_text()`; pure functions, no GUI imports |
| `ascii_translator/gui.py` | CustomTkinter window with two tabs and the EN/PL switch |
| `ascii_translator/i18n.py` | Loads `locales/en.json` / `pl.json`; language: `APP_LANG`, then system locale, then English |
| `ascii_translator/theme.py` | WR colour and font tokens |

Dependencies: `customtkinter`, `pillow` (logo image), Python standard library.

## API, database, integrations, security

- No API, database, network or integrations.
- `ascii_to_text()` raises `ValueError(token)` for a non-numeric or out-of-range code; the GUI shows the translated `error_code` message.
- Security: input is only converted in memory; nothing is executed, stored or sent.

## Tests, maintenance and diagnostics

```bash
ruff check . && ruff format --check .
python3 -m unittest discover -s tests
python3 .github/wr/repo_check.py .
```

- `tests/test_convert.py`: both directions, Unicode, invalid tokens.
- `tests/test_i18n.py`: `en.json` and `pl.json` have the same keys; language selection.
- New interface text: add the key to both locale files, otherwise the key test fails.

---

This document is updated with each release.
