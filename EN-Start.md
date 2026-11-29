> Automatisch aus [`docs/en/README.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/en/README.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Documentation: English

German version: [docs/de](DE-Start). The files in `docs/` are the source. This directory sorts them by audience and topic and holds the pages that did not exist before (architecture, flows, glossary). Most older documents are still German and sit directly under `docs/`; they will be renamed and moved here later. Links to them are marked (German).

## Start by audience

| I am ... | I want to ... | Start |
|---|---|---|
| A listener | use the app | [README, For listeners](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md#for-listeners), [Accessibility](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md) |
| The operator (LineFM Studios) | set up accounts, approve, ship | [Setup](Doku-EINRICHTUNG) (German), [Release checklist](Doku-FREIGABE-CHECKLISTE) (German), [Build and run](Doku-BAUEN-UND-STARTEN) (German) |
| A developer or admin | build, test, extend, host | [Development](Doku-ENTWICKLUNG) (German), [Architecture](EN-architecture), [Hosting](Doku-hosting-uebersicht) (German) |
| Press, partner station, auditor | state, privacy, verifiability | [Consent data flow](EN-consent-data-flow), [Verify a release](Doku-RELEASE-VERIFIZIEREN) (German), [Standards and compliance](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md#standards-and-compliance) |

## Structure

```mermaid
flowchart LR
    R[README] --> N[Users]
    R --> B[Operators]
    R --> E[Development]
    R --> P[Auditors]
    B --> BO[Operations]
    E --> SI[Security]
    P --> RE[Legal]
    E --> RF[Reference]
    E --> ADR[Decisions]
    N --> FAQ[Glossary]
```

| Module | Content | Documents |
|---|---|---|
| Users | Features, accessibility | [README](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md), [ACCESSIBILITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md), [Accessibility statement](Doku-BARRIEREFREIHEIT) (German) |
| Operators | Accounts, configuration, build, stores, approval | [Setup](Doku-EINRICHTUNG), [Configuration](Doku-KONFIGURATION), [Manage stations](Doku-SENDER-VERWALTEN), [Build and run](Doku-BAUEN-UND-STARTEN), [Store pipelines](Doku-stores-pipelines), [Secrets](Doku-secrets) (all German) |
| Development | Structure, tests, platforms | [Development](Doku-ENTWICKLUNG), [Architecture](EN-architecture), [Performance](Doku-PERFORMANCE), [Device tests](Doku-GERAETETESTS) |
| Operations | Hosting, monitoring, emergencies | [Hosting](Doku-hosting-uebersicht), [CI and releases](Doku-CI#english), [Telemetry](Doku-telemetry) (German) |
| Security | Verifying releases | [Verify a release](Doku-RELEASE-VERIFIZIEREN) (German), [Desktop updater](EN-desktop-updater), [SECURITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SECURITY.md) |
| Legal | Privacy, licenses, store disclosures | [Record of processing](Doku-VERARBEITUNGSVERZEICHNIS), [Store privacy disclosures](Doku-STORE-DATENSCHUTZANGABEN), [Third-party licenses](Doku-LIZENZEN-DRITTE), [Material for the lawyer](Doku-ANWALT-UNTERLAGEN) (all German) |
| Reference | Store policies, competition | [Store policies](Doku-STORE-POLICIES) (English), [Store texts](Doku-STORE-TEXTE), [Competition](Doku-WETTBEWERB) (German) |
| Decisions | ADRs | [Index](ADR-Start) (German) |
| New in this directory | Flows and terms | [Architecture](EN-architecture), [Consent data flow](EN-consent-data-flow), [Release flow](EN-release-flow), [Glossary](EN-glossary) |

Operations documents (runbook, incident, threat model) live in `docs/betrieb/` and are filed in a separate step. What is still missing is listed in the [inventory](EN-inventory).
