# Ziel
Das Ziel des dritten Sprints ist, den Skill auf Randfälle zu testen und vorhandene Bugs zu beseitigen. Als zusätzliches Feature wird vor allem auf eine erweiterte Ausgabemöglichkeit für das Nutzen in einem Laden eingegangen. Außerdem soll die Funktionalität des Skills visualisiert werden und für die Abschlusspräsentation grafisch aufbereitet werden.


# Highlight Userstory- Rezept bearbeiten

- Über Befehl "bearbeite Rezept {Recipe}" wird der Name des Rezepts in den Session Context geladen
- Implementierung des Session Context über Stack (pushContext) 
- Abhängig von Inhalt im Stack reagieren Handler unterschiedlich 
z.B.: AddIngredientIntentHandler fügt Zutaten der Einkaufsliste hinzu, wenn Stack leer, ansonsten dem Rezept hinzu das sich im Stack befindet
- Über Befehl "Zurück" wird der Stack geleert und damit die Ebene "Rezept bearbeiten" verlassen (popContext)

# Fachklassendiagramm
### Übersicht
[![fachklassendiagramm_ubersicht](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-fr-11/master/05-Sprint3/class-overview.png)](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-fr-11/master/05-Sprint3/class-overview.png)

### Detailansicht
[![fachklassendiagramm](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-fr-11/master/05-Sprint3/class-diagram.png)](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-fr-11/master/05-Sprint3/class-diagram.png)

### ShoppingListService - Klasse
[![fachklassendiagramm](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-fr-11/master/05-Sprint3/class-shoppinglist.png)](https://raw.githubusercontent.com/sweIhm-ws2018-19/skillproject-fr-11/master/05-Sprint3/class-shoppinglist.png)