# Modpack installer

The modpack installer **sets up your server with a whole modpack in a few clicks**, without downloading any server files by hand.
You can pick from thousands of modpacks on CurseForge, Modrinth and FTB. The dashboard picks the right mod loader and Minecraft version for you and backs up your server before the install. Uploading a finished export from your launcher (CurseForge, Modrinth) is just as easy.

![The Modpacks tab with two options: Modpack catalog (CurseForge, Modrinth and FTB) and Upload a launcher export (.zip or .mrpack, up to 5 GB)](https://cdn.eternyx.eu/edb72573-abd7-4492-8e5d-66a96bc32167.png)

> [!NOTE]
> Modpacks can be installed on Minecraft Java servers. Big modpacks need a lot of memory (RAM); the modpack's description usually says how much its author recommends.

## How it works

### What happens to my world and files?
A modpack from the catalog **replaces every file on the server, the world included**, so your server starts fresh with the modpack. Before the install, the dashboard offers a backup, and you can go back to your old server from it at any time.

### Is the server online during the install?
No. The server stops for a few minutes and players are disconnected. You can follow the progress on the install page; once it's done, the dashboard takes you back to the console.

### Do players need the modpack too?
Yes. Players need the same modpack, in the same version, installed in their launcher (CurseForge, Modrinth App, FTB App, Prism Launcher).

### Who can use it?
The server owner and [subusers](subusers.md) with the **Change software and reinstall** permission.

## Modpack catalog

Click **Modpack catalog** and search for a modpack. The **Modrinth**, **FTB** and **CurseForge** buttons next to the search turn each source on or off. A modpack's page shows its description (**Overview**) and the versions you can install (**Versions**).

![Opening the catalog, searching for Cobblemon Official and opening the page of Cobblemon Official Modpack for Fabric with its Overview and Versions tabs and the Install button](https://cdn.eternyx.eu/573d7df3-fc47-434f-983a-f326d97bcf3a.gif)

> [!TIP]
> Some CurseForge modpacks don't allow their mods to be downloaded anywhere except through CurseForge. The dashboard then lists those mods in the [File browser](file-browser.md) as mods to add, and uploads them for you from your launcher.

## Installing

On the modpack's page, click **Install**. The window sums up which version you're installing, with which mod loader and Minecraft version, and tells you the server gets backed up first. Click the version or the backup to change either one. **Back up and install** starts the install.

![The install confirmation: Cobblemon Official Modpack 1.8.3 replaces every file on Modded, the world too, and first we back up the server; below it Fabric 0.20.1 · Minecraft 1.21.1 · the server stops for a few minutes, and the Back up and install button](https://cdn.eternyx.eu/30c71939-cd19-4fb3-ba9b-fc748c820ddc.png)

> [!WARNING]
> Installing a modpack from the catalog deletes your world and every other file on the server. Leave the backup on, or download your world first in [Backups](backups.md).

## The modpack's mods

After the install, the **Mods** tab shows the modpack at the top, with its version, mod loader and Minecraft version, and lists every mod in it below. Mods that only run in players' games are turned off on the server and marked **Off · runs only in players' games**. To add more mods, use **Add mods**, either **From Modrinth** or **Upload a .jar file**.

![The Mods tab after the install: Cobblemon Official Modpack (Fabric) 1.8.4 at the top, then the search, the All, On and Off filters and the mods in the pack](https://cdn.eternyx.eu/346e4dc1-42b2-4697-bd4c-011de9f954e7.png)

## Launcher export

**Upload a launcher export** puts a modpack from your computer on the server: an export from the CurseForge app (`.zip`) or the Modrinth App (`.mrpack`), up to 5 GB. It's handy for your own or customized modpacks that aren't in the catalog.

## Reinstalling later

You can install the same modpack again in [Change server software](change-server-software.md) with **Reinstall modpack**. A reinstall replaces only the modpack's folders (mods, configs, scripts), and your world stays. Any mods you added to those folders yourself are lost, though.

## FAQ

### Can I install a modpack and keep my world?
No, a modpack from the catalog replaces the world too. If you want to keep playing on it, back it up first and upload it again in the [File browser](file-browser.md) after the install. Keep in mind that the modpack's mods may not be compatible with it.

### Can I upload my own modpack?
Yes, with **Upload a launcher export** (a `.zip` from CurseForge or an `.mrpack` from Modrinth).

### Why can't I find a modpack in the catalog?
Check that the right source is turned on (**Modrinth**, **FTB**, **CurseForge**). Some CurseForge modpacks have no server files and don't show up in the catalog; you can install those as a launcher export.

### Why won't the server start with the modpack?
Most often it's running out of memory. Look in the [console](server-console.md); if you see memory errors there, move to a [plan with more RAM](server-list.md). Otherwise, open a [ticket](support-tickets.md): [Alfred](ai-assistant-alfred.md) goes through the log and helps you sort it out.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/instalator-modpacku) · [Slovenčina](https://eternyx.sk/wiki/funkcie/instalator-modpackov) · [Deutsch](https://eternyx.de/wiki/funktionen/modpack-installer) · [Polski](https://eternyx.pl/wiki/funkcje/instalator-modpackow) · [Magyar](https://eternyx.hu/wiki/funkciok/modpack-telepito) · [Français](https://eternyx.fr/wiki/fonctionnalites/installateur-de-modpacks)
