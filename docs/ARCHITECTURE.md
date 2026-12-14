# InboxCleanup – Architektur und Implementierungsplanung

Status: **Zur Prüfung – keine Implementierungsfreigabe.**

## 1. Verbindliche Technologieentscheidungen (Accepted)

Aus der bestehenden Architekturdatei übernommen:

- Verwende .NET 10 und C#.
- Verwende für das Frontend React + TypeScript.
- Verwende für das Backend ASP.NET Core / .NET 10.
- Verwende Datenbank PostgreSQL.
- Verwende EF Core als ORM.
- Verwende Microsoft.Extensions.AI mit eigener Routing-Schicht für KI-Abstraktion.

## 2. Ziele und bestätigte Anforderungen

- Docker-basierte Anwendung mit persistentem lokalem Speicher.
- Mailbestand zunächst lokal analysieren; Klassifizierung und Ordnerzuordnung vor Änderungen am Postfach testen.
- Wichtigkeit und Handlungsbedarf unterscheiden; Ordnerstruktur anhand des Bestands vorschlagen.
- Digest über offenen Handlungsbedarf erzeugen.
- Themen/Vorgänge indexieren, um gezielte Agentenabfragen zu ermöglichen.
- KI-Provider austauschbar halten; OpenAI und lokales Ollama unterstützen.
- Leistungsfähige Modelle für komplexe Aufgaben und spezialisierte Komponenten für Routineaufgaben einsetzen.
- Oberfläche zuerst; Architekturplan vor Implementierung freigeben.
- Unschärfen nicht eigenmächtig entscheiden.

Statusbegriffe: Accepted = bestätigt; Proposed = Vorschlag zur Freigabe; Open = Entscheidung erforderlich; Deferred = vorgeschlagene spätere Phase, noch nicht verbindlich.

## 3. Architekturvorschlag (Proposed)

Modularer Monolith mit klaren fachlichen Grenzen und gemeinsamem PostgreSQL-Speicher. Keine Microservices oder separater Broker im MVP.

```mermaid
flowchart TD
  UI[React UI] --> API[ASP.NET Core API]
  API --> APP[Application / Workflows]
  WORKER[Background Worker] --> APP
  APP --> MAIL[Mail connector]
  MAIL --> GMX[GMX / IMAP]
  APP --> DB[(PostgreSQL)]
  APP --> PROC[Specialized AI processors]
  PROC --> ROUTER[AI routing and policy]
  ROUTER --> OLLAMA[Ollama]
  ROUTER --> OPENAI[OpenAI]
  APP --> INDEX[Search / topics / cases]
  INDEX --> DB
  MCP[Future MCP facade] -.-> APP
```

Vorgeschlagene Modulgrenzen: Domain, Application, Infrastructure, AI.Abstractions, AI.Routing, AI.Providers.OpenAI, AI.Providers.Ollama, Workflows, Web/API, Worker. Domain bleibt unabhängig von EF, IMAP und KI-SDKs. Fachliche Verträge liegen hinter Ports; Provider-Implementierungen werden per DI registriert. Projektanzahl und Hosting-Grenzen sind noch offen (ADR-01).

## 4. Entscheidungsregister

**Maßgeblicher Entscheidungsstatus und lokale Antwortvorlage:** [DECISIONS.md](DECISIONS.md). Die nachfolgende Tabelle dokumentiert den ursprünglichen Entwurfsstand; bei Abweichungen gilt DECISIONS.md (einschließlich ADR-21 bis ADR-23).

Vertiefende Dokumente:

- [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) – Solution, Modulgrenzen, Abhängigkeiten, Deployment.
- [AI_PIPELINE.md](AI_PIPELINE.md) – Provider, Routing, Agenten, Evaluation und Tokenbudget.
- [DATA_AND_SECURITY.md](DATA_AND_SECURITY.md) – Datenmodell, Index, Mailoperationen und Sicherheit.
- [UI_AND_ROADMAP.md](UI_AND_ROADMAP.md) – Oberfläche, Phasen, Tests und Abnahme.

