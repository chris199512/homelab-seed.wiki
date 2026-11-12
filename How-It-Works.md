# How it works

*[Deutsche Version](So-funktioniert-es)*

homelab-seed produces **one image for a USB stick**. That stick contains a
small installer system and, inside it, the complete, pre-configured system for
the SD card.

```
 your computer / CI            USB stick (installer)                 SD card (your system)
 ──────────────────            ─────────────────────                 ─────────────────────
 config.env ─▶ build ─▶ .img ─▶ boot ─▶ write + verify SD card ─▶ reboot ─▶ first-boot setup
                                                                            ├─ updates
                                                                            ├─ Docker
                                                                            ├─ Semaphore
                                                                            ├─ nginx + TLS
                                                                            ├─ Ansible bootstrap
                                                                            └─ your hooks
```

## 1. Build

`build.sh` / `build.ps1` / the GitHub Action start a privileged Docker
container that

1. validates `config.env` and reports all problems at once,
2. downloads Raspberry Pi OS Lite (64-bit), verifies its checksum and caches it,
3. creates the **system image**: hostname, locale, admin user with SSH keys,
   network, SSH hardening and the setup service – your configuration is
   stored inside it,
4. creates the **installer image** from the same base, adds the system image
   and the installer service,
5. writes `homelab-seed-<hostname>-<date>.img(.xz)` and a SHA256 checksum.

Nothing is installed at build time – that happens on the Pi, so the image
stays small and the build is fast (a few minutes).

## 2. Installer (USB stick)

The Pi boots from the stick when the SD card is empty. Raspberry Pi OS first
expands its file system and reboots once; then the installer

- waits for the target disk (`TARGET_DEVICE`, normally the SD card),
- **refuses** to write to the disk it is running from,
- skips the installation if the target already contains a homelab-seed
  system (`INSTALLER_IF_INSTALLED="skip"`),
- writes the system image, **compares it byte by byte** with the original and
  retries once on a mismatch,
- reboots (or powers off).

Progress is shown on an HDMI screen and in `journalctl -u homelab-seed-installer`.

## 3. First boot (SD card)

The Pi now boots from the SD card. The setup service waits for internet access
and a synchronised clock (the Pi has no real-time clock), then runs these
steps:

| Step | What happens |
| --- | --- |
| system | package lists, full upgrade (optional), extra packages |
| unattended_upgrades | automatic security updates (optional) |
| docker | Docker Engine, Docker network |
| semaphore | Semaphore UI container |
| proxy | nginx container, first with plain HTTP |
| certificate | TLS certificate, then nginx switches to HTTPS |
| semaphore_bootstrap | project, keys, repository, inventory, secrets, bootstrap playbook |
| hooks | your own scripts |
| firewall | ufw rules (optional, last, so a wrong rule cannot break the setup) |
| finish | the configuration with all secrets is shredded, the setup service disabled |

Every step runs **once**. Completed steps are recorded in
`/var/lib/homelab-seed/steps`. If a step fails – for example because the
network is down – systemd restarts the setup after a minute and it continues
with the failed step (up to 10 attempts in 2 hours; every reboot tries again).

At the end the Pi reboots once more. From then on your Ansible project in
Semaphore takes over.

## Security model

- SSH accepts **keys only**, root login is disabled. The admin password is for
  the console and `sudo`.
- The image and the USB stick contain your secrets – treat them like a
  password.
- After the setup, only what the services need stays on the system
  (Semaphore environment, DNS credentials for renewals) in
  `/etc/homelab-seed`, readable by root only.
