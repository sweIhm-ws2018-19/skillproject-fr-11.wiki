# DynamoDB setup
## AWS Management Console
1. Services -> IAM -> Roles -> Rolle, welches im AWS lambda eingetragen wurde
1. Attach policies: AmazonDynamoDBFullAccess -> Attach policy
1. Services -> DynamoDB -> Create table
1. Create table:
  - name: hypershopData
  - Primary key: id (String)

# Java
## Model
Die zu speichernden Models (`ShoppingList`, `Recipe`) erhalten jeweils eine Methode zum Serialisieren in bytes und eine Methode zum Deserialisieren. Die serialisierten Objekte können anschließend direkt in der DynamoDB gespeichert werden.

## Handler
Der `HypershopStreamHandler` erhält für alle verwendeten Datenbank-Tabellen einen `.withTableName("...")` Aufruf.
### Laden
Die persistenten Daten aus der Datenbank werden durch den `AttributesManager` und einem Aufruf von `getPersistentAttributes` geladen.
### Speichern
Beim Speichern eines Objektes werden zunächst die persistenten Daten geladen. Anschließend werden die zu speichernden Daten zu den geladenen Daten hinzugefügt; die Daten werden im `AttributesManager` gesetzt und mit `savePersistentAttributes` wieder zurückgespeichert.

# Datenbankstruktur
Da die Models in Form von Bytes direkt in die Datenbank gespeichert werden entspricht die Struktur auf logischer Ebene den Beziehungen der Models. Dabei werden die Models mit einer eindeutigen user-id verknüpft. Die genaue Struktur in der Datenbank ist durch die hohe Abstraktionsschicht des `AttributesManager` nicht ersichtlich. 

# ModelService - Service für Kommunikation mit Datenbank
save(Object o): Das übergebene Objekt o wird in Binarcode umgewandelt und in der Datenbank abgespeichert.

get(String key, Class clazz): Über das Datenbankfeld "key" wird hier ein Objekt aus der Datenbank geladen und in die Klasse "clazz" umgewandelt.

# Alternativansatz Datenbank
## 1. DynamoDB auf localhost
### 1.1 Installieren von AWS-cli

[AWS-doc](https://docs.aws.amazon.com/cli/latest/userguide/awscli-install-linux.html)

* `pip3 install awscli --upgrade --user`
* Der Befehl `aws` befindet sich in `~/.local/bin`. Falls sich der Pfad noch nicht im `$PATH` (Suchpfad für executables) befinden, beispielsweise folgende Zeilen in `~/.profile` anhängen:
```
if [ -d "$HOME/.local/bin" ] ; then
    PATH="$HOME/.local/bin:$PATH"
fi
```
und `source ~/.profile` ausführen.

Testen, ob `aws` gefunden wird: `aws --version`
### 1.2 Herunterladen von Downloadable DynamoDB für localhost (Alternativen: Maven/Docker):

[Download+Doc Link](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/DynamoDBLocal.DownloadingAndRunning.html)

1. Entpacken
2. In das Directory gehen und `java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -sharedDb` ausführen (starten von DynamoDB)

### 1.3 Konfigurieren von AWS-cli
`aws configure` ausführen ([AWS-Doc](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)): 

Zunächst werden dort dummy Eingaben gemacht, später müssten hier die korrekten keys engegeben werden

Wichtig: Konfiguration der `region` für den Zugriff auf die DynamoDB
1. AWS Access Key ID: `fakeMyKeyId`
1. AWS Secret Access Key: `fakeSecretAccessKey` 
1. Default region name: `us-east-1`
1. Default output format: `<enter>`
### 1.4 Testen der DynamoDB
[AWS-doc](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Tools.CLI.html)

Dabei wird an jeden Befehl, der später auf der Production DB ausgeführt werden würde, ein `--endpoint-url http://localhost:8000` angehängt (Verbindung mit der DynamoDB auf localhost)
1. `aws dynamodb list-tables --endpoint-url http://localhost:8000` sollte eine leere Liste zurückgeben
2. Create table ([AWS-doc](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/WorkingWithTables.Basics.html#WorkingWithTables.Basics.CreateTable))
```
aws dynamodb create-table --endpoint-url http://localhost:8000 \
 --table-name test \
 --attribute-definitions AttributeName=user_id,AttributeType=S \
 --key-schema AttributeName=user_id,KeyType=HASH \
 --provisioned-throughput ReadCapacityUnits=1,WriteCapacityUnits=1
```
dabei ist das Attribut `user_id` vom Typ `S` (String) und ist ein `HASH` key (Primary Key). Die throughput Definitionen beschreiben dabei die Menge an Daten, die pro Sekunden geschrieben/gelesen werden dürfen (maximal sind 5 Einheiten mit dem Educate Account möglich)

3. Ein erneutes Ausführen von `aws dynamodb list-tables --endpoint-url http://localhost:8000` sollte nun einen Eintrag anzeigen.

## 2. DynamoDB auf AWS
### 2.1 Konfiguration
[AWS-doc](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html)

Die AWS credentials können wie auf [AWS-link](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#config-settings-and-precedence) beschrieben, mit einem der vorgeschlagenen Wege eingetragen werden. Die Credentials finden sich dabei unter 

awseducate -> Go to classroom (vocareum) -> Account Details

Das Problem dabei ist, dass sich diese bei der Educate Version ändern.

Auch der Versuch, einen extra IAM user anzulegen wie unter [AWS-link](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-started.html#cli-quick-configuration) beschrieben, scheitert an den Berechtigungen.

## 3. Arbeiten mit DynamoDB in java
[AWS-doc](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/GettingStarted.Java.html)

Dabei sind mit dem AWS SDK, welches in der `POM.xml` als dependency eingetragen ist, grundsätzlich mehrere Möglichkeiten gegeben: [AWS-doc](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Programming.SDKs.Interfaces.html)

Da jeder Nutzer auf die selbe Datenbank zugreift, ist es wichtig, dass jeder Nutzer nur auf seine persönlichen Daten zugriff hat. Dies könnte mit einem Attribut in der Datenbank erreicht werden, das die user-id des Nutzers speichert. Diese user-id ist einmalig und gebunden an den Amazon-Account des jeweiligen Nutzers. In java kann sie abgefragt werden mit 
```
HandlerInput input;
...
String userId = input.getRequestEnvelope().getSession().getUser().getUserId();
```
(ungetestet)