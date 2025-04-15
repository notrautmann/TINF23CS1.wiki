> Von Sean Ziegler & Maximilian Schildt
# Bestellportal
## High-Level
### Anforderungen an die Umsetzung
* Bestellungen erzeugen/generieren
  * Regeln zur Bestellungsgeneration selber erstellen
  * Bestellungen in verschiedene Formate exportieren (PDF, E-Mail, PNG, ...)
* Bestellungen an Lieferanten schicken (falls automatisiert möglich)
  * Rückmeldung von Lieferanten ermöglichen (optional)
  * Management der Bestellungen (Stornierung, Aktualisierung, ...)
* Anhand vom Lagerbestand Bestellvorschläge generieren
  * Einbindung von Lagerbestandsdaten, Kassensystem, etc.
  * ggf. Benachrichtigungen (Push-Benachrichtigungen bei wichtigen Produkten, ...)
* Bestellstatus (Versendet, Abgeschlossen, ...)
* Benutzer- und Rollensystem (Admin, Lieferant, Besteller, ...)
* Produktpflege
  * Welche Produkte gibt es und welche können bestellt werden?
  * Über welchen Lieferanten / Rahmenvertrag kann man bestellen?
  * Welche Produkte haben keinen aktiven Lieferanten?
* Systemübergreifende Kompatibilität (App soll auf Windows, Mac, Mobile laufen) (optional)

## Entwicklungsaufwand
Aus [Anforderungsanalsyse](https://github.com/notrautmann/TINF23CS1/wiki/Anforderungsanalyse):
* Einzelne Filiale, hohe Lieferanteneinbindung, kein extrem hohes Budget für IT-Lösungen --> eigene minimalistische Lösung programmieren

Fertige Lösungen (ohne Support) ab 2000€ verfügbar: [SmiloBACK](https://www.softguide.de/programm/smiloback), [BackShop](https://www.softguide.de/programm/backshop-das-kassensystem) --> Teure Lösung und ohne Support

Durch die mäßige Relevanz von IT bei einer Bäckerfiliale kann man einen (oder maximal zwei) Entwickler für so eine Applikation anstellen. Dadurch spart man sich hohe Lizenzkosten + Support und muss in dem Sinne nur die Entwickler bezahlen. Dadurch hat man die Entwicklung, den Support und die Administration in einer Rolle (Entwickler). Außerdem kann man durch das Programmieren auf interner Seite viele spezifische Schnittstellen erstellen.
