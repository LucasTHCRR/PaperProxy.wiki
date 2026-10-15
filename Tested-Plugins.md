# Tested Plugins

Which plugins were tested on PaperProxy, and **how thoroughly**. "It loads" and "it works" are not the same, so every entry has a coverage level:

| Level | Meaning |
|---|---|
| **Loads** | Starts without errors, nothing else checked |
| **Basic** | Main commands work and permissions are respected |
| **Full** | Commands, permissions, server switches and reconnects tested with players |

Not listed does not mean broken, only untested. Check BungeeCord plugins first with the [Plugin Checker](https://opaperstream.github.io/PaperProxy/).

## BungeeCord plugins

| Plugin | Version | PaperProxy | Level | What was tested |
|---|---|---|---|---|
| LuckPerms-Bungee | 5.5.71 | 1.2.1 | **Full** | Console commands (`lpb user ... permission set`), permissions for proxy and BungeeCord commands with a real 26.1.2 client, server switches, reconnect after all backends restarted (limbo) |
| BungeeMessages | 1.2-RELEASE | 1.2.0 | Loads | Starts and injects its 44 translation keys; join and leave messages were not checked on purpose |
| EmpireBan | 1.1-RELEASE | 1.0.1 | Loads | 100 bots joined under load without errors (after the scheduler fix for blocking SQLite calls); commands not tested |
| ProxyShield | 2.5.1 | 1.2.0 | Loads | Starts, loads its cached VPN lists |
| MaskVPN | 1.0 | 1.2.0 | Loads | Starts |

## Velocity plugins

Velocity plugins run as on Velocity; PaperProxy does not change their API.

| Plugin | Version | PaperProxy | Level | What was tested |
|---|---|---|---|---|
| ViaVersion + ViaBackwards | 5.12.0 | 1.2.1 | **Full** | Installed with `/pp via install`, a 26.1.2 client on 1.21.4 backends: join, server switches, reconnect after restarts |

## Add your results

Tested a plugin? Tell us on [Discord](https://dc.gg/paperstream) or in an [issue](https://github.com/OPaperStream/PaperProxy/issues) with:

- plugin name, version and download link
- PaperProxy version (`/paperproxy`)
- the level you reached and what exactly you tried

If something does not work, please use the bug report template; it asks for everything needed to reproduce it.
