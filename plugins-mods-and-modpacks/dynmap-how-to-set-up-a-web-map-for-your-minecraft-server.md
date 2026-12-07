# Dynmap: how to set up a web map for your Minecraft server

Dynmap draws a map of your world that players open in their browser. They see the terrain, who is online and where they stand, and the messages from chat.

![Dynmap web map: snowy mountains, forest and sea around spawn, with the heads of online players in the middle](https://cdn.eternyx.eu/3b056bf9-d0b6-4231-b171-a9efb6627ef5.png)

## Quick overview

1. Download Dynmap from GitHub and upload it to the `plugins` folder.
2. Click **Restart**. Dynmap creates its settings.
3. Under **Settings** › **Network**, click **Allocate port**.
4. In `plugins/dynmap/configuration.txt`, change `webserver-port: 8123` to the new port.
5. Click **Restart**.
6. Open `http://<server address>:<new port>` in your browser.

Dynmap is a plugin, so your server must run software that supports plugins (Paper, Purpur, Spigot).

## Why Dynmap needs its own port

Players connect to the game through the server's port. The map is a web page that Dynmap runs next to the game, and it needs a different port. Its default port `8123` doesn't work on Eternyx: only the ports allocated to your server under **Network** can be reached from outside.

## 1. Download and upload Dynmap

You won't find Dynmap for current Minecraft versions in the catalog of the **Plugins** tab. Download it from [Dynmap's GitHub page](https://github.com/webbukkit/dynmap/releases): under the latest release, expand **Assets** and pick the file `Dynmap-CE-<version>-spigot.jar`. It runs on Paper, Purpur and Spigot.

In the **File browser**, open the `plugins` folder, click **Upload** › **Upload files** and pick the file you downloaded.

Note: on Fabric and Forge, Dynmap is a mod. Download the `-fabric-` or `-forge-` file for your Minecraft version and upload it to the `mods` folder. Its settings are then in `dynmap/configuration.txt`, directly in the server's main folder.

## 2. Restart the server

Click **Restart**. Dynmap loads on startup and creates the `plugins/dynmap` folder with its settings. In the **Console** you'll see the line `[dynmap] Enabled`.

The map doesn't work yet, because it runs on port `8123`.

## 3. Allocate a port

Open **Settings** › **Network** and click **Allocate port**. A new row appears in the **Ports** table right away. You'll need its number from the **Port** column in the next step (`25610` in the example).

![Network section with the Allocate port button and the new port 25610](https://cdn.eternyx.eu/335f73b8-85c1-4fdd-9300-243dcd3a1e28.png)

> [!TIP]
> Click **Edit note** next to the new port and type `Dynmap`, so you remember what the port is for.

## 4. Write the port into Dynmap's settings

In the File browser, open `plugins/dynmap/configuration.txt`. The file opens in the **File editor**. Find (Ctrl + F, ⌘ + F on a Mac) the line:

```yaml
webserver-port: 8123
```

Change the number to the port from **Network**:

```yaml
webserver-port: 25610
```

Click **Save**.

![File editor with configuration.txt and the line webserver-port: 25610 highlighted](https://cdn.eternyx.eu/39c89fb4-fe8a-4801-bfd6-fd8946e7c9f2.png)

## 5. Restart the server and open the map

Click **Restart**. The map then runs at your server's address with the new port. You'll find the address under **Network**, at **Server address**: take the part before the colon and add Dynmap's port after it. It starts with `http://`, not `https://`:

```
http://philip.p.eternyx.cz:25610
```

Send this link to your players.

## Render the whole map

Dynmap draws the map bit by bit as players explore the world. To render everything that already exists in the world, run this in the console:

```
dynmap fullrender world
```

Rendering puts load on the processor and can take hours on a big world; the server keeps running meanwhile. `dynmap stats` shows the progress, and `dynmap cancelrender world` cancels it. Dynmap only draws the part of the world that's already generated. If you want the map to show a bigger area than players have explored, [pre-generate the world with Chunky](how-to-pre-generate-your-minecraft-world-with-chunky.md) first.

## What's on the map

- **Worlds and views**: in the panel on the right you switch between the overworld, the Nether and the End, and between the **Surface** (3D view), **Flat** (top-down map) and **Cave** (caves) views.
- **Players**: the list of online players and their heads on the map.
- **Chat**: messages from the game chat at the bottom of the map.

## Commands for players and admins

| Command | What it does | Who can use it |
| --- | --- | --- |
| `/dynmap hide` | hides you from the map | everyone |
| `/dynmap show` | shows you on the map again | everyone |
| `/dynmap hide <name>` | hides another player | OP |
| `/dynmap fullrender world` | renders the whole world | OP |
| `/dynmap radiusrender <blocks>` | renders the area around you | OP |
| `/dynmap pause all` | pauses rendering | OP |
| `/dynmap pause none` | resumes rendering | OP |

## Common problems

### The map doesn't load

Check that the address starts with `http://` (not `https://`), that the port in `configuration.txt` matches the one under **Network**, and that you restarted the server after saving the file.

### The map is black

Dynmap hasn't rendered it yet, or the map is zoomed out so far that the rendered part is just a small square in the middle. Zoom in with **+** in the top left, or run `dynmap fullrender world`.

### The server lags while rendering

Pause rendering with `dynmap pause all` and resume it with `dynmap pause none` when fewer players are online.

### A player is missing from the map

They probably hid with `/dynmap hide`. They'll show up again after `/dynmap show`.

---

Part of the [Eternyx wiki](../README.md). Last updated 28 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/dynmap-jak-nastavit-webovou-mapu-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/dynmap-ako-nastavit-webovu-mapu-minecraft-servera) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/dynmap-webkarte-fuer-minecraft-server-einrichten) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/dynmap-konfiguracja-mapy-internetowej-serwera-minecraft) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/dynmap-webes-terkep-beallitasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/dynmap-configurer-une-carte-web-pour-ton-serveur-minecraft)
