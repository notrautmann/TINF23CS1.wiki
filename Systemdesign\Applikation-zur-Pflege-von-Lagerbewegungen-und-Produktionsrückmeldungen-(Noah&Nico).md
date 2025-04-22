## Ziel

Nach einem Login mit Mitarbeiter-ID und Passwort soll die Applikation Lagerbewegungen (Warenein- und -ausgänge, Umlagerungen, Inventuren) sowie Produktionsrückmeldungen (z.B. produzierte Mengen, Ausschuss, Verbrauch von Rohstoffen) effizient und benutzerfreundlich erfassen, verwalten und auswerten können.


## Ein- und Ausgabedaten

### Input:

* Manuelle Eingabe durch Mitarbeitende (z.B. über PC, Tablet)

* Import von [Lieferantendaten](https://github.com/notrautmann/TINF23CS1/wiki/Systemdesign%5CWareneingangsverbuchung-(Julian-Linus)) (z.B. Schnittstellen zu ERP/POS)

* Import von [Produktionsdaten](https://github.com/notrautmann/TINF23CS1/wiki/Systemdesign%5CApplikation-oder-Report-zur-Einsicht-der-Produktionsplanung-(Long&Dennis)) aus der Produktionsplanung (z.B. Produktionsmengen usw.)

### Output:

* Aktuelle Lagerbestände (Rohstoffe, Halbfertig- und Fertigprodukte)

* Produktionsberichte (z.B. produzierte Mengen, Ausschuss, Verbrauch)

* Bestellvorschläge und Warnungen bei Unterschreitung von Mindestbeständen

* Exportfunktionen (z.B. für Buchhaltung, Controlling, Einkauf)


## Zentrale Funktionen

### Lagerverwaltung:

* Wareneingangs/-ausgangsdaten verwalten

* Lagerbestände überprüfen

* Verfallsdaten-Tracking

* Automatische Bestandsaktualisierung bei Produktion und Verkauf

### Produktionsrückmeldung:

* Automatischer Import produzierter Mengen

* Rückmeldung von Ausschuss und Ursachen

* Anpassung der Lagerbestände in Echtzeit

## Mockup

### Lagersystem

Eine Übersichtliche Darstellung vorhandener Produkte im Lager, dessen Bestand man manuell und benutzerfreundlich bearbeiten kann.

![Lagersystem](https://github.com/user-attachments/assets/047d5983-42df-409b-93b5-d3097a0c8cfc)

### Lagerbewegungen

Eine Übersicht der Ein- und Ausgänge von Produkten in den letzten 24 Stunden. Zusätzlich die Möglichkeit verbrauchte Ressourcen und produzierte Produkte genauer aufzulisten bzw. zu exportieren.

![Lagerbewegungen](https://github.com/user-attachments/assets/4b67ec8f-8357-4667-9124-24422c29a3d1)
