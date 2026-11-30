<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/deployment.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# Deployment: asciiTranslator

Author: WR · [Back to README](../README.md)

## Requirements and dependencies

- Python 3.10 or newer with Tkinter (`python3-tk` on Debian/Ubuntu; included in the python.org installers for Windows and macOS).
- Python packages from `requirements.txt`: `customtkinter` and `pillow`.
- No server, database or network access: the app runs locally on the desktop.

## Install, configure, verify and roll back

```bash
git clone https://github.com/vviktooor/asciiTranslator.git
cd asciiTranslator
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt
python3 -m ascii_translator            # English
APP_LANG=pl python3 -m ascii_translator  # Polish
```

Verify: the window opens, `Hello` converts to `72 101 108 108 111` and back.
Roll back: check out the previous tag or commit and reinstall `requirements.txt`; the app keeps no data, so nothing else needs restoring.

## Service health and diagnostics

- `ModuleNotFoundError: No module named 'tkinter'`: install `python3-tk` (Linux) or use a python.org build.
- `ModuleNotFoundError: customtkinter`: the virtual environment is not active or `pip install -r requirements.txt` was skipped.
- No window on a server without a display: the app needs a desktop session (for screenshots in CI use `xvfb-run`).

---

This document is updated with each release.
