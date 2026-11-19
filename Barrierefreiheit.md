# Barrierefreiheit

Die App soll sich ohne Maus, mit Screenreader, mit starker Vergrößerung und bei eingeschränktem Sehen bedienen lassen. Maßstab ist WCAG 2.2 in Stufe AA, wo es machbar ist AAA.

## Was geprüft ist

- Die Web-Version wurde automatisch mit axe-core 4.14.0 geprüft: alle Hauptansichten und Dialoge, bei 390 und 1280 Pixel Breite, hell und dunkel, dazu Impressum und Datenschutz auf Deutsch und Englisch. Ergebnis: 58 Läufe ohne Verstoß.
- Dabei gefundene Fehler sind behoben, zum Beispiel ein Dialog ohne zugänglichen Namen und eine untere Navigationsleiste, die sich per Screenreader nicht auslösen ließ.
- Texte erreichen in beiden Designs mindestens 4,5:1 Kontrast. Das ist per Test aus den Farbwerten belegt.
- Die App lässt sich mit der Tastatur bedienen.

## Was noch fehlt

- Mit echten Screenreadern (TalkBack, VoiceOver, NVDA) ist die App noch nicht durchgehört worden.
- Die Systemdialoge des Radioweckers sind nicht geprüft.
- Im Browser springt der Fokus am Seitenende kurz auf unbeschriftete Flutter-Elemente, bevor er oben wieder anfängt. Das kommt aus Flutter Web selbst.

## Laufende Prüfung

Der Workflow `a11y.yml` lässt axe-core bei jedem Pull Request und jedem Push auf `main` über die Web-Version laufen. Jeder Verstoß lässt den Lauf scheitern. Vor jedem Release kommen Tastaturdurchlauf, Zoom auf 200 Prozent und eine Screenreader-Stichprobe von Hand dazu.

## Problem gefunden?

Schreib ein [Issue](https://github.com/VectoDE/linefm-radio-app/issues/new/choose) und nenne Gerät und Hilfstechnik, die du nutzt. Die ausführliche Erklärung steht in [docs/BARRIEREFREIHEIT.md](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/BARRIEREFREIHEIT.md). Sie ist ein Entwurf und rechtlich noch nicht geprüft.
