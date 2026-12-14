# Projektstruktur und Abhängigkeiten

Status: Proposed, siehe ADR-01/17/21/22. Namen und Projektgrenzen sind ein Vorschlag, kein bereits angelegter Code.

```text
InboxCleanup/
  AGENTS.md
  README.md
  docs/
    ARCHITECTURE.md
    DECISIONS.md
    PROJECT_STRUCTURE.md
    AI_PIPELINE.md
    DATA_AND_SECURITY.md
    UI_AND_ROADMAP.md
  InboxCleanup.sln (Format offen)
  src/
    InboxCleanup.Domain/
    InboxCleanup.Application/
    InboxCleanup.Infrastructure/
    InboxCleanup.AI.Abstractions/
    InboxCleanup.AI.Routing/
    InboxCleanup.AI.Providers.OpenAI/
    InboxCleanup.AI.Providers.Ollama/
    InboxCleanup.Workflows/
    InboxCleanup.Api/
    InboxCleanup.Worker/
    InboxCleanup.Web/
    InboxCleanup.Mcp/ (später)
  tests/
    InboxCleanup.UnitTests/
    InboxCleanup.IntegrationTests/
    InboxCleanup.AI.EvaluationTests/
    InboxCleanup.ArchitectureTests/
    web-e2e/
  prompts/
  evaluations/ (nur synthetische/anonymisierte Daten)
  docker-compose.yml
  .env.example (nur Platzhalter)
```

| Modul | Aufgabe / zulässige Abhängigkeit |
|---|---|
| Domain | Entitäten, Value Objects, Invarianten; keine Infrastruktur/SDKs |
| Application | Use Cases und Ports; Domain und AI.Abstractions |
| Infrastructure | EF Core, PostgreSQL, IMAP, Jobs, Storage; implementiert Application-Ports |
| AI.Abstractions | Task-/Ergebnisverträge, Capabilities, Provider- und Embedding-Ports |
| AI.Routing | Policy, Budget, Auswahl, Validierung, Cache; kennt abstrakte Provider |
| AI.Providers.* | Konkrete Provideradapter, SDK- und Transportdetails; keine Fachlogik |
| Workflows | Orchestriert Use Cases und spezialisierte Processors; keine konkreten Provider |
| Api | HTTP/DI Composition Root, DTOs, Auth, Health |
| Worker | Job-Hosting; zunächst ggf. im API-Prozess, keine zweite fachliche Implementierung |
| Web | React/TS, ausschließlich API-Zugriff |
| Mcp | Spätere Fassade für Application-Use-Cases, keine direkte DB-Freigabe |

Keine zyklischen Projektreferenzen. Projekte sind keine zwingend getrennten Deployments. Falls die Projektanzahl für den MVP zu groß ist, können Modulgrenzen zunächst als Namespaces abgebildet werden; Entscheidung ADR-01.

## Laufzeit und Betrieb

Compose-Vorschlag: App (API + UI + Worker), PostgreSQL mit Volume, Ollama optional per Profil mit Modellvolume. Nur benötigte Ports veröffentlichen. DB-Migrationen kontrolliert ausführen; Healthcheck, Backup/Restore, Secrets außerhalb Git. GPU- und Host-Konfiguration offen.

## Entwicklungsworkflow

AGENTS.md bleibt maßgeblich. Vor Codeänderungen Abhängigkeiten prüfen, Restore/Build/Tests ausführen. Vorschlag: main als freigegebener Stand, feature-Branches/PRs; CI und Testframeworks in ADR-22 entscheiden. Dokumentationsänderungen benötigen keinen Anwendungsbuild.
