# WSL2 Backup und Wiederherstellung

_! USERNAME durch den eigenen Usernamen ersetzen. 5 Stellen im Dokument. !_ 




*für WSL-Backup-Recover.ps1*

Diese Fassung deckt Backup, SHA-256-Prüfung, Wiederherstellung, automatischen Restore-Test und das sichere Entfernen der Testdistribution ab.
# 1. Ziel und Funktionsumfang
Kompletter Export der WSL2-Distribution Debian in eine datierte TAR-Datei.

Automatische SHA-256-Prüfsumme in Hash.txt.

Aufbewahrung der letzten Sicherungen über -Keep, standardmäßig 5.

Import einer Sicherung auf einem neuen PC.

Automatischer Testimport als Debian-Test.

Automatische Prüfung als Linux-Benutzer germanlion67.

Sicheres Entfernen von Debian-Test nach Eingabe von LOESCHEN.

Schutz der produktiven Distribution Debian und der Backup-TAR.

Das Backup enthält das Linux-Dateisystem der Distribution. Windows-Dateien außerhalb von WSL sowie Windows-Einstellungen von Visual Studio Code werden nicht erfasst.
# 2. Empfohlene Ordnerstruktur
C:\Backup\ ├── WSL-Backup-Recover.ps1 ├── Anleitung_WSL2_Backup_und_Wiederherstellung_V2_aktualisiert.docx └── WSL\     ├── Debian_YYYY-MM-DD_HHMMSS.tar     └── Hash.txt

In WSL entspricht /mnt/c/Backup exakt dem Windows-Ordner C:\Backup. Es handelt sich um dieselben Dateien, nicht um eine zweite Kopie.

C:\Backup eignet sich für lokale Tests. Für einen echten Ausfall der System-SSD muss der gesamte Ordner zusätzlich auf eine externe, möglichst mit BitLocker verschlüsselte SSD oder Festplatte kopiert werden.
# 3. Skript vorbereiten
Die heruntergeladene Datei in C:\Backup ablegen.

Falls nur die TXT-Fassung heruntergeladen werden konnte, umbenennen:

