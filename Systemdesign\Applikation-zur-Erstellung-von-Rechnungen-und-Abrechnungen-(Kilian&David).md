# Funktionsumfang der Applikation

| Kernfunktion  | Funktionen |
| ------------- | ------------- |
| Rechnungserstellung  | Automatische Rechnungserstellung <br> Vorbestellungsrechnungen  |
| Abrechnungsfunktionen  | Tagesabschluss  |
| Export- und Reporting  | Exportmöglichkeiten für den Steuerberater <br> Rechnungsübersichten <br> Umsatzanalyse  |
| Schnittstelle mit anderen Systemkomponenten  |   |

# Stakeholder & Anforderungen

| Stakeholder  | Anforderungen |
| ------------- | ------------- |
| Bäckereibesitzer  | Kassenabrechnung und Tagesabschlüsse <br> Einblick in Finanzflüsse und ausstehende Rechnungen  |
| Kassierer  | Integration mit Kassensystem für direkte Rechnungserstellung <br> Erfassung von Vorbestellungen mit direkter Rechnungsstellung |
| Kunde  | Unterscheidung zwischen Endkunden und B2B-Kunden  |
| Steuerberater  | Einblick in relevante Finanzdaten <br> Datenexporte für steuerliche Zwecke  |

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

# Berechtigungskonzept

| Rolle  | Rechte |
| ------------- | ------------- |
| Bäckereibesitzer  | Vollzugriff auf alle Funktionen und Daten  |
| Kassierer  | Erstellung von Kundenabrechnungen  |
| Steuerberater  | Lesezugriff auf Rechnungsdaten oder Rechte zum exportieren der Rechnungen  |
| Systemadministrator  | Zugriff für mögliche Systemwartungen  |
| Entwickler  | Zugriff für Wartungsarbeiten und Erweiterungsarbeiten an dem Modul  |

# UI/UX Mockup
![UI-UX-Mockup](https://github.com/user-attachments/assets/155b125f-c70b-42c1-9322-e972e5a6d953)
Rechnungsübersicht
<img width="1043" alt="image" src="https://github.com/user-attachments/assets/bcaf811c-c8ee-46d6-b7e4-23d8d98e2b17" />
Neue Rechnung erstellen
<img width="1019" alt="image" src="https://github.com/user-attachments/assets/e3165a57-6789-47a3-a90e-872199bbd9e3" />
Tagesabschluss Ansicht
<img width="1043" alt="image" src="https://github.com/user-attachments/assets/fb8b4b95-a37e-416b-bb90-c0f081251534" />

# Technische Umsetzung

**Architektur:** Web-Client mit REST-API und SQL-Datenbank.  
**Stack:** React/Vue, Node.js/Django, PostgreSQL/MySQL, JWT.  
**Funktionen:** PDF-Erstellung, CSV/DATEV-Export, Rollenverwaltung.  
**Sicherheit:** HTTPS, XSS/CSRF/SQLi-Schutz, Logging.  
**Wartung:** Modular, API-first, Swagger-Doku, Monitoring.  
**Backups:** Täglich + manueller Export.  
**Schnittstellen:** Kassensysteme, DATEV, Webhooks.


# Verknüpfungen mit anderen Modulen

| Systemkomponente  | Integrationen |
| ------------- | ------------- |
| Kassenterminal  | Übertragung der Daten zur Rechnungserstellung <br> Rechnungsgenerierung |
| Stammdatenpflege  | Import von Kunden- und Produktdaten <br> Synchronisierung bei Änderungen  |
| Kundenbestellungen  | Rechnungserstellung bei Vorbestellungen <br> Bestellungsverwaltung  |
| Workflow zum Import von Eingangs-Rechnungen  | Abgleich zwischen ausgestellten und eingegangenen Rechnungen <br> Synchronisierung der Zahlungen |

# Weitere Überlegungen