# Sprint 1
## Ziel
Das Ziel des ersten Sprints ist, den grundlegenden Aufbau für das Alexa-Projekt "Hypershop" aufzusetzen und eine erste Nutzerinteraktion zu ermöglichen. 

Zum Setup gehören dabei die Konfiguration des AWS lambdas und der Alexa Invocation, sowie die Ansteuerung der DynamoDB zur persistenten Speicherung der nutzerspezifischen Daten. Zur Optimierung des Softwareentwicklungsprozesses und Sicherung der Qualität soll außerdem die Continous Integration (CI) mit Travis CI und SonarQube zur statischen Codeanalyse eingerichtet werden.

Nach dem Sprint sollen Nutzer die Applikation öffnen können, neue Zutaten zur Einkaufsliste hinzufügen und ausgeben lassen können, sowie die Hilfe aufrufen und das Programm wieder beenden können. Dabei ist das Ziel, dass die hinzugefügten Zutaten bereits persistent abgespeichert werden und somit auch in der nächsten Session ausgegeben werden können.

## Beispiel Interaktion
![image](https://user-images.githubusercontent.com/43847839/49254042-7692c700-f428-11e8-9b97-908eef5ab7da.png)

## Travis CI Setup
Die `pom.xml` Datei wurde so konfiguriert, dass das Testverzeichnis und das Quellcodeverzeichnis gefunden wird und alle Tests automatisch mit dem goal `test` ausgeführt werden können. Es wurde eine neue Datei `.travis.yml` angelegt, welche einen Befehl enthält um das gesamte Projekt zu testen und zu kompilieren. Dies wird durch das Maven goal `assembly` erreicht. Außerdem wurde die Integration für Sonarqube in der `.travis.yml` eingerichtet, wodurch der Code automatisch auf "Code Smells" und häufige Fehler überprüft wird.

### Continuous Delivery
Continuous Delivery konnte leider in der Kombination von TravisCI `dpl` in Kombination mit dem AWS Starter Accounts nicht umgesetzt werden. Ein AWS Starter Account erfordert eine Authentifizierung mit `aws_access_key_id`, `aws_secret_access_key` und `aws_session_token`, [was durch das TravisCI dpl Plugin nicht umgesetzt werden kann](https://github.com/travis-ci/dpl/issues/731). Die Alternative wäre die Verwendung der `aws-cli`, deren Automatisierung durch das 60-minütige Wechseln der AWS Starter Account Credentials schwer möglich wäre. Der Skill soll also bis auf weiteres manuell deployed werden.

## Anwendungsfalldiagramm
![swe sprint 1](https://user-images.githubusercontent.com/43847839/49148581-07be4c80-f308-11e8-8117-e98d6497d5fe.png)

## Sequenzdiagramm Add Ingredient to ShoppingList
![addingredient2shoppinglist-2-4](https://user-images.githubusercontent.com/43875688/49247707-33305c80-f418-11e8-83f5-902d41aaae08.png)

