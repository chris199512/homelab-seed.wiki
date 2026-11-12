# Erste Schritte

*[English version](Getting-Started)*

Diese Anleitung führt dich von null bis zu einem laufenden Pi mit Semaphore.
Plane etwa eine Stunde ein, das meiste davon ist Warten.

## Was du brauchst

- Raspberry Pi mit 64-Bit-Unterstützung und USB-Boot: **Pi 3B+, 4 oder 5**
- SD-Karte (≥ 8 GB) – sie wird **gelöscht**
- USB-Stick (≥ 16 GB) – er wird **gelöscht**
- LAN mit DHCP und Internetzugang (WLAN geht auch, siehe
  [Konfigurationsbeispiele](Konfigurationsbeispiele))
- Ein SSH-Schlüsselpaar auf deinem Rechner (`ssh-keygen -t ed25519`, falls
  du noch keins hast)
- Zum Bauen: Docker unter Linux/macOS, **oder** Docker Desktop unter Windows,
  **oder** gar nichts, wenn du mit [GitHub Actions](GitHub-Actions-DE) baust

## Schritt 1 – homelab-seed holen

Linux / macOS:

```bash
git clone https://github.com/chris199512/homelab-seed.git
cd homelab-seed
```

Windows (PowerShell, Docker Desktop läuft):

```powershell
git clone -c core.autocrlf=false https://github.com/chris199512/homelab-seed.git
cd homelab-seed
```

Kein Git? Lade das ZIP des [neuesten Releases](https://github.com/chris199512/homelab-seed/releases)
herunter und entpacke es. Unter Windows muss der Ordner auf einem **lokalen
Laufwerk** liegen – Docker Desktop kann keine Netzlaufwerke nutzen.

## Schritt 2 – Konfigurieren

```bash
cp config.example.env config.env                  # Windows: Copy-Item config.example.env config.env
mkdir secrets
cp ~/.ssh/id_ed25519.pub secrets/authorized_keys  # Windows: Copy-Item $HOME\.ssh\id_ed25519.pub secrets\authorized_keys
```

Öffne `config.env` in einem Editor. Mindestens nötig sind zwei Passwörter:

```bash
ADMIN_PASSWORD="…"            # Konsolen-Login und sudo auf dem Pi
SEMAPHORE_ADMIN_PASSWORD="…"  # Login in Semaphore
```

Alles andere hat sinnvolle Standardwerte. Typische Anpassungen:
`TARGET_HOSTNAME`, `TIMEZONE`, `LOCALE="de_DE.UTF-8"`, `KEYBOARD_LAYOUT="de"`.
Jede Einstellung ist in der Datei selbst erklärt; fertige Kombinationen stehen
unter [Konfigurationsbeispiele](Konfigurationsbeispiele).

> Passwörter mit `$` oder Backticks in einfache Anführungszeichen setzen:
> `ADMIN_PASSWORD='pa$$wort'`.

## Schritt 3 – Bauen

```bash
./build.sh                                             # Linux / macOS
powershell -ExecutionPolicy Bypass -File .\build.ps1   # Windows
```

Der Build prüft zuerst die Konfiguration und listet alle Probleme auf. Beim
ersten Build wird Raspberry Pi OS heruntergeladen (etwa 500 MB), danach kommt
es aus dem Cache. Das Image landet in `out/`, zusammen mit einer
`.sha256`-Prüfsumme.

## Schritt 4 – USB-Stick beschreiben

Mit [Raspberry Pi Imager](https://www.raspberrypi.com/software/)
(*OS wählen → Eigenes Image*) oder [balenaEtcher](https://etcher.balena.io/).
Im Raspberry Pi Imager **keine** OS-Anpassungen anwenden – das Image ist
bereits konfiguriert.

## Schritt 5 – Pi vorbereiten (einmalig)

- **Pi 4 / 5:** nichts zu tun. Die Standard-Bootreihenfolge probiert zuerst
  die SD-Karte, dann USB.
- **Pi 3B+:** USB-Boot einmalig aktivieren. Ein beliebiges Raspberry Pi OS
  auf eine SD-Karte schreiben, am Ende der `config.txt` auf der
  Boot-Partition `program_usb_boot_mode=1` ergänzen, den Pi einmal damit
  starten und die Zeile wieder entfernen. Die Einstellung bleibt dauerhaft im
  Pi gespeichert.

## Schritt 6 – Installieren

1. **Leere** SD-Karte und USB-Stick einstecken, LAN anschließen, einschalten.
2. Der Stick startet, vergrößert sein Dateisystem und startet einmal neu.
3. Der Installer schreibt und prüft die SD-Karte (5–15 Minuten, sichtbar über
   HDMI) und startet neu.
4. Der Pi startet jetzt von der SD-Karte und richtet sich selbst ein
   (10–30 Minuten). Den USB-Stick kannst du jetzt abziehen.

Die Einrichtung per SSH verfolgen:

```bash
ssh admin@<hostname-oder-ip>      # z. B. ssh admin@seed.local
journalctl -fu homelab-seed-setup
```

Die Einrichtung endet mit `Setup complete` und einem letzten Neustart.

## Schritt 7 – Semaphore öffnen

- ohne Proxy: `http://<pi>:3000`
- mit Proxy: `http://<pi>` oder `https://<SEMAPHORE_FQDN>`

Anmelden mit `SEMAPHORE_ADMIN_USER` / `SEMAPHORE_ADMIN_PASSWORD`.

**Weiter:** dein Ansible-Repository automatisch per Bootstrap anbinden
([Konfigurationsbeispiele](Konfigurationsbeispiele#übergabe-an-dein-ansible-repository))
oder [Betrieb](Betrieb) lesen.
