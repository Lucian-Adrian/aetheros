# AetherOS releases

AetherOS is a Debian 13 desktop. This repository holds its update releases only; the source is kept elsewhere.

Installed AetherOS systems read the newest release here once a week (`devos-update`). Each release has:

- `manifest.json`: version, release notes and the SHA-256 of each file
- `manifest.json.sig`: ed25519 signature of the manifest; the system checks it with the public key it was installed with and refuses an update that does not match
- `kit-VERSION.tar.gz`: the desktop files
- `nox-VERSION`: the desktop shell binary (x86-64-v2)

Nothing here needs to be downloaded by hand. On an installed system:

```sh
devos-update status     # installed version and the newest release
devos-update apply      # install the newest release now
devos-update rollback   # go back to the version before the last update
```

Systems installed from an image dated 30 November 2026 or earlier look for updates in a private repository and cannot reach it. Point them here once:

```sh
echo REPO=Lucian-Adrian/aetheros >>/mnt/d/ops/devbook-debian/desktop/state/update.conf
```
