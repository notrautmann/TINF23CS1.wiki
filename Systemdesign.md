# Relevante Daten

## Verwaltbare Stammdaten

* Produkte (Verkaufsprodukte) inkl. Preise & Steuer, inkl. Allergene & Inhaltsstoffe
* Rezepte
* Zutaten (Einkaufsprodukte) inkl. Preise & Steuer
* Lieferanten 
* Kunden
* Mitarbeiter inkl. Lohndaten
* Maschinen
* Konten
* Schichten
* Filialen inkl. Öffnungszeiten & Bestellzeiten
* Lager
* Kassen
* Benutzer (inkl. Berechtigungen)

## Verwaltbare Bewegungsdaten / Transaktionsdaten

* Lagerbewegungen | & Lager(be)stände
* Kunden-Bestellungen
* Produktionsplan /-auftrag
* Schichtplan
* Produktionsrückmeldungen
* Lieferanten-Bestellungen
* Lieferanten-Eingangsrechnungen
* Zahlungsvorgänge (Ein- & Auszahlungen) inkl Zahlungsmethode
* Wareneingänge
* Rechnung / Kassenbon (Anzahl der Verkauften Produkte inkl. Preis, Menge, Zahlungsinformation und Betrag)
* Kundenfeedback (Produktrückmeldungen, Feedback zu Preisen, Filiale...)
* Reklamationen
* Mitarbeiterzeiterfassung

# Architektur des Systems

## Systemkomponenten
* Kassenterminal inkl. Kartenzahlungsterminal - inkl. Kassenbon-Drucker
* Datenbank
* Scanner für die Warenanlieferung / Wareneingangsverbuchung
* Applikation zur Stammdatenpflege
* Applikation zur Pflege von Kundenbestellungen 
* Applikation zur Pflege von Kundenbestellungen B2B
* Applikation oder Report zur Einsicht der Produktionsplanung
* Web-Shop oder Telefon zur Bestellannahme
* Applikation zur Pflege von Lagerbewegungen und Produktionsrückmeldungen
* Zeiterfassungsterminal
* Applikation zur Pflege von Produktionsplan und Schichtplan
* Applikation zur Erstellung von Rechnungen und Abrechnungen
* Applikation oder autom. Workflow zum Import von Eingangs-Rechnungen (E-Rechnung berücksichtigen)
* Applikation zur Erzeugung / dem Vorschlag Lieferanten-Bestellungen inkl. ggf. Anbindung an Lieferanten-Systeme oder Portale
* Anbindung von Banking zum Import von Zahlungen
* Applikation zur Pflege von Rezessionen, Feedbacks und Rückmeldungen

# Datenbank

