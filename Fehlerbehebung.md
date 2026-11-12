# Fehlerbehebung

*[English version](Troubleshooting)*

## Wo nachsehen

| Phase | Log |
| --- | --- |
| Build | Ausgabe von `build.sh` / `build.ps1` / dem Workflow-Lauf |
| Installer (USB-Stick) | HDMI-Bildschirm oder `journalctl -u homelab-seed-installer` auf dem Stick |
| Einrichtung (SD-Karte) | `journalctl -u homelab-seed-setup` |
| Container | `docker logs semaphore`, `docker logs nginx-proxy` |
| Zertifikate | `/var/log/letsencrypt/letsencrypt.log` |

## Build

**`config.env is invalid`** – die Liste über der Meldung nennt jedes Problem.
Alle beheben und neu bauen.

**`Unknown setting '…' (typo?)`** – ein Einstellungsname ist falsch
geschrieben und wird ignoriert.

**`must point inside the directory of the config file`** – der Build sieht nur
den Ordner mit der `config.env`. Keys, Secrets und Hooks dort ablegen
(Unterordner sind in Ordnung) und mit relativen Pfaden wie `./secrets/key`
angeben.

**`Windows line endings`** – neu klonen mit
`git clone -c core.autocrlf=false …` oder das ZIP herunterladen.

**Docker Desktop: leere Mounts / „drive is not shared“** – Repository und
Konfiguration auf ein lokales Laufwerk verschieben.

**`Checksum mismatch`** – der Download war beschädigt und wurde gelöscht;
einfach neu bauen.

**Kein Speicherplatz mehr** – der Cache liegt in Docker-Volumes:
`docker volume rm homelab-seed-cache homelab-seed-work`.

## Installer

**Der Pi startet nicht vom Stick** – die SD-Karte ist nicht leer (der Pi
startet sie zuerst) oder USB-Boot ist bei einem Pi 3B+ nicht aktiviert
([Erste Schritte, Schritt 5](Erste-Schritte#schritt-5--pi-vorbereiten-einmalig)).

**`Target device /dev/mmcblk0 not found`** – keine SD-Karte eingelegt oder
das Ziel ist ein anderes Laufwerk: `TARGET_DEVICE` setzen.

**`already contains a homelab-seed system – nothing to do`** – gewollter
Schutz. SD-Karte löschen oder mit `INSTALLER_IF_INSTALLED="overwrite"` neu bauen.

**`Verification failed`** zweimal – die SD-Karte ist vermutlich defekt. Eine
andere probieren.

## Einrichtung

**Hängt bei `Waiting for internet access`** – der Pi braucht DHCP und
Internet. Kabel bzw. WLAN-Einstellungen prüfen (`WIFI_COUNTRY`!). Die
Einrichtung wartet 10 Minuten pro Versuch und versucht es erneut.

**Ein Schritt ist fehlgeschlagen** – den Fehler in
`journalctl -u homelab-seed-setup` lesen, die Ursache beheben, dann

```bash
sudo systemctl restart homelab-seed-setup
```

Erledigte Schritte werden übersprungen. Nach 10 Fehlversuchen in 2 Stunden
hört systemd auf; der nächste Neustart beginnt erneut.

**Zertifikatsschritt scheitert**

- `letsencrypt-dns`: API-Token und seine Berechtigungen prüfen; bei mittwald
  muss die Zone `_acme-challenge.<fqdn>` existieren. Bei langsamem DNS
  `ACME_DNS_PROPAGATION_SECONDS` erhöhen.
- `letsencrypt-http`: `SEMAPHORE_FQDN` muss auf deine öffentliche IP zeigen
  und Port 80 den Pi erreichen.
- Zu viele Versuche? Es gelten die Limits von Let's Encrypt – beim Testen
  `ACME_STAGING="true"` nutzen.

**Bootstrap-Task fehlgeschlagen** – das hält die Einrichtung nicht auf. Task in
Semaphore öffnen, Playbook korrigieren und über die Oberfläche erneut starten.

## Nach der Einrichtung

**Semaphore nicht erreichbar** – `docker ps`: läuft `semaphore`? Mit Proxy
lauscht Semaphore nur auf localhost; nimm die Proxy-Adresse.
`docker logs nginx-proxy` zeigt nginx-Fehler.

**Ein Update hat einen Container kaputt gemacht** – `homelab-seed-update`
rollt automatisch zurück, wenn der neue Container nicht startet. Sonst die
vorherige Version gezielt installieren:
`sudo homelab-seed-update semaphore <version>`.