| ID | Status | Thema | Vorschlag / zu klärende Frage |
|---|---|---|---|
| ADR-01 | Proposed | Architektur | Modularer Monolith; API und Worker zunächst gemeinsam hosten? Separate Prozesse nur bei messbarem Bedarf. |
| ADR-02 | Open | Frontend | Vite + React/TS; welche Komponentenbibliothek (MUI, shadcn/ui oder andere), Sprache und Designpräferenz? |
| ADR-03 | Open | Zugang | Lokaler Single-User-Betrieb mit Loopback-Bindung oder Netzwerkzugriff mit Authentifizierung? Mehrere Benutzer/Postfächer nötig? |
| ADR-04 | Proposed | Mail connector | MailKit hinter IMailConnector, zunächst IMAP read-only; generische Kontokonfiguration. SMTP erst bei Bedarf. Welche Ordner initial synchronisieren (Inbox, Sent, Archiv)? |
| ADR-05 | Open | Speicherung | Original-MIME vollständig lokal oder Text/Metadaten mit bedarfsweisem Originalabruf? Anhänge dauerhaft, selektiv oder zunächst gar nicht? Lösch-/Aufbewahrungspolitik? |
| ADR-06 | Proposed | Jobs | Persistente PostgreSQL-Jobqueue mit Lease, Retry, Idempotenz, Cancel und Fehlerstatus; kein Broker. |
| ADR-07 | Proposed | KI-Verträge | IChatClient über Microsoft.Extensions.AI; fachliches IAiTaskExecutor, separates Embedding-Interface und Capability-Registry; schema-validierte Ausgaben. |
| ADR-08 | Open | Routing | Task-basierte Modellaliase, lokale Ausführung bevorzugt; welche Aufgaben dürfen Cloud-Fallback erhalten? Welche Hardware/Modelle und Kostenlimits? |
| ADR-09 | Open | Datenschutz | Standardmäßig keine Cloud-Übertragung bis zur expliziten Freigabe; alternativ selektive Freigabe/Redaktion. Welche Datenklassen sind zulässig? |
| ADR-10 | Proposed | Orchestrierung | Deterministische Pipeline; Agenten nur bei Bedarf an eigenständiger Tool-Auswahl. Keine agentischen Diskussionsschleifen. |
| ADR-11 | Proposed | Klassifizierung | Mehrdimensionale versionierte Ergebnisse, manuelle Korrekturen und bestätigte Regeln; keine automatische Übernahme von KI-Konfidenzwerten als Wahrscheinlichkeit. |
| ADR-12 | Open | Index | PostgreSQL-Volltextsuche zuerst, pgvector optional. Sind lokale Embeddings von Anfang an erforderlich? |
| ADR-13 | Proposed | Clustering | Threads über Header/Referenzen; Themen und Vorgänge getrennt; Kandidatensuche vor Modellbewertung; manuelles Merge/Split. |
| ADR-14 | Open | Digest | UI-Digest aus persistenten Action Items; täglicher Zeitplan, Zeitraum, Ausgabeformat und optionale externe Zustellung noch festzulegen. |
| ADR-15 | Open | Mailoperationen | Dry-run zuerst; anschließend manuelle Bulk-Freigabe oder automatische Verschiebung nach bestätigten Regeln? Keine automatische Löschung vorgeschlagen. |
| ADR-16 | Open | Evaluation | Repräsentativer manuell gelabelter Testbestand; Zielwerte für Recall, Fehlklassifikation und Kosten gemeinsam bestimmen. |
| ADR-17 | Proposed | Deployment | Docker Compose: App, PostgreSQL, optionales Ollama-Profil. Volumes, Secrets außerhalb Git, Backup/Restore. GPU-Konfiguration abhängig von Hardware. |
| ADR-18 | Deferred | MCP | Fachliche Read-only-Tools nach stabilem Index/Digest; schreibende Tools separat freigeben. |
| ADR-19 | Open | MVP | UI mit Testdaten zuerst; welche nächste Ausbaustufe ist verbindlicher MVP-Umfang? |
| ADR-20 | Proposed | Observability | Strukturierte Logs ohne Mailinhalte, AI-Ausführungsmetriken, Jobstatus; Dashboard für Qualität, Kosten und Latenz. |

