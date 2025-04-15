## Kassenterminal


## Die Kasse
### Was muss vorhanden sein (Hardware)
- Gerät für die Kassierer um Preise einzugeben / Produkte auszuwählen und somit den Bezahlprozess zu starten
-> [Orderman Kassensystem mit allen optionalen Sachen bitti](https://orderman.com/wp-content/uploads/Orderman-Magellan-Product-Sheet-v2-DEUTSCH-1.pdf)
- (Gerät für die Bargeldlose Zahlung verbunden via USB mit dem Kassenterminal) -> im Kassensystem enthalten
- Kasse mit Bargeld zum aufnehmen und wechseln von Bargeld
- (Anzeige für den Kunden zur Darstellung des Preises (Bei Kartenzahlung, diese Info auch auf dem Kartenlesegerät)) -> im Kassensystem enthalten 
- Kassenbondrucker integriert in der Kasse oder extern verbunden
-> [Bondrucker](https://orderman.com/wp-content/uploads/Orderman_Pulse_ST20ST30-DE-1.pdf)

### Funktionen
| Funktion | Beschreibung
|-|-
| Revisionssicherheit | Kassenbons müssen gespeichert werden (GoBD konform)
| Tagesabschluss-Funktion | Mitarbeiter macht Schichtende inkl. Zählung
| Produktfilter / Schnellsuche | Für Bedienung mit vielen Produkten
| Möglichkeit Preise direkt einzugeben | Für Sonderaktionen o.ä.
| Vorbestellungen | Kunden können vor Ort abholen
| Mehrwertsteuer korrekt anzeigen | Unterschiedlich je nach Produkt (z. B. 7 %/19 %)
| Allergenanzeige / Inhaltsstoffe abrufbar | Per QR-Code auf Bon


## Informationen die vom System benötigt werden
|Datenquelle | Art der Daten | Beschreibung
|-|-|-
|Produkt-Stammdaten | Name, Preis, Steuersatz, Allergene | Für Auswahl und Anzeige auf dem Terminal
|Kundendaten (optional) | Kunden-ID, Vorbestellung, Rabatt/Gutscheine | B2B, Vorbestellungen
|Mitarbeiterdaten | Schicht-Zuordnung, Berechtigung | Für Zugangssteuerung zur Kasse
|Rezepte/Zutaten (indirekt) | Allergen-Hinweis, Rückverfolgbarkeit | Für Kundeninformation
|Zahlungsmethoden | Erlaubte Optionen | z. B. Bar, Girocard, Kreditkarte, Apple Pay, etc. 

## Informationen die durch das Kassensystem erfasst und an das backend System weitergeleitet werden müssen
|Datenart | Beschreibung
|-|-
|Verkaufsbelege (Bon) | Produkt, Menge, Preis, Steuer, Zahlungsart, Zeitstempel
|Zahlungsvorgänge | Typ, Betrag, Zahlungsanbieter-Referenz (bei Karte)
|Kundenfeedback / Reklamation | Kommentar, Grund, bezogenes Produkt
|Kassenabschluss / Tagesabschluss | Summe Bar / Karte, Differenz, Stornos
|Mitarbeiter-Zeiterfassung (optional) | Login / Logout-Zeitpunkt, Kassen-ID
