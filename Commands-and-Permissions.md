# Commands and Permissions

| Command | Permission |
|---|---|
| `/paperproxy` (`/pp`) | everyone, unless `paperproxy.command.info` is denied |
| `/pp reload` | `paperproxy.command.reload` |
| `/pp servers`, `/pp network` | `paperproxy.command.servers` |
| `/pp maintenance [on\|off] [server]` | `paperproxy.command.maintenance` |
| `/pp limit [players\|off]` | `paperproxy.command.limit` |
| `/pp plugin list\|reload\|unload\|load` | `paperproxy.command.plugin` |
| `/pp via install\|update` | `paperproxy.command.via` |
| `/pp update` | `paperproxy.update` |
| `/pp restart <seconds> [reason]`, `/pp restart cancel` | `paperproxy.command.restart` |
| `pp paperguard key\|rotate` | console only |
| `/alert`, `/find`, `/ip` | `paperproxy.command.alert`, `.find`, `.ip` |
| `/hub`, `/lobby` | everyone (when `hub-command.target` is set) |
| `/queue`, `/queue leave` | everyone |
| `/party`, `/pc` | everyone |
| `/send` | `velocity.command.send` |
| `/ban`, `/unban`, `/banlist` | `paperproxy.command.ban` (with `punish.enabled`) |
| `/mute`, `/unmute` | `paperproxy.command.mute` (with `punish.enabled`) |
| `/kick` | `paperproxy.command.kick` (with `punish.enabled`) |

## Other permissions

| Permission | Effect |
|---|---|
| `paperproxy.maintenance.bypass` | join during maintenance |
| `paperproxy.limit.bypass` | join when the network is full (`limits.max-players`) |
| `paperproxy.notify.health` | told when servers go down or come back |
| `paperproxy.notify.antibot` | told about bot attacks |
| `paperproxy.update` | update notice on join |
| `paperproxy.queue.bypass` | join full servers |
| `paperproxy.queue.priority.<0-100>` | queue priority |
| `paperproxy.antibot.bypass` | ignore the accounts per IP limit |
| `paperproxy.tabcomplete.bypass` | see hidden commands |
| `paperproxy.punish.exempt` | cannot be banned, muted or kicked |
