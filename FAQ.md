# FAQ

*[Deutsche Version](FAQ-DE)*

**Which Raspberry Pi models are supported?**
64-bit models that can boot from USB: Pi 3B+, 4 and 5. The image is based on
Raspberry Pi OS Lite (64-bit).

**Do I need the USB stick after the installation?**
No. Keep it for a reinstall – but store it safely, it contains your secrets.

**Why a USB stick and not just the SD card?**
The stick installs and verifies a fresh system on the SD card by itself.
You can reinstall at any time just by booting the stick with an empty SD
card – no computer needed.

**Can I install to a USB SSD instead of the SD card?**
Set `TARGET_DEVICE` to that disk (e.g. `/dev/sda`) and boot the installer
from a different medium. The installer refuses to overwrite the disk it is
running from.

**Is the image reproducible?**
Pin `RASPIOS_IMAGE_URL` to a specific release and set `RASPIOS_IMAGE_SHA256`.
Container versions are set by `SEMAPHORE_VERSION` and `NGINX_VERSION`.

**Where are my secrets stored?**
In `config.env` and the files next to it (never committed – they are
git-ignored), inside the image and on the USB stick. On the Pi the
configuration is shredded at the end of the setup; only what the services
need stays in `/etc/homelab-seed` (root only).

**Does the firewall protect my containers?**
Only partly. Docker publishes container ports past ufw, so a container started
with `-p` is reachable regardless of the ufw rules. Bind ports to
`127.0.0.1` or put services behind the proxy.

**Why Semaphore?**
It gives Ansible a web UI, schedules, secrets and an API. The bootstrap
connects it to your repository, so from the first boot on your playbooks
manage the rest of the homelab – including other Pis set up with homelab-seed.

**Can I use it without Semaphore?**
Yes: `SEMAPHORE_ENABLED="false"` (and `DOCKER_ENABLED="false"` if you need no
containers). See [Configuration examples](Configuration-Examples#just-a-hardened-updated-pi).

**Which DNS providers are supported for Let's Encrypt?**
Every certbot DNS plugin (Cloudflare, DigitalOcean, OVH, Linode, RFC 2136, Google, …)
plus mittwald, which is built in. See
[Configuration examples](Configuration-Examples#lets-encrypt-with-any-other-dns-provider).

**How do I get updates of homelab-seed?**
Pull the repository (or the newest release) and build a new image. In GitHub
Actions `@v1` always uses the newest tested 1.x release.
