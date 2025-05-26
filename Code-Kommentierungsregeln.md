# Code Kommentierungsregeln
## Deutsch
Generell gilt:

1) Kommentare nur wenn sinnvoll, hilfreich, nötig und klar.
2) Kommentare alle auf Englisch
### Header
Referenziert: [PEP 257](https://peps.python.org/pep-0257/)

Jede Datei, Klasse und Funktion sollte zuerst eine kurze Beschreibung haben, die zusammenfasst, wofür sie da ist, welche Parameter übergeben werden müssen und was zurückgegeben wird.

#### Beispiel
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

### Inline Kommentare
- Nur wenn der Zweck des Abschnitts von anderen beziehungsweise nicht eingearbeiteten Personen nicht eindeutig erkennbar ist
- Es soll erläutert werden, warum etwas gemacht wird und nicht nur was gemacht wird
- Alten Code löschen , anstatt einfach auszukommentieren
- Bei "TODO", "FIXME" Kommentaren eine Referenz in ein externes Planungstool erstellen

***

## English
In general:

1) Comments only if useful, helpful, necessary and clear.
2) Comments all in English
### Header
Referenced: [PEP 257](https://peps.python.org/pep-0257/)

Each file, class and function should first have a short description that summarizes what it is for, which parameters must be provided and what is returned.

#### Example
```
def add(a, b):
    “"”
    Adds two numbers.

    Parameters:
    a (int | float): The first number.
    b (int | float): The second number.

    Return:
    int | float: The sum of a and b.
    “"”
    return a + b
```

### Inline comments
- Only if the purpose of the section is not clearly recognizable by other developers or new persons in the project
- It should be explained why something is done and not just what is done
- Delete old code instead of simply commenting it 
- For “TODO” and “FIXME” comments: create a reference in an external planning tool

Translated with DeepL.com (free version)