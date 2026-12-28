---
description: Deploy ContentBox as a WAR on a servlet container
---

# WAR

The ContentBox WAR runs on the BoxLang servlet. It is tested on **Apache Tomcat 10.1** (Jakarta EE 10, Java 21). Other servlet containers should work but are not tested.

## Deploy

Download `contentbox-latest.war` (or a versioned `contentbox-7.0.0.war`, see [Downloads](downloads.md)) from `https://downloads.ortussolutions.com/ortussolutions/contentbox/`, check its `.sha512`, and copy it to the `webapps` folder of Tomcat as `ROOT.war` (the site at `/`) and set the environment of the Tomcat process:

```bash
export CONTENTBOX_AUTO_MIGRATE=true
export CONTENTBOX_ADMIN_USERNAME=admin
export CONTENTBOX_ADMIN_EMAIL=me@example.com
export CONTENTBOX_ADMIN_PASSWORD='Change-Me-123'
export DB_DRIVER=postgresql
export DB_CONNECTIONSTRING=jdbc:postgresql://localhost:5432/contentbox
export DB_USER=contentbox
export DB_PASSWORD=contentbox
export ORM_DIALECT=org.hibernate.dialect.PostgreSQLDialect
```

`DB_DRIVER` is `sqlite`, `mysql`, `postgresql`, `mssql` or `oracle`. The BoxLang home is inside the WAR at `WEB-INF/boxlang`, and it already has the ORM, mail, PDF and JDBC driver modules. The first request builds the database and takes about a minute. See [First Start and Setup](first-start-and-setup.md).

The WAR includes the URL rewrite filter, so clean URLs work with no extra setup.
