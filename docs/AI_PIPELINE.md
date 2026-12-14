# KI-Pipeline, Agenten und Routing

Status: Proposed; Entscheidungen ADR-06 bis 13, 16, 20, 23.

## Ausführung

IMAP Sync → persistenter Job → Normalisierung → bestätigte Regeln → lokaler strukturierter Processor → Validierung → bei Bedarf freigegebener stärkerer Provider oder Review → versioniertes Ergebnis → Vorgangsindex → Digest. Keine Remote-Mailänderung in dieser Pipeline.

| Task | Vorgeschlagene Rolle |
|---|---|
| Classification + Extraction | Kombinierter strukturierter Aufruf, wenn möglich |
| Action Detection | Evidenzbasierter Handlungsbedarf, Fristen; Eskalation bei Unsicherheit |
| Case Assignment | Header und Suchkandidaten, Modell nur für Zweifelsfälle |
| Case Analysis | Starkes Modell für komplexe Vorgänge, begrenzter Kontext |
| Taxonomy Discovery / Rule Discovery | Heavy lifting über Stichproben, Regeln nur nach Freigabe |
| Digest Generation | SQL zuerst, optionale sprachliche Verdichtung |
| Quality Assessment | Vergleich mit menschlich validierter Referenz |

Processor = strukturierter Input/Output; echter Agent erst bei eigenständiger Tool-Auswahl. Keine pauschale Multi-Agent-Diskussion je Nachricht.

## Provider-Vertrag

Konzeptionell IAiTaskExecutor.ExecuteAsync<TRequest,TResponse>(taskType, request, cancellationToken), Microsoft.Extensions.AI IChatClient als technische Abstraktion, separater Embedding-Port. Fachliche Taskdefinition enthält Prompt/Schema-Version, benötigte Capabilities und Datenklasse. Ergebnis enthält Daten, Evidenz, Provider/Modell, Validierungsstatus, Usage und Ausführungs-ID. Kein Provider-Typ im Domain-Modell.

Modellaliase local-fast, local-balanced, cloud-reasoning sind Beispiele, keine Modellwahl. Routing: Datenschutz → Fähigkeiten → Qualität → Verfügbarkeit → Budget. Keine Cloud-Eskalation ohne Freigabe. Fehler, fehlende Evidenz oder Schemaabweichung führen zu begrenztem Retry/Fallback oder Review; selbstberichtete Confidence ist kein kalibrierter Score.

## Kosten, Performance und Evaluation

- HTML/Signaturen/Zitate reduzieren, Original erhalten; keine Anhänge blind an Modelle senden.
- Cache über Input/Modell/Provider/Prompt/Schema/Regeln/Taxonomie/Kontextversion; manuelle Korrektur hat Vorrang.
- Begrenzte Parallelität je Provider und GPU; persistente Queue, idempotente Jobs, Backoff, Budgetreservierung bei parallelen Calls.
- AiExecution: Task, Provider/Modell, Laufzeit, Input/Output-Tokens (unbekannt falls nicht gemeldet), geschätzte Kosten, Fehler, Cache-Hit, Eskalationsgrund, ParentId.
- Benchmark: p50/p95, Durchsatz, Tokens/Mail, Cloud-Anteil, Korrekturrate, Recall/Precision für Handlungsbedarf, fälschlich unwichtig.
- Teacher-Student optional: starkes Modell erzeugt Vorschläge/Beispiele; menschlich bestätigte Labels als Referenz, getrennte Testmenge. Kein ungeprüftes automatisches Training oder Regelaktivieren.
- Kontext aus persistenten Vorgängen, Quellen und offenen Aufgaben; Zusammenfassungen regelmäßig gegen Quellen prüfbar. Kein unbeschränkt wachsender Agentenchat.

Konkrete Modelle, Hardware, Grenzwerte und Budget stehen in DECISIONS.md offen.
