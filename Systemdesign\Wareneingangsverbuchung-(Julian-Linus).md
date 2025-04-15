## Requirements
### Daten im System
* Zutaten mit EAN
* Bestellungen (erwartete Ware)
* Lagerbestand
### Extern
* Bluetooth Barcode Scanner 150€ https://www.barcodescanner.de/Barcodescanner-Casper-BCS200/101528
* Computer mit Tastatur (IT-Dienstleister)

## Workflow
```mermaid
flowchart TD;
    start[Warenanlieferung];
    vendor[Auswahl Bestellung im UI];
    check{Barcode vorhanden und lesbar?}
    scan[Scan];
    manual[Manuelle Eingabe UI];
    scanInterface[Schnittstelle Applikation];
    checkAPI{EAN erwartet?};
    accept[Ware einbuchen];
    deny[Ware ablehnen];
    checkManual{Ware einbuchen?};
    stock[Bestand aktualisieren];
    order[Ausstehende Menge reduzieren];
    start-->vendor;
    vendor-->check;
    check-->|Ja| scan;
    check-->|Nein| manual;
    scan-->|Übertragung EAN| scanInterface;
    scanInterface-->checkAPI;
    checkAPI-->|Ja| accept;
    checkAPI-->|Nein| manual;
    manual-->checkManual;
    checkManual-->|Ja| accept;
    checkManual-->|Nein| deny;
    accept-->stock;
    accept-->order;
```
## UI Wireframes
![image](https://github.com/user-attachments/assets/851cbec4-bd98-4f14-9c24-d5897cc06cd1)
