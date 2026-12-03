> Automatisch aus [`docs/en/README.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/en/README.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Documentation: English

German version: [docs/de](DE-Start). The files in `docs/` are the source. This directory sorts them by audience and topic and holds the pages that did not exist before (architecture, flows, glossary). The operator, build and development guides have English versions here.

## Start by audience

| I am ... | I want to ... | Start |
|---|---|---|
| A listener | use the app | [README, For listeners](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md#for-listeners), [FAQ](EN-faq), [Platforms](EN-platforms), [Accessibility](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md) |
| The operator (LineFM Studios) | set up accounts, approve, ship | [Operator path](EN-operator-path), [Repository settings](EN-repo-settings), [Setup](EN-setup-guide), [Release checklist](EN-release-checklist), [Build and run](EN-build-and-run), [Configuration reference](EN-config-reference), [config folder](EN-config-folder) |
| A developer or admin | build, test, extend, host | [Development](EN-development), [Architecture](EN-architecture), [Hosting](EN-hosting-overview) |
| Press, partner station, auditor | state, privacy, verifiability | [Consent data flow](EN-consent-data-flow), [Verify a release](EN-release-verification), [Standards and compliance](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md#standards-and-compliance) |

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
| Users | Features, accessibility | [README](https://github.com/VectoDE/linefm-radio-app/blob/main/README.en.md), [ACCESSIBILITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md), [Accessibility statement](EN-accessibility) |
| Operators | Accounts, configuration, build, stores, approval | [Setup](EN-setup-guide), [Configuration](EN-configuration), [Manage stations](EN-managing-stations), [Build and run](EN-build-and-run), [Store pipelines](EN-stores-pipelines), [Secrets](EN-secrets), [Configuration reference](EN-config-reference), [config folder](EN-config-folder) |
| Development | Structure, tests, platforms | [Development](EN-development), [Architecture](EN-architecture), [Performance](EN-performance), [Device tests](EN-device-tests) |
| Operations | Hosting, monitoring, emergencies | [Hosting](EN-hosting-overview) ([Cloudflare](EN-hosting-cloudflare), [nginx](EN-hosting-nginx), [Traefik](EN-hosting-traefik), [Plesk](EN-hosting-plesk)), [Runbook](EN-runbook), [Incident handling](EN-incident), [CI and releases](EN-ci), [Telemetry](EN-telemetry) |
| Security | Verifying releases | [Verify a release](EN-release-verification), [Desktop updater](EN-desktop-updater), [Threat model](EN-threat-model), [SECURITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SECURITY.md) |
| Legal | Privacy, licenses, store disclosures | [Record of processing](EN-records-of-processing), [Store privacy disclosures](EN-store-privacy-disclosures), [Third-party licenses](EN-third-party-licenses), [Material for the lawyer](EN-lawyer-briefing) |
| Reference | Store policies, competition | [Store policies](Doku-STORE-POLICIES) (English), [Store texts](EN-store-listings), [Competition](EN-competitors), [Flathub domain verification](EN-flathub-domain-verification) |
| Decisions | ADRs | [Index](EN-ADR-Start) |
| Help | Questions and platforms | [FAQ](EN-faq), [Platforms](EN-platforms) |
| New in this directory | Flows and terms | [Architecture](EN-architecture), [Consent data flow](EN-consent-data-flow), [Operator path](EN-operator-path), [Setup guide introduction](EN-setup-guide), [Build and run: macOS](EN-build-and-run), [Configuration: Trustpilot](EN-configuration), [Release flow](EN-release-flow), [Web share images](EN-web-images), [Glossary](EN-glossary), [Screenshot mode](EN-screenshot-mode), [Playback surfaces](EN-playback-surfaces), [Screenshots](EN-screenshots), [Web quality](EN-web-quality), [Stable playback and alarm](EN-audio-stability), [Android TV](EN-android-tv) |

The German originals of the runbook, incident handling and threat model live in `docs/operations/`. What is still missing is listed in the [inventory](EN-inventory).
