# EssentialsX: install and configure on a Minecraft server

EssentialsX adds commands that vanilla Minecraft doesn't have: homes (`/home`), warps, teleport requests (`/tpa`), kits, money, private messages and tools for admins. It runs on servers with Paper or Purpur. If your server is on Vanilla, first switch it to Paper with **Change software** in **Settings**.

## Install from the plugin catalog

You install EssentialsX on the **Plugins** tab, without downloading or uploading any files.


1. Open your server and the **Plugins** tab.
2. In the top right, click **Catalog**.
3. In the **Search plugins…** field, type `EssentialsX`.
4. On the **EssentialsX** result by mdcfe, click **Add to cart**. The other results are add-on modules.
5. In the cart at the bottom, click **Install**.
6. Check what will be installed and click **Confirm install**.


![EssentialsX is searched in the catalog and added to the cart; after Install and Confirm install it shows up in the plugin list](https://cdn.eternyx.eu/42258c1b-7d76-4349-b5d6-d521a719c722.gif "From the search to the installed plugin.")

## Restart the server

The server loads plugins only when it starts. So open the **Console** tab and click **Restart**. On its first start, EssentialsX creates the `plugins/Essentials` folder with its settings.

To check that the plugin loaded, type `plugins` in the Console. Under the **Bukkit Plugins** line, Essentials must be green. A red or missing name means the plugin didn't load. For that case, see [Minecraft server won't start because of a plugin](../server-errors-and-how-to-fix-them/minecraft-server-wont-start-because-of-a-plugin.md).

