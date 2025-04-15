> Von Sean Ziegler & Maximilian Schildt
# Bestellportal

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
