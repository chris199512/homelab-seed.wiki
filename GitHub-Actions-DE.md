# Bauen mit GitHub Actions

*[English version](GitHub-Actions)*

GitHub kann das Image für dich bauen – auf deinem Rechner brauchst du dann
kein Docker. Weil das Image deine Secrets enthält, **immer ein privates
Repository verwenden**: Artefakte öffentlicher Repositories kann jeder
herunterladen.

## Welcher Weg?

| Du … | Nimm |
| --- | --- |
| willst nur ein Image, hast noch kein eigenes Repository | **A – private Kopie** von homelab-seed |
| hast deine Homelab-Konfiguration schon in einem privaten Repository | **B – die Action** in deinem eigenen Workflow |

## A – Private Kopie von homelab-seed

1. Auf GitHub: *New repository → Import a repository*, URL
   `https://github.com/chris199512/homelab-seed`, Sichtbarkeit **private**.
   (Ein Fork eines öffentlichen Repositories kann nicht privat sein.)
2. Konfiguration als Secrets hinterlegen (*Settings → Secrets and variables →
   Actions*), entweder einzeln:

   | Secret | Inhalt |
   | --- | --- |
   | `SEED_CONFIG` | deine `config.env` |
   | `SEED_AUTHORIZED_KEYS` | deine öffentlichen SSH-Keys |
   | `SEED_SSH_PRIVATE_KEY` | optional, für den Semaphore-Bootstrap |
   | `SEED_SECRETS_ENV` | optional, `KEY=VALUE`-Zeilen für Semaphore |

   oder als ein Bundle, lokal erstellt (prüft alles vor dem Hochladen):

   ```bash
   ./build.sh --bundle          # Windows: .\build.ps1 -Bundle
   gh secret set SEED_CONFIG_BUNDLE < out/config.bundle.b64
   ```

   Lösche `out/config.bundle.b64` danach – sie enthält deine Secrets im
   Klartext. Hooks sind nicht geheim: committe sie nach `hooks/*.sh`.
3. *Actions → Build image → Run workflow* und Ziel wählen:
   - **artifact** – Download am Workflow-Lauf (3 Tage aufbewahrt, zählt zum
     Speicherkontingent – das komprimierte Image hat etwa 1,2 GB, der
     Free-Plan enthält 0,5 GB)
   - **webdav** – Upload in die Nextcloud oder einen anderen WebDAV-Ordner;
     Secrets `SEED_WEBDAV_URL`, `SEED_WEBDAV_USER`, `SEED_WEBDAV_PASSWORD`

Updates: `git pull https://github.com/chris199512/homelab-seed.git main` in
deiner Kopie.

## B – Die Action im eigenen Workflow

```yaml
jobs:
  image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      # config.env und die referenzierten Dateien bereitstellen – z. B. aus
      # deinem Repository entschlüsseln (GPG, SOPS, …) oder ein Bundle entpacken.
      - run: ./entschluesseln.sh

      - id: seed
        uses: chris199512/homelab-seed@v1
        with:
          config: seed/config.env
          output: ${{ runner.temp }}/out

      - run: curl --fail -T "${{ steps.seed.outputs.image }}" -u "$USER:$PASS" "$WEBDAV_URL/"
```

| Eingabe | Standard | |
| --- | --- | --- |
| `config` | `config.env` | Pfad zur `config.env`; referenzierte Dateien müssen in ihrem Ordner liegen |
| `output` | `out` | Ausgabeordner |
| `compress` | `true` | mit xz komprimieren |
| `free-disk-space` | `true` | auf GitHub-Runnern vorher ungenutzte Software entfernen |

Ausgaben: `image`, `checksum` (Dateipfade).

`@v1` zeigt immer auf das neueste **getestete** 1.x-Release: Ein Release
verschiebt `v1` erst, wenn sein kompletter Image-Build erfolgreich war. Pinne
eine genaue Version (`@v1.2.3`), wenn du Updates bewusst übernehmen willst.

## Hinweise

- Der Build braucht einen **Linux**-Runner mit Docker (`ubuntu-latest` passt).
- Ein Build dauert auf GitHub-Runnern etwa 6 Minuten.
- Das Entschlüsseln deiner Dateien ist Aufgabe deines Workflows. Meldet GnuPG
  auf `ubuntu-latest` (Ubuntu 26.04) `Bad passphrase`, obwohl die Passphrase
  stimmt, setze `runs-on: ubuntu-24.04`.
