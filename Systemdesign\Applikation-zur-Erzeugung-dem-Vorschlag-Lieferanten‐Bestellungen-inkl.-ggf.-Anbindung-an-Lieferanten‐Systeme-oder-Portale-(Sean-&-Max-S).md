> Von Sean Ziegler & Maximilian Schildt
# 📄 Bestellportal 
## 🔝 High-Level
### 💡 Anforderungen an die Umsetzung
* [Bestellungen erzeugen/generieren](#bestellungen-erzeugengenerieren)
  * Regeln zur Bestellungsgeneration selber erstellen
  * Bestellungen in verschiedene Formate exportieren (PDF, E-Mail, PNG, ...)
* [Anhand vom Lagerbestand Bestellvorschläge generieren](#bestellvorschläge-generieren)
  * Einbindung von Lagerbestandsdaten, Kassensystem, etc.
  * ggf. Benachrichtigungen (Push-Benachrichtigungen bei wichtigen Produkten, ...)
* [Bestellungen an Lieferanten schicken](#bestellungen-an-lieferanten-schicken) (falls automatisiert möglich)
  * Rückmeldung von Lieferanten ermöglichen (optional)
  * Management der Bestellungen (Stornierung, Aktualisierung, ...)
* [Bestellstatus](#bestellstatus) (Versendet, Abgeschlossen, ...)
* [Benutzer- und Rollensystem](#benutzer--und-rollensystem) (Admin, Lieferant, Besteller, ...)
* [Produktpflege](#produktpflege)
  * Welche Produkte gibt es und welche können bestellt werden?
  * Über welchen Lieferanten / Rahmenvertrag kann man bestellen?
  * Welche Produkte haben keinen aktiven Lieferanten?
* [Systemübergreifende Kompatibilität](#systemübergreifende-kompatibilität) (App soll auf Windows, Mac, Mobile laufen) (optional)

## 🤡 Entwicklungsaufwand
Aus [Anforderungsanalsyse](https://github.com/notrautmann/TINF23CS1/wiki/Anforderungsanalyse):
* Einzelne Filiale, hohe Lieferanteneinbindung, kein extrem hohes Budget für IT-Lösungen --> eigene minimalistische Lösung programmieren

Fertige Lösungen (ohne Support) ab 2000€ verfügbar: [SmiloBACK](https://www.softguide.de/programm/smiloback), [BackShop](https://www.softguide.de/programm/backshop-das-kassensystem) --> Teure Lösung und ohne Support

Durch die mäßige Relevanz von IT bei einer Bäckerfiliale kann man einen (oder maximal zwei) Entwickler für so eine Applikation anstellen. Dadurch spart man sich hohe Lizenzkosten + Support und muss in dem Sinne nur die Entwickler bezahlen. Dadurch hat man die Entwicklung, den Support und die Administration in einer Rolle (Entwickler). Außerdem kann man durch das Programmieren auf interner Seite viele spezifische Schnittstellen erstellen.

---
## 🚸 Low-Level
### 🖥 Technische Funktionen der Anforderungen
> _Kursiver Text_ zeigt, dass die Umsetzung Schnittstellen von außen benötigt (z.B. API der Lieferanten).
#### Bestellungen erzeugen/generieren
* Formular zur Bestellung von Produkten mit folgenden Daten:
  * Zu bestellendes Produkt (ggf. über Produktnummer aus dem Lagerbestand)
  * Menge des zu bestellenden Produkts (je nach Produkttyp in Liter, Packungen, Stück, ...)
  * Lieferanten auswählen (aus verfügbaren für dieses Produkt)
    * ggf. Rahmenvertrag auswählen
  * Bestelldatum (Bestellung in x Tagen abschicken)
* Vorlagen für wiederkehrende Bestellungen
* _Export-Funktionen_: PDF, CSV, JSON, Excel, ...
  * PDF: Zum Ausdrucken
  * CSV, JSON: für nicht eingebundene Lieferanten API
  * ...
  * E-Mail Export Funktion: Vorgefertigte E-Mail für E-Mail-Verkehr mit nicht eingebundenem Lieferanten

#### Bestellvorschläge generieren

#### Bestellungen an Lieferanten schicken

#### Bestellstatus

#### Benutzer- und Rollensystem

#### Produktpflege

#### Systemübergreifende Kompatibilität

### 🆘 Drittanbieterkomponenten
* Exportfunktionen für PDF, CSV, JSON, Excel durch Drittanbieter App