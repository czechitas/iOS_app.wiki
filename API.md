# Autorizácia

Basic Auth pod užívateľom:
* username: mobile.user
* password: Encoder237

Poznámka: Časom môžem zmeniť na token autorizáciu.

# Dokumentácia
Dokumentácia je dostupná na adrese https://czechitas-app.herokuapp.com/api/docs/ .
* username: admin
* password: Encoder237

# Ručná aktualizácia dát
Okrem metód v dokumentácii je dostupná aktualizácia dát na základe rozdielovej metóde na https://czechitas-app.herokuapp.com/api/v1/update-from={timestamp}/

Timestamp je zadaný v unixovom formáte vrátane časovej zóny. 

Návratovou hodnotou je zoznam zdrojov, ktoré môžu nadobúdať nasledujúce stavy:
* U - Updated - dáta boli zmenené
* I - Created - novo vytvorené dáta
* D - Unpublished (Deleted) - dáta boli odpublikované, v aplikácii by sa nemali zobrazovať
* R - Removed - dáta boli vymazané, v aplikácii by sa nemali zobrazovať
* O - Open - kurz bol otvorený na registráciu - zmena stavu z False na True
