# Lösungen zum 1. Übungsblatt: UML-Klassen- und -Objektdiagramme
## Aufgabe 4
Den Source-Code der Klassen Adresse, Konto, Kunde, Privatkunde und Geschäftskunde finden Sie unter:
https://github.com/sweIhm-ws2018-19/skillproject-fr-11/tree/master/01UML/src
### Adresse
```
public class Adresse {
    private String strasse;
    private int hausnummer;
    private String plz;
    private String ort;
}
```
### Geschäftskunde
```
public class Geschäftskunde extends Kunde {
    private String firmenname;
    private Adresse domizilAdresse;
}
```
### Konto
```
import java.util.List;
public class Konto {
    private String bezeichnung;
    private List<Kunde> zeichnungsberechtigter;

    private Konto(Kunde... zeichnungsberechtigter) throws IllegalArgumentException {
        if(zeichnungsberechtigter == null || zeichnungsberechtigter.length < 1) {
            throw new IllegalArgumentException("at least one zeichnungsberechtigter has to be supplied");
        }
	this.zeichnungsberechtigter.addAll(zeichnungsberechtigter);
    }
    public GeldBetrag saldo(){ }
    public void einzahlen(GeldBetrag eingBetrag){ }
}
```
### Kunde
```
import java.util.List;
public abstract class Kunde {
    private List<Konto> konto;

    private Kunde(Konto... konto) throws IllegalArgumentException {
        if(konto == null || konto.length < 1) {
            throw new IllegalArgumentException("at least one konto has to be supplied");
        }
	this.konto.addAll(konto);
    }
}
```
### Privatkunde
```
public class Privatkunde extends Kunde {
    private String vorname;
    private String nachname;
    private Adresse postAdresse;
}
```
## Aufgabe 5
Das Objektdiagramm für das Beispiel ist mit draw.io erstellt worden:
[draw.io Datei]( https://github.com/sweIhm-ws2018-19/skillproject-fr-11/blob/master/01UML/05-diagram.xml )
![05-diagram](https://user-images.githubusercontent.com/43848053/47214761-3ce98d80-d39f-11e8-8094-c55c4becd5c7.png)