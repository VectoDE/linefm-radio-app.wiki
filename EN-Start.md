> Automatisch aus [`docs/en/README.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/en/README.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Documentation: English

German version: [docs/de](DE-Start). The files in `docs/` are the source. This directory sorts them by audience and topic and holds the pages that did not exist before (architecture, flows, glossary). Most older documents are still German and sit directly under `docs/`; they will be renamed and moved here later. Links to them are marked (German).

## Start by audience

| I am ... | I want to ... | Start |
|---|---|---|
| A listener | use the app | [README, For listeners](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md#for-listeners), [Accessibility](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md) |
| The operator (LineFM Studios) | set up accounts, approve, ship | [Setup](Doku-SETUP) (German), [Release checklist](Doku-RELEASE-CHECKLIST) (German), [Build and run](Doku-BUILD-AND-RUN) (German) |
| A developer or admin | build, test, extend, host | [Development](Doku-DEVELOPMENT) (German), [Architecture](EN-architecture), [Hosting](Doku-hosting-overview) (German) |
| Press, partner station, auditor | state, privacy, verifiability | [Consent data flow](EN-consent-data-flow), [Verify a release](Doku-RELEASE-VERIFICATION) (German), [Standards and compliance](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md#standards-and-compliance) |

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
| Users | Features, accessibility | [README](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md), [ACCESSIBILITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md), [Accessibility statement](Doku-ACCESSIBILITY) (German) |
| Operators | Accounts, configuration, build, stores, approval | [Setup](Doku-SETUP), [Configuration](Doku-CONFIGURATION), [Manage stations](Doku-MANAGING-STATIONS), [Build and run](Doku-BUILD-AND-RUN), [Store pipelines](Doku-stores-pipelines), [Secrets](Doku-secrets) (all German) |
| Development | Structure, tests, platforms | [Development](Doku-DEVELOPMENT), [Architecture](EN-architecture), [Performance](Doku-PERFORMANCE), [Device tests](Doku-DEVICE-TESTS) |
| Operations | Hosting, monitoring, emergencies | [Hosting](Doku-hosting-overview), [CI and releases](Doku-CI#english), [Telemetry](Doku-telemetry) (German) |
| Security | Verifying releases | [Verify a release](Doku-RELEASE-VERIFICATION) (German), [Desktop updater](EN-desktop-updater), [SECURITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SECURITY.md) |
| Legal | Privacy, licenses, store disclosures | [Record of processing](Doku-RECORDS-OF-PROCESSING), [Store privacy disclosures](Doku-STORE-PRIVACY-DISCLOSURES), [Third-party licenses](Doku-THIRD-PARTY-LICENSES), [Material for the lawyer](Doku-LAWYER-BRIEFING) (all German) |
| Reference | Store policies, competition | [Store policies](Doku-STORE-POLICIES) (English), [Store texts](Doku-STORE-LISTINGS), [Competition](Doku-COMPETITORS) (German) |
| Decisions | ADRs | [Index](ADR-Start) (German) |
| New in this directory | Flows and terms | [Architecture](EN-architecture), [Consent data flow](EN-consent-data-flow), [Configuration: Trustpilot](EN-configuration), [Release flow](EN-release-flow), [Web share images](EN-web-images), [Glossary](EN-glossary), [Screenshot mode](EN-screenshot-mode), [Stable playback and alarm](EN-audio-stability), [Android TV](EN-android-tv) |

Operations documents (runbook, incident, threat model) live in `docs/operations/` and are filed in a separate step. What is still missing is listed in the [inventory](EN-inventory).
