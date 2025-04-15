## Requirements
### Daten im System
* Zutaten mit EAN
* Bestellungen (erwartete Ware)
* Lagerbestand
### Extern
* Bluetooth Barcode Scanner 150€ https://www.barcodescanner.de/Barcodescanner-Casper-BCS200/101528

## Workflow
```mermaid
flowchart TD;
    start[Warenanlieferung];
    check{Barcode vorhanden und lesbar?}
    scan[Scan];
    manual[Manuelle Eingabe Userinterface];
    scanInterface[Schnittstelle Applikation];
    checkAPI{EAN erwartet?};
    accept[Ware einbuchen];
    deny[Ware ablehnen];
    checkManual{Ware einbuchen?};
    stock[Bestand aktualisieren];
    order[Ausstehende Menge reduzieren];
    start-->check;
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