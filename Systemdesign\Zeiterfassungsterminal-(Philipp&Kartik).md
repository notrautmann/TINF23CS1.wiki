### Frontend:
* NFC Scanner mit Bildschirm zur Anzeige einer Nachricht beim Scannen bzw. zum Bestätigen
* Mitarbeiter checked sich Badge ein und aus
* (optional: screen der heutige Arbeitszeit anzeigt)

### Backend
#### Zeitnehmer Software
* nimmt Badgenummer mit Timestamp entgegen
* enthält Prüfmechanismen bezüglich der Arbeitszeit und Gültigkeit des Ausweises
* leitet Daten an DB weiter
* gibt eine Rückmeldung an den Scanner zurück

#### Datenbank
* Wenn Check-In erkannt schicke Datum + Uhrzeit zu DB
* Wenn checkout erkannt schicke Datum + Uhrzeit zu DB
* (optional: bei checkout rechne heutige Arbeitszeit aus)

### DB in/out Anforderungen:
* Checkout Tabelle mit Datum+Uhrzeit
* Benutzer Tabelle (Pass-ID + Mitarbeiter ID + Mitarbeiter Name)
* Check-In Tabelle mit Datum+Uhrzeit
* Zugriff auf alle Tabellen


![zeiterfassung](https://github.com/user-attachments/assets/388b05a9-401a-46da-987a-875cd1607774)



