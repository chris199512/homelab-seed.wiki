# Konfigurationsbeispiele

*[English version](Configuration-Examples)*

Jedes Beispiel zeigt nur die Zeilen, die du zusätzlich zu den zwei
Pflicht-Passwörtern in `config.env` einträgst oder änderst. Alles andere
behält den Standardwert aus
[`config.example.env`](https://github.com/chris199512/homelab-seed/blob/main/config.example.env).
Die Beispiele lassen sich beliebig kombinieren – der Build meldet, wenn etwas
nicht zusammenpasst.

## Nur ein gehärteter, aktueller Pi

Keine Container – eine saubere Basis für deine eigenen Ansible-Playbooks.

```bash
DOCKER_ENABLED="false"
SEMAPHORE_ENABLED="false"
UNATTENDED_UPGRADES="true"
FIREWALL_ENABLED="true"
```

## Deutsche Sprache und Tastatur

```bash
TARGET_HOSTNAME="pi-seed"
TIMEZONE="Europe/Berlin"
LOCALE="de_DE.UTF-8"
KEYBOARD_LAYOUT="de"
```

## Feste IP-Adresse

```bash
NETWORK_IPV4="static"
NETWORK_ADDRESS="192.168.1.10/24"
NETWORK_GATEWAY="192.168.1.1"
NETWORK_DNS="192.168.1.1 9.9.9.9"
```

Die Adresse gilt auch für den Installer-Stick – du kannst dich während der
Installation also per SSH darauf verbinden.

## WLAN statt LAN

```bash
NETWORK_INTERFACE="wifi"
WIFI_SSID="MeinNetz"
WIFI_PASSWORD="geheime-passphrase"
WIFI_COUNTRY="DE"
```

`WIFI_COUNTRY` ist Pflicht – Raspberry Pi OS lässt WLAN ausgeschaltet, bis ein
Land gesetzt ist.

## HTTPS im LAN ohne Domain

nginx vor Semaphore mit selbstsigniertem Zertifikat. Der Browser warnt einmal,
die Verbindung ist trotzdem verschlüsselt.

```bash
PROXY_ENABLED="true"
TLS_MODE="selfsigned"
```

Semaphore ist dann unter `https://<pi>` erreichbar. Setze `SEMAPHORE_FQDN`,
wenn du einen lokalen DNS-Namen nutzt – er landet im Zertifikat.

## Let's Encrypt mit Cloudflare-DNS

Funktioniert auch für Hosts, die **nicht** aus dem Internet erreichbar sind.
Du brauchst eine Domain bei Cloudflare und einen API-Token mit der
Berechtigung *Zone → DNS → Bearbeiten*.

```bash
PROXY_ENABLED="true"
SEMAPHORE_FQDN="semaphore.example.com"
TLS_MODE="letsencrypt-dns"
ACME_EMAIL="du@example.com"
ACME_DNS_PROVIDER="cloudflare"
ACME_DNS_API_TOKEN="…"
# beim Testen, um Limits zu vermeiden:
ACME_STAGING="true"
```

Lass `SEMAPHORE_FQDN` in deinem DNS (oder Router) auf die lokale Adresse des
Pi zeigen, damit du ihn erreichst.

## Let's Encrypt mit mittwald-DNS

```bash
PROXY_ENABLED="true"
SEMAPHORE_FQDN="semaphore.example.com"
TLS_MODE="letsencrypt-dns"
ACME_EMAIL="du@example.com"
ACME_DNS_PROVIDER="mittwald"
ACME_DNS_API_TOKEN="…"
```

Lege vorher im mStudio eine DNS-Zone `_acme-challenge.semaphore.example.com` an.
Die Domain wird automatisch aus deinem mittwald-Konto ermittelt.

## Let's Encrypt mit jedem anderen DNS-Anbieter

Jedes [certbot-DNS-Plugin](https://eff-certbot.readthedocs.io/en/stable/using.html#dns-plugins)
funktioniert – das Paket `python3-certbot-dns-<anbieter>` wird automatisch
installiert. Anbieter, die mehr als einen Token brauchen, bekommen eine
Zugangsdatei im Format des Plugins, zum Beispiel OVH:

```bash
PROXY_ENABLED="true"
SEMAPHORE_FQDN="semaphore.example.com"
TLS_MODE="letsencrypt-dns"
ACME_EMAIL="du@example.com"
ACME_DNS_PROVIDER="ovh"
ACME_DNS_CREDENTIALS_FILE="./secrets/ovh.ini"
```

```ini
# secrets/ovh.ini
dns_ovh_endpoint = ovh-eu
dns_ovh_application_key = …
dns_ovh_application_secret = …
dns_ovh_consumer_key = …
```

Für `cloudflare`, `digitalocean`, `dnsimple`, `linode` und `mittwald` reicht
`ACME_DNS_API_TOKEN`.

## Let's Encrypt für einen Pi, der aus dem Internet erreichbar ist

```bash
PROXY_ENABLED="true"
SEMAPHORE_FQDN="semaphore.example.com"
TLS_MODE="letsencrypt-http"
ACME_EMAIL="du@example.com"
```

`SEMAPHORE_FQDN` muss auf deine öffentliche IP zeigen und Port 80 muss an den
Pi weitergeleitet sein.

## Übergabe an dein Ansible-Repository

Der Bootstrap legt ein Semaphore-Projekt mit allem an, was Ansible braucht,
und startet ein Playbook aus deinem Repository – ab da übernehmen deine
Playbooks.

```bash
BOOTSTRAP_ENABLED="true"
BOOTSTRAP_PROJECT_NAME="Homelab"
BOOTSTRAP_REPO_URL="https://github.com/du/homelab.git"
BOOTSTRAP_REPO_TOKEN="github_pat_…"          # nur für private Repositories
BOOTSTRAP_SSH_LOGIN="admin"
BOOTSTRAP_SSH_PRIVATE_KEY_FILE="./secrets/ansible_key"
BOOTSTRAP_BECOME_PASSWORD="…"                # sudo-Passwort auf deinen Hosts
BOOTSTRAP_INVENTORY_PATH="inventory/hosts.yaml"
BOOTSTRAP_SECRETS_FILE="./secrets/semaphore.env"
BOOTSTRAP_PLAYBOOK="playbooks/bootstrap.yaml"
BOOTSTRAP_RUN_AFTER="Monitoring ausrollen,Server aktualisieren"
```

`secrets/semaphore.env` enthält ein Secret pro Zeile; jedes wird zu einer
Umgebungsvariable in der Semaphore-Umgebung (`BOOTSTRAP_ENVIRONMENT_NAME`):

```
PUSHOVER_TOKEN=abc123
GRAFANA_ADMIN_PASSWORD=…
```

Ein API-Token des Admin-Benutzers kommt immer als `SEMAPHORE_TOKEN` dazu – so
kann dein Bootstrap-Playbook über die Semaphore-API weitere Templates
anlegen. `BOOTSTRAP_RUN_AFTER` startet danach Templates nach Namen,
nacheinander.

Alle Namen (Projekt, Repository, Keys, Inventory, Umgebung) sind
konfigurierbar. Vorhandene Playbooks, die Ressourcen über ihren Namen suchen,
funktionieren also weiter.

## Jeder Wert nur einmal

Einstellungen können frühere wiederverwenden, und die Secrets-Datei für
Semaphore kann Einstellungen mit `${NAME}` einsetzen – ein Passwort oder Token
steht so nur an einer Stelle:

```bash
# config.env
ADMIN_PASSWORD="…"
BOOTSTRAP_BECOME_PASSWORD="$ADMIN_PASSWORD"
```

```
# secrets/semaphore.env
MITTWALD_TOKEN=${ACME_DNS_API_TOKEN}
LINUX_ROOT_PASSWORD=${ADMIN_PASSWORD}
CLOUD_VM_SSH_PUBLIC_KEY=${ADMIN_SSH_KEYS}
```

`${ADMIN_SSH_KEYS}` steht für alle Keys aus `ADMIN_AUTHORIZED_KEYS_FILE`,
getrennt durch `;`. Die Verweise werden beim Bauen des Images aufgelöst; ein
falsch geschriebener Name fällt bei der Prüfung auf.

## Zusätzliche Pakete und eigene Skripte

```bash
EXTRA_PACKAGES="htop vim tmux"
HOOKS_DIR="./hooks"
```

Jedes `hooks/*.sh` läuft einmal als root am Ende der Einrichtung, in
alphabetischer Reihenfolge, mit allen Einstellungen als Umgebungsvariablen:

```bash
# hooks/10-motd.sh
echo "Willkommen auf $TARGET_HOSTNAME" > /etc/motd
```

## Firewall

```bash
FIREWALL_ENABLED="true"
FIREWALL_SSH_FROM="192.168.1.0/24"   # SSH nur aus dem LAN
FIREWALL_ALLOW="8080/tcp 53/udp"     # zusätzliche offene Ports
```

Die Ports der aktivierten Dienste werden automatisch geöffnet. Ports, die
Docker-Container veröffentlichen, umgehen ufw – siehe [FAQ](FAQ-DE).

## Andere Ports

```bash
SEMAPHORE_PORT="3001"
PROXY_HTTP_PORT="8080"
PROXY_HTTPS_PORT="8443"
```
