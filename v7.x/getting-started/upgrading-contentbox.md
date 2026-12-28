---
description: Learn how to upgrade ContentBox CMS with just a couple of steps.
---

# Updates

If you upgrade from minor to minor or patch level, you most likely do not need a guide. When you upgrade between major versions, read the guide of each major version first.

## Upgrading from 6.x to 7

ContentBox 7 is a major change of runtime and install. Read this before you start.

* **BoxLang only.** Adobe ColdFusion and Lucee are not supported. Move your site to BoxLang with the `bx-compat-cfml` module first and test it. Your own themes, widgets and modules need to run on BoxLang too.
* **No web installer.** The `contentbox-installer` module is gone. Set up with [`contentbox setup`](installation/commandbox-installation.md) or the `CONTENTBOX_*` environment variables, see [First Start and Setup](installation/first-start-and-setup.md).
* **Passwords.** The `BCrypt` module is replaced by the BoxLang `bx-password-encrypt` module. Existing hashes keep working, they are standard bcrypt. New and changed passwords use cost 12.
* **Databases.** MySQL 5.7, HyperSonicSQL and Apache Derby are no longer supported.
* **PostgreSQL.** The 7.0 migrations create lowercase table and column names. A PostgreSQL database that 6.x built with mixed case names needs checking before you migrate, [contact us](https://www.ortussolutions.com/contact) if unsure.
* **Dependencies.** `cfmigrations` and `qb` are now production dependencies, and the migrations can run when the site starts.
* **Packages.** Express is a MiniServer with a bundled Java 21 and the Docker image is built on BoxLang. There is a WAR for Tomcat.

## Make a full backup

Back up your database and source. Try the upgrade on a development copy first.

## Update

With the ContentBox CLI project, in the root of your site:

```bash
update --force
```

This updates ColdBox, ContentBox and the other `dependencies` of your `box.json`. Make sure your `.env` credentials are set.

## Run the database migrations

```bash
contentbox setup migrate=true
```

or start the site with `CONTENTBOX_AUTO_MIGRATE=true`. Express, WAR and Docker installs: replace the package or image with the new version and keep your database and `contentbox-custom` folder.

## Professional Updating

The ContentBox team can do the heavy lifting for you, [contact us](https://www.ortussolutions.com/contact).

## Issues Upgrading

Ask in our [community forum](https://community.ortussolutions.com/c/communities/contentbox/15).