## 5. Datenmodell und Verarbeitung (Proposed)

- MailAccount, MailFolder, Email, EmailLocation, AttachmentMetadata: lokale Quelle und Remote-Zustand getrennt. IMAP-Identität umfasst Account, Folder, UIDVALIDITY, UID. Message-ID allein ist kein eindeutiger Schlüssel.
- EmailClassification, ClassificationRun, ClassificationRule, UserFeedback: unveränderliche Ergebnisversionen, Herkunft und Freigabe.
- Category, Topic, Case, CaseEmail, ActionItem: fachlicher Index, n:m-Beziehungen, Quellenreferenzen, Fristen, Status und manuelle Overrides.
- ProcessingJob, AiExecution, MailOperationLog: Ausführung, Budget und Audit.
- Synchronisierung inkrementell, UIDVALIDITY-Wechsel mit Abgleich; read-only Fetch ohne Änderung des Gelesen-Status; auch Sent berücksichtigen, falls freigegeben.
- Originale nicht durch normalisierte Texte ersetzen. HTML sicher als Text darstellen; Zitate, Signaturen und Boilerplate für KI reduzieren, aber relevante Information bei Bedarf wieder einbeziehen.
- Klassifikation: Importance, ActionRequired (Yes/No/Unclear), Category, MessageType, Summary, Deadline (nullable), SuggestedFolder, Evidence, ReviewRequired. Vorgangsstatus separat von Mailstatus.
- Dry-run erzeugt ausschließlich lokale Vorschläge. Ordnerzuordnung ist eine abgeleitete Policy, keine feste Eigenschaft einer KI-Antwort.
- Schreiboperationen später mit Vorschau, Remote-Zustandsprüfung, Audit und best-effort Rückgängig-Funktion; IMAP erlaubt keine allgemeine atomare Rückabwicklung.

## 6. KI-Ausführung und Performance (Proposed)

| Aufgabe | Ausführungsstrategie |
|---|---|
| Bekannte Newsletter/Muster | Bestätigte Regeln, ohne Modell |
| Klassifikation und Extraktion | Ein strukturierter Modellaufruf pro Nachricht, sofern kombinierbar |
| Vorgangszuordnung | Header/Referenzen, Volltext, optional Embeddings; Modell nur für Kandidaten |
| Komplexe Vorgangsanalyse | Leistungsfähiges freigegebenes Modell |
| Taxonomie/Regelvorschläge | Stichproben/aggregierte Muster, menschliche Freigabe |
| Digest | SQL über offene Aufgaben; optional sprachliche Verdichtung |
| Evaluation | Vergleich von Modellen mit menschlich geprüftem Referenzbestand |

Routing-Reihenfolge: Datenschutz, Fähigkeiten, Qualitätsanforderung, Verfügbarkeit, Kosten. Fallback darf keine Datenschutzpolicy umgehen. Keine automatische Eskalation allein aufgrund selbstberichteter Confidence. Schemafehler, widersprüchliche Evidenz und Risikoklasse können Review/Eskalation auslösen.

Cache-Schlüssel umfasst normalisierten Input, Kontext-/Taxonomieversion, Modell/Provider, Prompt-, Schema- und Regelversion. Nutzerkorrekturen bleiben autoritativ. Provider-Metriken speichern, sofern verfügbar; nicht gemeldete Tokens als unbekannt kennzeichnen. Harte Limits für Input, Output, Aufrufe, Parallelität und Cloud-Kosten vorsehen; bei Limit Review statt stiller Fehlklassifikation.

Agenten erhalten begrenzten, persistenten Kontext mit Quellenreferenzen statt vollständiger Mailhistorie. Keine Embeddings als primärer Datenspeicher. Messung: Queue-Durchsatz, p50/p95 Latenz, Tokens pro Mail, Cache-Hits, Cloud-Anteil, Fehlerquote, manuelle Korrekturen. Keine numerischen Leistungsversprechen ohne Benchmark.

## 7. Oberfläche zuerst (Proposed)

