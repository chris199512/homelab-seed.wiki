# FAQ

*[English version](FAQ)*

**Welche Raspberry-Pi-Modelle werden unterstützt?**
64-Bit-Modelle, die von USB starten können: Pi 3B+, 4 und 5. Das Image basiert
auf Raspberry Pi OS Lite (64-bit).

**Brauche ich den USB-Stick nach der Installation noch?**
Nein. Heb ihn für eine Neuinstallation auf – aber sicher, er enthält deine
Secrets.

**Warum ein USB-Stick und nicht direkt die SD-Karte?**
Der Stick installiert und prüft ein frisches System auf der SD-Karte ganz
allein. Du kannst jederzeit neu installieren, indem du den Stick mit leerer
SD-Karte startest – ohne Rechner.

**Kann ich statt auf die SD-Karte auf eine USB-SSD installieren?**
`TARGET_DEVICE` auf dieses Laufwerk setzen (z. B. `/dev/sda`) und den
Installer von einem anderen Medium starten. Auf das Laufwerk, von dem er
selbst läuft, schreibt der Installer nie.

**Ist das Image reproduzierbar?**
`RASPIOS_IMAGE_URL` auf ein bestimmtes Release festlegen und
`RASPIOS_IMAGE_SHA256` setzen. Die Container-Versionen bestimmen
`SEMAPHORE_VERSION` und `NGINX_VERSION`.

**Wo liegen meine Secrets?**
In `config.env` und den Dateien daneben (werden nie committet – sie stehen in
`.gitignore`), im Image und auf dem USB-Stick. Auf dem Pi wird die
Konfiguration am Ende der Einrichtung sicher gelöscht; nur was die Dienste
brauchen, bleibt in `/etc/homelab-seed` (nur root).

**Schützt die Firewall meine Container?**
Nur teilweise. Docker veröffentlicht Container-Ports an ufw vorbei – ein mit
`-p` gestarteter Container ist unabhängig von den ufw-Regeln erreichbar.
Ports an `127.0.0.1` binden oder Dienste hinter den Proxy stellen.

**Warum Semaphore?**
Es gibt Ansible eine Weboberfläche, Zeitpläne, Secrets und eine API. Der
Bootstrap verbindet es mit deinem Repository – ab dem ersten Start verwalten
deine Playbooks den Rest des Homelabs, auch weitere Pis mit homelab-seed.

**Geht es auch ohne Semaphore?**
Ja: `SEMAPHORE_ENABLED="false"` (und `DOCKER_ENABLED="false"`, wenn du keine
Container brauchst). Siehe [Konfigurationsbeispiele](Konfigurationsbeispiele#nur-ein-gehärteter-aktueller-pi).

**Welche DNS-Anbieter werden für Let's Encrypt unterstützt?**
Jedes certbot-DNS-Plugin (Cloudflare, DigitalOcean, OVH, Linode, RFC 2136, Google, …)
und zusätzlich mittwald, das eingebaut ist. Siehe
[Konfigurationsbeispiele](Konfigurationsbeispiele#lets-encrypt-mit-jedem-anderen-dns-anbieter).

**Wie bekomme ich Updates von homelab-seed?**
Repository (oder das neueste Release) holen und ein neues Image bauen. In
GitHub Actions nutzt `@v1` immer das neueste getestete 1.x-Release.
