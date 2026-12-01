# Welcome to the lager_app wiki!

* [Emoji - Unicode](https://github.com/germanlion67/lager_app/wiki/Symbole-Emoji-Unicode)

* [Übersetzungs-Prompt in Markdown](https://github.com/germanlion67/lager_app/wiki/%C3%9Cbersetzungsprompt-in-Markdown)

* [Prompt MarkDown‐Formater](https://github.com/germanlion67/lager_app/wiki/Prompt-MarkDown%E2%80%90Formater-DeepSeekR1)

* [Visual Studio Code – Shortcuts](https://github.com/germanlion67/lager_app/wiki/Visual-Studio-Code-%E2%80%93-Shortcuts)

* [Anleitung-WSL2-Backup-und-Wiederherstellung](https://github.com/germanlion67/lager_app/wiki/Anleitung-WSL2-Backup-und-Wiederherstellung)

***

## Projekt interna

- `dart run flutter_launcher_icons` | Erstellt Applogo aus Datei assets/images/app_logo.png
- `dart run flutter_native_splash:create` | Erstellt Splash-Screen aus Datei assets/images/app_logo.png

- `docker exec -it pocketbase /pb/pocketbase superuser create admin@example.com changeme123 --dir=/pb_data` | Superuser direkt im Container neu erstellen

Test User : (user@lager.app / changeme123)

***

## Versionieren

- `pubspec.yaml` anpassen, version: 0.3.0+3 | Die Build-Nummer (+3) einfach bei jedem Merge um 1 erhöhen — für Android/iOS Stores ist sie Pflicht, für Desktop/Web egal aber schadet nicht.

*** 
## Git
### Stagen
- `git add .`   Staged:     neue Dateien, geänderte Dateien, gelöschte Dateien (im aktuellen Verzeichnisbereich)
- `git add -u`  Staged nur: Änderungen an bereits bekannten Dateien inklusive Löschungen
- `git add -A`  Staged:     alles, also neue, geänderte und gelöschte Dateien

- `git add datei.xxx`  &  `git commit --amend --no-edit`  & `git push --force-with-lease`  Datei in den vorherigen Commit nachtragen

### Kontrolle
- `git log --oneline -5`        letzten 5 Commits prüfen
- `git tag`                     Tag sichtbar?
- `git branch`                  main aktiv?

### neuen Branch erstellen/wechseln
- `git pull origin main`                      sicherstellen dass main aktuell ist 
- `git checkout -b chore/pub-upgrade-safe`    neuen Branch "chore/pub-upgrade-safe" erstellen und direkt wechseln
- `git branch chore/pub-upgrade-safe`         neuen Branch "chore/pub-upgrade-safe" erstellen
- `git switch chore/pub-upgrade-safe`         zum Branch wechseln


### zurücknehmen
- git checkout -- <dateiname>`                nimmt lokal gemachte änderungen zurück.
 
***

## Entwicklungsumgebung und Dependancys updaten

### Ohne nennenswertes Laufzeit-Risiko

- `flutter pub outdated` 
- `flutter pub get` 
- `flutter analyze` 
- `flutter test`

### Mit moderatem Risiko

- `flutter pub upgrade`

### Mit höherem Risiko:

- `flutter pub upgrade --major-versions`
- `flutter upgrade`

*** 

