# Operations

*[Deutsche Version](Betrieb)*

What you have on the Pi after the setup, and how to look after it.

## Log in

```bash
ssh <ADMIN_USER>@<pi>
```

SSH only accepts keys. Your admin password is for the console and `sudo`.

## Services

| Container | Purpose | Data |
| --- | --- | --- |
| `semaphore` | Semaphore UI (Ansible) | Docker volumes `semaphore_data`, `semaphore_config`, `semaphore_tmp` |
| `nginx-proxy` | reverse proxy (if enabled) | `/etc/nginx/conf.d`, certificates in `/etc/letsencrypt` or `/etc/nginx/certs` |

Both are attached to the Docker network `DOCKER_NETWORK` and restart
automatically.

```bash
docker ps
docker logs -f semaphore
```

## Updates

Containers – the new image is pulled first; if the new container does not
start, the previous version is started again:

```bash
sudo homelab-seed-update semaphore           # latest stable version
sudo homelab-seed-update semaphore v2.17.30  # specific version
sudo homelab-seed-update nginx
```

Operating system: with `UNATTENDED_UPGRADES="true"` security updates are
installed automatically. Everything else: `sudo apt update && sudo apt full-upgrade`
– or, better, an Ansible playbook in Semaphore.

Let's Encrypt certificates renew themselves (`systemctl list-timers certbot`);
nginx is reloaded afterwards.

## Adding more sites to the proxy

Other services (for example deployed by your playbooks) join the Docker
network and get a server block in `/etc/nginx/conf.d/`:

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

Using a variable for the upstream lets nginx start even when that container is
down. Do not edit `semaphore.conf` – it is managed by homelab-seed.

## Files

| Path | Content |
| --- | --- |
| `/etc/homelab-seed/runtime.env` | versions, ports, network – used by `homelab-seed-update` |
| `/etc/homelab-seed/semaphore.env` | Semaphore environment incl. passwords (root only) |
| `/etc/homelab-seed/dns-credentials.ini`, `dns.env` | DNS credentials for certificate renewals (root only) |
| `/etc/homelab-seed/release` | homelab-seed version and build date |
| `/var/lib/homelab-seed/steps/` | completed setup steps |
| `/etc/nginx/conf.d/` | nginx server blocks |

## Reinstalling

Build a new image, write it to the stick and boot with an **empty** SD card –
or rebuild with `INSTALLER_IF_INSTALLED="overwrite"` to let the installer
overwrite an existing homelab-seed system. Back up the Semaphore volumes
first if you need its history.

Because the setup and your Ansible project rebuild everything, a reinstall is
also the quickest disaster recovery.
