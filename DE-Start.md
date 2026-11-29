> Automatisch aus [`docs/de/README.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/de/README.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Dokumentation: Deutsch

Englische Fassung: [docs/en](EN-Start). Die Dateien in `docs/` sind die Quelle. Dieses Verzeichnis ordnet sie nach Zielgruppe und Thema und enthält die Seiten, die es noch nicht gab (Architektur, Abläufe, Glossar). Ältere Dokumente liegen weiter direkt unter `docs/`; sie werden später umbenannt und hierher einsortiert.

## Einstieg nach Zielgruppe

| Ich bin ... | Ich will ... | Start |
|---|---|---|
| Hörerin oder Hörer | die App nutzen | [README, Für Hörer](https://github.com/VectoDE/linefm-radio-app/blob/main/README.md#für-hörer), [Barrierefreiheit](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md) |
| Betreiber (LineFM Studios) | Konten einrichten, freigeben, ausliefern | [Einrichtung](Doku-EINRICHTUNG), [Freigabe-Checkliste](Doku-FREIGABE-CHECKLISTE), [Bauen und Starten](Doku-BAUEN-UND-STARTEN) |
| Entwickler oder Admin | bauen, testen, erweitern, hosten | [Entwicklung](Doku-ENTWICKLUNG), [Architektur](DE-architektur), [Hosting](Doku-hosting-uebersicht) |
| Presse, Partnersender, Prüfer | Stand, Datenschutz, Prüfbarkeit | [Datenfluss der Einwilligung](DE-datenfluss-einwilligung), [Release prüfen](Doku-RELEASE-VERIFIZIEREN), [Standards und Konformität](https://github.com/VectoDE/linefm-radio-app/blob/main/README.md#standards-und-konformität) |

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
| Nutzer | Funktionen, Barrierefreiheit | [README](https://github.com/VectoDE/linefm-radio-app/blob/main/README.md), [ACCESSIBILITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md), [Barrierefreiheit](Doku-BARRIEREFREIHEIT) |
| Betreiber | Konten, Konfiguration, Bauen, Stores, Freigabe | [Einrichtung](Doku-EINRICHTUNG), [Konfiguration](Doku-KONFIGURATION), [Sender verwalten](Doku-SENDER-VERWALTEN), [Bauen und Starten](Doku-BAUEN-UND-STARTEN), [Store-Pipelines](Doku-stores-pipelines), [Secrets](Doku-secrets) |
| Entwicklung | Aufbau, Tests, Plattformen | [Entwicklung](Doku-ENTWICKLUNG), [Architektur](DE-architektur), [Performance](Doku-PERFORMANCE), [Gerätetests](Doku-GERAETETESTS) |
| Betrieb | Hosting, Überwachung, Notfall | [Hosting](Doku-hosting-uebersicht), [CI und Releases](Doku-CI), [Telemetrie](Doku-telemetry) |
| Sicherheit | Prüfung von Releases | [Release prüfen](Doku-RELEASE-VERIFIZIEREN), [Desktop-Updater](DE-desktop-updater), [SECURITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SECURITY.md) |
| Recht | Datenschutz, Lizenzen, Store-Angaben | [Verarbeitungsverzeichnis](Doku-VERARBEITUNGSVERZEICHNIS), [Store-Datenschutzangaben](Doku-STORE-DATENSCHUTZANGABEN), [Lizenzen Dritter](Doku-LIZENZEN-DRITTE), [Unterlagen für den Anwalt](Doku-ANWALT-UNTERLAGEN) |
| Referenz | Store-Richtlinien, Wettbewerb | [Store-Richtlinien](Doku-STORE-RICHTLINIEN), [Store-Texte](Doku-STORE-TEXTE), [Wettbewerb](Doku-WETTBEWERB) |
| Entscheidungen | ADRs | [Übersicht](ADR-Start) |
| Neu in diesem Verzeichnis | Abläufe und Begriffe | [Architektur](DE-architektur), [Datenfluss der Einwilligung](DE-datenfluss-einwilligung), [Release-Fluss](DE-release-fluss), [Glossar](DE-glossar) |

Betriebsdokumente (Runbook, Vorfall, Bedrohungsmodell) liegen unter `docs/betrieb/` und werden in einem eigenen Schritt eingeordnet. Was noch fehlt, steht in der [Bestandsaufnahme](DE-bestandsaufnahme).
