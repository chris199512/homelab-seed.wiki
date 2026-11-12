# Building in GitHub Actions

*[Deutsche Version](GitHub-Actions-DE)*

GitHub can build the image for you – you need no Docker on your computer.
Because the image contains your secrets, **always use a private repository**:
artifacts of public repositories can be downloaded by anyone.

## Which way?

| You … | Use |
| --- | --- |
| just want an image, no own repository yet | **A – private copy** of homelab-seed |
| already keep your homelab configuration in a private repository | **B – the action** in your own workflow |

## A – Private copy of homelab-seed

1. On GitHub: *New repository → Import a repository*, URL
   `https://github.com/chris199512/homelab-seed`, visibility **private**.
   (A fork of a public repository cannot be private.)
2. Store your configuration as secrets (*Settings → Secrets and variables →
   Actions*), either individually:

   | Secret | Content |
   | --- | --- |
   | `SEED_CONFIG` | your `config.env` |
   | `SEED_AUTHORIZED_KEYS` | your SSH public key(s) |
   | `SEED_SSH_PRIVATE_KEY` | optional, for the Semaphore bootstrap |
   | `SEED_SECRETS_ENV` | optional, `KEY=VALUE` lines for Semaphore |

   or as one bundle, created locally (validates everything before upload):

   ```bash
   ./build.sh --bundle          # Windows: .\build.ps1 -Bundle
   gh secret set SEED_CONFIG_BUNDLE < out/config.bundle.b64
   ```

   Delete `out/config.bundle.b64` afterwards – it contains your secrets in
   plain text. Hooks are not secret: commit them to `hooks/*.sh`.
3. *Actions → Build image → Run workflow* and choose the destination:
   - **artifact** – download from the run (kept 3 days, counts towards your
     storage quota – the compressed image is about 1.2 GB, the free plan
     includes 0.5 GB)
   - **webdav** – upload to Nextcloud or any WebDAV folder; secrets
     `SEED_WEBDAV_URL`, `SEED_WEBDAV_USER`, `SEED_WEBDAV_PASSWORD`

Updates: `git pull https://github.com/chris199512/homelab-seed.git main` into
your copy.

## B – The action in your own workflow

```yaml
jobs:
  image:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v6

      # Provide config.env and the files it references – e.g. decrypt
      # them from your repository (GPG, SOPS, …) or unpack a bundle.
      - run: ./decrypt-my-config.sh

      - id: seed
        uses: chris199512/homelab-seed@v1
        with:
          config: seed/config.env
          output: ${{ runner.temp }}/out

      - run: curl --fail -T "${{ steps.seed.outputs.image }}" -u "$USER:$PASS" "$WEBDAV_URL/"
```

| Input | Default | |
| --- | --- | --- |
| `config` | `config.env` | path to `config.env`; files it references must be in its directory |
| `output` | `out` | output directory |
| `compress` | `true` | compress with xz |
| `free-disk-space` | `true` | remove unused software on GitHub-hosted runners first |

Outputs: `image`, `checksum` (file paths).

`@v1` always points to the newest **tested** 1.x release: a release only
moves `v1` after its full image build succeeded. Pin an exact version
(`@v1.2.3`) if you want to update deliberately.

## Notes

- The build needs a **Linux** runner with Docker (`ubuntu-latest` works).
- A build takes about 6 minutes on GitHub-hosted runners.
- Decrypting your own files is your workflow's job. If you use GnuPG and see
  `Bad passphrase` on `ubuntu-latest` (Ubuntu 26.04) although the passphrase
  is correct, pin `runs-on: ubuntu-24.04`.
