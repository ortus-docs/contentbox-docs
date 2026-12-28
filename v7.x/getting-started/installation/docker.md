---
description: Run ContentBox in a container
---

# Docker

The official image is `ortussolutions/contentbox`, in two flavors: the BoxLang **MiniServer** (default) and **CommandBox** running BoxLang. The source is at [Ortus-Solutions/docker-contentbox](https://github.com/Ortus-Solutions/docker-contentbox).

## Images and tags

| | MiniServer (default) | CommandBox |
|---|---|---|
| Built from | [`ortussolutions/boxlang:miniserver`](https://hub.docker.com/r/ortussolutions/boxlang) | [`ortussolutions/commandbox:jdk21`](https://hub.docker.com/r/ortussolutions/commandbox) with the BoxLang engine (1.20.1) |
| Latest stable | `:latest` | `:commandbox-latest` |
| A version | `:7.0.0` | `:7.0.0-commandbox` |
| Development | `:snapshot` | `:commandbox-snapshot` |

`:latest` and `:commandbox-latest` move only for stable releases (`x.y.z`), never for a prerelease. `:snapshot` and `:commandbox-snapshot` are built from the `development` branch, use them to try what is coming, not in production. In production, pin a version tag such as `:7.0.0`.

Both use the same settings on this page. Settings of the base image also apply: `PORT`, `MAX_MEMORY`, `DEBUG` for the MiniServer, and `BOX_SERVER_*` overrides for CommandBox.

## Quick start

```bash
docker run -d --name contentbox -p 8080:8080 \
  -e CONTENTBOX_ADMIN_USERNAME=admin \
  -e CONTENTBOX_ADMIN_EMAIL=admin@example.com \
  -e CONTENTBOX_ADMIN_PASSWORD='Change-Me-123' \
  -v contentbox-data:/data \
  ortussolutions/contentbox
```

The first start builds the database and takes about a minute. Open `http://localhost:8080`, and the admin at `/cbadmin`. Without the administrator variables a new SQLite database does not start, and the container says why.

## Database

SQLite in the `/data` volume is the default. For another database:

```yaml
environment:
  DB_DRIVER: postgresql          # mysql, postgresql, mssql or oracle
  DB_CONNECTIONSTRING: jdbc:postgresql://db:5432/contentbox
  DB_USER: contentbox
  DB_PASSWORD: contentbox
```

The Hibernate dialect comes from `DB_DRIVER`, set `ORM_DIALECT` to change it. The repository has a [PostgreSQL compose file](https://github.com/Ortus-Solutions/docker-contentbox/blob/development/examples/postgresql/docker-compose.yml).

## Volumes

* `/data` the SQLite database
* `/app/modules_app/contentbox-custom` your themes, widgets, modules and media

## Build your own image

```bash
git clone https://github.com/Ortus-Solutions/docker-contentbox && cd docker-contentbox
docker build --build-arg CONTENTBOX_VERSION=7.0.0 -t contentbox .                                     # MiniServer
docker build -f Dockerfile.commandbox --build-arg CONTENTBOX_VERSION=7.0.0 -t contentbox:commandbox .  # CommandBox
docker build --build-arg CONTENTBOX_VERSION=7.0.0-snapshot -t contentbox:snapshot .                    # development snapshot
```

The build downloads `contentbox-app-{version}.zip` from the [Downloads](downloads.md) folder of that version and checks its `.sha512`. To use another file, pass `--build-arg CONTENTBOX_APP_URL=https://.../contentbox-app-7.0.0.zip`, with its `.sha512` next to it. The moving names `contentbox-app-latest.zip` and `contentbox-app-snapshot.zip` work too, but pin a version for repeatable builds.

## From ContentBox 6

The Lucee and Adobe images, the H2 express database and the `INSTALL`, `EXPRESS`, `BE` and `REMOVE_CBADMIN` variables are gone. See [Upgrading to 7](../upgrading-contentbox.md).
