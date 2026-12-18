# MB9: Katalog gier

## Uruchomienie
1. `npm install` – instaluje zależności, bo `node_modules` nie ma w repozytorium.
2. `npm start` – uruchamia serwer.
3. Otwórz http://localhost:3000.

## Struktura projektu
- `serwer.js` – udostępnia pliki strony i Bootstrap przez Express.
- `public/index.html` – katalog sześciu gier.
- `public/skrypt.js` – przy otwieraniu okna pobiera nazwę i opis z przycisku „Szczegóły”.
- `docs/zrzuty/` – zrzuty ekranu.

## Interfejs
| Element strony | Komponent | Klasy |
|---|---|---|
| Menu u góry | navbar | `navbar navbar-expand-lg` |
| Zwijane linki | collapse | `collapse navbar-collapse` |
| Komunikat | alert | `alert alert-info alert-dismissible fade show` |
| Kategorie | list group | `list-group list-group-item` |
| Liczba gier | badge | `badge rounded-pill` |
| Gra | card | `card h-100` |
| Szczegóły gry | modal | `modal fade`, `modal-dialog-centered` |

## Zrzuty ekranu
1400 px – pełny katalog z kategoriami po lewej.

![Katalog](docs/zrzuty/szeroki.png)

400 px – rozwinięte menu na telefonie.

![Menu](docs/zrzuty/menu.png)

Okno z opisem gry Splendor.

![Szczegóły gry](docs/zrzuty/okno.png)

## Autor
Przemysław Sobański