![Console with the output of plugins: Server Plugins (3), with Essentials, LuckPerms and ViaVersion in green under Bukkit Plugins](https://cdn.eternyx.eu/235aac18-00ac-4514-bfda-04dd2ddfda06.png "Essentials is green in the list, so the plugin is running.")

## Who can use the commands

Without a permissions plugin, only operators can use EssentialsX commands. A regular player who types `/sethome` or `/home` gets the answer "You do not have access to that command."

![In-game chat: the player typed /sethome base and the server answered You do not have access to that command.](https://cdn.eternyx.eu/08dfdf68-397a-4279-8419-190ebb2e8ca0.png "A player without permissions who isn't an operator.")

You allow the commands for players with the [LuckPerms](luckperms.md) plugin. Type these commands in the Console and every player gets homes, teleport requests and warps:

```
lp group default permission set essentials.sethome true
lp group default permission set essentials.home true
lp group default permission set essentials.delhome true
lp group default permission set essentials.tpa true
lp group default permission set essentials.tpaccept true
lp group default permission set essentials.tpdeny true
lp group default permission set essentials.warp true
```

Every EssentialsX command has the permission `essentials.<command>`. Operators have every permission, also with LuckPerms.

## The most used commands

In the game you type commands with a slash, in the Console without it. Give the commands marked as admin only to operators or your team.

### Homes and warps

| Command | What it does |
| --- | --- |
| `/sethome <name>` | saves a home where you're standing |
| `/home <name>` | teleports you to the home |
| `/delhome <name>` | deletes a home |
| `/setwarp <name>` | creates a warp for every player (admin) |
| `/warp <name>` | teleports you to the warp |
| `/delwarp <name>` | deletes a warp (admin) |

### Teleport

| Command | What it does |
| --- | --- |
| `/tpa <player>` | asks a player if you can teleport to them |
| `/tpahere <player>` | asks a player to teleport to you |
| `/tpaccept` | accepts a teleport request |
| `/tpdeny` | denies a teleport request |
| `/back` | takes you back to where you were before your last teleport |
| `/tp <player>`, `/tphere <player>` | teleport without a request (admin) |

The request arrives in the chat together with how to accept or deny it. If the player doesn't answer within 120 seconds, it times out.

![In-game chat: Home set to current location, then KubaPvP has requested to teleport to you, the hints for /tpaccept and /tpdeny and the 120 second timeout](https://cdn.eternyx.eu/6c17e67f-0191-431b-bd12-04e172ea9a10.png "The player saved a home and KubaPvP asks to teleport to them.")

### Money and kits

EssentialsX has its own money. You don't need any other plugin for `/balance` and `/pay`. Install Vault only when another plugin asks for it, a shop for example.

| Command | What it does |
| --- | --- |
| `/balance` | shows your balance |
| `/pay <player> <amount>` | sends money to another player |
| `/baltop` | list of the richest players |
| `/eco give <player> <amount>` | gives a player money (admin) |
| `/kit <name>` | gives you a set of items, the default one is `tools` |

Kits are defined in the `kits.yml` file in the plugin's folder.

### Managing players

| Command | What it does |
| --- | --- |
| `/heal <player>` | fills a player's health |
| `/feed <player>` | fills a player's hunger |
| `/fly <player>` | turns flying on or off |
| `/mute <player>` | mutes a player in the chat |
| `/kick <player> <reason>` | kicks a player from the server |

## Settings in config.yml

You edit the EssentialsX files right on the **Plugins** tab, without searching the file browser.


1. On the **Plugins** tab, click **Config** next to EssentialsX.
2. On the left, pick `config.yml`.
3. Change the value and click **Save** in the top right.
4. Type `essentials reload` in the Console. The change applies right away, no restart needed.


![File editor with the EssentialsX config.yml, the lines #locale: en and per-player-locale: true highlighted](https://cdn.eternyx.eu/f5a82b0c-73c4-4d6c-9638-925dbb91bde0.png "You set the language of the messages on two lines of config.yml.")

If you don't see the **Config** button, click the **Rescan** icon in the top right. The settings folder only appears after the plugin's first start.

| Setting | Default | What it does |
| --- | --- | --- |
| `locale` | off (`#locale: en`) | language of the messages; remove the `#` and write a language code, for example `locale: de` |
| `per-player-locale` | `false` | with `true`, every player gets the messages in the language of their game |
| `teleport-delay` | `0` | how many seconds a player waits for a teleport; moving cancels it |
| `teleport-cooldown` | `0` | how many seconds must pass between two teleports |
| `starting-balance` | `0` | how much money a new player gets |
| `currency-symbol` | `'$'` | currency symbol next to amounts |
| `custom-join-message` | `"none"` | your own message when a player joins |
| `disabled-commands` | empty | EssentialsX commands you want to turn off |

## Add-on modules

The main EssentialsX plugin is enough for everything above. Modules add more features and work only together with it. You install them the same way from the catalog, even several at once in one cart. Click **Restart** again afterwards.

| Module | What it adds |
| --- | --- |
| EssentialsX Spawn | `/spawn`, `/setspawn` and the place where new players appear |
| EssentialsX Chat | your own chat format and player prefixes |
| EssentialsX Protect | stops fire spread, TNT explosions and more, set in the `protect` section of `config.yml` |
| EssentialsX AntiBuild | building only with a permission |
| EssentialsX Discord | links the server chat with Discord |

## Frequently asked questions

### A player types /home and the server answers "You do not have access to that command."

The player has no permission and isn't an operator. Allow the commands in LuckPerms as described in the Who can use the commands part.

### The /spawn command doesn't work.

`/spawn` and `/setspawn` aren't in the main plugin. Install the EssentialsX Spawn module and restart the server.

### Do I need Vault for money?

Not for `/balance`, `/pay` and `/eco`. Only other plugins that want to use the EssentialsX money need Vault.

### EssentialsX messages are in English and I want another language.

In `config.yml`, remove the `#` in front of `locale` and write the language code, for example `locale: de`, or turn on `per-player-locale: true`. Then type `essentials reload` in the Console.

### I changed config.yml and nothing happened.

EssentialsX reads its settings when it starts. After you save, type `essentials reload` in the Console or restart the server.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/essentials-x-instalace-a-nastaveni-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/essentialsx-instalacia-a-nastavenie-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/essentialsx-installation-und-einrichtung-auf-einem-minecraft-server) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/instalacja-i-konfiguracja-essentialsx-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/essentialsx-telepitese-es-beallitasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/essentialsx-installation-et-configuration-sur-un-serveur-minecraft)
