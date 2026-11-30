> Automatisch aus [`docs/de/consent-data-flow.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/de/consent-data-flow.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Datenfluss der Einwilligung

Statistik und Absturzberichte sind optional und nur mit Einwilligung aktiv. Konfiguration und Hosting: [Telemetrie](Doku-telemetry). Entscheidung: [ADR 0006](ADR-0006-swappable-telemetry-with-consent).

```mermaid
flowchart TD
    S([App-Start]) --> K{Telemetrie in der Konfiguration eingerichtet?}
    K -- nein --> N1[Kein Dialog, keine Dienste, kein Netzwerkaufruf]
    K -- ja --> E{Einwilligung erteilt?}
    E -- nein --> N2[Dienste bleiben aus, Fehler nur lokal im Log]
    E -- ja --> A[Dienste starten: Umami, Sentry oder GlitchTip, Firebase]
    A --> W{Widerruf?}
    W -- ja --> X[Dienste stoppen, Warteschlange leeren, SDK beenden]
    W -- nein --> A
    X --> N2
```

## Was lokal bleibt

| Daten | Ort | Bedingung |
|---|---|---|
| Favoriten, Verlauf, Einstellungen | Gerät | erst nach bestätigtem Speicher-Hinweis |
| Gewählte Sprache, „Cover laden: aus“ | Gerät | sofort, auch ohne Bestätigung (begründete Ausnahmen) |

## Was nach Einwilligung gesendet wird

Ereignisse wie App-Start, Bildschirmaufrufe, Wiedergabe mit Sender und grober Hörzeit, Favoriten, Teilen, Export und Stream-Fehler. Die IP-Adresse geht technisch immer mit. Die vollständige Liste und die Hinweise zum Server-Log stehen in [Telemetrie](Doku-telemetry). Im Web kommt optional Google Analytics hinzu, mit gesonderter Einwilligung. Dasselbe gilt für das Trustpilot-Bewertungs-Widget, aber nur, wenn `config/trustpilot.yaml` ein Profil und die Widget-Kennungen nennt ([Konfiguration, Trustpilot](Doku-CONFIGURATION#trustpilot)); ohne diese Datei wird zu Trustpilot nichts gebaut und nichts gefragt.
