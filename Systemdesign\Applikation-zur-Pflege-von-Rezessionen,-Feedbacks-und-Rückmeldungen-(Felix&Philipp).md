# Anforderungen
## Von Kunden
- Kunde muss geziehlt zu seiner Bestellung Feedback geben können
- Vielleicht sogar gezielt zu einzelnen Items in der Bestellung
## Von Verkaufs-Mitarbeitern
- Mitarbeiter müssen verbal vom Kunden entgegen genommenes Feedback ins System einpflegen können
- (Mitarbeiter muss basierend auf Feedback eine Rückerstattung veranlassen können -> Kassenprozess)
## Von Geschäftsführung / Managern
- Alle Feedback-Einträge müssen filterbar und übersichtlich in einer Liste einsehbar sein
- Jeder Feedback-Eintrag muss in Detail einsehbar sein
# Umsetzung
## Ansichten
### Input
- Nur eine Ansicht, die Selbe für Kunden und Mitarbeiter
- Irgendwie auf eigene Bestelliung beziehen (Code auf dem Bon?)
- Generelles Feedback mit Smileys
- Detailiertes Feedback über einzelne Items als Drop-Down mit vorgefertigten Auswahlmöglichkeiten
### Einsicht
- Filter View
  - Datum
  - Inhalt der Bestellung
- Detail View
  - Alle Details der Bestellung
## Schnittstellen
- Bestellungs-Informationen abrufen
- Feedback-Informationen persistent speichern -> Datenbank
- Feedback-Informationen für andere Prozesse abrufbar machen -> API
- Graphische Benutzeroberflächen

### Kaufenden-/Verkaufendenansicht(*innen)
![image](https://github.com/user-attachments/assets/cab16d71-7fd0-40de-a1ad-33bf9035856a)
### Adminpanel
![image](https://github.com/user-attachments/assets/46467a0a-5434-4ba7-b014-ae7199f1a336)

