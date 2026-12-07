# Mod installer

The mod installer **finds and installs server mods in one click**, with no files to download or upload.
The Modrinth catalog only lists mods for your mod loader and Minecraft version, a cart lets you install several mods at once, and for mods that need a port of their own (voice chat), the dashboard sets one up for you.

![The Mods tab of the Modded server: Chunky, Fabric API, Lithium and Simple Voice Chat installed, Port 25623 is set up. under Simple Voice Chat, and an Uninstall button on each](https://cdn.eternyx.eu/eafd401c-7c88-41fc-822a-c1500de525fc.png)

> [!NOTE]
> The **Mods** tab appears on servers with a mod loader (Fabric, Forge, NeoForge, Quilt). On Paper, Spigot and the like you get **Plugins** instead; see the [Plugin installer](plugin-installer.md). Whole modpacks go through the [Modpack installer](modpack-installer.md).

## How it works

### Which mods are in the catalog?
Mods on Modrinth that have a version for your server's mod loader and Minecraft version. On a Fabric server, for example, you won't see a mod made for Forge.

### Does the server need to be stopped?
No, you can install mods while it's running. The server only loads them on its next start, so restart it after you install or uninstall a mod.

### Do players need the mod too?
It depends on the mod. Performance mods (Lithium, Krypton) and tools like Chunky only need to be on the server. Mods that add blocks, items or something like voice chat have to be installed in each player's game as well. A mod's page (the **Open** button) tells you what it needs.

### Who can use it?
The server owner and [subusers](subusers.md) with the **Install and remove plugins and mods** permission.

## Installing from the catalog

Click **Catalog**, search for a mod and click **Add to cart**. Then click **Install**, wait while the dashboard checks what it's about to install, and click **Confirm install**. The mod is saved to the `mods` folder. If the server is running, the message above the list asks you to restart it and gives you a **Restart** button, so the mod loads right away.

![The catalog: searching for Krypton, Add to cart, Install, Confirm install, and the message Installed Krypton to /mods/krypton-0.3.2.jar. Restart the server to load it. with a Restart button](https://cdn.eternyx.eu/fb57f985-1c56-4a94-9f99-7401270175dc.gif)

> [!TIP]
> Most Fabric mods need **Fabric API**. If it isn't on the server yet, the install window lists it under **Missing required dependencies**, along with any other mods the one you picked needs. Add it with **Add to cart**, or the server won't start with that mod.

## Mods with their own port

For voice chat mods (Simple Voice Chat, Plasmo Voice), the install window offers **Set up a port for …**. The server then gets one extra port and the dashboard writes it into the mod's settings. Afterwards, the mod list shows "Port … is set up." under the mod, and you'll find the port in [Network settings](network-settings.md).

![The install window for Plasmo Voice with Set up a port for Plasmo Voice ticked and the Confirm install button](https://cdn.eternyx.eu/ea5ae9f0-85c7-4fe7-aa9f-5c744f0aba9a.png)

## Installed mods

The list shows every mod with its version, source, file and size. Mods you uploaded yourself are listed too; if one is missing, click **Rescan** (the arrows icon in the top right). When the catalog has a newer version of a mod, its version is highlighted, for example "1.5.66 → 1.5.70", and an **Update** button appears. It installs the newest version for your server's mod loader and Minecraft version. You'll find the mods' settings in the `config` folder in the [File browser](file-browser.md).

If a mod is missing another mod it needs, or has the wrong version of it, its update is blocked: instead of **Update** you see "Update blocked" with the name of the mod it needs, such as Fabric API. If a mod needs a newer Java than your server runs, you'll see **Needs Java …** next to it and a **Change Java version** button (see [Change Java version](change-java-version.md)).

**Uninstall** removes the mod from the server.

> [!WARNING]
> Removing a mod that adds blocks, items or dimensions can permanently delete the parts of your world that came from it. Make a [backup](backups.md) before you uninstall a mod like that.

## FAQ

### Can I upload a mod that isn't in the catalog?
Yes. Upload the `.jar` file to the `mods` folder in the [File browser](file-browser.md) and restart the server. That's also how you install mods from CurseForge that aren't on Modrinth.

### Can I put a Forge mod on a Fabric server?
No. A mod has to be made for the mod loader your server runs. You can switch the mod loader in [Change server software](change-server-software.md), but that reinstalls the server.

### Why won't the server start after I installed a mod?
Usually the mod is missing another mod it depends on (most often Fabric API), or the versions don't match. In the [console](server-console.md), a line like "requires … which is missing!" tells you so. Install the missing mod from the catalog, or uninstall the mod that's causing the trouble.

### Why can't I see a mod in the catalog?
It has no version for your server's mod loader or Minecraft version, or it isn't on Modrinth.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/instalator-modu) · [Slovenčina](https://eternyx.sk/wiki/funkcie/instalator-modov) · [Deutsch](https://eternyx.de/wiki/funktionen/mod-installer) · [Polski](https://eternyx.pl/wiki/funkcje/instalator-modow) · [Magyar](https://eternyx.hu/wiki/funkciok/modtelepito) · [Français](https://eternyx.fr/wiki/fonctionnalites/installateur-de-mods)
