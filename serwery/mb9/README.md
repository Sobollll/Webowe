# MB8 Bootstrap podstawy i siatka

## Uruchamianie:
1. Sklonuj repozytorium
2. Zainstaluj zależności: `npm install`
3. Uruchom serwer: `npm start`

npm install jest konieczne poniewaz node_modules nie jest w repozytorium. Bez niego strona otworzy sie bez stylow

## Struktura projektu:
- `public/index.html` - główny plik HTML

## uzyte klasy:
| Element | Klasy | Po co |
| --- | --- | --- |
| nagłówek strony | `bg-primary text-white py-5` | niebieskie tło, biały tekst, duże odstępy |
| układ strony | `col-12 col-lg-3` i `col-12 col-lg-9` | menu i gry w jednym rzędzie od `lg` |
| kontener główny | `container my-4` | wyśrodkowanie treści i marginesy góra-dół |
| menu / nawigacja | `list-group` i `list-group-item` | pionowa lista kategorii lub linków |
| siatka kart | `row g-4` | układ kart w kolumnach ze stałym odstępem między nimi |
| karty gier | `card h-100 shadow-sm` | estetyczne kafelki o równej wysokości z lekkim cieniem |
| przycisk akcji | `btn btn-primary w-100` | wyraźny przycisk na całą szerokość karty |
| stopka strony | `bg-dark text-white text-center py-3 mt-5` | ciemne tło, wyśrodkowany tekst, odstęp od treści |

## zrzuty ekranu
![img.png](img.png)
![img_2.png](img_2.png)


## Autor: przemyslaw sobanski