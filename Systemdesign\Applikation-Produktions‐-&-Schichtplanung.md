Software-Konzept: Applikation Produktions- & Schichtplanung
Version: 1.0
Datum: 15.04.2025
Autoren: Marius & Maurice

# 1. Funktionsumfang der Applikation
Diese Applikation dient der grundlegenden Planung und Verwaltung von Produktionsaufträgen sowie der dazugehörigen Personaleinsatzplanung (Schichtplanung).

## 1.1 Produktionsplanung

### Erstellung von Produktionsaufträgen:

* Manuelle Erstellung von Aufträgen.
* Auswahl des zu produzierenden Produkts (inkl. Rezeptbezug).
* Festlegung der Produktionsmenge.
* Zuweisung zu einer Filiale/Produktionsstätte.
* Terminierung (Start-/Enddatum/-zeit).

### Verwaltung von Produktionsaufträgen:

* Übersichtliche Darstellung aller geplanten Produktionsaufträge (z.B. in einer Liste).
* Filtern und Suchen von Aufträgen (nach Produkt, Datum, Filiale).
* Bearbeiten von Auftragsdetails (Menge, Termin).
* Manuelle Änderung des Auftragsstatus (z.B. von "Geplant" auf "In Produktion").

## 1.2 Schichtplanung

### Erstellung und Verwaltung von Schichten:

* Definition von Standardschichten pro Filiale basierend auf Öffnungszeiten und benötigten Rollen (z.B. Bäcker, Verkauf).
* Erstellung individueller Schichten für bestimmte Tage/Zeiträume.
* Festlegung von Start-/Endzeit und benötigter Personalanzahl/Rollen pro Schicht.

### Mitarbeiterzuweisung:

* Übersichtliche Darstellung verfügbarer Mitarbeiter (inkl. Rollen).
* Manuelle Zuweisung von Mitarbeitern zu offenen Schichten (z.B. über Auswahlmenüs).
* Berücksichtigung von Mitarbeiterverfügbarkeiten (manuelle Eingabe oder über Schnittstelle zur Zeiterfassung/Abwesenheitsplanung).

### Ansichten & Export:

* Wochen-/Monatsansicht des Schichtplans pro Filiale oder Mitarbeiter.
* Druckfunktion für Schichtpläne (als einfacher Export).

# 2. Stakeholder & Anforderungen

## Planungsverantwortliche (z.B. Filialleiter, Produktionsleiter):

* Benötigen eine einfache, übersichtliche Oberfläche zur Erstellung und Verwaltung von Produktions- und Schichtplänen.
* Müssen schnell auf Änderungen reagieren können (z.B. Ausfälle von Mitarbeitern).
* Benötigen eine Übersicht über die geplante Produktion und den Personaleinsatz.

(Optional) Mitarbeiter:

Könnten (ggf. über eine separate Ansicht oder einen Export) lesenden Zugriff auf ihre geplanten Schichten benötigen.

(Indirekt) Management/Bäckereibesitzer:

Benötigen ggf. aggregierte Daten oder Berichte über die Planung (liegt außerhalb des Kernfokus dieser App).

# 3. Datenfluss

## 3.1 Eingangsdaten (Input)

Stammdaten (aus anderen Modulen):
* Produkte (Was soll produziert werden?)
* Rezepte (Wie wird produziert? - zur Info)
* Mitarbeiter (Wer kann arbeiten? Welche Rollen?)
* Filialen (Wo wird gearbeitet/produziert?)
* Benutzer (Wer darf die Applikation nutzen?)
* Bewegungsdaten / Informationen:
* Manuelle Eingaben des Planers (Mengen, Termine, Zuweisungen).
* (Optional) Mitarbeiterverfügbarkeiten/Abwesenheiten (aus Zeiterfassung/HR).

## 3.2 Ausgabedaten (Output)

* Produktionsplan /-auftrag: Strukturierte Daten über geplante Produktion (Was, Wann, Wo, Wie viel?).
* Schichtplan: Strukturierte Daten über Personaleinsatz (Wer, Wann, Wo, Welche Rolle?).
* Ansichten/Exporte: Visuelle Darstellung der Pläne (Bildschirm, Druck).

# 4. Benötigte Informationen im System (Datenmodell Auszug)

* Produktionsauftrag: ID, ProduktID (FK), Menge, GeplantesStartdatum, GeplantesEnddatum, FilialeID (FK), Status.
* Schicht: ID, FilialeID (FK), Startzeit, Endzeit, Datum, BenötigteRolle.
* Schichtbesetzung: ID, SchichtID (FK), MitarbeiterID (FK).
(FK = Foreign Key / Fremdschlüssel)

# 5. Berechtigungskonzept

Rolle: Planer

* Vollzugriff auf alle Funktionen der Applikation (Erstellen, Bearbeiten, Löschen von Plänen und Zuweisungen).
* (Optional) Rolle: Mitarbeiter (Lesend)
* Nur Lesezugriff auf eigene Schichten oder den gesamten Schichtplan der Filiale.
* Systemadministrator / Entwickler:
* Technischer Zugriff für Wartung und Entwicklung (außerhalb der fachlichen Rollen).

# 6. UI/UX Mockup (Konzeptionell)

### Hauptansichten:

* Dashboard/Übersicht.
* Listenansicht für Produktionsaufträge (filterbar, sortierbar).
* Kalenderansicht für Schichtplan (Wochen-/Monatsansicht).

### Interaktion:

* Klare Formulare zur Erstellung/Bearbeitung von Aufträgen und Schichten.
* Auswahlmenüs für Zuweisungen (Produkte, Mitarbeiter, Filialen).
* Design: Einfach, klar strukturiert, Fokus auf Übersichtlichkeit.

# 7. Technische Umsetzung (Vorschlag)

Typ: Web-Applikation.

Architektur:

* Frontend: Browser-basierte Oberfläche.
* Backend: Serverseitige Logik.
* Datenbank: Anbindung an die zentrale Projektdatenbank.

API: Interne API zwischen Frontend und Backend.

# 8. Verknüpfungen mit anderen Modulen

Stammdatenpflege: Import/Nutzung von Produkt-, Mitarbeiter-, Filial- und Benutzerdaten. Änderungen müssen synchronisiert oder aktuell abgerufen werden.

* Zeiterfassungsterminal: Austausch von Informationen über geplante Schichten und gemeldete Abwesenheiten/Ist-Zeiten.
* Applikation zur Pflege von Produktionsrückmeldungen: Übergabe der Produktionsaufträge als Basis für die Rückmeldung.
* (Optional) Kundenbestellungen: Könnten als Informationsquelle für die manuelle Produktionsplanung dienen (lesender Zugriff).

