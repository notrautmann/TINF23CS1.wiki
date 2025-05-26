### 1. KISS - Keep It Stupid And Simple
* Stets die einfachste Lösung für ein Problem suchen oder nutzen

### 2. DRY - Don't Repeat Yourself
* Wiederholung von Software-Mustern reduzieren
* Ersetzung durch Abstraktion

### 3. SRP – Single Responsibility Principle

* Jede Funktion, Klasse und jedes Modul soll **genau eine Aufgabe** haben.
* Trenne z. B. Datenverarbeitung, Datenbankzugriff und UI voneinander.

### 4. Meaningful Names – Sag, was du meinst

* Verwende sprechende Bezeichner:
  * Schlechte Beispiele: `x`, `data`, `tmp`
  * Gute Beispiele: `kunden_liste`, `berechne_umsatz_pro_tag()`
* Keine kryptischen Abkürzungen oder gemischte Sprachen im Code.
* Nutze Snake-Case für Variablen/Funktionen (`bestell_id`, `drucke_rechnung()`).

### 5. Short and Focused – Funktionen klein halten
* Eine Funktion sollte **möglichst maximal 20 Zeilen** lang sein.
* Eine Funktion = eine Aufgabe = ein Abstraktionsniveau.

### 6. Fail Fast – Fehler früh und klar behandeln

* Verwende `try/except`, wo Fehler auftreten können, aber keine leeren Blöcke:

  ```python
  try:
      bestellung.speichern()
  except Datenbankfehler as e:
      logger.error(f"Fehler beim Speichern: {e}")
  ```
* Validierungen so früh wie möglich durchführen (`if not`, `assert`).
* Vermeide `except: pass`.

### 7. No Magic – Keine magischen Zahlen oder Strings

* Verwende Konstanten:

  ```python
  STATUS_ABGESCHLOSSEN = 3
  if bestellung.status == STATUS_ABGESCHLOSSEN:
      ...
  ```
* Gruppiere Konstanten z.B. in einer `constants.py` Datei.

### 8. Clean Structure – Projekt sauber strukturieren

* Logische Modulstruktur (z.B. `produkte/`, `kunden/`, `bestellungen/`).
* Trenne UI, Logik, Datenbankzugriff.

### 9. Test Everything – Tests sind Teil des Codes

* [Testrichtlinien](https://github.com/notrautmann/TINF23CS1/wiki/Test%E2%80%90Framework-&-Code-Coverage) einhalten

### 10. Kommentiere sinvoll
* [Kommentierungsregeln](https://github.com/notrautmann/TINF23CS1/wiki/Code-Kommentierungsregeln) einhalten
