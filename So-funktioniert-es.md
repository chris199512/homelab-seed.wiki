# So funktioniert es

*[English version](How-It-Works)*

homelab-seed erzeugt **ein Image für einen USB-Stick**. Der Stick enthält ein
kleines Installer-System und darin das komplette, vorkonfigurierte System für
die SD-Karte.

```
 dein Rechner / CI             USB-Stick (Installer)                  SD-Karte (dein System)
 ─────────────────             ─────────────────────                  ──────────────────────
 config.env ─▶ Build ─▶ .img ─▶ Boot ─▶ SD-Karte schreiben + prüfen ─▶ Neustart ─▶ Ersteinrichtung
                                                                                    ├─ Updates
                                                                                    ├─ Docker
                                                                                    ├─ Semaphore
                                                                                    ├─ nginx + TLS
                                                                                    ├─ Ansible-Bootstrap
                                                                                    └─ deine Hooks
```

## 1. Build

`build.sh` / `build.ps1` / die GitHub Action starten einen privilegierten
Docker-Container, der

1. die `config.env` prüft und alle Probleme auf einmal meldet,
2. Raspberry Pi OS Lite (64-bit) herunterlädt, die Prüfsumme kontrolliert und
   es zwischenspeichert,
3. das **System-Image** erstellt: Hostname, Sprache, Admin-Benutzer mit
   SSH-Keys, Netzwerk, SSH-Härtung und den Einrichtungsdienst – deine
   Konfiguration liegt darin,
4. aus derselben Basis das **Installer-Image** erstellt und das System-Image
   sowie den Installer-Dienst hinzufügt,
5. `homelab-seed-<hostname>-<datum>.img(.xz)` und eine SHA256-Prüfsumme
   schreibt.

Beim Build wird nichts installiert – das passiert auf dem Pi. Das Image bleibt
dadurch klein und der Build schnell (wenige Minuten).

## 2. Installer (USB-Stick)

Der Pi startet vom Stick, wenn die SD-Karte leer ist. Raspberry Pi OS
vergrößert zuerst sein Dateisystem und startet einmal neu; danach

- wartet der Installer auf das Ziellaufwerk (`TARGET_DEVICE`, normalerweise
  die SD-Karte),
- **verweigert** er das Schreiben auf das Laufwerk, von dem er selbst läuft,
- überspringt er die Installation, wenn auf dem Ziel schon ein
  homelab-seed-System ist (`INSTALLER_IF_INSTALLED="skip"`),
- schreibt er das System-Image, **vergleicht es Byte für Byte** mit dem
  Original und versucht es bei Abweichungen ein zweites Mal,
- startet er neu (oder schaltet ab).

Den Fortschritt zeigt ein HDMI-Bildschirm und `journalctl -u homelab-seed-installer`.

## 3. Erster Start (SD-Karte)

Jetzt startet der Pi von der SD-Karte. Der Einrichtungsdienst wartet auf
Internetzugang und eine synchronisierte Uhr (der Pi hat keine Echtzeituhr) und
führt dann diese Schritte aus:

| Schritt | Was passiert |
| --- | --- |
| system | Paketlisten, Komplett-Upgrade (optional), zusätzliche Pakete |
| unattended_upgrades | automatische Sicherheitsupdates (optional) |
| docker | Docker Engine, Docker-Netzwerk |
| semaphore | Semaphore-UI-Container |
| proxy | nginx-Container, zunächst mit HTTP |
| certificate | TLS-Zertifikat, danach schaltet nginx auf HTTPS |
| semaphore_bootstrap | Projekt, Keys, Repository, Inventory, Secrets, Bootstrap-Playbook |
| hooks | deine eigenen Skripte |
| firewall | ufw-Regeln (optional, zuletzt – eine falsche Regel kann die Einrichtung nicht unterbrechen) |
| finish | die Konfiguration mit allen Secrets wird sicher gelöscht, der Dienst deaktiviert |

Jeder Schritt läuft **einmal**. Erledigte Schritte stehen in
`/var/lib/homelab-seed/steps`. Scheitert ein Schritt – etwa weil das Netz
weg ist –, startet systemd die Einrichtung nach einer Minute neu und sie macht
beim fehlgeschlagenen Schritt weiter (bis zu 10 Versuche in 2 Stunden; jeder
Neustart versucht es erneut).

Zum Schluss startet der Pi noch einmal neu. Ab dann übernimmt dein
Ansible-Projekt in Semaphore.

## Sicherheit

- SSH akzeptiert **nur Keys**, root-Login ist gesperrt. Das Admin-Passwort
  gilt für die Konsole und `sudo`.
- Image und USB-Stick enthalten deine Secrets – behandle sie wie ein Passwort.
- Nach der Einrichtung bleibt nur, was die Dienste brauchen (Semaphore-Umgebung,
  DNS-Zugangsdaten für Zertifikatsverlängerungen), in `/etc/homelab-seed`,
  nur für root lesbar.
