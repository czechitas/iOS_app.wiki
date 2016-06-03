| Názov       | Detail kurzu | 
| ------------- |:-------------:| 
| Popis      | Detail kurzu  |
| Používateľ    | Neregistrovaný používateľ     |
| Cieľ | Zobraziť detailné informácie o kurze.     | 
| Režim | Online      | 
| Zobrazenie | Portrait     | 
| Vstupné podmienky | Dátové pripojenie      | 
| Výstupné podmienky | Aktuálny zoznam pripravovaných kurzov      | 
| Chybový stav | V prípade výpadku pripojenia, zobrazenie informácie o chybe.      | 
| Screen | ![](https://cloud.githubusercontent.com/assets/3219358/15455541/71e5486a-2057-11e6-91e2-581c4e62d179.jpg) | 

# Dáta
GET https://czechitas-app.herokuapp.com:443/api/v1/courses/{pk}/

Parametre:
pk - id kurzu (integer)

Atribúty:
* Názov kurzu - title
* Popis kurzu - course_description
* Dátum začatia kurzu - course_start_date
* Dátum konca kurzu - course_end_date
* Čas začiatku kurzu - course_start_date 
* Čas ukončenia kurzu - course_end_date
* Cena kurzu - course_price (ak nie je zadaná, alebo je zadaná nula, zobraziť Zdarma)
* Čo so sebou - notes
* Miesto konania kurzu - course_venue.title, course_venue.street_name, course_venue.street_number, course_venue.city
* Farba kategórie kurzu - course_category.color_code
* Názov kategórie kurzu - course_category.title
* Email organizátora - couch.user
* Link na registračný formulár - registration_form_link

# Stavy tlačítok
Podľa typu kurzu = pripravovaný/otvorený sa zobrazia dva stavy:

**1. Registrovat se** - ak je kurz otvorený a je možné sa naň registrovať. Preddefinovane pri prvom načítaní pre všetky kurzy dostupné na adrese GET /api/v1/courses/open/ . Súčasťou tlačítka je link , na ktorom sa otvorí vo forme webview registračný formulár dostupný z atribútu registration_form_link . 

**2. Mám zájem ** - ak je kurz pripravovaný a nie je možné sa naň registrovať. Preddefinovane pri prvom načítaní pre všetky kurzy dostupné na adrese GET /api/v1/courses/prepared/ . Po kliknutí na tlačítko sa zobrazí modálne okno, do ktorého zadá užívateľ email a potvrdí záujem o kurz. Následne pri otvorení kurzu užívateľ obdrží email s informáciou o spustenej registrácii. Po prvom zadaní emailu si aplikácia zapamätá email užívateľa až do resetu alebo odinštalovania a automaticky pri druhom až n potvrdení tlačítka predvyplní adresu užívateľa. // Todo - došpecifikovať, v budúcnosti informácia pomocou PUSH notifikácie. 