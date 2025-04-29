# Änderungen und Logging

## 1. Einleitung
Dieses Dokument beschreibt das Design für die Änderungsnachverfolgung (Audit Trail) und das Logging in unserem System. Ziel ist es, Änderungen nachvollziehbar und auswertbar zu machen, ohne unnötige Daten zu sammeln (Datensparsamkeit). Gleichzeitig soll das Logging standardisiert, kontextreich und datenschutzkonform erfolgen.

## 2. Anforderungen
- **Nachvollziehbarkeit**: Jede Änderung muss zeitlich, inhaltlich und ursächlich nachvollziehbar sein.  
- **Datensparsamkeit**: Es werden nur die minimal notwendigen Daten gespeichert.  
- **Standardisierung**: Einheitliche Formate und Prozesse für Änderungen und Logs.  
- **Auswertbarkeit**: Einfaches Erstellen von Berichten, Dashboards und Alerts.  
- **Datenschutz**: Pseudonymisierung oder Anonymisierung sensibler Informationen.

---

## 3. Änderungsnachverfolgung (Audit Trail)

### 3.1 Ziel und Konzept
- Protokollierung aller CRUD-Operationen auf kritischen Entitäten.  
- Speicherung von Diffs statt ganzer Objekte (nur geänderte Felder).  
- Append-only-Tabelle oder Event-Sourcing-Ansatz.

### 3.2 Datenmodell
| Feld             | Typ       | Beschreibung                                 |
|------------------|-----------|----------------------------------------------|
| `change_id`      | UUID      | Eindeutige Kennung der Änderung              |
| `timestamp`      | DATETIME  | Zeitpunkt der Änderung                       |
| `user_id`        | UUID      | ID des ausführenden Benutzers                |
| `entity_type`    | STRING    | Klasse der betroffenen Entität               |
| `entity_id`      | UUID      | Primärschlüssel der Entität                  |
| `operation`      | ENUM      | CREATE, UPDATE, DELETE                       |
| `changed_data`   | JSONB     | Alte und neue Werte der geänderten Felder    |
| `correlation_id` | UUID/null | Optional: Zusammenfassung mehrerer Änderungen|

### 3.3 Architektur
- **Event Store**: Speicherung als Event-Log mit Event-Sourcing.  
- **Audit-Table**: Separate Audit-Tabelle mit Triggern oder Application-Logik.  
- **Read-Model**: Materialisierte Ansicht für Reporting.

### 3.4 Konzepte und Best Practices
- **Diff-basiert** statt Snapshot, um Speicher zu sparen.  
- **Retention Policy**: Ältere Audit-Daten nach definierten Fristen löschen oder archivieren.  
- **Pseudonymisierung** sensibler Felder (z. B. E-Mail, IP-Adresse).

---

## 4. Logging

### 4.1 Log-Levels und Kategorien
- **ERROR**: Kritische Fehler, die zum Abbruch oder Datenverlust führen.  
- **WARN**: Unerwartete Situationen ohne unmittelbare Fehler.  
- **INFO**: Laufende Prozesse, Job-Starts/-Ends, wichtige Zustandswechsel.  
- **DEBUG**: Detailinformationen für Entwicklung und Fehleranalyse.

### 4.2 Log-Format
- **Struktur**: JSON-Format für einfache Verarbeitung.  
- **Mindestfelder**:  
  - `timestamp`: ISO 8601  
  - `level`: Log-Level  
  - `service`: Name der Anwendung/Komponente  
  - `trace_id` / `span_id`: Für verteiltes Tracing  
  - `user_id`: Optional, wenn verfügbar  
  - `message`: Freitextnachricht  
  - `context`: JSON-Objekt mit zusätzlichen Attributen

#### Beispiel-Eintrag
```json
{
  "timestamp":"2025-04-29T14:23:05Z",
  "level":"INFO",
  "service":"user-service",
  "trace_id":"abcd-1234-efgh-5678",
  "user_id":"user-9876",
  "message":"User login successful",
  "context":{"ip":"203.0.113.5","auth_method":"oauth2"}
}
