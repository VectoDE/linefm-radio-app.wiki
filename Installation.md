# Installation

## Als Hörerin oder Hörer

Noch gibt es keinen fertigen Download. Geplant sind:

| Plattform | Weg |
|---|---|
| Android | Google Play, zusätzlich APK in den GitHub Releases |
| Windows | Microsoft Store, zusätzlich Installer in den GitHub Releases |
| Linux | Flathub und Snap Store |
| macOS | unsigniertes DMG in den GitHub Releases (mit Anleitung zum Öffnen) |
| Web | `https://app.linefm.de` |
| iOS, Mac App Store | vorbereitet, aber zurückgestellt |

Sobald etwas veröffentlicht ist, steht es unter [Releases](https://github.com/VectoDE/linefm-radio-app/releases) und in der README.

## Selbst bauen

Du brauchst Flutter 3.50 (Dart 3.14) und Git. Für Windows zusätzlich Visual Studio 2022 mit „Desktop development with C++“ und Rust, für Android JDK 17 und das Android SDK.

```bash
git clone https://github.com/VectoDE/linefm-radio-app.git
cd linefm-radio-app
flutter pub get
flutter test
flutter run -d chrome
```

Statt `chrome` gehen auch `windows`, `android` oder ein angeschlossenes Gerät.

Einstellungen wie Web-Adresse oder Statistik kommen aus `config/app.json`. Lege sie aus der Vorlage an:

```bash
cp config/app.example.json config/app.json
flutter run -d windows --dart-define-from-file=config/app.json
```

Ohne diese Datei läuft die App auch, sie sendet dann keinerlei Statistik.

Auf Linux, macOS und iOS ist der Build bisher ungetestet. Mehr Details, auch zu Release-Builds und Signierung, stehen in [docs/ENTWICKLUNG.md](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/ENTWICKLUNG.md).
