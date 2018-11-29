# Sprint 1
## Ziel
Das Ziel des ersten Sprints ist, den grundlegenden Aufbau für das Alexa-Projekt "Hypershop" aufzusetzen und eine erste Nutzerinteraktion zu ermöglichen. 

Zum Setup gehören dabei die Konfiguration des AWS lambdas und der Alexa Invocation, sowie die Ansteuerung der DynamoDB zur persistenten Speicherung der nutzerspezifischen Daten. Zur Optimierung des Softwareentwicklungsprozesses und Sicherung der Qualität soll außerdem die Continous Integration (CI) mit Travis CI und SonarQube zur statischen Codeanalyse eingerichtet werden.

Nach dem Sprint sollen Nutzer die Applikation öffnen können, neue Zutaten zur Einkaufsliste hinzufügen und ausgeben lassen können, sowie die Hilfe aufrufen und das Programm wieder beenden können. Dabei ist das Ziel, dass die hinzugefügten Zutaten bereits persistent abgespeichert werden und somit auch in der nächsten Session ausgegeben werden können.
## Anwendungsfalldiagramm
![swe sprint 1](https://user-images.githubusercontent.com/43847839/49148581-07be4c80-f308-11e8-8117-e98d6497d5fe.png)

## Sequenzdiagramm Add Ingredient to ShoppingList
![addingredient2shoppinglist-2-4](https://user-images.githubusercontent.com/43875688/49247707-33305c80-f418-11e8-83f5-902d41aaae08.png)

