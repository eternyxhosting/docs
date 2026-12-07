# Add support for older and newer versions on a Minecraft server

ViaVersion, ViaBackwards, and ViaRewind translate the protocol. A newer client can join an older server, and an older client can join a newer one. They do not add new blocks, items, or world height.

Your server software must support plugins (Paper, Purpur, Spigot). Start with the installer on the **Plugins** tab.

## Quick overview

1. Open **Plugins** and install ViaVersion. For older clients from 1.9, add ViaBackwards. For 1.8 clients, also add ViaRewind.
2. Click **Restart**. A plain `reload` is not enough.
3. On **Console**, type `plugins` and `viaversion`. Green names mean they are running.

## What each plugin does

| Plugin | Who it lets in | Dependency |
| --- | --- | --- |
| **ViaVersion** | Newer clients on an older server | Enough on its own if you only want newer clients |
| **ViaBackwards** | Older clients from 1.9 on a newer server | Needs ViaVersion |
| **ViaRewind** | 1.8 clients on a newer server | Needs ViaVersion and ViaBackwards |

ViaRewind also documents 1.7 clients. On Paper the practical target is usually 1.8.

## 1. Install the plugins

Open the server and the **Plugins** tab. In **Search plugins…**, type ViaVersion. Enable **Modrinth** and **Hangar**. Click **Add to cart**. Add ViaBackwards and ViaRewind the same way if you need them. ViaVersion needs Java 17 or newer. Change Java here: How to change the Java version on a Minecraft server in Eternyx Dashboard.

![ViaVersion search on the Plugins tab](https://cdn.eternyx.eu/bd3374a7-3d07-44bc-a6db-f073fdb9aa18.png)

The `.jar` files must land in `plugins/`, not next to `server.jar`. Two copies of the same plugin fight over commands. Keep one ViaVersion jar, one ViaBackwards, and one ViaRewind.

A `plugins/` folder never appears on Vanilla. Vanilla does not run plugins. Switch to Paper: How to change the Minecraft server type in Eternyx Dashboard.

If you upload by hand, download from [Modrinth](https://modrinth.com/plugin/viaversion) ([ViaBackwards](https://modrinth.com/plugin/viabackwards), [ViaRewind](https://modrinth.com/plugin/viarewind)) or [Hangar](https://hangar.papermc.io/ViaVersion/ViaVersion). Open **File browser**, the `plugins` folder, then **Upload**.

![File browser plugins folder](https://cdn.eternyx.eu/425c34b7-1caf-4679-b712-30cdb3ab8311.png)

## 2. Restart the server

Via* plugins load only on start. `reload` does not reload them. After a bad reload ViaVersion breaks and players cannot join. Click **Restart**.

![Restart after installing Via plugins](https://cdn.eternyx.eu/45f3a9b1-173a-440d-a1f1-d0d879d6781e.png)

After the first start ViaVersion creates `plugins/ViaVersion/config.yml`. Defaults are fine. Optionally use `block-versions` to block specific clients.

## 3. Check in Console

The server must be running. Open **Console**. Type commands in **Type a command and press Enter…**, without a leading slash.

```
plugins
```

ViaVersion, ViaBackwards, and ViaRewind should be green. Red or missing means they did not load. Read the startup log.

![Plugins tab after Via install](https://cdn.eternyx.eu/bc77a9bd-20fc-4d0e-b5c0-5066bdcaf887.png)

Then:

```
viaversion
```

Console prints the version and commands. Alias: `viaver`.

![Console viaversion command output](https://cdn.eternyx.eu/ed968d71-6dd5-4e79-902f-a7950219abfa.png)

When players connect, `viaversion list` shows their protocol.

## What Via* does not fix

Via* translates packets. They do not give an old client a new block, item, or mechanic. That is not a bug a newer plugin version will fix.

A 1.16 client on a 1.21 server does not see new blocks the way a new client does. Textures and behaviour are missing.

On a 1.17+ world, clients below 1.17 cannot see or edit blocks below y=0 or above y=255. Keep spawn and builds between y=0 and y=255, or require client 1.17+.

Other plugins must match the server version, not the client. An anticheat that expects one protocol can kick players.

## Common problems

### Older clients cannot join, newer ones can

You only have ViaVersion. It lets newer clients in. From 1.9 add ViaBackwards. For 1.8 also add ViaRewind. Then **Restart**.

### After reload players cannot join

`reload` does not load Via*. A plugin manager does not either. Click **Restart**.

### Vanilla will not run plugins

Software must support plugins. The JAR must be in `plugins/`. On Vanilla there is no `plugins/`. Change software with How to change the Minecraft server type in Eternyx Dashboard, then restart.

### Two jars of the same plugin in plugins

Keep one ViaVersion, one ViaBackwards, and one ViaRewind. Delete duplicates, then **Restart**.

### A client below 1.17 cannot see tunnels under y=0

World height from 1.17+ goes outside 0-255. Clients below 1.17 cannot see those blocks. ViaBackwards cannot translate that. Keep spawn between 0 and 255, or require a newer client.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/jak-pridat-podporu-pro-starsi-a-novejsi-verze-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/ako-pridat-podporu-pre-starsie-a-novsie-verzie-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/unterstuetzung-fuer-aeltere-und-neuere-versionen-auf-einem-minecraft-server-hinzufuegen) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/dodawanie-obslugi-starszych-i-nowszych-wersji-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/regebbi-es-ujabb-verziok-tamogatasanak-hozzaadasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/comment-ajouter-le-support-des-anciennes-et-nouvelles-versions-sur-un-serveur-minecraft)
