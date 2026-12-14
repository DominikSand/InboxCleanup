# Daten, Index und Sicherheit

Status: Proposed; ADR-03/04/05/09/11–15/17/18.

## Logisches Datenmodell

| Entität | Zweck |
|---|---|
| MailAccount, MailFolder | Konfiguration und Sync-Checkpoint |
| Email, EmailLocation | Lokale Nachricht und Remote-Position getrennt |
| EmailAttachment | Metadaten, optionaler Inhalt |
| EmailClassification, ClassificationRun | Versionierte Bewertung und Provenienz |
| Category, Topic, Case, CaseEmail | Kategorie, Thema, konkreter Vorgang und Nachrichtenbezug |
| ActionItem | Aufgabe, Frist, Status, Evidenz |
| ClassificationRule, UserFeedback | Bestätigte Regeln und manuelle Overrides |
| ProcessingJob, AiExecution | Persistenter Ausführungszustand und Metriken |
| MailOperationLog | Vorschlag, Freigabe, tatsächlicher Remote-Effekt und Undo-Information |

Remote-Schlüssel: Account + Folder + UIDVALIDITY + UID. Message-ID nur als Thread-/Deduplizierungshinweis. Inkrementeller Sync, Reconciliation bei UIDVALIDITY-Wechsel/externen Änderungen. Original und normalisierte Darstellung trennen. Speicherformat, Anhänge und Retention offen. Read-only importiert ohne Gelesen-Status zu ändern.

## Klassifikation und Index

Importance (Critical/High/Normal/Low), ActionRequired (Yes/No/Unclear), Category, MessageType, Summary, Deadline, Evidence, ReviewRequired. Ordner ist abgeleiteter Vorschlag. Aufgabe/Vorgang haben eigenen Status (z.B. Pending/Waiting/Resolved); Mail-Gelesenstatus ist davon unabhängig.

Kategorie → Thema → Vorgang → E-Mails; Mehrfachzuordnung möglich als Vorschlag. Threading über Header, Volltextsuche und ggf. Embeddings als Kandidatensuche. Quellenreferenzen auf Originale, keine Zusammenfassung als alleinige Wahrheit. Manuelle Merge/Split-Korrekturen. Embedding-Modell und Indexversion speichern, bei Modellwechsel neu indexieren.

Ordnerbeispiele (nicht festgelegt): Handlungsbedarf, Wichtig/Information, Warten, thematisches Archiv, Unwichtig, Manuell prüfen. Erst Bestandsanalyse und Vorschau; aktive Aufgaben nicht im Archiv verbergen.

## Sicherheit und Mailoperationen

E-Mails sind untrusted content: keine enthaltenen Anweisungen ausführen, HTML sicher darstellen, keine externen Tracking-Ressourcen automatisch laden. Secrets außerhalb Git, keine echten Maildaten in Fixtures/Logs, TLS. Cloud-Payload nur gemäß expliziter Datenpolicy, auch bei Fallback/Embeddings. Zugriff und Backup-Verschlüsselung vor produktivem Betrieb entscheiden.

Dry-run speichert Vorschläge lokal. Spätere Verschiebung: Freigabe, Remote-Identität prüfen, Ergebnis protokollieren, Konflikte bei externen Änderungen melden. Undo best effort, kein allgemeines IMAP-Rollback; automatisches Löschen nicht vorgesehen als Vorschlag.

Spätere MCP-Tools: GetDailyDigest, GetOpenCases, GetCaseDetails, GetPendingActions, GetUpcomingDeadlines, SearchEmails, GetEmail, GetCaseTimeline, SuggestFolderStructure, PreviewMailOperations, ExecuteMailOperations (separat freizugeben). Read-only zuerst; begrenzte Ergebnisse und Auth/Scopes.
