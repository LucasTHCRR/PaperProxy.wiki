# Metrics

## Prometheus

```toml
[metrics]
enabled = true
bind = "127.0.0.1"
port = 9225
```

The endpoint is `http://<bind>:<port>/metrics`. It shows players per proxy, server and client version, server status, queue lengths, logins and refused logins, connect times, kicks from backends, the network player count with sync, bot attack mode, heap, threads and uptime.

Keep `bind` on `127.0.0.1` or a private address. The endpoint has no password.

## Status as JSON

Since 1.2.5-BETA the same port also answers `http://<bind>:<port>/status` with JSON for status pages, website widgets and bots:

```json
{"online":42,"max":100,"maintenance":false,
 "servers":[{"name":"lobby","online":true,"players":30,"queue":0,"maintenance":false}],
 "version":"1.2.5-BETA","uptime_seconds":86400}
```

`max` is `limits.max-players`, or `show-max-players` from `velocity.toml` when there is no limit. With network sync there is also `network_online`. Player names are never included. The answer allows requests from any website (CORS), so a status page can fetch it directly through a reverse proxy.

## Grafana

Import [`docs/grafana/paperproxy-dashboard.json`](https://github.com/LucasTHCRR/PaperProxy/blob/main/docs/grafana/paperproxy-dashboard.json) and pick your Prometheus data source.

## Discord webhook

```toml
[discord]
webhook-url = "https://discord.com/api/webhooks/..."
username = "PaperProxy"
events = ["proxy", "health", "antibot", "maintenance", "update", "restart", "punish"]
```

Create the webhook in Discord under channel settings, Integrations, Webhooks. The URL can also be `"${env:NAME}"` or `"file:path"`. The texts are in `messages.yml` under `paperproxy.discord` and can be changed or translated.

## bStats

PaperProxy reports anonymous usage statistics to [bStats](https://bstats.org/plugin/server-implementation/PaperProxy/34471). Turn it off in `plugins/bStats/config.txt`.
