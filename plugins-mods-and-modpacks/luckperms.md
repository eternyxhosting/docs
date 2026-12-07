# LuckPerms: set up permissions on a Minecraft server

LuckPerms is the go-to plugin for managing permissions on a Minecraft server. You decide exactly what players can do, from vanilla commands to features other plugins add. It scales from a small friends server to a full network.

Your server software must support plugins. On Vanilla, a `plugins/` folder never appears, so LuckPerms will not run.

## Quick overview

1. Open the **Plugins** tab, search for LuckPerms, and click **Add to cart** for the Paper build.
2. Click **Restart**. A plain `reload` will not load the plugin.
3. In **Console**, type `lp editor` (no leading slash) and open the link.
4. Create a group (for example default, vip, admin).
5. Add permissions (for example `minecraft.command.gamemode`).
6. Assign a player: `/lp user <player> parent set <group>`

## What are permissions?

Commands and features on a server each sit behind a permission node. Some come from Minecraft itself. Others come from plugins. The permission controls who may use that action.

A permission is dotted text, for example:

```
minecraft.command.ban
```

That is the permission for `/ban` (see [How to ban and unban players in Minecraft](../general-guides/how-to-ban-and-unban-players-in-minecraft.md)).

- Every plugin can ship its own permission nodes
- LuckPerms is the central place to manage them
- You attach permissions to players or to groups

## Install LuckPerms

Open your server and go to the **Plugins** tab. In the search field (**Search plugins…**), type LuckPerms. Enable **Modrinth** and **Hangar**. Click **Add to cart** for the Paper build, not an abandoned old variant.

Your software must support plugins (Paper, Purpur, or Spigot). Vanilla will not run LuckPerms. Switch the fork with How to change the Minecraft server type in Eternyx Dashboard.

If you prefer a manual upload, download the matching build from the official LuckPerms site. Open **File browser**, go to `plugins` (or `mods` on Fabric or Forge), and click **Upload**.

After install, click **Restart**.

## LuckPerms editor (web UI)

LuckPerms includes a web editor so you can manage groups and permissions with clicks instead of console-only work.

### Open the editor

In **Console**, without a leading slash:

```
lp editor
```

Click the generated link.

The first time, a prompt shows a trust command:

`/lp trusteditor <code>`

Paste it into **Console**. Without that step the editor stays locked. After you trust it, the UI loads and you work there.

### What you do in the editor

- create groups (ranks)
- add permissions
- manage players

### Create a group

Click **+** next to **GROUP** and fill in:

| Option | Meaning |
| --- | --- |
| Group name | Internal group name |
| Display name | Name shown to players |
| Weight | Priority (higher number wins) |
| Parent | Parent group |
| Prefix/Suffix | Tag before or after the name |

### Add a permission

Open the group and type the permission in the bottom row.

Examples:

- `minecraft.command.ban`: the player may use `/ban`
- `minecraft.command.gamemode`: the player may change game mode (creative, survival)
- `minecraft.command.whitelist`: the player may manage the whitelist

Set **true** or **false** to allow or deny. If you set `bukkit.command.plugins` to **FALSE**, that group cannot use `/pl`. The change applies right away. To restore access, set the same node back to **true**, or remove it with `permission unset`.

## Basic LuckPerms commands

### General commands

- `/lp help`: help and command list
- `/lp creategroup <group>`: create a group
- `/lp deletegroup <group>`: delete a group
- `/lp listgroups`: list groups
- `/lp editor`: open the web editor link

### Player permissions

- `/lp user <player>`: player management commands
- `/lp user <player> permission set <permission>`: add a permission (add `false` to deny)
- `/lp user <player> permission unset <permission>`: remove a permission
- `/lp user <player> permission info`: list the player's permissions

### Groups

- `/lp group <group>`: group management commands
- `/lp group <group> permission set <permission>`: add a permission to the group
- `/lp group <group> permission unset <permission>`: remove a permission from the group
- `/lp group <group> permission info`: list group permissions
- `/lp group <group> meta setprefix <prefix>`: set the group prefix

### Assign groups

- `/lp user <player> parent set <group>`: set the player's primary group
- `/lp user <player> parent addtemp <group> 7d`: temporary group (for example 7 days)

### Group inheritance

- `/lp group <group> parent set <parent>`: the group inherits the parent's permissions

## MySQL database (advanced)

Without a database, permissions stay local and will not sync across a network. If you run BungeeCord or Velocity, MySQL is required for sync.

### Configure MySQL

1. Open `/plugins/LuckPerms/config.yml`
2. Set:

```yml
storage-method: MySQL
data:
  address: <IP>
  database: <database-name>
  username: <user>
  password: '<password>'
```

Wrong credentials mean LuckPerms will not connect. The server may still start, but permissions stay wrong or stuck on the old local store. Double-check address, database name, user, and password, then click **Restart**.

Create the database in Eternyx Dashboard before you fill in these values.

## Proxy (BungeeCord / Velocity)

LuckPerms also runs on a proxy (BungeeCord or Velocity). That is the usual setup for larger networks.

### How the pieces fit

- Install LuckPerms on the proxy (BungeeCord or Velocity build)
- Install LuckPerms on every backend (Paper, Spigot, and similar)
- Every server must use the **same MySQL database**, or permissions stay isolated

Players then keep the same groups and rights across the network.

### Commands on the proxy

Without a shared MySQL between proxy and backends, use different commands:

- `/lpb`: on BungeeCord
- `/lpv`: on Velocity

With a correctly shared database, use:

- `/lp`: works on every server

## Set up prefixes

LuckPerms stores and manages prefixes. It does not render them in-game by itself. To show a prefix in chat or on the TAB list, you need extra plugins. Your software must support plugins.

### Plugins that display prefixes

**Chat**

- [LPC (LuckPerms Chat)](https://www.spigotmc.org/resources/lpc-chat-formatter-1-7-10-1-21-11.68965/): recommended
- [EssentialsX Chat](https://modrinth.com/plugin/essentialsx-chat-module/versions): part of [EssentialsX](essentialsx-install-and-configure-on-a-minecraft-server.md)

**TAB list**

- [TAB (by NEZNAMY)](https://modrinth.com/plugin/tab-was-taken)

## Common problems

### LuckPerms commands do nothing

Confirm you have OP. In **Console**, without a slash: `op <your_name>`. See [How to give a player OP on a Minecraft server](../general-guides/how-to-give-a-player-op-on-a-minecraft-server.md).

Check that LuckPerms loaded and the console shows no errors for it.

### Prefixes missing in chat or TAB

- The player must be in the right group
- If the prefix shows in one place only (TAB yes, chat no), you are missing a chat plugin
- Check group **weight**: higher number wins
- Use compatible plugins (LPC, EssentialsX Chat, TAB)

### Permissions do not work

- Run only **one** permissions plugin (LuckPerms)
- The permission must actually exist (each plugin has its own nodes)
- Check that you did not set it to `false`
- After bigger changes, click **Restart**

On Fabric servers, vanilla Minecraft permissions often do not apply. That is a Fabric limitation.

### Permissions do not sync between servers

- MySQL is not configured
- Each server stores locally: set up MySQL (see the section above)
- Every server must use the same database credentials

### Prefixes show in the wrong order

- Wrong group **weight** values
- Multiple groups on one player can overlap
- Review group order and priority

For a private server, also set up a [whitelist](../general-guides/how-to-set-up-whitelist-on-a-minecraft-server.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/luckperms) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/luckperms) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/luckperms) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/luckperms) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/luckperms) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/luckperms)
