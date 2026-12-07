# Plugin installer

The plugin installer **finds, installs and updates plugins in one click, with no files to download or upload**.
The catalog searches Modrinth and Hangar at once and only lists plugins that have a version for your server. A cart lets you install several plugins together, the install window tells you about any required dependency you're missing, and you edit each plugin's config right on the page.

![The Plugins tab listing Chunky, LuckPerms, ViaVersion and WorldEdit, each with its version, the Modrinth source, its file and the Config and Uninstall buttons](https://cdn.eternyx.eu/2c00630b-e36d-410e-91a0-0c0b33275a80.png)

> [!NOTE]
> The **Plugins** tab only appears on servers that run plugins (Paper, Spigot, Purpur and the like). On Fabric, Forge and NeoForge you get **Mods** instead; see the [Mod installer](mod-installer.md).

## How it works

### Does the server need to be stopped?
No, you can install plugins while it's running. The server only loads a new plugin on its next start, so restart it after you install, update or uninstall one.

### Which plugins are in the catalog?
Plugins from Modrinth and Hangar that support your server's Minecraft version. If a plugin doesn't support a new Minecraft version yet, it won't show up in the catalog. The **Modrinth** and **Hangar** buttons next to the search turn each source on or off.

### Where does the plugin go?
Into the server's `plugins` folder, just as if you'd uploaded it yourself, so you'll see it in the [File browser](file-browser.md) too.

### Who can use it?
The server owner and [subusers](subusers.md) with the **Install and remove plugins and mods** permission.

## Installing from the catalog

Click **Catalog**, search for a plugin and click **Add to cart**. You can add several plugins to the cart. Then click **Install**, check what's about to be installed, and click **Confirm install**. The plugin shows up in your list of installed plugins. If the server is running, the message above the list asks you to restart it and gives you a **Restart** button, so the plugin loads right away.

![The catalog: searching for VeinMiner, Add to cart, Install, the window with the plugin to install, Confirm install, and the message Installed VeinMiner to /plugins/veinminer-paper-2.14.1.jar. Restart the server to load it. with a Restart button](https://cdn.eternyx.eu/0ed7f7c5-71ae-4486-8bb8-5b106c34567a.gif)

> [!TIP]
> If a plugin needs another plugin you don't have on the server, the window lists it under **Missing required dependencies**. Click **Add to cart** next to it and both get installed together. The **Open** button next to a plugin takes you to its page on Modrinth or Hangar, with its description and docs.

## Installed plugins

The list shows every plugin with its version, source, file and size. Plugins you uploaded yourself are listed too. If one is missing, click **Rescan** (the arrows icon in the top right).

- **Update**: appears when the catalog has a newer version, and the plugin's version is highlighted, for example "1.5.66 → 1.5.70". It installs the newest version for your server's Minecraft version and software
- **Config**: opens the plugin's config files
- **Uninstall**: removes the plugin from the server

If a plugin needs a newer Java than your server runs, you'll see **Needs Java …** next to it and a **Change Java version** button (see [Change Java version](change-java-version.md)).

If a plugin is missing another plugin it needs, or has the wrong version of it, its update is blocked: instead of **Update** you see "Update blocked" with the name of the plugin it needs, such as Vault. Install or update that plugin first.

## Configuring a plugin

**Config** opens the plugin's folder in an editor right on the page. Pick a file on the left, edit it and click **Save**. It's the same editor as in the [File browser](file-browser.md#file-editor).

![Chunky's config: the tasks folder and config.yml on the left, the file's contents in the editor on the right](https://cdn.eternyx.eu/c3abe1e0-3ce2-44d3-af60-2427cd4bf0c0.png)

A plugin only creates its config folder the first time it starts, so for a plugin you've just installed, **Config** appears once you've restarted the server.

## Uninstalling

**Uninstall** asks whether to delete just the plugin's file, or its folder with its settings and data as well (for Chunky, **Also delete /plugins/Chunky**).

![The Uninstall Chunky window with the Also delete /plugins/Chunky option and the Cancel and Uninstall buttons](https://cdn.eternyx.eu/01d344b1-be3b-4749-97d9-331ee3b1d24a.png)

> [!WARNING]
> A plugin's folder often holds its data too: players' homes, regions, permissions or the economy. Once you delete it, the only way to get it back is from a [backup](backups.md). If you might want the plugin back later, keep the folder.

## Plugins that need their own port

Some plugins, such as Simple Voice Chat, Geyser, BlueMap, Dynmap and Plan, need a port of their own. When you install one, the install window offers **Set up a port for …**, already ticked: the server gets one more port and the dashboard writes it into the plugin's settings. You'll find the port, labeled with the plugin's name, in [Network settings](network-settings.md).

## FAQ

### Can I upload my own or a paid plugin?
Yes. Upload the plugin's `.jar` (from SpigotMC, or one you bought) to the `plugins` folder in the [File browser](file-browser.md) and restart the server. It then shows up in the list of installed plugins too; the dashboard just can't update it from the catalog.

### Can I install several plugins at once?
Yes. Add them to the cart and install them all with one click on **Install**.

### Why can't I find a plugin I know in the catalog?
Either it doesn't support your server's Minecraft version yet, or it's on neither Modrinth nor Hangar. Wait for the plugin to be updated, or upload it yourself if its author says it works with your version.

### Why doesn't the new plugin do anything in the game?
The server hasn't loaded it yet. Restart the server in the [Console](server-console.md) and check the log to make sure the plugin was enabled.

### Why don't I see the Config button?
The plugin hasn't created its config yet. Restart the server; the button appears once the plugin has created its config folder. If it still isn't there, click **Rescan**.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/instalator-pluginu) · [Slovenčina](https://eternyx.sk/wiki/funkcie/instalator-pluginov) · [Deutsch](https://eternyx.de/wiki/funktionen/plugin-installer) · [Polski](https://eternyx.pl/wiki/funkcje/instalator-wtyczek) · [Magyar](https://eternyx.hu/wiki/funkciok/plugintelepito) · [Français](https://eternyx.fr/wiki/fonctionnalites/installateur-de-plugins)
