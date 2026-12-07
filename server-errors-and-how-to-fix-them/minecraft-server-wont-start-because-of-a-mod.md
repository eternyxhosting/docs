# Minecraft server won't start because of a mod: missing dependency or wrong version

The mod loader (Fabric, Forge, NeoForge) checks every mod in the `mods` folder when the server starts. If a mod is missing another mod it needs, or is made for a different Minecraft version, the loader stops the start and writes in the console which mod it is and what it's missing.

## How to recognise it

The server won't start after you add the mod, and its status is **Offline**. On Fabric, the dashboard tries to start it three times and then turns it off. In the Console, that's the last line:

```text
[eternyx] 2026-11-29T12:16:13Z crashed (exit 1) 3 times within 5 minutes, powering off
```

NeoForge shuts itself down after an error like this, on the very first try.

## Find the mod that's missing something

The error is in the Console a little above the last line. The quickest way to find it is the search: in the Console, click the magnifying glass (**Search**) and type `requires`. The error line always starts with `Mod`, followed by the mod's name and what it needs.

![Console with the search for requires open, the lines Mod Waystones requires any version of fabric-api, which is missing and requires any version of balm, which is missing highlighted](https://cdn.eternyx.eu/6fc41b15-98e4-435b-a64d-82723c3ac5a1.png "Under More details, Fabric lists every mod that's missing something.")

This is the error on Fabric. Waystones is missing two mods, Fabric API and Balm:

```text
[main/ERROR]: Incompatible mods found!
More details:
	 - Mod 'Waystones' (waystones) 21.1.47 requires any version of fabric-api, which is missing!
	 - Mod 'Waystones' (waystones) 21.1.47 requires any version of balm, which is missing!
```

NeoForge writes the same thing under `Loading errors encountered:`, in two lines:

```text
	- Mod betterf3 requires cloth_config 15.0.0 or above
	  Currently, cloth_config is not installed
```

If the Console has already started over after a restart, you'll find the error in the log of the previous start or in the crash report, see [How to download latest.log](how-to-download-latest-log-from-a-minecraft-server.md).

## What the error means

| Line in the console | What it means | What to do |
|---|---|---|
| `requires any version of fabric-api, which is missing!` (Fabric) or `Currently, cloth_config is not installed` (NeoForge) | the mod is missing another mod it depends on | install the missing mod |
| `requires version 1.20.1 of 'Minecraft' (minecraft), but only the wrong version is present: 1.21.1!` (Fabric) or `requires minecraft 1.21.4 or above … Currently, minecraft is 1.21.1` (NeoForge) | the mod is made for a different Minecraft version than your server runs | install the version of the mod for your Minecraft version |

The error names mods by their short ID, not their full name: `fabric-api` is Fabric API, `cloth_config` is Cloth Config API. The **Mods** tab shows the same IDs: under the mod that's missing something there's a yellow **Update blocked** line followed by `fabric-api, balm`.

On a modpack server, the **Mods** tab points to the broken mod right away. The mod that stopped the server is listed under **Your changes** with a red line: "Stopped the last start: a mod it needs is missing or the wrong version".

## Fix: install the missing mod


1. In the **Mods** tab, click **Catalog** in the top right.
2. Search for the missing mod, here Fabric API, and click **Add to cart**. Add the other missing mods the same way, here Balm.
3. Click **Install**, then **Confirm install** in the install window.
4. In the **Console** tab, click **Start**.


![In the catalog, Fabric API and Balm are searched for, both go into the cart and get installed after Install and Confirm install](https://cdn.eternyx.eu/2d296b80-23c7-4705-981b-3215e1054aa3.gif "Install the missing mods from the catalog, then start the server.")

The catalog picks the version for your server's mod loader and Minecraft version. If the missing mod isn't in the catalog, download it from the author's page and upload it to the `mods` folder in the File browser.

## Fix: a mod for a different Minecraft version


1. In the **Mods** tab, click **Uninstall** next to the mod.
2. Click **Catalog**, search for the same mod and install it with **Add to cart**, **Install** and **Confirm install**.
3. In the **Console** tab, click **Start**.


The catalog only offers mods that have a version for your server. If you can't find the mod there, check the mod's page from its author for the Minecraft versions it supports.

## A mod for a different mod loader

A mod for a different loader won't stop the server. Fabric and NeoForge both skip it at startup, the server runs and the mod simply doesn't work. At startup the console shows a warning: Fabric writes `Found 1 non-fabric mod:` with the file name below it, NeoForge writes `Skipping jar. File … is a Fabric mod and cannot be loaded`.

Forge and NeoForge mods aren't the same thing: NeoForge for Minecraft 1.21.1 also skips a Forge mod (`is for Minecraft Forge or an older version of NeoForge`). Uninstall the mod and install the version for your server's loader from the **Catalog**. You can change the loader by changing the server software, but that wipes the whole server.

## How to tell it worked

After the start the console shows `Done (…)! For help, type "help"` and the server's status is **Running**. Right at the beginning, Fabric lists the loaded mods (`Loading 45 mods:`) and the fixed mod is among them.

## How to avoid it

Install mods from the **Catalog** in the **Mods** tab. It only shows mods for your loader and Minecraft version, and the install window offers to add the mods the chosen mod needs. Make a backup before bigger changes to your mods.

## FAQ

### The error says net/minecraft/client or invalid dist DEDICATED_SERVER.

There's a mod on the server that belongs only in the players' game. See [Minecraft server crashes because of a client-only mod](minecraft-server-crashes-because-of-a-client-only-mod.md).

### My server runs Paper with plugins, not mods.

Then read [Minecraft server won't start because of a plugin](minecraft-server-wont-start-because-of-a-plugin.md).

### I don't understand the error.

Open a support ticket. Alfred, the AI assistant, reads the console and the mod list and suggests a fix.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-se-nespousti-kvuli-modu) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-sa-nespusti-kvoli-modu) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-startet-nicht-wegen-eines-mods) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-nie-startuje-z-powodu-moda) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-nem-indul-el-egy-mod-miatt) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-ne-demarre-pas-a-cause-d-un-mod)
