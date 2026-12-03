> Automatisch aus [`docs/de/README.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/de/README.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Dokumentation: Deutsch

Englische Fassung: [docs/en](EN-Start). Die Dateien in `docs/` sind die Quelle. Dieses Verzeichnis ordnet sie nach Zielgruppe und Thema und enthält die Seiten, die es noch nicht gab (Architektur, Abläufe, Glossar). Ältere Dokumente liegen noch direkt unter `docs/` und ziehen später hierher um.

## Einstieg nach Zielgruppe

| Ich bin ... | Ich will ... | Start |
|---|---|---|
| Hörerin oder Hörer | die App nutzen | [README, Für Hörer](https://github.com/VectoDE/linefm-radio-app/blob/main/README.md#für-hörer), [FAQ](DE-faq), [Plattformen](DE-platforms), [Barrierefreiheit](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md) |
| Betreiber (LineFM Studios) | Konten einrichten, freigeben, ausliefern | [Betreiber-Strecke](DE-operator-path), [Repository-Einstellungen](DE-repo-settings), [Einrichtung](Doku-SETUP), [Freigabe-Checkliste](Doku-RELEASE-CHECKLIST), [Bauen und Starten](Doku-BUILD-AND-RUN) |
| Entwickler oder Admin | bauen, testen, erweitern, hosten | [Konfigurationsreferenz](DE-config-reference), [Entwicklung](Doku-DEVELOPMENT), [Architektur](DE-architecture), [Hosting](Doku-hosting-overview) |
| Presse, Partnersender, Prüfer | Stand, Datenschutz, Prüfbarkeit | [Datenfluss der Einwilligung](DE-consent-data-flow), [Release prüfen](Doku-RELEASE-VERIFICATION), [Standards und Konformität](https://github.com/VectoDE/linefm-radio-app/blob/main/README.md#standards-und-konformität) |

## Gliederung

```mermaid
flowchart LR
    R[README] --> N[Nutzer]
    R --> B[Betreiber]
    R --> E[Entwicklung]
    R --> P[Prüfer]
    B --> BO[Betrieb]
    E --> SI[Sicherheit]
    P --> RE[Recht]
    E --> RF[Referenz]
    E --> ADR[Entscheidungen]
    N --> FAQ[Glossar]
```

| Modul | Inhalt | Dokumente |
|---|---|---|
| Nutzer | Funktionen, Barrierefreiheit | [README](https://github.com/VectoDE/linefm-radio-app/blob/main/README.md), [ACCESSIBILITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md), [Barrierefreiheit](Doku-ACCESSIBILITY) |
| Betreiber | Konten, Konfiguration, Bauen, Stores, Freigabe | [Einrichtung](Doku-SETUP), [Konfiguration](Doku-CONFIGURATION), [Sender verwalten](Doku-MANAGING-STATIONS), [Bauen und Starten](Doku-BUILD-AND-RUN), [Store-Pipelines](Doku-stores-pipelines), [Secrets](Doku-secrets) |
| Entwicklung | Aufbau, Tests, Plattformen | [Entwicklung](Doku-DEVELOPMENT), [Architektur](DE-architecture), [Performance](Doku-PERFORMANCE), [Gerätetests](Doku-DEVICE-TESTS) |
| Betrieb | Hosting, Überwachung, Notfall | [Hosting](Doku-hosting-overview), [CI und Releases](Doku-CI), [Telemetrie](Doku-telemetry) |
| Sicherheit | Prüfung von Releases | [Release prüfen](Doku-RELEASE-VERIFICATION), [Desktop-Updater](DE-desktop-updater), [SECURITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SECURITY.md) |
| Recht | Datenschutz, Lizenzen, Store-Angaben | [Verarbeitungsverzeichnis](Doku-RECORDS-OF-PROCESSING), [Store-Datenschutzangaben](Doku-STORE-PRIVACY-DISCLOSURES), [Lizenzen Dritter](Doku-THIRD-PARTY-LICENSES), [Unterlagen für den Anwalt](Doku-LAWYER-BRIEFING) |
| Referenz | Store-Richtlinien, Wettbewerb | [Store-Richtlinien](Doku-STORE-POLICIES.de), [Store-Texte](Doku-STORE-LISTINGS), [Wettbewerb](Doku-COMPETITORS) |
| Entscheidungen | ADRs | [Übersicht](ADR-Start) |
| Hilfe | Fragen und Plattformen | [FAQ](DE-faq), [Plattformen](DE-platforms), [Konfigurationsreferenz](DE-config-reference) |
| Neu in diesem Verzeichnis | Abläufe und Begriffe | [Architektur](DE-architecture), [Datenfluss der Einwilligung](DE-consent-data-flow), [Release-Fluss](DE-release-flow), [Vorschaubilder der Webseiten](DE-web-images), [Glossar](DE-glossary), [Screenshot-Modus](DE-screenshot-mode), [Wiedergabe-Oberflächen](DE-playback-surfaces), [Screenshots](DE-screenshots), [Webqualität](DE-web-quality), [Stabile Wiedergabe und Wecker](DE-audio-stability), [Android TV](DE-android-tv) |

Betriebsdokumente (Runbook, Vorfall, Bedrohungsmodell) liegen unter `docs/operations/` und werden in einem eigenen Schritt eingeordnet. Was noch fehlt, steht in der [Bestandsaufnahme](DE-inventory).
