---
title: Email & Network
description: "Questions about sending email from apps, outbound connections, IP addresses, proxy headers, data centers and time zones."
sidebar:
  order: 3
---

## Sending Emails
Some apps need to send emails to work properly, e.g. for password resets, notifications or newsletters. PikaPods doesn't offer an email sending service, so you need an account with an email provider. Some popular options are [Mailjet](https://www.mailjet.com/), [Mailgun](https://www.mailgun.com/) and [Postmark](https://postmarkapp.com/). If you already have a Google/Gmail account, you could [use](https://support.google.com/a/answer/176600?hl=en#gmail-smtp-option) that too.

Your email provider will give you these SMTP details:

- **Host**: the provider's mail server, e.g. `smtp.mailgun.org`
- **Port**: use a *submission port*, like 465 or 587. To prevent spam from our systems, port 25 is blocked.
- **Username and password**: sometimes called SMTP credentials or API key
- **Sender address**: an address on a domain you have verified with the provider

Where to enter them depends on the app. Some have an email section in their own settings, others use environment variables under *⚙️ Edit Pod Settings* > *Env Vars*. The [App Help](/apps) page of your app has the details where special steps are needed.


## IPv6 Support
All our servers are reachable via both IPv4 and IPv6.


## Outbound Connections
Pods can open outbound connections to any host over IPv4 and IPv6. This includes HTTP and HTTPS (ports 80 and 443) and the SMTP submission ports 465 and 587. There is nothing to enable for this. The only exception is port 25, which is blocked to prevent spam from our systems.

If your app can't reach an external service or runs into timeouts, the connection is usually rejected on the side of that service. Check the exact error under *Troubleshooting > Logs* and ask the service whether it blocks the [IP address of your pod](#pod-ip-addresses).


## Pod IP Addresses
The IP addresses of a pod aren't guaranteed to be static and there is no fixed range to add to an allowlist. In practice a pod stays on the same server for years and its addresses only change when it's moved to another server, so changes are rare.

The current IPv4 and IPv6 addresses are the ones your pod's `.pikapod.net` hostname resolves to. Outbound connections from the pod use the same addresses:

```sh
dig a your-pod.pikapod.net +short
dig aaaa your-pod.pikapod.net +short
```

If a service that allowlists your pod by IP stops working, look up the addresses again. Where a service supports it, allowlisting by hostname avoids the problem.


## Proxy Headers

Your pod runs behind a proxy, which handles SSL. The following proxy headers are set and can be used by pods to e.g. log the actual IP of visitors:

- `X-Forwarded-For`
- `X-Forwarded-Proto`
- `X-Forwarded-Host`


## Data Centers

Depending on the region you choose, most pods will be deployed in the following data centers:

- EU region: Hetzner Falkenstein, Germany and Hetzner Finland
- US region: Evocative BOS1 Data Center, Boston, MA and Cyber WURX, Atlanta, GA

Additional data center partners may be added over time, depending on current market conditions and operational needs.


## Time Zones
Our servers all run on standard UTC time zone. If you prefer to use a different time zone, you can often adjust it in the app itself or pass a new time zone via the `TZ` environment variable in *⚙️ Edit Pod Settings* > *Env Vars*. See [here](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List) for a list of supported time zones. When supported, simply put any value from the *TZ Identifier* column as `TZ` env var. E.g. `EST`, `America/Detroit` or `Etc/GMT+5`.
