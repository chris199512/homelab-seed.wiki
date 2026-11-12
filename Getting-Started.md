# Getting started

*[Deutsche Version](Erste-Schritte)*

This guide takes you from nothing to a running Pi with Semaphore. Plan about
an hour, most of it waiting.

## What you need

- Raspberry Pi with 64-bit support that can boot from USB: **Pi 3B+, 4 or 5**
- SD card (≥ 8 GB) – it will be **erased**
- USB stick (≥ 16 GB) – it will be **erased**
- Ethernet with DHCP and internet access (Wi-Fi works too, see
  [Configuration examples](Configuration-Examples))
- An SSH key pair on your computer (`ssh-keygen -t ed25519` if you have none)
- To build: Docker on Linux/macOS, **or** Docker Desktop on Windows, **or**
  nothing at all if you build in [GitHub Actions](GitHub-Actions)

## Step 1 – Get homelab-seed

Linux / macOS:

```bash
git clone https://github.com/chris199512/homelab-seed.git
cd homelab-seed
```

Windows (PowerShell, Docker Desktop running):

```powershell
git clone -c core.autocrlf=false https://github.com/chris199512/homelab-seed.git
cd homelab-seed
```

No Git? Download the ZIP of the [latest release](https://github.com/chris199512/homelab-seed/releases)
and unpack it. On Windows keep the folder on a **local drive** – Docker
Desktop cannot use network drives.

## Step 2 – Configure

```bash
cp config.example.env config.env                  # Windows: Copy-Item config.example.env config.env
mkdir secrets
cp ~/.ssh/id_ed25519.pub secrets/authorized_keys  # Windows: Copy-Item $HOME\.ssh\id_ed25519.pub secrets\authorized_keys
```

Open `config.env` in an editor. The minimum is two passwords:

```bash
ADMIN_PASSWORD="…"            # console login and sudo on the Pi
SEMAPHORE_ADMIN_PASSWORD="…"  # login to Semaphore
```

Everything else has sensible defaults. Typical changes: `TARGET_HOSTNAME`,
`TIMEZONE`, `LOCALE`, `KEYBOARD_LAYOUT`. Every setting is explained in the
file itself; ready-made combinations are in
[Configuration examples](Configuration-Examples).

> Use single quotes for passwords containing `$` or backticks:
> `ADMIN_PASSWORD='pa$$word'`.

## Step 3 – Build

```bash
./build.sh                                   # Linux / macOS
powershell -ExecutionPolicy Bypass -File .\build.ps1   # Windows
```

The build first checks the configuration and lists every problem. The first
build downloads Raspberry Pi OS (about 500 MB); later builds use the cache.
The image ends up in `out/`, together with a `.sha256` checksum.

## Step 4 – Write the USB stick

Use [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
(*Choose OS → Use custom*) or [balenaEtcher](https://etcher.balena.io/).
In Raspberry Pi Imager **do not** apply OS customisation – the image is
already configured.

## Step 5 – Prepare the Pi (once)

- **Pi 4 / 5:** nothing to do. The default boot order tries the SD card
  first, then USB.
- **Pi 3B+:** enable USB boot once. Write any Raspberry Pi OS to an SD card,
  add `program_usb_boot_mode=1` at the end of `config.txt` on its boot
  partition, boot the Pi with it once, then remove the line again. The
  setting is stored permanently in the Pi.

## Step 6 – Install

1. Insert an **empty** SD card and the USB stick, connect Ethernet, power on.
2. The stick boots, expands its file system and reboots once.
3. The installer writes and verifies the SD card (5–15 minutes, visible on
   HDMI) and reboots.
4. The Pi now boots from the SD card and sets itself up (10–30 minutes). You
   can remove the USB stick now.

Follow the setup over SSH:

```bash
ssh admin@<hostname-or-ip>        # e.g. ssh admin@seed.local
journalctl -fu homelab-seed-setup
```

The setup ends with `Setup complete` and a final reboot.

## Step 7 – Open Semaphore

- without proxy: `http://<pi>:3000`
- with proxy: `http://<pi>` or `https://<SEMAPHORE_FQDN>`

Log in with `SEMAPHORE_ADMIN_USER` / `SEMAPHORE_ADMIN_PASSWORD`.

**Next:** connect your Ansible repository automatically with the bootstrap
([Configuration examples](Configuration-Examples#hand-over-to-your-ansible-repository)),
or read [Operations](Operations).
