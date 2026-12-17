# Installation

## Voraussetzungen

- Ubuntu 22.04/24.04 oder Debian 12, amd64
- Mindestens 2 GB RAM (empfohlen 4 GB); für die [[Zusatzdienste]] mindestens 8 GB RAM, 4 Kerne und 20 GB freier Speicher
- Zwei DNS-A-Einträge auf den Server: App (`one.<Hauptdomain>`) und Anmeldung (`login.<Hauptdomain>`). Am einfachsten `*.<Hauptdomain>` auf den Server legen.

## Installation mit einem Befehl

Als root:

```sh
curl -fsSL https://raw.githubusercontent.com/reinhardjung/cmx-one/main/install.sh | sudo bash
```

Eine bestimmte Version:

```sh
curl -fsSL https://raw.githubusercontent.com/reinhardjung/cmx-one/main/install.sh | sudo CMX_VERSION=X.Y.Z bash
```

## Was der Installer macht

1. **Zugang zuerst:** Auf einem frischen Server fragt er Hostname, Zeitzone, Benutzername (Vorgabe `cloudmeister`) und deinen öffentlichen SSH-Schlüssel und legt den Benutzer mit sudo an. Du meldest dich in einem **zweiten** Terminal per Schlüssel an. Erst wenn das geklappt hat, sperrt er root- und Passwort-Anmeldungen.
2. Er prüft System, Ports und DNS und härtet den Server (automatische Sicherheitsupdates, Firewall mit SSH/80/443, Swap bei wenig RAM).
3. Er installiert Docker, holt CMX One nach `/opt/cmx-one` und startet es mit Pocket ID und HTTPS (Caddy).
4. Er führt durch die Anlage des ersten Administrators (Passkey unter `https://login.<Hauptdomain>/setup`).
5. Er richtet die tägliche Sicherung und die [[Zusatzdienste]] ein und zeigt den Instanzschlüssel an.

Der Installer ist erneut ausführbar; vorhandene `.env` und Secrets bleiben. Ohne Rückfragen:
`CMX_BASE_DOMAIN=beispiel.ch CMX_YES=1 bash install.sh`

## Installation prüfen

Prüft DNS, HTTPS, Container und Dienste; ändert nichts:

```sh
cd /opt/cmx-one && sudo deploy/cmx.sh doctor
```

Aktualisieren: siehe [[Updates]].

## Adressen

| Adresse | Zweck |
|---|---|
| `one.<Hauptdomain>` | CMX One |
| `login.<Hauptdomain>` | Anmeldung (Pocket ID) |
| `<dienst>.<Hauptdomain>` | Zusatzdienste |

## Wichtig: Instanzschlüssel sichern

`deploy/secrets/instance_key` **ausserhalb des Servers aufbewahren.** Ohne ihn sind Tresor und Zugangsdaten nicht mehr lesbar, auch nicht aus einer Sicherung.

Ausführlich: [`deploy/README.md`](https://github.com/reinhardjung/cmx-one/blob/main/deploy/README.md)
