| Názov       | Pripravované kurzy | 
| ------------- |:-------------:| 
| Popis      | Zoznam pripravovaných (na ktoré nie je možné sa ešte registrovať) kurzov. Kurzy sú radené preddefinovane podľa dátumu zmeny (zo serveru) za všetky mestá a kategórie.  |
| Používateľ    | Neregistrovaný používateľ     |
| Cieľ | Zobraziť zoznam všetkých dostupných kurzov s možnosťou prejsť do detailu kurzu.      | 
| Režim | Online      | 
| Zobrazenie | Portrait     | 
| Vstupné podmienky | Dátové pripojenie      | 
| Výstupné podmienky | Aktuálny zoznam pripravovaných kurzov      | 
| Chybový stav | V prípade výpadku pripojenia, zobrazenie informácie o chybe.      |
| API | https://czechitas-app.herokuapp.com:443/api/v1/courses/prepared/     |  
| Poznámky | Atribúty: 
* Začiatok kurzu - course_start_date
* Koniec kurzu - course_end_date
* Mesto - course_venue.city
* Názov kurzu - title
* Popis kurzu - course_description
* Farba kategórie kurzu - course_category.color_code
* Názov kategórie kurzu - course_category.title   | 
| Screen | ![Pripravované kurzy](https://cloud.githubusercontent.com/assets/3219358/15455539/612464de-2057-11e6-9c00-b82b6101d153.png) | 



