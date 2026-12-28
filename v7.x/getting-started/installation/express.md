---
description: A self contained ContentBox with its own Java runtime
---

# Express

Express is a folder with everything in it: ContentBox, the BoxLang MiniServer and a Java 21 runtime (Liberica JDK Lite). Unzip it and start it, nothing else to install. It is like a USB edition of ContentBox.

Get the file for your platform from [Downloads](downloads.md): `linux-amd64`, `linux-aarch64`, `macos-amd64`, `macos-aarch64` or `windows-amd64`. For example, `https://downloads.ortussolutions.com/ortussolutions/contentbox/contentbox-express-latest-linux-amd64.tar.gz`.

## Start it

```bash
tar xzf contentbox-express-latest-linux-amd64.tar.gz
cd contentbox-express
./start.sh
```

On Windows, unzip it and run `start.bat`.

The first time, it asks for the administrator username, email and password (the password is not shown), builds the database and starts. The first request takes about a minute. Then open `http://127.0.0.1:8589`.

To start without questions (a service, a script), set the variables first:

```bash
CONTENTBOX_ADMIN_USERNAME=admin CONTENTBOX_ADMIN_EMAIL=me@example.com CONTENTBOX_ADMIN_PASSWORD='Change-Me-123' ./start.sh
```

## Settings

| Variable | Default | |
|---|---|---|
| `CONTENTBOX_PORT` | `8589` | The port |
| `CONTENTBOX_HOST` | `127.0.0.1` | Use `0.0.0.0` to share it on your network |
| `JAVA_OPTS` | `-Xmx1g` | JVM options |
| `DB_DRIVER`, `DB_CONNECTIONSTRING`, `DB_USER`, `DB_PASSWORD`, `ORM_DIALECT` | SQLite in `data/` | Use another database, see [First Start and Setup](first-start-and-setup.md) |

Your data is in the `data` folder, and your themes, widgets and media in `app/modules_app/contentbox-custom`. Back both up.

{% hint style="info" %}
Express is for trying, development and small sites. For production, use a database server and put a web server with HTTPS in front of it.
{% endhint %}
