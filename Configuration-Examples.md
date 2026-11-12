# Configuration examples

*[Deutsche Version](Konfigurationsbeispiele)*

Each example lists only the lines you add to or change in `config.env` on top
of the two required passwords. Everything not mentioned keeps its default from
[`config.example.env`](https://github.com/chris199512/homelab-seed/blob/main/config.example.env).
Combine them as you like – the build tells you if something does not fit
together.

## Just a hardened, updated Pi

No containers – a clean base for your own Ansible playbooks.

```bash
DOCKER_ENABLED="false"
SEMAPHORE_ENABLED="false"
UNATTENDED_UPGRADES="true"
FIREWALL_ENABLED="true"
```

## Local language and keyboard

```bash
TARGET_HOSTNAME="pi-seed"
TIMEZONE="Europe/Berlin"
LOCALE="de_DE.UTF-8"
KEYBOARD_LAYOUT="de"
```

## Static IP address

```bash
NETWORK_IPV4="static"
NETWORK_ADDRESS="192.168.1.10/24"
NETWORK_GATEWAY="192.168.1.1"
NETWORK_DNS="192.168.1.1 9.9.9.9"
```

The address applies to the installer stick as well, so you can SSH into it
during the installation.

## Wi-Fi instead of Ethernet

```bash
NETWORK_INTERFACE="wifi"
WIFI_SSID="MyNetwork"
WIFI_PASSWORD="secret-passphrase"
WIFI_COUNTRY="DE"
```

`WIFI_COUNTRY` is required – Raspberry Pi OS keeps Wi-Fi switched off until a
country is set.

## HTTPS in the LAN without a domain

nginx in front of Semaphore with a self-signed certificate. Browsers show a
warning once; the connection is encrypted nonetheless.

```bash
PROXY_ENABLED="true"
TLS_MODE="selfsigned"
```

Semaphore is then reachable at `https://<pi>`. Set `SEMAPHORE_FQDN` if you
use a local DNS name – it ends up in the certificate.

## Let's Encrypt with Cloudflare DNS

Works for hosts that are **not** reachable from the internet. You need a
domain managed by Cloudflare and an API token with the permission
*Zone → DNS → Edit*.

```bash
PROXY_ENABLED="true"
SEMAPHORE_FQDN="semaphore.example.com"
TLS_MODE="letsencrypt-dns"
ACME_EMAIL="you@example.com"
ACME_DNS_PROVIDER="cloudflare"
CLOUDFLARE_API_TOKEN="…"
# while testing, to avoid rate limits:
ACME_STAGING="true"
```

Point `SEMAPHORE_FQDN` to the Pi's local address in your DNS (or your router)
so you can reach it.

## Let's Encrypt with mittwald DNS

```bash
PROXY_ENABLED="true"
SEMAPHORE_FQDN="semaphore.example.com"
TLS_MODE="letsencrypt-dns"
ACME_EMAIL="you@example.com"
ACME_DNS_PROVIDER="mittwald"
MITTWALD_API_TOKEN="…"
MITTWALD_DOMAIN="example.com"
```

Create a DNS zone `_acme-challenge.semaphore.example.com` in mStudio first.

## Let's Encrypt for a Pi that is reachable from the internet

```bash
PROXY_ENABLED="true"
SEMAPHORE_FQDN="semaphore.example.com"
TLS_MODE="letsencrypt-http"
ACME_EMAIL="you@example.com"
```

`SEMAPHORE_FQDN` must resolve to your public IP and port 80 must be forwarded
to the Pi.

## Hand over to your Ansible repository

The bootstrap creates a Semaphore project with everything Ansible needs and
runs a playbook from your repository – from there your playbooks take over.

```bash
BOOTSTRAP_ENABLED="true"
BOOTSTRAP_PROJECT_NAME="Homelab"
BOOTSTRAP_REPO_URL="https://github.com/you/homelab.git"
BOOTSTRAP_REPO_TOKEN="github_pat_…"          # only for private repositories
BOOTSTRAP_SSH_LOGIN="admin"
BOOTSTRAP_SSH_PRIVATE_KEY_FILE="./secrets/ansible_key"
BOOTSTRAP_BECOME_PASSWORD="…"                # sudo password on your hosts
BOOTSTRAP_INVENTORY_PATH="inventory/hosts.yaml"
BOOTSTRAP_SECRETS_FILE="./secrets/semaphore.env"
BOOTSTRAP_PLAYBOOK="playbooks/bootstrap.yaml"
BOOTSTRAP_RUN_AFTER="Deploy monitoring,Update servers"
```

`secrets/semaphore.env` holds one secret per line; each becomes an
environment variable in the Semaphore environment (`BOOTSTRAP_ENVIRONMENT_NAME`):

```
PUSHOVER_TOKEN=abc123
GRAFANA_ADMIN_PASSWORD=…
```

An API token of the admin user is always added as `SEMAPHORE_TOKEN`, so your
bootstrap playbook can create further templates through the Semaphore API.
`BOOTSTRAP_RUN_AFTER` then runs templates by name, one after another.

All names (project, repository, keys, inventory, environment) are
configurable, so existing playbooks that look resources up by name keep
working.

## Extra packages and your own scripts

```bash
EXTRA_PACKAGES="htop vim tmux"
HOOKS_DIR="./hooks"
```

Every `hooks/*.sh` runs once as root at the end of the setup, in alphabetical
order, with all settings available as environment variables:

```bash
# hooks/10-motd.sh
echo "Welcome to $TARGET_HOSTNAME" > /etc/motd
```

## Firewall

```bash
FIREWALL_ENABLED="true"
FIREWALL_SSH_FROM="192.168.1.0/24"   # SSH only from the LAN
FIREWALL_ALLOW="8080/tcp 53/udp"     # additional open ports
```

The ports of the enabled services are opened automatically. Ports published
by Docker containers bypass ufw – see the [FAQ](FAQ).

## Different ports

```bash
SEMAPHORE_PORT="3001"
PROXY_HTTP_PORT="8080"
PROXY_HTTPS_PORT="8443"
```
