### Hardware nötig
* 2 x RFID-Terminal (https://www.amazon.de/Neuftech-Reader-Kartenleseger%C3%A4t-Kartenleser-Kontaktlos/dp/B018OYOR3E?source=ps-sl-shoppingads-lpcontext&ref_=fplfs&psc=1&smid=A1OF8IFZNB6IFO billig, einfach zu impelemtieren)(für admin hinzufügen zur DB, für check-in checkout)
* RFID-Karten (https://amzn.eu/d/1mrza1U billig, einfach)(gleiche wie bei Kassen Login)

### Frontend
* NFC Scanner mit Bildschirm zur Anzeige einer Nachricht beim Scannen bzw. zum Bestätigen
* Mitarbeiter checked sich mit Badge ein und aus
* (optional: screen der heutige Arbeitszeit anzeigt)
* login via RFID da schnell und einfach

### Backend
#### Zeitnehmer Software
* nimmt Badge-ID mit Timestamp entgegen
* überprüft Gültigkeit des Ausweises
* leitet Daten an DB weiter
* gibt eine Rückmeldung an den Scanner zurück

#### DB Datenstruktur Anforderungen:
* Checkin/Checkout Tabelle mit Timestamps + Badge-ID
* Benutzer Tabelle (Badge-ID + Mitarbeiter ID)
* Zugriff auf Mitarbeiter + Badge Tabellen, um Verifizierung durchzuführen

### Übersicht der Komponenten

![zeiterfassung](https://github.com/user-attachments/assets/388b05a9-401a-46da-987a-875cd1607774)

### Alternativen für das Frontend
#### QR-Codes
* Mitarbeiter haben personalisierten QR-Code auf ihren Smartphones, den sie an einem Tablet scannen lassen können
* Tablet scannt über Selfie-Kamera und gibt über Bildschirm Rückmeldung)

#### Biometrie
* Mitarbeiter nutzen Fingerabdruck statt Badge, allerdings Datenschutzrechtlich komplex und hohe Anschaffungskosten der Hardware 

