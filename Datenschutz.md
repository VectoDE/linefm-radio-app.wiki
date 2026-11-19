# Datenschutz in Kürze

Diese Seite fasst zusammen. Verbindlich ist die Datenschutzerklärung in der App und auf der Web-Seite unter `/datenschutz/`.

## Was auf deinem Gerät bleibt

Favoriten, Verlauf und Einstellungen. Die App hat keine Konten und kein eigenes Backend.

## Was die App ins Netz schickt

- Zum Abspielen und für Titelangaben fragt sie laut.fm an. Für Cover nutzt sie die iTunes-Suche. Dabei sehen diese Dienste wie bei jedem Abruf deine IP-Adresse.
- Statistik (Umami oder Firebase) und Absturzberichte (GlitchTip oder Sentry) sind ausgeschaltet, solange der Betreiber sie nicht einrichtet. Ist das geschehen, fragt die App dich vorher. Ohne deine Zustimmung geht nichts an diese Dienste.

## Wenn du zustimmst

Erfasst werden nur grobe Nutzungsereignisse: App-Start, welche Ansicht du öffnest, welchen Sender du startest und stoppst (Hördauer in groben Stufen), Favoriten und Teilen, Export und Abbrüche des Streams. Keine Namen, keine Konten, keine Cookies, keine Werbe-ID. Weil technisch die IP-Adresse mitläuft, gelten die Daten trotzdem als pseudonym und nicht als anonym.

Du kannst die Zustimmung in den Einstellungen jederzeit zurücknehmen. Die App stoppt die Übertragung dann sofort.

Technische Einzelheiten: [docs/telemetry.md](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/telemetry.md).
