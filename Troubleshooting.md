# Troubleshooting

*[Deutsche Version](Fehlerbehebung)*

## Where to look

| Phase | Log |
| --- | --- |
| Build | output of `build.sh` / `build.ps1` / the workflow run |
| Installer (USB stick) | HDMI screen, or `journalctl -u homelab-seed-installer` on the stick |
| Setup (SD card) | `journalctl -u homelab-seed-setup` |
| Containers | `docker logs semaphore`, `docker logs nginx-proxy` |
| Certificates | `/var/log/letsencrypt/letsencrypt.log` |

## Build

**`config.env is invalid`** – the list above the message names every problem.
Fix them all and build again.

**`Unknown setting '…' (typo?)`** – a setting name is misspelled and ignored.

**`must point inside the directory of the config file`** – the build only
sees the folder that contains `config.env`. Put keys, secrets and hooks there
(subfolders are fine) and use relative paths like `./secrets/key`.

**`Windows line endings`** – clone again with
`git clone -c core.autocrlf=false …`, or download the ZIP.

**Docker Desktop: empty mounts / "drive is not shared"** – move the
repository and your config to a local drive.

**`Checksum mismatch`** – the download was damaged and has been removed;
run the build again.

**Out of disk space** – the cache lives in Docker volumes:
`docker volume rm homelab-seed-cache homelab-seed-work`.

## Installer

**The Pi does not boot from the stick** – the SD card is not empty (the Pi
boots it first), or USB boot is not enabled on a Pi 3B+
([Getting started, step 5](Getting-Started#step-5--prepare-the-pi-once)).

**`Target device /dev/mmcblk0 not found`** – no SD card inserted, or the
target is a different disk: set `TARGET_DEVICE`.

**`already contains a homelab-seed system – nothing to do`** – intended
protection. Wipe the SD card or rebuild with `INSTALLER_IF_INSTALLED="overwrite"`.

**`Verification failed`** twice – the SD card is probably faulty. Try another one.

## Setup

**Stuck at `Waiting for internet access`** – the Pi needs DHCP and internet.
Check the cable or the Wi-Fi settings (`WIFI_COUNTRY`!). The setup waits
10 minutes per attempt and retries.

**A step failed** – read the error in `journalctl -u homelab-seed-setup`,
fix the cause, then

```bash
sudo systemctl restart homelab-seed-setup
```

Completed steps are skipped. After 10 failed attempts within 2 hours systemd
stops retrying; the next reboot starts again.

**Certificate step fails**

- `letsencrypt-dns`: check the API token and its permissions; for mittwald
  the zone `_acme-challenge.<fqdn>` must exist. Raise
  `ACME_DNS_PROPAGATION_SECONDS` if your DNS is slow.
- `letsencrypt-http`: `SEMAPHORE_FQDN` must resolve to your public IP and
  port 80 must reach the Pi.
- Too many attempts? Let's Encrypt rate limits apply – use
  `ACME_STAGING="true"` while testing.

**Bootstrap task failed** – this does not stop the setup. Open the task in
Semaphore, fix the playbook and run it again from the UI.

## After the setup

**Semaphore not reachable** – `docker ps`: is `semaphore` running? With the
proxy enabled, Semaphore only listens on localhost; use the proxy address.
`docker logs nginx-proxy` shows nginx errors.

**An update broke a container** – `homelab-seed-update` rolls back
automatically if the new container does not start. Otherwise install the
previous version explicitly: `sudo homelab-seed-update semaphore <version>`.
