---
description: How a new ContentBox builds its database and creates the first administrator
---

# First Start and Setup

ContentBox 7 has no web installer. Until it is set up, every request fails with a `ContentBoxNotSetup` error that says how to set it up. Setup does two things, in this order:

1. **Migrate**: build or update the database schema.
2. **Setup**: create the first administrator, the default site, the settings and the security rules. Setup is idempotent: once ContentBox is active it does nothing.

The [ContentBox CLI](commandbox-installation.md) does both with `contentbox setup`. Express, Docker and WAR do both on start from environment variables.

## Environment variables

| Variable | |
|---|---|
| `CONTENTBOX_AUTO_MIGRATE` | `true` builds and updates the database when ContentBox starts. Off by default, Express and Docker turn it on. |
| `CONTENTBOX_ADMIN_USERNAME`, `CONTENTBOX_ADMIN_EMAIL`, `CONTENTBOX_ADMIN_PASSWORD` | The first administrator. Required for a new install. |
| `CONTENTBOX_ADMIN_FIRSTNAME`, `CONTENTBOX_ADMIN_LASTNAME` | Optional |
| `CONTENTBOX_SITE_NAME`, `_TAGLINE`, `_DESCRIPTION`, `_KEYWORDS`, `_DOMAIN`, `_DOMAIN_REGEX`, `_EMAIL`, `_OUTGOING_EMAIL` | Optional site details |
| `CONTENTBOX_MAIL_SERVER`, `_USERNAME`, `_PASSWORD`, `_SMTP`, `_TLS`, `_SSL` | Optional mail settings |
| `DB_DRIVER`, `DB_CONNECTIONSTRING`, `DB_USER`, `DB_PASSWORD` | The `contentbox` datasource of the WAR, Express and Docker packages |
| `DB_GRAMMAR` | The migrations grammar. Leave it empty: ContentBox picks the one for your database. |
| `COLDBOX_REINITPASSWORD` | The framework reinit password. When it is not set, a random one is generated on every start, so nobody can reinit. |

The administrator password must have 8 or more characters with a digit, an uppercase letter, a lowercase letter and a special character. The administrator variables are only read until ContentBox is set up. They are never stored as settings and never logged. Remove the password from your environment once ContentBox is running.

Any other `CONTENTBOX_*` variable overrides a ContentBox setting by name.

## Databases

SQLite, MySQL 8, PostgreSQL, Microsoft SQL Server and Oracle.

* **PostgreSQL**: ContentBox creates every table and column name in lowercase. Do not rename them.
* **Oracle**: not release ready in 7.0.0. The schema builds but sign in does not work yet.

{% hint style="warning" %}
Take a backup before you turn on `CONTENTBOX_AUTO_MIGRATE` on an existing database.
{% endhint %}
