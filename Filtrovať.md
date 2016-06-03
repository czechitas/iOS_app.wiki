| Názov       | Popis | 
| ------------- |:-------------:| 
| Popis      | Filtrovať  |
| Používateľ    | Neregistrovaný používateľ     |
| Cieľ | Zobraziť vyfiltrované dáta. Filtrovať je možné podľa lokality a podľa kategórie kurzu. Je možné filtrovať podľa 1 alebo viacerých podmienok súčasne v rámci jedného alebo viacerých filtrov.    | 
| Režim | Online      | 
| Zobrazenie | Portrait     | 
| Vstupné podmienky | Dátové pripojenie. Zadanie podmienok filtrovania.      | 
| Výstupné podmienky | Zoznam vyfiltrovaných kurzov     | 
| Chybový stav | V prípade výpadku pripojenia, zobrazenie informácie o chybe.      | 
| Screen | ![](https://cloud.githubusercontent.com/assets/3219358/15448886/a6d0def2-1f6e-11e6-965b-56f9cfcd4836.jpg) | 

## Filtrovať podľa mesta (lokality)
Preddefinovane budú načítané všetky údaje za všetky mestá. Filter je tvorený mestami dostupnými na:

GET https://czechitas-app.herokuapp.com:443/api/v1/cities/

### Atribúty filtra
* Názov - title 

Je možné vybrať 1 .. N záznamov. Po uložení sa výber filtra zapamätá pre budúce použitie a dáta ostanú preddefinovane filtrované podľa nastavenia používateľa až do resetu alebo vymazania aplikácie.

## Filtrovať podľa kategórie
Filter podľa kategórie je tvorený na základe všetkých dostupných kategórií, ktoré sú priradené ku kurzom na danej obrazovke po zavolaní buď GET /api/v1/courses/open/ alebo GET /api/v1/courses/prepared/ . Každá z obrazoviek kurzov obsahuje vo filtri iba kategórie, ktoré sú k existujúcim kurzom priradené bez duplikácie kategórie. Je možné filtrovať podľa 1...N kategórií súčasne. Zapamätanie výberu filtru sa neukladá a po príchode na obrazovku pri znovunačítaní sú opät zobrazené kurzy zo všetkých kategórií.