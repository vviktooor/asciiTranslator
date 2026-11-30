<p><img alt="English" src="https://img.shields.io/badge/English-20C9B0?style=flat-square">&nbsp;<a href="pl/user-guide.md"><img alt="Polski" src="https://img.shields.io/badge/Polski-526077?style=flat-square"></a></p>

# User guide: asciiTranslator

Author: WR · [Back to README](../README.md)

## Roles and access

One local user, no accounts or permissions. The app reads and writes nothing on disk.

## Step-by-step scenarios

**Text to codes**
1. Open the **Text to ASCII** tab.
2. Type text in **Input**, for example `Hello`.
3. Click **Convert**: **Result** shows the decimal code of every character, separated by spaces (`72 101 108 108 111`).

**Codes to text**
1. Open the **ASCII to text** tab.
2. Type codes separated by spaces, for example `72 101 108 108 111`.
3. Click **Convert** to get the text back.

**Clear** empties both fields. The **EN/PL** switch changes the interface language at once.
Characters outside ASCII (for example Polish letters) get their Unicode code (`ą` is `261`).

## Errors and FAQ

- *"x" is not a valid character code*: a token is not a whole number or is beyond the Unicode range (above 1114111). Fix that token; the rest of the input is kept.
- Extra spaces between codes are ignored.
- **Why do I see numbers above 127?** They are Unicode code points of non-ASCII characters; strict 7-bit ASCII ends at 127.

---

This document is updated with each release.
