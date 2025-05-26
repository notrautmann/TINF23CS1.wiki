### KISS - Keep it stupid an simple
stets die einfachste Lösung für ein Problem suchen oder nutzen

### DRY - Don't repeat yourself
Wiederholung von Software-Mustern reduzieren
Ersetzung durch Abstraktion

## Source Code Konventionen einhaltet



## 1. KISS – Keep It Simple and Stupid

* Schreibe einfachen, klaren Code.
* Vermeide unnötige Komplexität – kein "cleverer" Code auf Kosten der Lesbarkeit.
* Bevorzuge einfache Sprachkonstrukte (`for` statt `map`, `if` statt ternärer Ausdruck, wo sinnvoll).

## 2. DRY – Don’t Repeat Yourself

* Vermeide Code-Duplikate.
* Gemeinsame Logik in Funktionen oder Hilfsmodule auslagern.
* Wenn du mehrmals den gleichen Code kopierst – abstrahiere.

## 3. SRP – Single Responsibility Principle

* Jede Funktion, Klasse und jedes Modul soll **genau eine Aufgabe** haben.
* Trenne z. B. Datenverarbeitung, Datenbankzugriff und UI voneinander.

## 4. Meaningful Names – Sag, was du meinst

* Verwende sprechende Bezeichner:

  * Schlechte Beispiele: `x`, `data`, `tmp`
  * Gute Beispiele: `kunden_liste`, `berechne_umsatz_pro_tag()`
* Keine kryptischen Abkürzungen oder gemischte Sprachen im Code.
* Nutze Snake-Case für Variablen/Funktionen (`bestell_id`, `drucke_rechnung()`).

## 5. Short and Focused – Funktionen klein halten

* Eine Funktion sollte **maximal 20 Zeilen** lang sein.
* Eine Funktion = eine Aufgabe = ein Abstraktionsniveau.
* Wenn du einen Kommentar brauchst, überlege, ob du die Funktion besser benennen oder aufteilen solltest.

## 6. Fail Fast – Fehler früh und klar behandeln

* Verwende `try/except`, wo Fehler auftreten können, aber keine leeren Blöcke:

  ```python
  try:
      bestellung.speichern()
  except Datenbankfehler as e:
      logger.error(f"Fehler beim Speichern: {e}")
  ```
* Validierungen so früh wie möglich durchführen (`if not`, `assert`).
* Vermeide `except: pass`.

## 7. No Magic – Keine magischen Zahlen oder Strings

* Verwende Konstanten:

  ```python
  STATUS_ABGESCHLOSSEN = 3
  if bestellung.status == STATUS_ABGESCHLOSSEN:
      ...
  ```
* Gruppiere Konstanten z. B. in einer `constants.py` Datei.

## 8. Clean Structure – Projekt sauber strukturieren

* Logische Modulstruktur (z. B. `produkte/`, `kunden/`, `bestellungen/`).
* Trenne UI, Logik, Datenbankzugriff.
* Nutze `__init__.py`, um Module explizit zu machen.

## 9. Test Everything – Tests sind Teil des Codes

* Jede zentrale Funktion bekommt einen Test.
* Fehlerbehebungen erhalten **mindestens einen Regressionstest**.
* Nutze `pytest` mit klaren, isolierten Tests.

## 10. Review First – Kein Code ohne Prüfung

* Jeder Merge erfolgt über Pull Request mit Review.
* Achte auf:

  * Lesbarkeit
  * Einhaltung dieser Richtlinie
  * Verständliche Commit-Messages

---

### Python-spezifische Hinweise

* **PEP8 einhalten** (am besten mit `flake8` oder `black` automatisch prüfen).
* **Keine globalen Variablen** – nutze Funktionen und Klassen.
* **Nutze Docstrings** für alle Funktionen und Module (mit `"""` statt `#`).
* **Logging statt Print**: `logging.info()` statt `print()`

