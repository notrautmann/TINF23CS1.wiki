### ## Systemkomponenten – Übersicht

| Komponente                                     | Make / Buy                           | Anmerkung                                                                                      |
|-----------------------------------------------|--------------------------------------|------------------------------------------------------------------------------------------------|
| Datei-Import (Mail, Upload, API)              | Buy (Standard-Lösung oder Mailparser/Upload-Service) | Viele fertige Lösungen verfügbar (z.B. Microsoft Power Automate, Mailparser.io)                |
| E-Rechnungs-Parser (XRechnung / ZUGFeRD)      | Buy                                  | Open-Source- oder Lizenzlösungen (z.B. Mustache XRechnung Parser, ecosio, Billwerk+)          |
| PDF- & Bild-Dokument-Parser (OCR)             | Buy                                  | OCR-Lösungen z.B. Tesseract, Abbyy, Azure Form Recognizer                                     |
| Validierungs-Logik (Pflichtfelder, Steuern, IBAN, Zahlungsziel) | Eigenentwicklung                    | Spezifisch für euer Unternehmen, daher selbst entwickeln.                                      |
| Datenübergabe ans ERP / Buchhaltungssystem    | Eigenentwicklung / Anpassung         | Schnittstelle auf euer Zielsystem, meist proprietär.                                           |
| Fehler- und Statusanzeige / User Interface    | Eigenentwicklung                     | Kleines Web-UI zur Fehlerkontrolle, Logs, manuelle Nachbearbeitung.                           |
