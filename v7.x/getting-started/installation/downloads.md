---
description: Where to download ContentBox, the latest release and the snapshot of the development branch
---

# Downloads

Every download is on `https://downloads.ortussolutions.com/ortussolutions/contentbox/`. Each archive has a `.sha512` and a `.md5` file next to it. Check the `.sha512` before you use it.

## Latest release

These names always point to the latest stable release, like BoxLang does.

| What | File |
|---|---|
| Application, the complete site ([Source Installation](source-installation.md), [Docker](docker.md)) | `contentbox-app-latest.zip` |
| [WAR](war.md) for a servlet container | `contentbox-latest.war` |
| [Express](express.md) for Linux amd64 | `contentbox-express-latest-linux-amd64.tar.gz` |
| Express for Linux aarch64 | `contentbox-express-latest-linux-aarch64.tar.gz` |
| Express for macOS amd64 | `contentbox-express-latest-macos-amd64.tar.gz` |
| Express for macOS aarch64 (Apple silicon) | `contentbox-express-latest-macos-aarch64.tar.gz` |
| Express for Windows | `contentbox-express-latest-windows-amd64.zip` |
| ContentBox module only | `contentbox-latest.zip` |
| Site skeleton only | `contentbox-site-latest.zip` |

`version-latest.properties` tells you which version `latest` is right now:

```
version=7.0.0+12
buildDate=2026-12-28 00:19:45
buildNumber=12
channel=latest
```

## Snapshot

The snapshot is built from every push to the `development` branch. Use it to try what is coming, not in production. The names are the same with `snapshot` in place of `latest`, for example `contentbox-app-snapshot.zip`, `contentbox-snapshot.war` and `contentbox-express-snapshot-linux-amd64.tar.gz`. `version-snapshot.properties` holds its version.

## A specific version

Each version has its own folder, and a snapshot has one too:

```
contentbox/7.0.0/contentbox-app-7.0.0.zip
contentbox/7.0.0/contentbox-7.0.0.war
contentbox/7.0.0/contentbox-express-7.0.0-linux-amd64.tar.gz
contentbox/7.0.0-snapshot/contentbox-app-7.0.0-snapshot.zip
```

Pin the versioned name in scripts and Dockerfiles, so a new release never changes what you build.

## Check a download

```bash
curl -fsSLO https://downloads.ortussolutions.com/ortussolutions/contentbox/contentbox-app-latest.zip
curl -fsSL https://downloads.ortussolutions.com/ortussolutions/contentbox/contentbox-app-latest.zip.sha512
sha512sum contentbox-app-latest.zip
```

The two hashes must match.
