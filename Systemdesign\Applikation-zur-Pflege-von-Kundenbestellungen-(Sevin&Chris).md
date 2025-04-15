## Grundlegende Anforderungen

* Bestellungen einpflegen können

* Bestellungen modifizieren können

* Bestellungen einsehen können

* (Bestellungen an andere Komponenten übergeben können / ein Interface anbieten)

## Einpflegen von Bestellungen

### Anwendung muss

* unterscheiden können zwischen B2B und Privatkunde
* Datum kennen wann Bestellung fertig sein soll
* Namen des Bestellers kennen
* Bei B2B (evtl.) wiederkehrende Bestellungen (jeden Arbeitstag/jeden Dienstag/ etc.)
* Wo soll abgeholt werden? (Filiale)
* Produkte mit Anzahl auswählen können
* Neue Bestellung an Datenbank übergeben können

## Modifizieren von Bestellungen

### Anwendung muss

* Bestellung aus Datenbank laden können
* Jedes Bestelldetail ändern können (selbe Ansicht wie beim Einpflegen)
* Änderungen an Datenbank übermitteln können

## Einsehen von Bestellungen

### Anwendung muss

* Relevante Bestellungen aus der Datenbank laden können
* Bestellungen sortieren können
* Bestellungen vereinfach anzeigen können

## Übergeben von Bestellungen an andere Komponenten

### Anwendung muss

* Schnittstelle(n) anbieten entsprechend des Bedarfs der anderen Komponenten
  * Relevante Bestellungen aus der Datenbank laden
  * Bestellungen in benötigte Formate konvertieren und weitergeben
  * Evtl. bei relevanten Events Benachrichtigungen an interessierte Komponenten senden


### Mock-UI
![Bestellungen drawio](https://github.com/user-attachments/assets/071d5348-19ec-48fb-8ffa-df9ed143478c)

