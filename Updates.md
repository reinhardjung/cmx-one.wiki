# Updates

Releases werden nur auf GitHub veröffentlicht (Tests und Abbilder). **Kein Server wird automatisch aktualisiert.** Welcher Server ein Update bekommt, entscheidet der Inhaber.

## In CMX One

Ab Version 1.0.23 unter **System → Updates** (nur Administration): Version wählen oder Kachel „Neueste“ anklicken. Der Update-Dienst des Servers führt das Update aus: Sicherung, Umstellung, bei Fehlern zurück. Zustand und Protokoll erscheinen auf der Seite.

## Auf dem Server

```sh
cd /opt/cmx-one && sudo deploy/cmx.sh update X.Y.Z
```

Ablauf: neue Abbilder laden (fehlen sie, bricht das Update ab, ohne etwas zu verändern) → Sicherung → Betriebsdateien auf die neue Version → starten und auf gesunde Container warten. Startet die neue Version nicht sauber, stellt `update` die vorherige wieder her.

Eine ältere Version setzt nur das Programm zurück; die Daten bleiben.

## Zusatzdienste

Stalwart, Pocket ID, Wazuh und die anderen [[Zusatzdienste]] aktualisiert dieselbe Seite einzeln:

1. Abbild laden, Dienst anhalten, seine Daten sichern (die letzten 3 Sicherungen je Dienst bleiben)
2. Neue Version starten
3. Stürzt der Dienst ab, kommen Programm und Daten sofort zurück
4. Lief er bis 1 Stunde nach dem Update nie gesund, wird automatisch zurückgespielt

## Neue Version veröffentlichen

Auf GitHub unter **Releases → Draft a new release** einen neuen Tag `vX.Y.Z` anlegen. Vorher muss `package.json` auf `main` dieselbe Version tragen. Danach laufen die Tests, und die Abbilder landen in `ghcr.io/reinhardjung/cmx-one/`.
