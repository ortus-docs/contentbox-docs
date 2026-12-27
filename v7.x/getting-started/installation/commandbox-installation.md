---
description: Install and set up ContentBox with the ContentBox CLI
---

# \*ContentBox CLI

![CommandBox CLI](../../.gitbook/assets/CommandBoxLogo.png)

[CommandBox](http://www.ortussolutions.com/products/commandbox) is a Command Line Interface (CLI), REPL, Package Manager and Embedded Server. The ContentBox CLI is a CommandBox package that installs ContentBox on BoxLang, connects your database, runs the migrations and sets the site up.

### Requirements

* MacOS, Windows, or Linux
* JDK 21+
* CommandBox 6
* A clean, empty directory on your machine

## Download CommandBox

You can download CommandBox from the official site: [http://www.ortussolutions.com/products/commandbox#download](http://www.ortussolutions.com/products/commandbox#download) and install it in your preferred Operating System (Windows, Mac, Unix).

{% embed url="https://commandbox.ortusbooks.com/setup/installation" %}
Installation Instructions
{% endembed %}

### Starting CommandBox

Once you download and expand CommandBox, you will have the `box.exe` or `box` binary, which you can place in your Windows Path or \*Unix `/usr/bin` folder to have it available system-wide. Then open the binary, and CommandBox will unpack itself in your user's directory: `{User}/.CommandBox`. This happens only once; the next thing you know, you are in the CommandBox interactive shell!

![box shell](<../../.gitbook/assets/image (8).png>)

We can execute a-la-carte commands from our command line or go into the interactive shell for multiple commands. We recommend the faster interactive shell, which can remain open in your project root.

## Install ContentBox-CLI

```bash
install contentbox-cli
```

## Install a site

Create an empty database first (not needed for SQLite), then an empty directory:

```bash
mkdir mySite --cd
contentbox install name="MySite" databaseType="PostgreSQL" databaseUsername="postgres" databasePassword="secret" adminEmail="me@example.com"
```

`databaseType` is `MySQL8`, `PostgreSQL`, `MicrosoftSQL`, `SQLite` or `Oracle`. Or run `contentbox install-wizard` and answer the questions. The command installs ContentBox and its dependencies, writes your `.env`, `box.json` and `server.json` for BoxLang, creates the migrations table and, when you give an `adminEmail`, finishes by running `contentbox setup`.

## Set it up

ContentBox 7 has no web installer. `contentbox setup` builds the database, creates the first administrator and the default site, restarts the server and waits until the site answers:

```bash
contentbox setup adminUsername=admin adminEmail=me@example.com
```

Leave `adminPassword` out and you are asked for it, masked. It needs 8 or more characters with a digit, an uppercase letter, a lowercase letter and a special character. The password is removed from the `.env` once the site is running. More options: `adminFirstName`, `adminLastName`, `siteName`, `siteTagLine`, `siteDomain`, `siteEmail`, `migrate=false`, `startServer=false` and `timeout`. See [First Start and Setup](first-start-and-setup.md) for the environment variables behind them.

Then open your site, and the admin at `/cbadmin`.

## PostgreSQL

ContentBox creates PostgreSQL tables and columns in lowercase. The CLI picks the right migration grammar for you, there is nothing to configure.

## Other commands

`contentbox create module`, `contentbox create theme` and `contentbox create widget` scaffold your own extensions. Run `contentbox` to see them all.
