---
description: Read and manage ContentBox content over HTTP with the headless REST API
---

# REST API

ContentBox ships a JSON REST API under `/cbapi/v1`. Content belongs to a site, so content URLs start with `/cbapi/v1/sites/{site}`, where `{site}` is the site slug or id. The first site is `default`.

The examples use `https://your-site.com`. If your server has no URL rewrites, add `/index.cfm` before `/cbapi`.

## Public reads

Published entries, pages and content store items can be read without logging in:

```bash
curl https://your-site.com/cbapi/v1/sites/default/entries
curl https://your-site.com/cbapi/v1/sites/default/pages
curl https://your-site.com/cbapi/v1/sites/default/contentStore
```

Without a login, items that are not published, are expired or are password protected are not returned.

## Log in

Everything else needs a token. Log in with a ContentBox user:

```bash
curl -X POST https://your-site.com/cbapi/v1/login \
  -d username=admin \
  --data-urlencode password='Your-Password'
```

The response holds the tokens in `data.tokens`:

| Token | Lifetime |
| --- | --- |
| `access_token` | 60 minutes |
| `refresh_token` | 7 days |

Send the access token in either header:

```bash
curl -H "Authorization: Bearer $TOKEN" https://your-site.com/cbapi/v1/whoami
curl -H "x-auth-token: $TOKEN" https://your-site.com/cbapi/v1/whoami
```

What a token may do follows the permissions of its user.

{% hint style="info" %}
Set the `JWT_SECRET` environment variable to a long random value. Without it, ContentBox creates a new key on every start and existing tokens stop working.
{% endhint %}

## Rate limiting

The ContentBox rate limiter also covers the API. A client that sends requests too fast gets a `503` with a "too many requests" message. See [Security Options](../using-contentbox/system/settings/security-options.md).

## Reference

* The OpenAPI specification: [contentbox-swagger.json](https://apidocs.ortussolutions.com/contentbox/7.0.0-snapshot/contentbox-swagger.json)
* The ContentBox classes: [API docs](https://apidocs.ortussolutions.com/contentbox/7.0.0-snapshot/index.html)
