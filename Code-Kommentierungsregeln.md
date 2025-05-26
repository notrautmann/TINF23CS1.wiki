# Code Kommentierungsregeln
Generell gilt:

1) Kommentare nur wenn sinnvoll, hilfreich, nötig und klar.
2) Kommentare alle auf Englisch
## Header
Referenziert: [PEP 257](https://peps.python.org/pep-0257/)

Jede Datei, Klasse und Funktion sollte zuerst eine kurze Beschreibung haben, die zusammenfasst, wofür sie da ist, welche Parameter übergeben werden müssen und was zurückgegeben wird.

### Beispiel
```
def add(a, b):
    """
    Addiert zwei Zahlen.

    Parameter:
    a (int | float): Die erste Zahl.
    b (int | float): Die zweite Zahl.

    Rückgabe:
    int | float: Die Summe von a und b.
    """
    return a + b
```

## Inline Kommentare
- Nur wenn der Zweck des Abschnitts von anderen beziehungsweise nicht eingearbeiteten Personen nicht eindeutig erkennbar ist
- Es soll erläutert werden, warum etwas gemacht wird und nicht nur was gemacht wird
- Alten Code löschen , anstatt einfach auszukommentieren
- Bei "TODO", "FIXME" Kommentaren eine Referenz in ein externes Planungstool erstellen
