# Änderungen und Logging

## 1. Einleitung
Dieses Dokument beschreibt das Design für die Änderungsnachverfolgung (Audit Trail) und das Logging in unserem System. Ziel ist es, Änderungen nachvollziehbar und auswertbar zu machen, ohne unnötige Daten zu sammeln (Datensparsamkeit). Gleichzeitig soll das Logging standardisiert, kontextreich und datenschutzkonform erfolgen.

## 2. Anforderungen
- **Nachvollziehbarkeit**: Jede Änderung muss zeitlich, inhaltlich und ursächlich nachvollziehbar sein.  
- **Datensparsamkeit**: Es werden nur die minimal notwendigen Daten gespeichert.  
- **Standardisierung**: Einheitliche Formate und Prozesse für Änderungen und Logs.  
- **Auswertbarkeit**: Einfaches Erstellen von Berichten, Dashboards und Alerts.  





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
