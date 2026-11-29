> Automatisch aus [`docs/adr/README.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/adr/README.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Architekturentscheidungen (ADR)

Jede Datei hält eine Entscheidung fest, die die App oder ihren Betrieb prägt: Kontext, Entscheidung, Folgen, verworfene Alternativen. Die Entscheidungen stammen vom Inhaber und aus der Planung vom 18. und 19.11.2026. Eine Datei wird nicht umgeschrieben, wenn sich die Lage ändert. Stattdessen kommt eine neue Datei dazu, die alte bekommt den Status "ersetzt durch ADR NNNN".

Neue Entscheidung: nächste Nummer, Dateiname `NNNN-kurztitel.md`, dieselben Abschnitte, hier eintragen.

| Nr. | Entscheidung |
|---|---|
| 0001 | [Kein Backend, keine Konten](ADR-0001-kein-backend-keine-konten) |
| 0002 | [laut.fm-WebSocket aus, Titel per Polling](ADR-0002-laut-fm-websocket-aus-polling) |
| 0003 | [Senderliste fest im Code](ADR-0003-senderliste-fest-im-code) (ersetzt durch 0008) |
| 0004 | [Zwei Sprachen, Deutsch und Englisch](ADR-0004-zwei-sprachen-de-en) |
| 0005 | [Proprietäre Lizenz bei öffentlichem Code](ADR-0005-proprietaere-lizenz-bei-oeffentlichem-code) |
| 0006 | [Telemetrie austauschbar und nur mit Einwilligung](ADR-0006-telemetrie-austauschbar-mit-einwilligung) |
| 0007 | [Audio mit just_audio und audio_service, media_kit auf dem Desktop](ADR-0007-audio-just-audio-audio-service-media-kit) |
| 0008 | [Senderliste als Konfigurationsdatei mit Nachladen](ADR-0008-senderliste-als-konfigurationsdatei) (ersetzt 0003) |
| 0009 | [Updater nicht in Store-Builds](ADR-0009-updater-nicht-in-store-builds) |
