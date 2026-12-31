---
description: Run ContentBox on your own BoxLang server from the application zip
---

# Source Installation

Use this when you run BoxLang yourself (MiniServer, a servlet container or CommandBox) and want the files on disk. If you only want a site running, use the [ContentBox CLI](commandbox-installation.md), [Express](express.md), [Docker](docker.md) or the [WAR](war.md).

## 1. Get the application

Download `contentbox-app-latest.zip` (or a versioned `contentbox-app-7.0.0.zip`, see [Downloads](downloads.md)) from `https://downloads.ortussolutions.com/ortussolutions/contentbox/`, check its `.sha512` and unzip it into your web root. It holds the site, the ContentBox module with its dependencies and ColdBox.

## 2. Prepare BoxLang

* BoxLang 1.20+ on Java 21
* Install the modules: `bx-orm`, `bx-compat-cfml`, `bx-esapi`, `bx-mail`, `bx-pdf`, `bx-password-encrypt`, `bx-image` and the JDBC module of your database (`bx-sqlite`, `bx-mysql`, `bx-postgresql`, `bx-mssql` or `bx-oracle`). The exact versions are in the `BX_MODULES` list of `build/Build.bx` in the ContentBox repository.
* Register the `contentbox` datasource in your `boxlang.json`. Express uses [this one](https://github.com/Ortus-Solutions/ContentBox/blob/development/build/resources/boxlang.json), which reads `DB_DRIVER`, `DB_CONNECTIONSTRING`, `DB_USER` and `DB_PASSWORD` from the environment.
* Create an empty database (not needed for SQLite).

## 3. Set up and start

Set the environment of the BoxLang process, then start the server. The first request builds the database and creates your administrator:

```bash
CONTENTBOX_AUTO_MIGRATE=true
CONTENTBOX_ADMIN_USERNAME=admin
CONTENTBOX_ADMIN_EMAIL=me@example.com
CONTENTBOX_ADMIN_PASSWORD='Change-Me-123'
```

See [First Start and Setup](first-start-and-setup.md) for every variable.
