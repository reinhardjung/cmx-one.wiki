# Sicherung und Wiederherstellung

## Tägliche Sicherung

Der Installer richtet die tägliche Sicherung ein. Von Hand:

```sh
deploy/cmx.sh backup            # schreibt backups/cmx-<zeit>.tar.gz (Datenbank, Dateiablage, Version)
deploy/cmx.sh restore <datei>   # spielt Datenbank und Dateiablage zurück (mit Rückfrage)
```

Alte Sicherungen werden nach `CMX_BACKUP_KEEP_DAYS` gelöscht. Die Zusatzdienste exportiert `services/export.sh` täglich um 01:45 nach `backups/services/`; dieser Export wird mitgesichert.

## Kopia (verschlüsselt, auf eigenem S3)

1. `CMX_KOPIA=1` in `deploy/.env`, dann `deploy/cmx.sh up`
2. In CMX One unter **Backup**: S3-Endpunkt, Bucket, Zugangsschlüssel und Repository-Passwort eintragen
3. „Repository verbinden/erstellen“, dann „Jetzt sichern“, optional Zeitplan

Gesichert werden Datenbank, Dateiablage, Pocket ID und der RustDesk-Schlüssel.

**Das Repository-Passwort ausserhalb des Servers aufbewahren.** Ohne es sind die Sicherungen nicht lesbar.

## Wiederherstellen

```sh
deploy/cmx.sh kopia-runs             # Läufe anzeigen
deploy/cmx.sh kopia-restore latest   # letzten Lauf zurückspielen
```

**Auf einem neuen Server:** installieren, `deploy/secrets/instance_key` aus der Aufbewahrung einspielen, CMX starten, unter Backup dieselben S3-Angaben und dasselbe Repository-Passwort eintragen, verbinden, dann `kopia-restore latest`.
