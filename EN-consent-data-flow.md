> Automatisch aus [`docs/en/consent-data-flow.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/en/consent-data-flow.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Consent data flow

Statistics and crash reports are optional and active only with consent. Configuration and hosting: [Telemetry](Doku-telemetry) (German). Decision: [ADR 0006](ADR-0006-swappable-telemetry-with-consent) (German).

```mermaid
flowchart TD
    S([App start]) --> K{Telemetry set up in the configuration?}
    K -- no --> N1[No dialog, no services, no network call]
    K -- yes --> E{Consent given?}
    E -- no --> N2[Services stay off, errors only in the local log]
    E -- yes --> A[Services start: Umami, Sentry or GlitchTip, Firebase]
    A --> W{Withdrawn?}
    W -- yes --> X[Services stop, queue is emptied, SDK is shut down]
    W -- no --> A
    X --> N2
```

## What stays local

| Data | Where | Condition |
|---|---|---|
| Favorites, history, settings | device | only after the storage notice is confirmed |
| Chosen language, "Load artwork: off" | device | saved at once, even without confirmation (justified exceptions) |

## What is sent after consent

Events such as app start, screen views, playback with station and a rough listening time, favorites, sharing, export and stream errors. The IP address is always transmitted technically. The full list and the notes on the server log are in [Telemetry](Doku-telemetry) (German). On the web, Google Analytics can be added, with separate consent. The same holds for the Trustpilot reviews widget, but only when `config/trustpilot.yaml` names a profile and the widget IDs ([Configuration: Trustpilot](EN-configuration)); without that file nothing about Trustpilot is built or asked.
