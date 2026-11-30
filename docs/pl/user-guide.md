<p><a href="../user-guide.md"><img alt="English" src="https://img.shields.io/badge/English-526077?style=flat-square"></a>&nbsp;<img alt="Polski" src="https://img.shields.io/badge/Polski-20C9B0?style=flat-square"></p>

# Instrukcja użytkownika: asciiTranslator

Autor: WR · [Powrót do README](../../README.pl.md)

## Role i dostęp

Jeden lokalny użytkownik, bez kont i uprawnień. Aplikacja niczego nie czyta ani nie zapisuje na dysku.

## Scenariusze krok po kroku

**Tekst na kody**
1. Otwórz kartę **Tekst na ASCII**.
2. Wpisz tekst w polu **Dane wejściowe**, np. `Hello`.
3. Kliknij **Konwertuj**: w polu **Wynik** pojawi się kod dziesiętny każdego znaku, oddzielony spacjami (`72 101 108 108 111`).

**Kody na tekst**
1. Otwórz kartę **ASCII na tekst**.
2. Wpisz kody oddzielone spacjami, np. `72 101 108 108 111`.
3. Kliknij **Konwertuj**, aby odzyskać tekst.

**Wyczyść** opróżnia oba pola. Przełącznik **EN/PL** od razu zmienia język interfejsu.
Znaki spoza ASCII (np. polskie litery) dostają swój kod Unicode (`ą` to `261`).

## Obsługa błędów i FAQ

- *„x” nie jest poprawnym kodem znaku*: fragment nie jest liczbą całkowitą albo wykracza poza zakres Unicode (powyżej 1114111). Popraw ten fragment; reszta danych zostaje.
- Dodatkowe spacje między kodami są pomijane.
- **Skąd liczby powyżej 127?** To kody Unicode znaków spoza ASCII; ścisłe 7-bitowe ASCII kończy się na 127.

---

Dokument jest aktualizowany przy każdym wydaniu.
