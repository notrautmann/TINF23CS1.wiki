### Systemkomponenten – Übersicht

| Komponente                                     | Make / Buy                           | Anmerkung                                                                                      |
|-----------------------------------------------|--------------------------------------|------------------------------------------------------------------------------------------------|
| Datei-Import Upload aus Systemkomponte 10 via API Aufruf              | Buy (Standard-Lösung oder Mailparser/Upload-Service) | Viele fertige Lösungen verfügbar (z.B. Microsoft Power Automate, Mailparser.io)                |
| E-Rechnungs-Parser (XRechnung / ZUGFeRD)      | Buy                                  | Open-Source- oder Lizenzlösungen (z.B. Mustache XRechnung Parser, ecosio, Billwerk+)          |
| PDF-Dokument-Parser(OCR)             | Buy                                  | OCR-Lösungen z.B. Tesseract, Abbyy, Azure Form Recognizer                                     |
| Validierungs-Logik (Pflichtfelder, Steuern, IBAN, Zahlungsziel) | Eigenentwicklung                    | Spezifisch für euer Unternehmen, daher selbst entwickeln.                                      |
| Datenübergabe an eine Datenbank     | Eigenentwicklung / Anpassung         | Schnittstelle auf euer Zielsystem, meist proprietär.                                           |

### User Interface – Mockup / Funktionalitäten

Startseite: Rechnungsübersicht
(⚠️ Nur Funktionalitäten, kein Design!)
| Spalte                   | Inhalt                                |
|---------------------------|----------------------------------------|
| Name und Adresse des Lieferanten           | Automatisch ausgelesen                |
| Name und Adresse des Unternehmens          | Automatisch ausgelesen
| Rechnungsnummer (eindeutige Kennung)       | Automatisch ausgelesen                |
| Rechnungsdatum            | Automatisch ausgelesen                |
| Beschreibung der gelieferten Waren oder Dienstleistungen | Automatisch ausgelesen |
| Menge und Einzelpreis der Waren oder Dienstleistungen   | Automatisch ausgelesen |
| Betrag                    | Automatisch ausgelesen                |
| Status                    | Erfolgreich / Fehler / In Bearbeitung |
| Fehlerdetails (bei Fehler)| Link zu Fehlerbeschreibung            |

## Detailansicht einer Rechnung:

Eingelesene Felder: Rechnungsnummer, Lieferant, Betrag, Zahlungsziel, IBAN.

Ursprüngliches Dokument (PDF / XML) als Download / Vorschau.

Manuelle Korrektur möglich.

Button: Fehler beheben & neu verarbeiten.

### Eingaben / Datenquellen

| Quelle                  | Format                       |
|--------------------------|-------------------------------|
| E-Mail-Postfach          | PDF, XRechnung (XML)         |
| Datei-Upload             | PDF, XRechnung, ZUGFeRD      |
| Externe API-Schnittstellen | JSON, XML                   |

## Komponentendetailbeschreibung

Datei-Import:

E-Rechnungsparser:

PDF-Dokument-Parser:

Validierungslogik:

Datenübergabe:
