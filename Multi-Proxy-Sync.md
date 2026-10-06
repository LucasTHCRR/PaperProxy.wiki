# Multi Proxy Sync

Several PaperProxy instances can share state through Redis.

```toml
[sync]
enabled = true
proxy-id = "proxy-1"
redis-host = "127.0.0.1"
redis-port = 6379
redis-password = ""
redis-database = 0
network-player-count = true
```

Give every proxy its own `proxy-id`.

## What is shared

- Player count of the whole network in the server list (`network-player-count`)
- `/find` finds players on other proxies
- `/alert` reaches players on every proxy
- `/pp network` lists all proxies and their players
- A player who logs in on a second proxy is removed from the first
- Bans and mutes (see [Moderation](Moderation))

Each proxy sends a heartbeat every 10 seconds. A proxy that stops without cleaning up drops out after 30 seconds.

## Not shared yet

Parties and queues are per proxy.
