# MB10: Zgłoszenie gry do katalogu

## Uruchomienie
1. `npm install` – instaluje Express i Bootstrap.
2. `npm start` – uruchamia serwer.
3. Otwórz http://localhost:3000.

## Struktura projektu
- `serwer.js` – serwer Express.
- `public/index.html` – formularz i tabela z trzema grami.
- `public/skrypt.js` – walidacja, komunikat i czyszczenie formularza.
- `docs/zrzuty/` – zrzuty ekranu.

## Interfejs
| Element strony | Komponent | Klasy |
|---|---|---|
| Nazwa i liczba graczy | form control | `form-label`, `form-control` |
| Lista kategorii | select | `form-select` |
| Cena z jednostką | input group | `input-group has-validation`, `input-group-text` |
| Dostępność | switch | `form-check form-switch` |
| Zgłoszenie i czyszczenie | button | `btn btn-primary`, `btn btn-outline-secondary` |
| Potwierdzenie | alert | `alert alert-success alert-dismissible` |
| Katalog | table | `table-responsive`, `table table-striped table-hover align-middle` |

## Walidacja
| Pole | Reguła | Komunikat |
|---|---|---|
| Nazwa gry | Co najmniej 2 znaki po usunięciu spacji z początku i końca | Wpisz nazwę (co najmniej 2 znaki). |
| Min. graczy | Minimum 1 | Minimum to 1 gracz. |
| Maks. graczy | Co najmniej 1 i nie mniej niż minimum | Maksimum musi być co najmniej równe minimum. |
| Kategoria | Wybrana jedna z trzech kategorii | Wybierz kategorię. |
| Cena | Liczba całkowita od 1 zł | Podaj cenę w pełnych złotych (co najmniej 1). |

Po poprawnym zgłoszeniu pojawia się potwierdzenie, a formularz wraca do wartości początkowych. Tabela pozostaje bez zmian.

## Zrzuty ekranu
Pięć błędów po próbie wysłania pustego formularza.

![Walidacja](docs/zrzuty/walidacja.png)

Potwierdzenie zgłoszenia gry Splendor.

![Zgłoszenie](docs/zrzuty/zgloszenie.png)

400 px – formularz nad tabelą, którą można przewijać w poziomie.

![Widok wąski](docs/zrzuty/waski.png)

## Autor
Przemysław Sobański