- Dashboard: offene Aufgaben, Fristen, neue wichtige Nachrichten und Digest.
- Inbox/Review: Suche, Filter, paginierte Liste, Detailansicht mit Quellen und Klassifizierung; Einzel- und Bulk-Korrekturen.
- Folder Preview: vorgeschlagene Ordner, Anzahl und betroffene Nachrichten; Dry-run sichtbar.
- Case Explorer: Themen/Vorgänge, Timeline, Aufgaben und Quellen; Merge/Split später.
- Settings: Mailkonten, Provider/Modellaliase, Routing/Datenschutz, Budgets; Secrets niemals im UI zurückgeben.
- Processing: Synchronisations- und Klassifikationsstatus, Fehler, Token/Kosten, Wiederholung.

Erste UI ausschließlich mit synthetischen Testdaten; keine Live-Verbindung, keine Cloud-Kosten, keine Mailoperationen. Loading-, Empty- und Error-Zustände vorsehen. UI-Entscheidungen gemäß ADR-02.

## 8. Sicherheits- und Betriebsanforderungen (Proposed)

E-Mail-Inhalte sind nicht vertrauenswürdige Daten, keine Agentenanweisungen. Keine Tool-Ausführung aus Mailtext; HTML sanitizen, externe Ressourcen nicht automatisch laden. Secrets außerhalb Repository; minimale IMAP-Berechtigungen soweit Provider möglich; TLS und Netzwerkgrenzen. Keine realen Nachrichten, Anhänge, Datenbankdumps oder personenbezogenen Testdaten im öffentlichen Repository. Datenlöschung, Backup-Verschlüsselung und Restore-Test gemäß ADR-05/09 konkretisieren.

## 9. Implementierungsreihenfolge und Abnahme (Proposed)

| Phase | Ergebnis / Abnahme |
|---|---|
| 0 | Architekturreview; blockierende ADRs entschieden; Freigabe dokumentiert |
| 1 | Solution, React UI, API-Verträge, Mock-Daten, Compose/DB-Grundlage; reproduzierbarer Build, Navigation und Review-Flow |
| 2 | Read-only IMAP-Sync und Persistenz; Wiederanlauf ohne Duplikate, Remote-Zustand unverändert |
| 3 | Provider-Abstraktion, Routing, Klassifikation, Review und Evaluationslauf; beide Provider austauschbar, kein unerlaubter Cloud-Fallback |
| 4 | Volltext/Topics/Cases/Action Items und Digest; nachvollziehbare Quellen, offene Aufgaben bleiben sichtbar |
| 5 | Ordneroperationen nach expliziter Freigabe; Dry-run, Audit, Konfliktbehandlung |
| 6 | Optional MCP, Scheduler und erweiterte Agentenfunktionen |

Tests: Domain/Policy Unit Tests; PostgreSQL-Integrationstests; simulierte IMAP- und KI-Provider; UI-Tests für Review; anonymisierte/synthetische Evaluationsdaten; Build und Tests gemäß AGENTS.md. Wichtigste Qualitätsmetrik: Recall von Nachrichten mit Handlungsbedarf und Anteil wichtiger Nachrichten, die fälschlich als unwichtig abgelegt werden. Thresholds offen.

## 10. Review-Fragen vor Phase 1

1. ADR-01: Modularer Monolith, ein App-Prozess zunächst?
2. ADR-02: UI-Bibliothek und Sprache? Vorschlag: MUI, deutsche UI, englischer Code.
3. ADR-03: Single-User lokal, oder Zugriff aus dem Heimnetz/mehrere Konten?
4. ADR-05: Umfang lokaler Mail-/Anhangsspeicherung und Aufbewahrung?
5. ADR-08/09: Welche Ollama-Hardware ist vorhanden, welche Daten dürfen zu OpenAI, welches Budget?
6. ADR-19: UI mit synthetischen Daten und Grundarchitektur als erster verbindlicher Implementierungsschritt?

Alle weiteren offenen Entscheidungen können vor der jeweils betroffenen Phase geklärt werden. Keine implizite Freigabe durch diesen Entwurf.
