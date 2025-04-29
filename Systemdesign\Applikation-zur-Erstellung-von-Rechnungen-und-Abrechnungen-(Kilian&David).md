# Funktionsumfang der Applikation

| Kernfunktion | Funktionen und Beschreibung |
|:-------------|:-----------------------------|
| Rechnungserstellung | Das System ermöglicht sowohl die automatische als auch die manuelle Erstellung von Rechnungen. Außerdem können Rechnungen speziell für Vorbestellungen erzeugt werden. |
| Abrechnungsfunktionen | Am Ende eines Geschäftstages können Tagesabschlüsse erstellt werden. Zusätzlich bietet das System Funktionen zum Stornieren von Rechnungen und zur Ausstellung von Gutschriften. |
| Export- und Reporting | Nutzer können Daten für den Steuerberater exportieren. Es gibt außerdem Übersichten über alle ausgestellten Rechnungen sowie Analysefunktionen, um Umsätze auszuwerten. |
| Schnittstelle mit anderen Systemkomponenten | Die Applikation kann Daten mit anderen Teilen des Systems (Kassenterminal, Bestellverwaltung, Stammdatenpflege) austauschen und so einen reibungslosen Ablauf sicherstellen. |

# Stakeholder & Anforderungen

| Stakeholder  | Anforderungen |
| ------------- | ------------- |
| [Bäckereibesitzer](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CThomas-Becker-(B%C3%A4ckereibesitzer))  | Kassenabrechnung und Tagesabschlüsse <br> Einblick in Finanzflüsse und ausstehende Rechnungen  |
| [Kassierer](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CGiselinde-M%C3%BCller-(Kassiererin))  | Integration mit Kassensystem für direkte Rechnungserstellung <br> Erfassung von Vorbestellungen mit direkter Rechnungsstellung |
| [Kunde](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CHans-Bauer-(Kunde))  | Unterscheidung zwischen Endkunden und B2B-Kunden  |
| [Steuerberater](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CJustus-Weber-(Steuerberater))  | Einblick in relevante Finanzdaten <br> Datenexporte für steuerliche Zwecke  |

# Datenfluss

## Eingangsdaten (Input)
- Aussteller der Rechnung 
- Empfänger der Rechnung  (optional)
- Material/ Produkte ( Welches Produkt, Stückzahl)
- Rabatte und Skonto
- Preis 
- Ausstellungsdatum 

## Ausgabedaten (Output)
- Rechnungsdokumente 
- Steuerrelevante Exportdaten
- Reports für den Bäckereibesitzer 

## Benötigte Informationen im System
- Kundendaten (für Geschäftskunden) 
- Produktdaten (Preis, Produktliste, ...)
- Steuerliche Daten (MwSt., ...)
- Zahlungsinformationen (Bankverbindung, ...)

# Berechtigungskonzept

| Rolle  | Rechte |
| ------------- | ------------- |
| [Bäckereibesitzer](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CThomas-Becker-(B%C3%A4ckereibesitzer))  | Vollzugriff auf alle Funktionen und Daten  |
| [Kassierer](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CGiselinde-M%C3%BCller-(Kassiererin))  | Erstellung von Kundenabrechnungen  |
| [Steuerberater](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CJustus-Weber-(Steuerberater))  | Lesezugriff auf Rechnungsdaten oder Rechte zum exportieren der Rechnungen  |
| [Systemadministrator](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CKing-Julien-(Systemadministrator))  | Zugriff für mögliche Systemwartungen  |
| [Entwickler](https://github.com/notrautmann/TINF23CS1/wiki/Persona%5CDaniel-Weber-(Entwickler))  | Zugriff für Wartungsarbeiten und Erweiterungsarbeiten an dem Modul  |

# UI/UX Mockup
Rechnungsübersicht
<img width="1043" alt="image" src="https://github.com/user-attachments/assets/bcaf811c-c8ee-46d6-b7e4-23d8d98e2b17" />
Neue Rechnung erstellen
<img width="1019" alt="image" src="https://github.com/user-attachments/assets/e3165a57-6789-47a3-a90e-872199bbd9e3" />
Tagesabschluss Ansicht
<img width="1043" alt="image" src="https://github.com/user-attachments/assets/fb8b4b95-a37e-416b-bb90-c0f081251534" />

# Verknüpfungen mit anderen Modulen

| Systemkomponente | Integrationen | Kurzbeschreibung |
|:-----------------|:--------------|:-----------------|
| [Kassenterminal](https://github.com/notrautmann/TINF23CS1/wiki/Systemdesign%5CKassenterminal-inkl.-Kartenzahlungsterminal-%E2%80%90-inkl.-Kassenbon%E2%80%90Drucker-(Matthis&Florian)) | Übertragung der Verkaufsdaten zur Rechnungserstellung | Verkäufe werden automatisch an das Rechnungsmodul übergeben. |
| Rechnungsgenerierung | Nutzung der Kassendaten und Bestellungen | Rechnungen werden auf Basis der Verkaufs- und Bestelldaten erstellt. |
| [Stammdatenpflege](https://github.com/notrautmann/TINF23CS1/wiki/Systemdesign%5CApplikation-der-Stammdatenpflege-(Paul-&-Tim)) | Import und Synchronisierung von Kunden- und Produktdaten | Stammdaten (Kunden, Produkte) werden zentral gepflegt und bei Änderungen aktualisiert. |
| [Kundenbestellungen](https://github.com/notrautmann/TINF23CS1/wiki/Systemdesign%5CApplikation-zur-Pflege-von-Kundenbestellungen-(Sevin&Chris)) | Rechnungserstellung und Bestellungsverwaltung | Vorbestellungen führen automatisch zu Rechnungen und werden im System verwaltet. |
| [Workflow zum Import von Eingangs-Rechnungen](https://github.com/notrautmann/TINF23CS1/wiki/Systemdesign%5CApplikation-oder-autom.-Workflow-zum-Import-von-Eingangs%E2%80%90Rechnungen-(E%E2%80%90Rechnung-ber%C3%BCcksichtigen)-(Max&Manuel)) | Abgleich ausgestellter und eingegangener Rechnungen, Synchronisation von Zahlungen | Rechnungen werden abgeglichen und Zahlungsstatus wird automatisch aktualisiert. |
