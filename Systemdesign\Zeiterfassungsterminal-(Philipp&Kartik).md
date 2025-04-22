### Frontend
* NFC Scanner mit Bildschirm zur Anzeige einer Nachricht beim Scannen bzw. zum Bestätigen
* Mitarbeiter checked sich mit Badge ein und aus
* (optional: screen der heutige Arbeitszeit anzeigt)

### Backend
#### Zeitnehmer Software
* nimmt Badge-ID mit Timestamp entgegen
* enthält Prüfmechanismen bezüglich der Arbeitszeit und Gültigkeit des Ausweises
* leitet Daten an DB weiter
* gibt eine Rückmeldung an den Scanner zurück

#### DB Datenstruktur Anforderungen:
* Checkin/Checkout Tabelle mit Timestamps + Badge-ID
* Benutzer Tabelle (Badge-ID + Mitarbeiter ID)
* Zugriff auf Mitarbeiter + Badge Tabellen, um Verifizierung durchzuführen

### Übersicht der Komponenten

![zeiterfassung](https://github.com/user-attachments/assets/388b05a9-401a-46da-987a-875cd1607774)



