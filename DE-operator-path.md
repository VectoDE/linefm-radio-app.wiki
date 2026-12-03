> Automatisch aus [`docs/de/operator-path.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/de/operator-path.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Betreiber-Strecke: vom Konto bis zum Live-Betrieb

Diese Seite führt LineFM Studios als Betreiber in der richtigen Reihenfolge durch alles, was zwischen "nichts eingerichtet" und "läuft im Alltag" liegt. Zu jedem Schritt verweist sie auf die ausführliche Anleitung.

English version: [operator-path.md](EN-operator-path)

```mermaid
flowchart LR
    A[1 Voraussetzungen und Konten] --> B[2 Konfiguration]
    B --> C[3 Bauen]
    C --> D[4 Stores und Web]
    D --> E[5 Releases und Updater]
    E --> F[6 Live-Betrieb]
    F --> G[7 Notfall]
    G -.-> F
```

## 1. Voraussetzungen und Konten

Was du brauchst, bevor irgendetwas gebaut wird: ein GitHub-Zugang zum Repository, Zugänge zu den Stores, die du bedienen willst, eine Domain mit DNS-Zugriff und die Rechtstexte.

| Aufgabe | Anleitung |
|---|---|
| Reihenfolge, Kosten und Konten im Überblick | [Einrichtung, Reihenfolge im Überblick](Doku-SETUP#reihenfolge-im-überblick) und [Was kostet das](Doku-SETUP#übersicht-was-kostet-das) |
| Konten und Vorbereitung | [Einrichtung, 1. Vorbereitung](Doku-SETUP#1-vorbereitung) |
| Verträge und Bestätigungen der Stores | [Einrichtung, 2. Verträge](Doku-SETUP#2-verträge-und-bestätigungen) |
| Impressum, Datenschutzerklärung, Pflichtangaben | [Einrichtung, 3. Rechtstexte](Doku-SETUP#3-rechtstexte-und-pflichtangaben) |
| Domain, DNS, HTTPS | [Einrichtung, 4. Domain](Doku-SETUP#4-domain-dns-https-cdn-mail-dns) |

Das ist Betreiber-Arbeit, die niemand für dich übernehmen kann (Konten, Verträge, Zahlungsdaten). Alle Secrets und Variablen in einer Tabelle: [Secrets](Doku-secrets).

## 2. Konfiguration

Alles, was die App an dein Projekt anpasst, liegt in `config/`: Senderliste, Betreiberdaten, Telemetrie, Updater, Trustpilot. Eine Beispieldatei kopieren, `.example` aus dem Namen nehmen, ausfüllen. Fehlt eine Datei, ist die Funktion aus.

| Aufgabe | Anleitung |
|---|---|
| Alle Dateien und Schlüssel | [Konfiguration](Doku-CONFIGURATION) und [config/README.md](https://github.com/VectoDE/linefm-radio-app/blob/main/config/README.md) |
| Sender hinzufügen, ändern, entfernen | [Sender verwalten](Doku-MANAGING-STATIONS) |
| Statistik und Absturzberichte | [Telemetrie](Doku-telemetry) und [Datenfluss der Einwilligung](DE-consent-data-flow) |
| Trustpilot-Badge | [Konfiguration, Trustpilot](Doku-CONFIGURATION#trustpilot) |

Prüfen: `dart run tool/check_config.dart`. Die CI macht dasselbe bei jeder Änderung.

## 3. Bauen

GitHub baut alle Plattformen für dich, ohne dass du etwas installieren musst. Wer lokal bauen will, findet in derselben Anleitung auch diesen Weg.

| Aufgabe | Anleitung |
|---|---|
| Bauen in GitHub Actions, ohne Installation | [Bauen und Starten, Teil A](Doku-BUILD-AND-RUN#teil-a-bauen-lassen-auf-github-ohne-installation) |
| Lokal selbst bauen | [Bauen und Starten, Teil B](Doku-BUILD-AND-RUN#teil-b-lokal-selbst-bauen) |
| Wenn etwas schiefgeht | [Bauen und Starten, Wenn etwas schiefgeht](Doku-BUILD-AND-RUN#wenn-etwas-schiefgeht) |
| Welche Workflows es gibt | [CI und Releases](Doku-CI) |

## 4. Stores und Web

| Ziel | Anleitung |
|---|---|
| Web-Hosting und automatisches Ausrollen | [Einrichtung, 5. Web-Hosting](Doku-SETUP#5-web-hosting-und-automatisches-ausrollen) und [Hosting-Übersicht](Doku-hosting-overview) |
| Google Play | [Einrichtung, 6. Google Play](Doku-SETUP#6-google-play-android) |
| Microsoft Store | [Einrichtung, 7. Partner Center](Doku-SETUP#7-microsoft-partner-center-windows-store) |
| Flathub und Snap Store | [Einrichtung, 8. Linux](Doku-SETUP#8-linux-flathub-und-snap-store) |
| Apple (später) | [Einrichtung, 15. Apple](Doku-SETUP#15-apple-später-apple-runde) |
| Datenschutzangaben je Store | [Einrichtung, 13. Datenschutzangaben](Doku-SETUP#13-datenschutzangaben-je-store) und [Store-Datenschutzangaben](Doku-STORE-PRIVACY-DISCLOSURES) |
| Store-Texte, Bilder, Screenshots | [Store-Texte](Doku-STORE-LISTINGS) |
| Welcher Workflow wohin liefert | [Store- und Deploy-Pipelines](Doku-stores-pipelines) |

## 5. Releases und Updater

Ein Release entsteht aus der Versionsnummer im Changelog, nicht von Hand. `release.yml` baut, signiert und prüft alle Pakete und legt sie am GitHub-Release ab. Vorabversionen gehen in keinen Store.

| Aufgabe | Anleitung |
|---|---|
| Freigabe vor dem Veröffentlichen | [Freigabe-Checkliste](Doku-RELEASE-CHECKLIST) |
| Ablauf von der Änderung bis zum Release | [Release-Ablauf](DE-release-flow) |
| Signaturen und Prüfsummen prüfen | [Release prüfen](Doku-RELEASE-VERIFICATION) und [Einrichtung, 12. Signierte Releases](Doku-SETUP#12-signierte-releases-und-sicherheits-scanner) |
| Automatische Updates der Desktop-Version | [Desktop-Updater](DE-desktop-updater) |

Der Updater ist nur in Direkt-Downloads mit Installer aktiv, nur mit geprüfter Ed25519-Signatur, und lässt sich in den Einstellungen abschalten. Store-Builds enthalten ihn nicht.

## 6. Live-Betrieb und Überwachung

| Aufgabe | Anleitung |
|---|---|
| Was läuft wo, Deploy, Rollback | [Betriebshandbuch](Operations-RUNBOOK) |
| Uptime-Überwachung | [Betriebshandbuch, Überwachung](Operations-RUNBOOK#überwachung-uptime-monitor) |
| Regelmäßige Aufgaben (monatlich, quartalsweise) | [Betriebshandbuch, Regelmäßig](Operations-RUNBOOK#regelmäßig) |
| Statistik und Fehlerberichte lesen | [Telemetrie](Doku-telemetry) |
| Search Console, GA4, GTM | [Einrichtung, 10. Search Console](Doku-SETUP#10-search-console-ga4-und-gtm) |
| Support und Pflege | [Einrichtung, 20. Support und Pflege](Doku-SETUP#20-support-und-pflege) |

## 7. Notfall

| Lage | Anleitung |
|---|---|
| Störung oder Ausfall | [Störungen und Vorfälle](Operations-INCIDENT) |
| Sicherheitslücke melden oder behandeln | [SECURITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SECURITY.md) |
| Fehlerhafte Version zurücknehmen | [Betriebshandbuch, Rollback](Operations-RUNBOOK#rollback) |
| Bedrohungen und Gegenmaßnahmen | [Bedrohungsmodell](Operations-THREAT-MODEL) |

Eine veröffentlichte App-Version lässt sich im Store nicht zurücknehmen. Du veröffentlichst eine neue, höhere Version mit dem alten Stand oder stoppst den gestaffelten Rollout.
