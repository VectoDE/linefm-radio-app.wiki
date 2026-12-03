> Automatisch aus [`docs/de/faq.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/de/faq.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Häufige Fragen

Kurze Antworten auf die Fragen, die am häufigsten kommen. Die Details stehen jeweils in der verlinkten Anleitung. English: [FAQ](EN-faq).

## Für Hörerinnen und Hörer

### Was ist LINEFM Radio?

Eine App zum Live-Hören der LINEFM-Sender: LineFM +MAIN, +RAP, +GAMING, +LOFI, dazu Radio3FM und FobFM. Die Sender laufen über laut.fm, eine öffentliche Radio-Plattform. Mehr in der [README](https://github.com/VectoDE/linefm-radio-app/blob/main/README.md#für-hörer).

### Auf welchen Geräten läuft die App?

Android, Windows, macOS, Linux und im Browser. iOS ist im Code vorbereitet, aber nicht veröffentlicht. Die ganze Übersicht steht unter [Plattformen](DE-platforms).

### Kostet die App etwas, brauche ich ein Konto?

Die App ist kostenlos und braucht kein Konto. Es gibt keinen eigenen Server, der Daten über dich speichert ([ADR 0001](ADR-0001-no-backend-no-accounts)).

### Wo finde ich die App im Store?

Noch in keinem. Bis zum Start gibt es nach jeder Änderung eine Testversion zum Herunterladen unter [Releases](https://github.com/VectoDE/linefm-radio-app/releases). Welche Datei zu welchem Gerät passt, steht in [Bauen und Starten](Doku-BUILD-AND-RUN).

### Was passiert mit meinen Daten?

Favoriten, Verlauf und Einstellungen bleiben auf deinem Gerät. Ohne eingeschaltete Statistik spricht die App nur mit laut.fm (API und Streams), mit Apple (sucht das Albumcover zum laufenden Titel, abschaltbar) und mit cdn.linefm.de (Sender-Logos). Der Ablauf ist in [Datenfluss der Einwilligung](DE-consent-data-flow) beschrieben.

### Sammelt die App Statistik oder Absturzberichte?

Nur, wenn LINEFM das in der App einschaltet, und dann erst nach deiner Zustimmung. Ein Widerruf stoppt beides. In der Web-Version kann zusätzlich Google Analytics dazukommen, ebenfalls nur nach eigener Zustimmung. Details: [Telemetrie](Doku-telemetry).

### Welche Sprachen gibt es?

Deutsch und Englisch. Steht dein Gerät auf einer anderen Sprache, zeigt die App Englisch. Die Sprache lässt sich in den Einstellungen festlegen. Warum es bei zwei Sprachen bleibt, steht in der [README](https://github.com/VectoDE/linefm-radio-app/blob/main/README.md#sprachen).

### Kann ich die App mit Screenreader oder Tastatur bedienen?

Die App lässt sich mit der Tastatur bedienen, und die Bedienelemente haben Beschriftungen für Screenreader. Ein Test mit echten Screenreadern steht noch aus. Was geht und was fehlt: [Barrierefreiheit](https://github.com/VectoDE/linefm-radio-app/blob/main/.github/ACCESSIBILITY.md).

### Wie prüfe ich, ob ein Download echt ist?

Jede Datei ist digital unterschrieben, und zu jeder gibt es eine Prüfsumme, mit der du feststellst, ob sie unverändert ist. Wie das geht, steht in [Release-Dateien prüfen](Doku-RELEASE-VERIFICATION).

### Warum warnt macOS beim Öffnen?

Die Mac-Datei (DMG) ist nicht bei Apple registriert, deshalb warnt macOS. Wie du es trotzdem öffnest, steht in der [Öffnen-Anleitung](https://github.com/VectoDE/linefm-radio-app/blob/main/packaging/macos/README.txt).

### Aktualisiert sich die App am Computer selbst?

Ab Werk nicht. Die Downloads von GitHub enthalten eine Update-Funktion, die ausgeschaltet ist. Ist sie an, fragt sie vor dem Herunterladen und vor der Installation nach und prüft vorher, ob die Datei echt ist. Versionen aus einem Store aktualisiert der Store. Details: [Desktop-Updater](DE-desktop-updater).

## Für Betreiber

### Was muss ich vor dem Start erledigen?

Konten einrichten und schriftlich freigeben. Programmieren musst du nichts. Die Schritte stehen in der [Betreiber-Strecke](DE-operator-path), in der [Einrichtung](Doku-SETUP) und in der [Freigabe-Checkliste](Doku-RELEASE-CHECKLIST).

### Wie ändere ich die Senderliste?

In `config/stations.yaml`. Neue Sender, Reihenfolge, Farbe und Ausblenden erklärt [Sender verwalten](Doku-MANAGING-STATIONS). Mit `STATIONS_URL` lädt die App die Liste beim Start zusätzlich von einer festen https-Adresse nach, siehe [Konfigurationsreferenz](DE-config-reference#appyaml).

### Wie schalte ich Trustpilot ein?

Lege `config/trustpilot.yaml` mit `profileUrl` an. Mit `businessUnitId` und `templateId` kommt in der Web-Version das Widget dazu, mit eigener Einwilligung. Ohne Datei zeigt nichts Trustpilot. Details: [Konfiguration, Trustpilot](Doku-CONFIGURATION#trustpilot).

### Wie schalte ich Statistik und Absturzberichte ein?

Über `UMAMI_URL`, `UMAMI_WEBSITE_ID` und `SENTRY_DSN` in `config/app.yaml` oder in den Variablen der automatischen Builds auf GitHub (CI). Alle Schlüssel stehen in der [Konfigurationsreferenz](DE-config-reference#appyaml), den Betrieb beschreibt [Telemetrie](Doku-telemetry).

### Darf ich Passwörter in die Konfiguration schreiben?

Nein. Alle Werte landen lesbar in der fertigen App. Trag dort nur öffentliche Kennungen ein. Wo Secrets hingehören, steht in [Secrets](Doku-secrets).

### Wie veröffentliche ich in den Stores?

Über automatische Abläufe auf GitHub für Google Play, Microsoft Store und Snap Store, dazu eine Vorbereitung für Flathub. Sie laufen erst, wenn die Zugangsdaten der Store-Konten als Secrets hinterlegt sind. Reihenfolge und Grenzen: [Store-Pipelines](Doku-stores-pipelines).

### Wo hoste ich die Web-Version?

Anleitungen für nginx, Traefik, Cloudflare Pages, Netlify, Vercel, GitHub Pages und Plesk stehen im [Hosting-Überblick](Doku-hosting-overview).

## Für Entwicklerinnen und Entwickler

### Was brauche ich zum Bauen?

Flutter 3.50 und Git, für Android zusätzlich Android Studio, für Windows Visual Studio mit C++ und Rust. Der Einstieg steht in [Entwicklung](Doku-DEVELOPMENT), die Wege je Plattform in [Bauen und Starten](Doku-BUILD-AND-RUN).

### Startet die App ohne Konfiguration?

Ja. Fehlt eine echte Datei in `config/`, gelten die Standardwerte, Statistik und Zusatzfunktionen bleiben aus. Prüfen kannst du die Dateien mit `dart run tool/check_config.dart`. Alle Schlüssel: [Konfigurationsreferenz](DE-config-reference).

### Was muss vor einem Änderungsvorschlag grün sein?

`dart format .`, `flutter analyze --fatal-infos` und `flutter test`. Was die CI darüber hinaus prüft, steht in [CI und Releases](Doku-CI).

## Hilfe

### Wo stelle ich Fragen oder melde Fehler?

Fragen in den [Discussions](https://github.com/VectoDE/linefm-radio-app/discussions), Fehler und Ideen als Ticket (Reiter „Issues“). Sicherheitslücken bitte nicht öffentlich, sondern wie in [SECURITY.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SECURITY.md) beschrieben. Fragen zum Programm oder zur Musik gehen an LINEFM selbst. Alles Weitere: [SUPPORT.md](https://github.com/VectoDE/linefm-radio-app/blob/main/SUPPORT.md).
