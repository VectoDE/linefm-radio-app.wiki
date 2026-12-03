> Automatisch aus [`docs/en/operator-path.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/en/operator-path.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Operator path: from the first account to live operation

This page walks LineFM Studios as operator through everything between "nothing set up" and "runs day to day", in the right order. For each step it links to the detailed guide.

German version: [operator-path.md](DE-operator-path)

```mermaid
flowchart LR
    A[1 Requirements and accounts] --> B[2 Configuration]
    B --> C[3 Build]
    C --> D[4 Stores and web]
    D --> E[5 Releases and updater]
    E --> F[6 Live operation]
    F --> G[7 Emergency]
    G -.-> F
```

## 1. Requirements and accounts

What you need before anything is built: a GitHub account with access to the repository, accounts for the stores you want to serve, a domain with DNS access, and the legal texts.

| Task | Guide |
|---|---|
| Order, costs and accounts at a glance | [Setup guide introduction](EN-setup-guide), [order](EN-setup-guide#order-at-a-glance) and [costs](EN-setup-guide#overview-what-does-it-cost) |
| Accounts and preparation | [Setup, 1. Preparation](EN-setup-guide#1-preparation) |
| Store contracts and confirmations | [Setup, 2. Contracts](EN-setup-guide#2-contracts-and-confirmations) |
| Imprint, privacy policy, mandatory information | [Setup, 3. Legal texts](EN-setup-guide#3-legal-texts-and-mandatory-details) |
| Domain, DNS, HTTPS | [Setup, 4. Domain](EN-setup-guide#4-domain-dns-https-cdn-mail-dns) |

This is operator work that nobody can do for you (accounts, contracts, payment details). All secrets and variables in one table: [Secrets](EN-secrets).

## 2. Configuration

Everything that adapts the app to your project lives in `config/`: station list, operator data, telemetry, updater, Trustpilot. Copy an example file, drop `.example` from the name, fill it in. If a file is missing, the feature is off.

| Task | Guide |
|---|---|
| All files and keys | [Configuration](EN-configuration), [Trustpilot switch](EN-configuration), [config/README.md](EN-config-folder) |
| Add, change or remove stations | [Manage stations](EN-managing-stations) |
| Statistics and crash reports | [Telemetry](EN-telemetry), [Consent data flow](EN-consent-data-flow) |

Check with `dart run tool/check_config.dart`. CI does the same on every change.

## 3. Build

GitHub builds every platform for you, with nothing to install. If you prefer to build locally, the same guide covers that.

| Task | Guide |
|---|---|
| Build in GitHub Actions, no installation | [Build and run, part A](EN-build-and-run#part-a-let-github-build-it-no-installation) |
| Build locally | [Build and run, part B](EN-build-and-run#part-b-build-locally-yourself) |
| macOS first launch | [Build and run: macOS](EN-build-and-run) |
| What the workflows do | [CI and releases](EN-ci) |

## 4. Stores and web

| Target | Guide |
|---|---|
| Web hosting and automatic roll-out | [Setup, 5. Web hosting](EN-setup-guide#5-web-hosting-and-automatic-rollout) and [Hosting overview](EN-hosting-overview) |
| Google Play | [Setup, 6. Google Play](EN-setup-guide#6-google-play-android) |
| Microsoft Store | [Setup, 7. Partner Center](EN-setup-guide#7-microsoft-partner-center-windows-store) |
| Flathub and Snap Store | [Setup, 8. Linux](EN-setup-guide#8-linux-flathub-and-snap-store) |
| Apple (later) | [Setup, 15. Apple](EN-setup-guide#15-apple-later-apple-round) |
| Privacy disclosures per store | [Store privacy disclosures](EN-store-privacy-disclosures) |
| Store texts, images, screenshots | [Store texts](EN-store-listings) |
| Which workflow delivers where | [Store and deploy pipelines](EN-stores-pipelines) |
| Store policies | [Store policies](Doku-STORE-POLICIES) |

## 5. Releases and updater

A release comes from the version in the changelog, not by hand. `release.yml` builds, signs and checks all packages and attaches them to the GitHub release. Pre-releases go to no store.

| Task | Guide |
|---|---|
| Approval before publishing | [Release checklist](EN-release-checklist) |
| From change to release | [Release flow](EN-release-flow) |
| Verify signatures and checksums | [Verify a release](EN-release-verification) |
| Automatic updates of the desktop app | [Desktop updater](EN-desktop-updater) |

The updater is only active in direct downloads with an installer, only with a verified Ed25519 signature, and can be switched off in the settings. Store builds do not contain it.

## 6. Live operation and monitoring

| Task | Guide |
|---|---|
| What runs where, deploy, rollback | [Runbook](EN-runbook) |
| Uptime monitoring | [Runbook, monitoring](EN-runbook#monitoring-uptime-monitor) |
| Recurring tasks (monthly, quarterly) | [Runbook, recurring](EN-runbook#recurring-tasks) |
| Reading statistics and crash reports | [Telemetry](EN-telemetry) |
| Search Console, GA4, GTM | [Setup, 10. Search Console](EN-setup-guide#10-search-console-ga4-and-gtm) |
| Support and upkeep | [Setup, 20. Support](EN-setup-guide#20-support-and-maintenance) |

## 7. Emergency

| Situation | Guide |
|---|---|
| Outage or incident | [Incidents](EN-incident) |
| Report or handle a vulnerability | [SECURITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SECURITY.md) |
| Roll back a faulty version | [Runbook, rollback](EN-runbook#rollback) |
| Threats and countermeasures | [Threat model](EN-threat-model) |

A published app version cannot be withdrawn from a store. You publish a new, higher version with the old state, or stop the staged rollout.
