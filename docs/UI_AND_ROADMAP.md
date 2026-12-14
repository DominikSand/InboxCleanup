# UI und Entwicklungsplan

Status: Proposed. UI-first ist bestätigte Anforderung; konkrete Umsetzung und MVP-Grenze siehe ADR-02/19/21.

## Oberfläche

| Ansicht | Funktionen |
|---|---|
| Dashboard | Offene Aufgaben, Fristen, wichtige neue Mails, Digest |
| Inbox/Review | Suche, Filter, paginierte Liste, Detailansicht, Evidenz, manuelle Einzel-/Bulk-Korrektur |
| Folder Preview | Ordnerbaum, Anzahl, Zuordnung, Dry-run und ungeklärte Fälle |
| Case Explorer | Themen, Vorgänge, Timeline, Aufgaben und Quellen |
| Settings | Konten, Modellaliase, Routing, Datenschutz und Budgets; Secrets nicht zurückliefern |
| Processing | Sync-/Jobstatus, Fehler, Retry, Laufzeit, Token und Kosten |

Erste UI mit synthetischen Testdaten, klarer Kennzeichnung von Mock/Dry-run. Loading-, Empty-, Error-Zustände; Tastaturbedienung und nachvollziehbare Filter. Kein Live-IMAP, keine Cloud-Kosten und keine Remote-Änderung in Phase 1 vorgeschlagen.

## Phasen

| Phase | Ergebnis / Abnahme |
|---|---|
| 0 | ADRs der nächsten Phase geklärt, explizite Freigabe |
| 1 | Solution, UI, API-Verträge, Mock-Daten, Compose/DB-Grundlage; Build, Navigation und Review-Flow funktionieren |
| 2 | Read-only IMAP + Persistenz; Wiederanlauf ohne Duplikate, Remote-Zustand unverändert |
| 3 | OpenAI/Ollama austauschbar, Routing, Klassifikation, Review, Evaluation; kein unzulässiger Cloud-Fallback |
| 4 | Volltext, Vorgänge, Action Items, Digest; Quellen nachvollziehbar, offene Altaufgaben sichtbar |
| 5 | Freigegebene Ordneroperationen, Dry-run, Audit, Konfliktbehandlung |
| 6 | Optional MCP, Scheduler und komplexe Agenten |

Digest aus persistenten offenen Action Items (SQL zuerst), nicht jedes Mal alle Mails neu lesen. Zeitraum für neue Nachrichten von offenen Altaufgaben unterscheiden; Fristen und Quellen anzeigen.

## Teststrategie

Unit Tests für Domain und Policies, PostgreSQL-Integration, IMAP/AI-Fakes, UI-E2E für Review, synthetische/anonymisierte Evaluationsfixtures. Tests für Provider-Ausfall, ungültiges JSON, Datenschutz-Fallback, Wiederanlauf, Cache-Invalidierung und falsch als unwichtig klassifizierte Aufgaben. Zielwerte erst nach Benchmark festlegen.

## Implementierungsfreigabe

- [ ] Entscheidungen in DECISIONS.md für Phase 1 abgeschlossen.
- [ ] Architektur und Struktur geprüft.
- [ ] Freigabe durch Projektinhaber dokumentiert.

Keine Implementierung vor Freigabe.
