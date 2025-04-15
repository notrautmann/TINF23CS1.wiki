> Von Sean Ziegler & Maximilian Schildt
# 📄 Bestellportal
## 📚 Inhaltsverzeichnis
* [🔝 High-Level](#-high-level)
  * [Anforderungen an die Umsetzung](#-anforderungen-an-die-umsetzung)
    * [Bestellungen erzeugen/generieren 📓](#bestellungen-erzeugengenerieren-)
    * [Bestellvorschläge generieren 🤖](#bestellvorschläge-generieren-)
    * [Bestellungen an Lieferanten schicken 📦](#bestellungen-an-lieferanten-schicken-)
    * [Bestellungsmanagement 👣](#bestellungsmanagement-)
    * [Benutzer- und Rollensystem 👥](#benutzer--und-rollensystem-)
    * [Produktpflege 💅](#produktpflege-)
    * [Systemübergreifende Kompatibilität 🗺](#systemübergreifende-kompatibilität-)
  * [🤡 Entwicklungsaufwand](#🤡-entwicklungsaufwand)
* [🚸 Low-Level](#-low-level)
  * [Technische Funktionen der Anforderungen](#-technische-funktionen-der-anforderungen)
    * [Bestellungen erzeugen/generieren 📓](#bestellungen-erzeugengenerieren-)
    * [Bestellvorschläge generieren 🤖](#bestellvorschläge-generieren-)
    * [Bestellungen an Lieferanten schicken 📦](#bestellungen-an-lieferanten-schicken-)
    * [Bestellungsmanagement 👣](#bestellungsmanagement-)
    * [Benutzer- und Rollensystem 👥](#benutzer--und-rollensystem-)
    * [Produktpflege 💅](#produktpflege-)
    * [Systemübergreifende Kompatibilität 🗺](#systemübergreifende-kompatibilität-)
* [🆘 Drittanbieterkomponenten](#-drittanbieterkomponenten)
* [👙 Bonus-Content](#-bonus-content)

## 🔝 High-Level
### 💡 Anforderungen an die Umsetzung
* [Bestellungen erzeugen/generieren](#bestellungen-erzeugengenerieren-)
  * Regeln zur Bestellungsgeneration selber erstellen
  * Bestellungen in verschiedene Formate exportieren (PDF, E-Mail, PNG, ...)
* [Anhand vom Lagerbestand Bestellvorschläge generieren](#bestellvorschläge-generieren-)
  * Einbindung von Lagerbestandsdaten, Kassensystem, etc.
  * ggf. Benachrichtigungen (Push-Benachrichtigungen bei wichtigen Produkten, ...)
* [Bestellungen an Lieferanten schicken](#bestellungen-an-lieferanten-schicken-) (falls automatisiert möglich)
* [Bestellungsmanagement](#bestellungsmanagement-)
  * Bestellzustände: Versendet, Abgeschlossen, ...
  * Rückmeldung von Lieferanten ermöglichen (optional)
  * Management der Bestellungen (Stornierung, Aktualisierung, ...)
* [Benutzer- und Rollensystem](#benutzer--und-rollensystem-) (Admin, Lieferant, Besteller, ...)
* [Produktpflege](#produktpflege-)
  * Welche Produkte gibt es und welche können bestellt werden?
  * Über welchen Lieferanten / Rahmenvertrag kann man bestellen?
  * Welche Produkte haben keinen aktiven Lieferanten?
* [Systemübergreifende Kompatibilität](#systemübergreifende-kompatibilität-) (App soll auf Windows, Mac, Mobile laufen) (optional)

## 🤡 Entwicklungsaufwand
Aus [Anforderungsanalsyse](https://github.com/notrautmann/TINF23CS1/wiki/Anforderungsanalyse):
* Einzelne Filiale, hohe Lieferanteneinbindung, kein extrem hohes Budget für IT-Lösungen --> eigene minimalistische Lösung programmieren

Fertige Lösungen (ohne Support) ab 2000€ verfügbar: [SmiloBACK](https://www.softguide.de/programm/smiloback), [BackShop](https://www.softguide.de/programm/backshop-das-kassensystem) --> Teure Lösung und ohne Support

Durch die mäßige Relevanz von IT bei einer Bäckerfiliale kann man einen (oder maximal zwei) Entwickler für so eine Applikation anstellen. Dadurch spart man sich hohe Lizenzkosten + Support und muss in dem Sinne nur die Entwickler bezahlen. Dadurch hat man die Entwicklung, den Support und die Administration in einer Rolle (Entwickler). Außerdem kann man durch das Programmieren auf interner Seite viele spezifische Schnittstellen erstellen.

---
## 🚸 Low-Level
### 🖥 Technische Funktionen der Anforderungen
> _Kursiver Text_ zeigt, dass die Umsetzung Schnittstellen von außen benötigt (z.B. API der Lieferanten).
#### Bestellungen erzeugen/generieren 📓
* Formular zur Bestellung von Produkten mit folgenden Daten:
  * Zu bestellendes Produkt (ggf. über Produktnummer aus dem Lagerbestand)
  * Menge des zu bestellenden Produkts (je nach Produkttyp in Liter, Packungen, Stück, ...)
    * Stückzahl-Multiplikatoren (z. B. „immer in 6er-Einheiten“)
  * Lieferanten auswählen (aus verfügbaren für dieses Produkt)
    * ggf. Rahmenvertrag auswählen
  * Bestelldatum (Bestellung in x Tagen abschicken)
  * Erstellt von: Mitarbeiter XY, Generierter Vorschlag, ...
* Vorlagen für wiederkehrende Bestellungen
* _Export-Funktionen_: PDF, CSV, JSON, Excel, ...
  * PDF: Zum Ausdrucken
  * CSV, JSON: für nicht eingebundene Lieferanten API
  * ...
  * E-Mail Export Funktion: Vorgefertigte E-Mail für manuellen E-Mail-Verkehr
* UI-Mockup (mithilfe von ChatGPT):
<img src="https://github.com/user-attachments/assets/35a73ea2-25d5-4933-9435-fd79225ac3cc" width="600">

#### Bestellvorschläge generieren 🤖
* _Anhand von aktuellen Lagerbeständen Vorschläge generieren_
  * Anhand von Mindestlagerbestand
  * Regelmäßige Bestellungen
* Als Nutzer der Applikation Regeln zur Vorschlagsgenerierung erstellen
  * Beispiel UI: „Wenn X unterschritten, dann Y bestellen“ (Regel-Baukasten)
  * Regeln in einer Datenbank speichern
* Bei wichtigen Produkten automatisierte Push-Benachrichtigungen per Mail oder App an Verantwortlichen senden
* UI-Mockup (mithilfe von ChatGPT):
<img src="https://github.com/user-attachments/assets/92340226-6a6c-4c2c-82b3-87048ac5582e" width="500">

#### Bestellungen an Lieferanten schicken 📦
* _API-Schnittstellen von Lieferanten verwenden, falls verfügbar_
* Automatisierte E-Mail verschicken, wenn z.B. keine API-Schnittstelle verfügbar ist

#### Bestellungsmanagement 👣
* Verschiedene Bestellzustände: Verschickt, Rückmeldung erhalten, Geliefert, Storniert, ...
* _Rückmeldung von Lieferanten per API_ oder Mail ermöglichen
  * Bestellstatus automatisiert anpassen
* Übersicht über Bestellungen über eine Datenbank
  * Filter für aktive/laufende Bestellungen, abgeschlossene Bestellungen, etc.
  * _Rechnungen an abgeschlossene Bestellen hängen_
* UI: Einfache Handhabung von abgeschickten Bestellungen
  * z.B. Stornierung über einen Button, alle Daten anzeigen lassen, ...

#### Benutzer- und Rollensystem 👥
* Accounts mit Benutzername und Passwort
* Rollen und Rechtesystem:
  * Admin: Entwickler für Support, administrative Zwecke
  * Lieferant: Stammdaten selber verwalten
    * Adresse, Telefonnummer, etc.
  * Besteller: Kann Bestellungen tätigen, verwalten, etc.
  * (Lagerpersonal): Verwaltung von Lagerbeständen (falls manuell) oder Hinzufügen neuer Produkte
  * (Mitarbeiter): Lesen-Rechte, kann Bestellvorschläge erstellen
  * ...

#### Produktpflege 💅
* Produkte über Stammdaten hinaus pflegen
  * _Stammdaten aus dem Lagerbestand_:
    * Produkt-Nr.
    * Lagerbestandsmenge
    * Produktbeschreibung (evtl. Bilder)
    * ...
  * Verfügbare Lieferanten und Rahmenverträge
  * Jegliche andere für Bestellungen relevante Informationen, die man von einem Produkt ableiten kann (uns ist nichts mehr eingefallen)
 * Produktübersicht über eine Datenbank
* UI Mockup (mithilfe von ChatGPT):
<img src="https://github.com/user-attachments/assets/36914608-c5ff-4066-927d-d0fdab5d21e5" width="500">

#### Systemübergreifende Kompatibilität 🗺
* Web-Oberfläche über ein lokales Netzwerk für Darstellung auf allen Geräten

---
### 🆘 Drittanbieterkomponenten
**Interne Schnittstellen**:
* [Interner Lagerbestand](https://github.com/notrautmann/TINF23CS1/wiki/Systemdesign%5CApplikation-zur-Pflege-von-Lagerbewegungen-und-Produktionsr%C3%BCckmeldungen-(Noah&Nico))
  * Anhand von aktuellen Lagerbeständen Vorschläge generieren: Interne Schnittstelle zum Bestandsmanagement
  * Daten aus dem Lagerbestand übernehmen
* API-Schnittstellen für Lieferanten (**Wir** stellen bereit)
* [Rechnungen von abgeschlossenen Bestellungen](https://github.com/notrautmann/TINF23CS1/wiki/Systemdesign%5CApplikation-zur-Erstellung-von-Rechnungen-und-Abrechnungen-(Kilian&David))

**Externe Schnittstellen**:
* Exportfunktionen für PDF, CSV, JSON, Excel durch Drittanbieter App
* API-Schnittstellen von Lieferanten (**Sie** stellen bereit)

## 👙 Bonus-Content
Video-Vorführung einer ersten Version der Bestellsoftware: [Link](https://www.youtube.com/watch?v=xvFZjo5PgG0)