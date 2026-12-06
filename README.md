# ModuCard System 3 — dokumentacja

Repozytorium zawiera źródła dokumentacji technicznej systemu **ModuCard**,
modułowego standardu elektroniki do budowy urządzeń robotycznych, rozwijanego
w Kole Naukowym Robotyków KoNaR. System obejmuje dwie komplementarne części:

- **ModuCard** — karty wpinane do wspólnego backplane'u (komputer pokładowy,
  zasilacz, karty użytkowe),
- **MiniModuCard (MMS)** — kontroler MMS3 z wieżą do ośmiu hatów (płytek
  wykonawczych).

## Zawartość repozytorium

| Katalog / plik | Opis |
| --- | --- |
| `Handbook/` | Główna dokumentacja systemu (LaTeX, `main.tex` → `main.pdf`). Zawiera specyfikację elektryczną, wymagania dla płytek, rozkłady wyprowadzeń złączy oraz przewodnik projektowania hatów. |
| `Introduction_Presentation/` | Krótka prezentacja wprowadzająca (Beamer), przedstawiająca ogólną koncepcję systemu. |
| `Prezentacja_techniczna/` | Szczegółowa prezentacja techniczna (Beamer): architektura, interfejsy, realizacje i plany rozwoju. |
| `ModuCard_photo_session/` | Zdjęcia sprzętu systemu. |

Dokumentem nadrzędnym jest Handbook. W przypadku rozbieżności między
dokumentami obowiązuje treść Handbooka.

## Kompilacja

Wszystkie dokumenty kompiluje się programem `latexmk` z katalogu danego
dokumentu:

```sh
cd Handbook
latexmk -pdf main.tex
```

Analogicznie dla `Introduction_Presentation/` oraz `Prezentacja_techniczna/`.
Pliki pośrednie kompilacji są wykluczone z repozytorium (`.gitignore`).

### Linux

Wymagana jest dystrybucja TeX Live z pakietami języka polskiego
(np. `texlive-langpolish` / `texlive-lang-polish`) oraz programem `latexmk`.

### Windows (Visual Studio Code)

1. Sklonować repozytorium.
2. Zainstalować dystrybucję [MiKTeX](https://miktex.org) (brakujące pakiety
   pobiera automatycznie przy pierwszej kompilacji).
3. Zainstalować interpreter [Strawberry Perl](https://strawberryperl.com),
   wymagany przez `latexmk`.
4. Zainstalować rozszerzenie **LaTeX Workshop** (autor: James Yu).
   Alternatywne konfiguracje opisano w
   [dokumentacji rozszerzenia](https://github.com/James-Yu/LaTeX-Workshop/wiki/Install#installation).
5. Otworzyć w VS Code katalog dokumentu (np. `Handbook/`).

Przydatne skróty rozszerzenia LaTeX Workshop:

- `Ctrl+S` — zapis i kompilacja dokumentu,
- `Ctrl+klik` w podglądzie PDF — przejście do odpowiadającego fragmentu źródła,
- `Ctrl+Alt+J` w pliku `main.tex` — przejście do odpowiadającego miejsca w PDF.

## Kontakt

Autor dokumentacji: Wojciech Szafrański (Discord: `@themuse061`).
Uwagi, niejasności i propozycje poprawek należy zgłaszać autorowi.
