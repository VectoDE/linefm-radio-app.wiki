> Automatisch aus [`docs/LAWYER-BRIEFING.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/LAWYER-BRIEFING.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# Unterlagen für die anwaltliche Prüfung

Stand: 27.11.2026. Diese Mappe sammelt, was ein Anwalt vor der Veröffentlichung von LINEFM Radio (App-Stores, Web-Version unter app.linefm.de, Windows- und Linux-Pakete) prüfen soll. Sie ist eine technische Zusammenstellung des Entwicklers und keine Rechtsberatung.

## Beteiligte

| Rolle | Wer |
|---|---|
| Hersteller (Entwickler, Urheber des Codes) | Tim Hauke (VectoDE) |
| Herausgeber, Store-Publisher, Windows-CompanyName | LineFM Studios |
| Inhaber von LineFM Studios, Impressumsangaben, Verantwortlicher nach MStV, Kontakt Barrierefreiheit | Julian Gebauer |
| Sender in der App | LINEFM, Radio3FM, FobFM (Streams über laut.fm, LAUT AG) |
| Betreiber von LineFM laut Impressum | RadioGruppe Deutschland im Auftrag der LINEFM Gruppe |

Schriftliche Freigaben liegen laut LineFM Studios vor (Stand 21.11.2026): App-Icon und Logos, Veröffentlichung des Quellcodes, Radio3FM und FobFM samt Logos, radiogruppe.de, laut.fm/GEMA/GVL, Impressum- und Datenschutztext, Store-Texte, Rechte und Übergabe. Die Schreiben selbst liegen bei LineFM Studios, nicht im Repository.

## Was das Produkt tut

Die App spielt die Livestreams der drei Sender, zeigt Titel und Cover und kann auf Chromecast, AirPlay, Android Auto und CarPlay übertragen. Es gibt kein Backend und keine Nutzerkonten. Telemetrie (Statistik, Fehlerberichte) ist optional, austauschbar und läuft nur nach Einwilligung. Technischer Überblick: [DEVELOPMENT.md](Doku-DEVELOPMENT), Architekturentscheidungen: [adr/](ADR-Start).

## Prüfpunkte

Jeder Punkt nennt die Stelle, an der der heutige Text oder die Umsetzung steht.

### Impressum und Medienrecht

1. Impressum nach § 5 DDG, Angaben nach § 18 Abs. 2 MStV und § 27a UStG. Texte: [assets/legal/de/legal_notice.json](https://github.com/VectoDE/linefm-radio-app/blob/main/assets/legal/de/legal_notice.json) (verbindlich), [assets/legal/en/legal_notice.json](https://github.com/VectoDE/linefm-radio-app/blob/main/assets/legal/en/legal_notice.json), Web: [web/legal-notice/index.html](https://github.com/VectoDE/linefm-radio-app/blob/main/web/legal-notice/index.html). Die Platzhalter füllt LineFM Studios über [assets/legal/placeholders.json](https://github.com/VectoDE/linefm-radio-app/blob/main/assets/legal/placeholders.json). Bis zur Prüfung zeigen App und Web oben den Hinweis „ENTWURF“.
2. MStV: Ist die App ein journalistisch-redaktionelles Telemedium im Sinne von § 18 Abs. 2 MStV, und wer ist verantwortlich? Zuständige Aufsicht (Landesmedienanstalt).
3. Formulierung zu Anbieter und Entwickler im Abschnitt „Über diese App“ (Betreiber, RadioGruppe, LineFM Studios, Entwickler Tim Hauke).

### Datenschutz (DSGVO, TDDDG)

4. Datenschutzerklärung insgesamt: [assets/legal/de/privacy.json](https://github.com/VectoDE/linefm-radio-app/blob/main/assets/legal/de/privacy.json), Web: [web/privacy/index.html](https://github.com/VectoDE/linefm-radio-app/blob/main/web/privacy/index.html). Blöcke mit `requires` erscheinen nur, wenn der jeweilige Dienst konfiguriert ist (Erklärung im Feld `reviewNote` der Datei).
5. Rolle von laut.fm: Die App lädt Stream und Titeldaten direkt von laut.fm. Eigene Verantwortung von LAUT AG, Auftragsverarbeitung oder gemeinsame Verantwortung?
6. Google Cast auf Android und iOS: SDK startet erst beim ersten Tippen auf den Cast-Knopf. Ausnahme Android: Das Plugin kann das SDK beim Beenden der App initialisieren, auch ohne Nutzung. Reicht Offenlegen, oder braucht es nach § 25 TDDDG eine Einwilligung? Gemeinsame Verantwortung mit Google (Art. 26 DSGVO)? Technik: [DEVELOPMENT.md](Doku-DEVELOPMENT), Abschnitt Google Cast; Code: `lib/services/cast/`.
7. Google Cast im Web: Das Skript von www.gstatic.com wird erst nach Einwilligung geladen, die Entscheidung liegt in `localStorage` (`linefm.googleCast`), Widerruf in den Einstellungen mit einmaligem Neuladen. Code: [web/cast.js](https://github.com/VectoDE/linefm-radio-app/blob/main/web/cast.js). Text: Datenschutzerklärung, Abschnitt 7.
8. Speichern ohne Einwilligung nach § 25 Abs. 2 Nr. 2 TDDDG: gewählte App-Sprache, die Cast-Entscheidung und ein Opt-out (Telemetrie aus, Cover aus). Trägt die Begründung „unbedingt erforderlich“?
9. Telemetrie: Umami und GlitchTip (selbst gehostet), Firebase, Sentry, alle optional. Einwilligungstexte, Empfänger, USA-Übermittlung (EU-US Data Privacy Framework) bei Google und Sentry, AVV je genutztem Dienst. Technik: [telemetry.md](Doku-telemetry), [adr/0006-swappable-telemetry-with-consent.md](ADR-0006-swappable-telemetry-with-consent).
10. GA4 in der Web-Version mit Consent Mode: Datenverarbeitungsbedingungen in der GA4-Verwaltung, Einwilligungstext. Einrichtung: [SETUP.md](Doku-SETUP), Schritte 2.4 und 10.2; Code: [web/analytics.js](https://github.com/VectoDE/linefm-radio-app/blob/main/web/analytics.js).
10a. Trustpilot (nur wenn `config/trustpilot.yaml` ein Profil nennt): Link „LINEFM bei Trustpilot bewerten“ (öffnet erst auf Tipp), in der Web-Version das Bewertungs-Widget nur nach Einwilligung (`localStorage` `linefm.trustpilot`, Widerruf mit Neuladen). Zu prüfen: Rechtsgrundlage und Einwilligungstext, Drittlandangabe (nur allgemein beschrieben), Rolle von Trustpilot A/S (Auftragsverarbeitung oder gemeinsame Verantwortung), Pflichtangaben im Text. Texte: `assets/legal/*/privacy.json` (Blöcke `trustpilot` und `trustpilot-widget`) und `lib/l10n` (`trustpilotConsent*`). Code: `lib/services/trustpilot/`.
11. Werbe-ID (AD_ID) auf Android, die Play-Dienste-Bibliotheken (Cast, Firebase) einbringen können. Kommentar in `android/app/src/main/AndroidManifest.xml`.
12. Store-Datenschutzangaben (Google Play Data safety, Apple Privacy Nutrition Label, Absturz- und Nutzungsdaten als „verknüpft“): [STORE-PRIVACY-DISCLOSURES.md](Doku-STORE-PRIVACY-DISCLOSURES).

### Urheberrecht, Marken, Lizenzen

13. Proprietäre Lizenz bei öffentlichem Quellcode: [LICENSE](https://github.com/VectoDE/linefm-radio-app/blob/main/LICENSE), Begründung in [adr/0005-proprietary-licence-with-public-code.md](ADR-0005-proprietary-licence-with-public-code). Rechteinhaber ist nach Entscheidung von LineFM Studios vom 27.11.2026 in beiden Sprachen LineFM Studios; der Wortlaut steht bis zur Prüfung unter Vorbehalt.
14. Entwurf der Nennungsklausel in der Datei [NOTICE](https://github.com/VectoDE/linefm-radio-app/blob/main/NOTICE) (die `LICENSE` bleibt unverändert, damit die Lizenz-Erkennung nicht leidet): Nutzung nur mit Nennung von Tim Hauke (VectoDE) und Link, Hersteller und Herausgeber LineFM Studios, Entwickler und Urheber Tim Hauke. Wirksamkeit, Verhältnis der `NOTICE` zum Satz „keine Lizenz wird erteilt“ in der `LICENSE`, Formulierung.
15. Nutzungsrechtevertrag Code zwischen Entwickler und LineFM Studios: Urheberrecht bleibt beim Entwickler, Nutzungsrechte übertragbar. Entwurf: [usage-rights-agreement-draft.de.md](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/legal/usage-rights-agreement-draft.de.md) (English reading aid: [usage-rights-agreement-draft.en.md](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/legal/usage-rights-agreement-draft.en.md)).
16. libmpv und FFmpeg (LGPL) in den Windows- und Linux-Paketen: Windows-Build ist nachweislich LGPL 3, Flatpak laut Manifest LGPL 2.1, der Snap baut mpv und FFmpeg jetzt selbst als LGPL (Nachweis nur über die CI-Prüfung, Snap-Bau noch nicht gelaufen). Lizenztexte und ein Quellcode-Angebot liegen bei (`assets/licenses/NATIVE-LIBRARIES.txt`): Wortlaut und Frist des Angebots prüfen. Pflichten aus LGPL 3, insbesondere ob die `LICENSE` das nach LGPL 3 Abschnitt 4 nötige Reverse Engineering zur Fehlersuche erlaubt. Belege und Stand: [THIRD-PARTY-LICENSES.md](Doku-THIRD-PARTY-LICENSES).
17. Albumcover aus der iTunes Search API (Apple): Darf die App sie anzeigen und an Cast-Geräte weitergeben? Hinweis im Impressum unter „Rechte an Namen, Logos und Covern“.
18. Sendernamen und Logos Dritter (Radio3FM, FobFM, radiogruppe.de, laut.fm): Freigaben liegen vor, Formulierung im Impressum und in der `LICENSE` prüfen.

### Barrierefreiheit

19. BFSG: Fällt die App darunter, und reicht die Erklärung? Stand und Erklärung: [ACCESSIBILITY.md](Doku-ACCESSIBILITY).

### Stores

20. Store-Richtlinien und Store-Texte (Werbeaussagen nach UWG, Angaben zum Entwickler): [STORE-POLICIES.de.md](Doku-STORE-POLICIES.de), [STORE-LISTINGS.md](Doku-STORE-LISTINGS).

## Weitere Unterlagen

- Freigabe-Checkliste mit den harten Sperren vor Veröffentlichung: [RELEASE-CHECKLIST.md](Doku-RELEASE-CHECKLIST)
- Bedrohungsmodell und Vorfallbehandlung: [operations/THREAT-MODEL.md](Operations-THREAT-MODEL), [operations/INCIDENT.md](Operations-INCIDENT)
- Hosting der Web-Version: [hosting-overview.md](Doku-hosting-overview)

## Ergebnis zurückmelden

Bitte je Prüfpunkt kurz: in Ordnung, Änderung (mit Wortlaut) oder offene Frage an LineFM Studios. Nach der Prüfung entfernt die Entwicklung die Entwurfshinweise in Impressum und `NOTICE`.
