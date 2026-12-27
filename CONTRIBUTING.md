# Zasady współpracy (CONTRIBUTING)

Dokument opisuje zasady pracy nad projektem w repozytorium GitHub.

## Przepływ pracy (Fork & Pull Request)
1. Wykonaj fork głównego repozytorium (lub pracuj na osobnej gałęzi w przypadku pracy indywidualnej).
2. Utwórz nową gałąź roboczą dla konkretnego zadania z Trello, np.:
   - `feature/ui-layout` – nowa funkcjonalność lub wygląd
   - `fix/poprawka-bledu` – naprawa błędu
   - `docs/aktualizacja-readme` – zmiany w dokumentacji
3. Wprowadź zmiany i wykonaj commity zgodnie z konwencją poniżej.
4. Wypchnij gałąź (`git push`) do repozytorium zdalnego.
5. Otwórz Pull Request (PR) do gałęzi `main`.

## Zasady tworzenia commitów
Każdy commit powinien dotyczyć jednej logicznej zmiany i mieć krótki, zrozumiały opis:
- `feat:` – dodanie nowej funkcjonalności (np. `feat: dodanie formularza zadań`)
- `style:` – zmiany wizualne / CSS (np. `style: poprawa wyglądu listy`)
- `fix:` – poprawka błędu
- `docs:` – zmiany w dokumentacji (np. `docs: uzupełnienie README`)
- `chore:` – konfiguracja projektu (np. dodanie `.gitignore`)

## Wymagania dla Pull Requesta
Każdy otwarty PR musi zawierać:
1. Jasny tytuł opisujący wprowadzone zmiany.
2. Krótki opis wykonanych prac.
3. Powiązanie z zadaniem w Trello (link do konkretnej karty).
4. Informację o ewentualnych problemach lub ograniczeniach.

Pull Request jest scalany (`Merge`) do gałęzi `main` po weryfikacji poprawności zmian.
