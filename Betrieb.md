# Betrieb

*[English version](Operations)*

Was nach der Einrichtung auf dem Pi läuft und wie du es pflegst.

## Anmelden

```bash
ssh <ADMIN_USER>@<pi>
```

SSH akzeptiert nur Keys. Dein Admin-Passwort gilt für die Konsole und `sudo`.

## Dienste

| Container | Zweck | Daten |
| --- | --- | --- |
| `semaphore` | Semaphore UI (Ansible) | Docker-Volumes `semaphore_data`, `semaphore_config`, `semaphore_tmp` |
| `nginx-proxy` | Reverse-Proxy (falls aktiviert) | `/etc/nginx/conf.d`, Zertifikate in `/etc/letsencrypt` oder `/etc/nginx/certs` |

Beide hängen im Docker-Netzwerk `DOCKER_NETWORK` und starten automatisch neu.

```bash
docker ps
docker logs -f semaphore
```

## Updates

Container – das neue Image wird zuerst heruntergeladen; startet der neue
Container nicht, läuft wieder die vorherige Version:

```bash
sudo homelab-seed-update semaphore           # neueste stabile Version
sudo homelab-seed-update semaphore v2.17.30  # bestimmte Version
sudo homelab-seed-update nginx
```

Betriebssystem: Mit `UNATTENDED_UPGRADES="true"` werden Sicherheitsupdates
automatisch installiert. Alles andere: `sudo apt update && sudo apt full-upgrade`
– oder besser ein Ansible-Playbook in Semaphore.

Let's-Encrypt-Zertifikate verlängern sich selbst (`systemctl list-timers certbot`);
nginx wird danach neu geladen.

## Weitere Seiten im Proxy

Andere Dienste (zum Beispiel von deinen Playbooks ausgerollt) hängen sich ins
Docker-Netzwerk und bekommen einen Server-Block in `/etc/nginx/conf.d/`:

```nginx
# /etc/nginx/conf.d/grafana.conf
server {
    listen 443 ssl;
    server_name grafana.example.com;
    ssl_certificate     /etc/letsencrypt/live/grafana.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/grafana.example.com/privkey.pem;

    resolver 127.0.0.11 valid=10s;
    set $upstream http://grafana:3000;
    location / {
        proxy_pass $upstream;
        proxy_set_header Host $host;
    }
}
```

```bash
docker exec nginx-proxy nginx -t && docker exec nginx-proxy nginx -s reload
```

Durch die Variable für das Ziel startet nginx auch dann, wenn dieser Container
gerade nicht läuft. `semaphore.conf` nicht bearbeiten – die Datei verwaltet
homelab-seed.

## Dateien

| Pfad | Inhalt |
| --- | --- |
| `/etc/homelab-seed/runtime.env` | Versionen, Ports, Netzwerk – genutzt von `homelab-seed-update` |
| `/etc/homelab-seed/semaphore.env` | Semaphore-Umgebung inkl. Passwörtern (nur root) |
| `/etc/homelab-seed/dns-credentials.ini`, `dns.env` | DNS-Zugangsdaten für Zertifikatsverlängerungen (nur root) |
| `/etc/homelab-seed/release` | homelab-seed-Version und Build-Datum |
| `/var/lib/homelab-seed/steps/` | erledigte Einrichtungsschritte |
| `/etc/nginx/conf.d/` | nginx-Server-Blöcke |

## Neu installieren

Neues Image bauen, auf den Stick schreiben und mit **leerer** SD-Karte
starten – oder mit `INSTALLER_IF_INSTALLED="overwrite"` neu bauen, dann
überschreibt der Installer ein vorhandenes homelab-seed-System. Sichere vorher
die Semaphore-Volumes, wenn du den Verlauf brauchst.

Weil die Einrichtung und dein Ansible-Projekt alles wieder aufbauen, ist eine
Neuinstallation auch die schnellste Notfallwiederherstellung.
