# Entscheidungsregister – lokal ausfüllen

Alle Einträge sind offen, vorgeschlagen oder zurückgestellt, bis der Projektinhaber ausdrücklich entscheidet. Diese Datei ist die maßgebliche Quelle für den Entscheidungsstatus; die Architektur beschreibt den Entwurf. Pro ADR bitte Entscheidung, Begründung und Status ergänzen. Accepted bedeutet nicht automatisch Implementierungsfreigabe. Bereits verbindlich: .NET 10/C#, ASP.NET Core, React/TypeScript, PostgreSQL, EF Core, Microsoft.Extensions.AI plus eigene Routing-Schicht.

| ID | Status | Spätestens vor | Frage / Empfehlung |
|---|---|---|---|
| ADR-01 | Proposed | Phase 1 | Modularer Monolith, gemeinsamer API/Worker-Prozess oder getrennte Hosts? Projektgrenzen gemäß PROJECT_STRUCTURE.md? |
| ADR-02 | Open | Phase 1 | Vite? MUI vs. shadcn/ui vs. andere? UI Deutsch/Englisch, Code Englisch? Desktop-first/responsiv, Theme? |
| ADR-03 | Open | Phase 1 | Single-User/Multi-User, ein/mehrere Konten, localhost/LAN/Internet? Authentifizierung und Rollen? |
| ADR-04 | Proposed | Phase 2 | MailKit hinter IMailConnector? Inbox/Sent/Archiv, Zeitraum, initiale Batchgröße, Polling/IDLE? Umgang mit externen Verschiebungen? |
| ADR-05 | Open | Phase 2 | MIME vollständig, nur Text/Metadaten oder selektiv? Anhänge abrufen/speichern? DB vs. Dateivolume? Retention, Löschabgleich, Verschlüsselung? |
| ADR-06 | Proposed | Phase 1/2 | PostgreSQL-Jobqueue selbst implementieren oder Bibliothek? Lease/Retry/Cancel, Dead Letter, Worker-Anzahl, Jobpriorität? |
| ADR-07 | Proposed | Phase 3 | IChatClient + fachlicher Executor, separate Embeddings, Capability Registry? Strukturierte Ausgaben und Validierungs-/Retry-Vertrag? |
| ADR-08 | Open | Phase 3 | Ollama CPU/GPU/RAM/VRAM, Modelle, Cloud-Modelle, Routing je Task, Parallelität, Token-/Eurobudget, Fallback-Kriterien? |
| ADR-09 | Open | Phase 2/3 | Cloud standardmäßig aus? Welche Inhalte dürfen wann übertragen werden? Redaktion, Logs, Secrets, Backup-Zugriff? |
| ADR-10 | Proposed | Phase 3 | Deterministische Pipeline statt Agentenschleifen? Welche Tasks wirklich autonom, welche Tools/Schrittlimits? |
| ADR-11 | Proposed | Phase 3 | Importance, ActionRequired, Kategorie, Typ, Evidenz, Frist getrennt? Regelpriorität, Konflikte, Versionierung, Feedback und Review? |
| ADR-12 | Open | Phase 4 | PostgreSQL FTS zuerst oder pgvector direkt? Embedding-Provider, Modellversion, Reindexierung, Suchsprache? |
| ADR-13 | Proposed | Phase 4 | Kategorie/Thema/Vorgang getrennt, Threading, Merge/Split, Mehrfachzuordnung? Statusübergänge und Quellen? |
| ADR-14 | Open | Phase 4 | Digest in UI, Zeitplan/Zeitzone, Zeitraum, offene Altaufgaben, Ausgabeformat, Zustellung, Aufgabenstatus? |
| ADR-15 | Open | Phase 5 | Ordnerstruktur, Freigabe je Nachricht/Bulk/Regel, automatisches Verschieben, Undo-Grenzen, nie automatisch löschen? |
| ADR-16 | Open | Phase 3 | Referenzdatensatz, Stichprobengröße, Recall/Precision, akzeptable False-Negatives, Laufzeit/Kostenlimits? |
| ADR-17 | Proposed | Phase 1 | Compose, optionale Ollama-Profile, GPU-Passthrough, Ports, Volumes, Secrets, Backup/Restore, Migrationen? |
| ADR-18 | Deferred | Phase 6 | MCP lokal/remote, Auth, Tool-Scope, Pagination, read-only zuerst, Schreiboperationen getrennt? |
| ADR-19 | Open | Phase 1 | MVP-Endpunkt: UI-Prototyp oder produktiver read-only Import + Review + Digest? Priorisierung und Freigabe? |
| ADR-20 | Proposed | Phase 1/3 | Logging, Metriken, Kostenberechnung, Aufbewahrung, Dashboard, Healthchecks? |
| ADR-21 | Open | Phase 1 | REST API, OpenAPI/TS-Client, Versionierung, Fehlerformat, Pagination und Statusupdates (Polling/SSE)? |
| ADR-22 | Open | Phase 1 | Testframeworks, CI, Paketversionen, Formatierung, Migrationstest und Branch-/PR-Regeln? |
| ADR-23 | Open | Phase 3 | Prompt-/Schemaablage, Freigabe von Regelvorschlägen, Benchmark/Teacher-Student, Reprocessing und Cache-Invalidierung? |

## Antwortvorlage

Für jeden ADR bei Bedarf kopieren:

- ID: ADR-xx
- Status: Open / Proposed / Accepted / Deferred / Rejected
- Entscheidung: TODO
- Begründung / Einschränkungen: TODO
- Datum: TODO

## Freigabepunkt Phase 1

- [ ] ADR-01, 02, 03, 17, 19, 21, 22 entschieden; relevante Teile von 06/20 geklärt.
- [ ] Projektstruktur und UI-Umfang überprüft.
- [ ] Implementierung ausdrücklich freigegeben.

Spätere Entscheidungen müssen nicht vor Phase 1 beantwortet werden, sofern keine Abhängigkeit entsteht. Keine stillschweigende Auswahl bei Unschärfen.
