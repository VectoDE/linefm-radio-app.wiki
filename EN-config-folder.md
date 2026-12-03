> Automatisch aus [`docs/en/config-folder.md`](https://github.com/VectoDE/linefm-radio-app/blob/main/docs/en/config-folder.md) erzeugt, Änderungen bitte dort. / Generated from the file above, edit it in the repository.

# config/

German original: [README.md](https://github.com/VectoDE/linefm-radio-app/blob/main/config/README.md).

Settings for building the app, one YAML file per topic, with a comment above every key. The repository holds examples (`*.example.yaml`), the station list (`stations.yaml`) and, once a profile exists, `trustpilot.yaml` (public identifiers only). To use one, copy an example file, remove `.example` from the name and fill it in. Real files stay local (`.gitignore`); if one is missing, the feature is off (without `trustpilot.yaml`, nothing shows Trustpilot).

Guide: [Configuration](EN-configuration), station list: [Managing stations](EN-managing-stations). Check with: `dart run tool/check_config.dart`. The German source of the guide is [CONFIGURATION.md](Doku-CONFIGURATION).
