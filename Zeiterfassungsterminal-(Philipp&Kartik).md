### Frontend:
* Touchscreen mit Namen
* touchscreen
* einfach Namen auswählen, dann auf einchecken drücken
* gilt auch für auschecken
* verification via. Fingerprint oder auf Vertrauensbasis
* (optional:  zeige bei Checkout heutige Arbeitszeit an)
### Backend
* Wenn Check-In erkannt schicke Datum + Uhrzeit zu DB
* Wenn checkout erkannt schicke Datum + Uhrzeit zu DB
* (optional: bei checkout rechne heutige Arbeitszeit aus)

### DB in/out Anforderungen:
* checkout Tabelle mit timestamps
* Check-In Tabelle mit timestamps
* Zugriff auf beide Tabellen


