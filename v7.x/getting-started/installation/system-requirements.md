---
description: The ContentBox system requirements
---

# System Requirements

## BoxLang

ContentBox 7 runs on [BoxLang](https://boxlang.io) 1.20 or newer, with the `bx-orm` 2 module (Hibernate 7). Adobe ColdFusion and Lucee are **not** supported, since they do not support Hibernate 7.

## Java

Java 21 or newer. The [Express](express.md) and [Docker](docker.md) packages bring their own.

## ContentBox CLI

Optional but recommended: the [ContentBox CLI](commandbox-installation.md) needs CommandBox 6.

## Databases

* SQLite (the default of Express and Docker)
* MySQL 8+ (InnoDB only)
* PostgreSQL 13+
* Microsoft SQL Server 2019+
* Oracle (not release ready in 7.0.0, see [First Start and Setup](first-start-and-setup.md))

MySQL 5.7, HyperSonicSQL and Apache Derby are no longer supported. If you need another database engine, [contact us](https://www.ortussolutions.com/contact).

### Microsoft SQL Caveats

If an error says that `cb_permission` cannot be inserted, the JDBC driver created the tables in the `master` schema and not in your database. Remove the `cb_*` tables from `master`, make sure the connection string names your database, and start again.

## URL Rewriting

ContentBox uses clean URLs. The BoxLang MiniServer (Express, Docker, CLI servers) and the WAR already have rewrite rules, there is nothing to configure. Behind Apache or IIS, proxy to the BoxLang server.
