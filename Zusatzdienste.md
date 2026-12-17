# Zusatzdienste

Jede Installation bekommt dieselben Dienste unter `<dienst>.<Basisdomain>`. Der eigene Server ist jeweils eingebunden, alle Dienste werden in Uptime Kuma überwacht. `install.sh` richtet sie nach dem ersten Administrator ein; sonst als root aus `deploy/`: `services/setup.sh` (wiederholbar).

| Dienst | Adresse | Zweck |
|---|---|---|
| Uptime Kuma | `uptime.` | Erreichbarkeit aller Dienste |
| Beszel | `beszel.` | Serverauslastung |
| PatchMon | `patch.` | Paket-Updates der Server |
| Wazuh | `secure.` | Sicherheitsüberwachung |
| MiroTalk SFU | `meet.` | Videokonferenzen |
| Frigate | `video.` | Kameras |
| ScreenTinker | `display.` | Bildschirme |
| Stalwart | `mail.` | E-Mail, Kalender, Adressbücher |
| FleetDM | `fleet.` | Geräteverwaltung |
| RustDesk | `remote.` | Fernwartung |
| Forgejo | `git.` | Git für Kunden- und Website-Repos |

Die Anmeldung läuft über Pocket ID (Gruppe `cmx_admin`).

## Nützliche Befehle

- `./cmx.sh doctor` zeigt je Dienst den Zustand (nicht eingerichtet, Abbild fehlt, gestoppt, ungesund oder ✓) mit dem passenden Befehl.
- Optionale Dienste abwählen: `CMX_SERVICES_OFF="video fleet display meet"` in `deploy/.env` (wirkt nur für Dienste, die noch nicht laufen).

Details und Anmeldewege je Dienst: [`deploy/README.md`](https://github.com/reinhardjung/cmx-one/blob/main/deploy/README.md#zusatzdienste-deployservices-kundenstandard)
