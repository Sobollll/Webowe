# MB8: Klub gier planszowych

## Uruchomienie
1. W katalogu projektu wykonaj `npm install`. Bez tego strona nie załaduje stylów, bo `node_modules` nie ma w repozytorium.
2. Otwórz `index.html` dwukrotnym kliknięciem.

## Struktura projektu
- `index.html` – strona klubu z listą kategorii i sześcioma grami.
- `package.json`, `package-lock.json` – zależności i ich wersje.
- `docs/zrzuty/` – widoki strony na trzech szerokościach.

## Użyte klasy
| Element | Klasy | Po co |
|---|---|---|
| Nagłówek | `bg-dark text-white py-5` | Ciemne tło, biały tekst i odstępy w pionie |
| Treść | `container my-5` | Wyśrodkowanie kontenera i marginesy w pionie |
| Kategorie i gry | `col-12 col-lg-3`, `col-12 col-lg-9` | Od 992 px kategorie zajmują 1/4 wiersza, a gry 3/4 |
| Siatka gier | `col-12 col-md-6 col-xl-4` | Jedna, dwie lub trzy gry w rzędzie |
| Kafelek | `border rounded p-3 h-100 shadow-sm` | Ramka, zaokrąglenie, odstęp, równa wysokość i lekki cień |
| Nagłówek i stopka | `text-center text-md-start` | Tekst na środku, a od 768 px po lewej |
| Stopka | `col-md-4` | Od 768 px trzy równe kolumny |

## Zrzuty ekranu
400 px – kategorie, gry i elementy stopki pod sobą.

![Widok wąski](docs/zrzuty/waski.png)

800 px – dwie gry w rzędzie, stopka w jednej linii.

![Widok średni](docs/zrzuty/sredni.png)

1400 px – kategorie z lewej, trzy gry w rzędzie.

![Widok szeroki](docs/zrzuty/szeroki.png)

## Autor
Przemysław Sobański