Rename-Item '.\WSL-Backup-Recover.txt' `     'WSL-Backup-Recover.ps1'

Die heruntergeladene Datei entsperren:

`Unblock-File .\WSL-Backup-Recover.ps1`

Falls erforderlich, nur für das aktuelle PowerShell-Fenster die Ausführung erlauben:

`Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`

Eine zentral vorgegebene Unternehmensrichtlinie darf nicht umgangen werden.
# 4. Hilfe und Prüfungen
## 4.1 Hilfe anzeigen
`.\WSL-Backup-Recover.ps1  .\WSL-Backup-Recover.ps1 -Action Help`
## 4.2 Voraussetzungen prüfen
`.\WSL-Backup-Recover.ps1 -Action Check`
## 4.3 Distributionen anzeigen
`.\WSL-Backup-Recover.ps1 -Action ListDistros`  # Direkter WSL-Befehl: `wsl --list --verbose`

Für die beschriebene Umgebung muss Debian mit VERSION 2 angezeigt werden.
# 5. Backup erstellen
## 5.1 Standardaufruf
`.\WSL-Backup-Recover.ps1 -Action Backup`

Standardwerte: Distribution Debian, Backupordner C:\Backup\WSL und maximal 5 Sicherungen.
## 5.2 Vollständiger Aufruf
.\WSL-Backup-Recover.ps1 `     -Action Backup `     -Distro Debian `     -BackupPath C:\Backup\WSL `     -Keep 5


## 5.3 Was das Skript ausführt
Prüfung, ob Debian registriert ist.

Erstellung des Backupordners, falls er fehlt.

`wsl --shutdown` für einen konsistenten Export.

`wsl --export` in eine datierte TAR-Datei.

SHA-256-Berechnung nach erfolgreichem Export.

Eintrag aus Hash und Dateiname in Hash.txt.

Löschen älterer Sicherungen oberhalb der mit -Keep festgelegten Anzahl.
## 5.4 Socket-Warnungen
Beim Praxistest erschienen Meldungen wie „pax format cannot archive sockets“ für temporäre Unix-Sockets unter .local/state/Dart/perf und .codex/ipc/ipc.sock. Solche IPC-Sockets werden von Programmen neu erzeugt. Entscheidend ist, dass wsl --export mit „Der Vorgang wurde erfolgreich beendet“ abschließt.
# 6. Backups und Hash prüfen
.\WSL-Backup-Recover.ps1 `     -Action ListBackups `     -BackupPath C:\Backup\WSL

Hash der TAR-Datei erneut berechnen:

Get-FileHash `     C:\Backup\WSL\Debian_2026-12-01_080413.tar `     -Algorithm SHA256

Der berechnete Wert muss mit dem Eintrag für dieselbe TAR-Datei in C:\Backup\WSL\Hash.txt übereinstimmen.
# 7. Automatischer Restore-Test
## 7.1 Test starten
.\WSL-Backup-Recover.ps1 `     -Action TestRestore `     -BackupFile C:\Backup\WSL\Debian_2026-12-01_080413.tar

Standardmäßig wird unter dem Namen Debian-Test nach C:\WSL\Debian-Test importiert. Die Prüfung läuft explizit als USERNAME, weil eine importierte Distribution zunächst als root starten kann.
## 7.2 Automatisch geprüfte Bestandteile
Benutzer und Home-Verzeichnis

`~/dev/HomeAssistant_wgb`

Git-Repository .git

`git --version`

`node --version`

`npm --version`

`npx --version`

`~/.nvm`

`~/.ssh`

`~/dev/HomeAssistant_wgb/.mcp.json`

Bei einem Fehler bleibt Debian-Test absichtlich registriert, damit die Ursache untersucht werden kann. Bei Erfolg wird Debian-Test nicht automatisch gelöscht. Das verhindert, dass ein positiver Test unbemerkt entfernt wird, bevor die Ausgabe geprüft wurde.
# 8. Manueller Zusatztest
`wsl -d Debian-Test -u USERNAME`

`whoami pwd ls -la ~/dev/HomeAssistant_wgb git --version node --version npm --version npx --version git config --global --list ls -la ~/.ssh`

Keine privaten SSH-Schlüssel, Tokens oder Zugangsdaten in Chats, E-Mails oder Tickets kopieren. Für die Kontrolle genügt das Vorhandensein der erwarteten Dateien.
# 9. Testdistribution sicher entfernen
`.\WSL-Backup-Recover.ps1 -Action RemoveTest`

Das Skript zeigt den Namen der zu löschenden Testdistribution und verlangt exakt:

LOESCHEN

Debian-Test wird beendet.

`wsl --unregister Debian-Test` wird ausgeführt.

C:\WSL\Debian-Test wird erst danach entfernt.

Debian, die TAR-Datei und Hash.txt bleiben erhalten.

Nicht manuell wsl --unregister Debian eingeben. Dieser Befehl würde die produktive Distribution endgültig löschen.
# 10. Wiederherstellung auf einem neuen PC
PowerShell als Administrator öffnen und WSL installieren:

`wsl --install`

Windows neu starten, falls angefordert.

Skript, TAR-Datei und Hash.txt auf den neuen PC kopieren.

Skript entsperren und Voraussetzungen prüfen:

`Unblock-File .\WSL-Backup-Recover.ps1` `.\WSL-Backup-Recover.ps1 -Action Check`

Backup importieren:

`.\WSL-Backup-Recover.ps1 `     -Action Restore `     -Distro Debian `     -BackupFile C:\Backup\WSL\Debian_YYYY-MM-DD_HHMMSS.tar `     -InstallPath D:\WSL\Debian`

Importierte Distribution kontrollieren:

wsl --list --verbose wsl -d Debian -u USERNAME
# 11. Standardbenutzer dauerhaft setzen
Wenn die importierte Distribution als root startet, innerhalb von Debian /etc/wsl.conf bearbeiten:

sudo nano /etc/wsl.conf

[user] default=USERNAME

Danach in PowerShell:

wsl --terminate Debian wsl -d Debian whoami

Erwartete Ausgabe: USERNAME
# 12. Parameterübersicht


| **Parameter** | **Zweck** | **Standard/Beispiel** |
| --- | --- | --- |
| -Action | Funktion auswählen | Backup, Restore, TestRestore, RemoveTest |
| -Distro | Produktive Distribution | Debian |
| -BackupPath | Ordner der Sicherungen | C:\Backup\WSL |
| -BackupFile | Konkrete TAR-Datei | Debian_...tar |
| -InstallPath | Ziel des normalen Imports | D:\WSL\Debian |
| -Keep | Anzahl aufzubewahrender Backups | 5 |
| -TestDistro | Name des Testimports | Debian-Test |
| -TestInstallPath | Zielordner des Tests | C:\WSL\Debian-Test |
| -TestUser | Benutzer für automatische Prüfung | USERNAME |
| -Force | Bewusstes Leeren bestimmter Zielordner | Nur gezielt verwenden |
# 13. Checkliste
☐  Skript in C:\Backup abgelegt und entsperrt.

☐  -Action Check erfolgreich.

☐  Debian als WSL2 erkannt.

☐  Backup erfolgreich beendet.

☐  TAR-Datei besitzt plausible Größe.

☐  Hash.txt vorhanden und Hash geprüft.

☐  TestRestore erfolgreich.

☐  HomeAssistant_wgb und Entwicklungsumgebung geprüft.

☐  RemoveTest ausgeführt und Debian-Test entfernt.

☐  Produktives Debian weiterhin vorhanden.

☐  C:\Backup zusätzlich auf externes, verschlüsseltes Laufwerk kopiert.
# 14. Kompakte Befehlsübersicht
 
Prüfen   `.\WSL-Backup-Recover.ps1 -Action Check`

Sichern `.\WSL-Backup-Recover.ps1 -Action Backup`
 
Backups anzeigen `.\WSL-Backup-Recover.ps1 -Action ListBackups`

Restore testen `.\WSL-Backup-Recover.ps1 -Action TestRestore -BackupFile C:\Backup\WSL\Debian_....tar`

Test entfernen `.\WSL-Backup-Recover.ps1 -Action RemoveTest`

Auf neuem PC wiederherstellen `.\WSL-Backup-Recover.ps1 -Action Restore -Distro Debian -BackupFile C:\Backup\WSL\Debian_....tar -InstallPath D:\WSL\Debian`


PowerShell-Hinweis: Für einen Zeilenumbruch innerhalb eines Befehls wird der Backtick ` verwendet. Ein Backslash \ ist kein PowerShell-Zeilenfortsetzungszeichen.
