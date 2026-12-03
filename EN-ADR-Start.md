> Automatisch aus [`docs/en/adr/README.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/en/adr/README.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Architecture decisions (ADR)

German original: [README.md](ADR-Start).

Each file records one decision that shapes the app or its operation: context, decision, consequences, rejected alternatives. The decisions come from the owner and from the planning of 18 and 19.11.2026. A file is not rewritten when the situation changes. Instead, a new file is added, and the old one gets the status "superseded by ADR NNNN".

For a new decision: take the next number, name the file `NNNN-short-title.md`, use the same sections, and add it here.

| No. | Decision |
|---|---|
| 0001 | [No backend, no accounts](EN-ADR-0001-no-backend-no-accounts) |
| 0002 | [laut.fm WebSocket off, track updates by polling](EN-ADR-0002-laut-fm-websocket-off-polling) |
| 0003 | [Station list fixed in code](EN-ADR-0003-station-list-fixed-in-code) (superseded by 0008) |
| 0004 | [Two languages, German and English](EN-ADR-0004-two-languages-de-en) |
| 0005 | [Proprietary licence with public code](EN-ADR-0005-proprietary-licence-with-public-code) |
| 0006 | [Swappable telemetry, only with consent](EN-ADR-0006-swappable-telemetry-with-consent) |
| 0007 | [Audio with just_audio and audio_service, media_kit on the desktop](EN-ADR-0007-audio-just-audio-audio-service-media-kit) |
| 0008 | [Station list as a config file with reloading](EN-ADR-0008-station-list-as-config-file) (supersedes 0003) |
| 0009 | [Updater not in store builds](EN-ADR-0009-updater-not-in-store-builds) |
