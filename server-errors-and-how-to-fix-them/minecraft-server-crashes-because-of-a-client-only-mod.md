# Minecraft server crashes because of a client-only mod

Some mods belong only in the players' game: minimaps, shaders, HUD and visual mods. The server doesn't need them, and when Forge or NeoForge tries to load them anyway, the start crashes. They usually end up on the server with the whole `mods` folder from your game, or with a modpack made for players rather than for the server.

## How to recognise it

The server won't start and its status is **Offline**. In the Console, click the magnifying glass (**Search**) and type `invalid dist`. On NeoForge or Forge, a client-only mod gives itself away with these two lines:

```text
[modloading-worker-0/ERROR] [ne.ne.fm.co.as.RuntimeDistCleaner/DISTXFORM]: Attempted to load class net/minecraft/client/Minecraft for invalid dist DEDICATED_SERVER
[modloading-worker-0/ERROR] [ne.ne.fm.ja.FMLModContainer/LOADING]: Failed to create mod instance. ModID: falls, class org.midar1000.falls.Falls
```

`DEDICATED_SERVER` is the server, and `net/minecraft/client` is the part of the game only the player has. The second line tells you which mod it was: `ModID: falls` is Falling Leaves. Further down, in the error summary, the same mod shows up as `Falls (falls) has failed to load correctly`.

![Console with the search for invalid dist, the lines Attempted to load class net/minecraft/client/Minecraft for invalid dist DEDICATED_SERVER and Failed to create mod instance. ModID: falls highlighted](https://cdn.eternyx.eu/89f868b8-3905-4bfc-b83f-d8d9dd762c72.png "Searching for invalid dist finds the client-only mod's error.")

An error where the server is missing a class from `org/lwjgl` (the game's graphics) with the word `client` in the lines below it has the same cause. This is how Sodium crashes a server, for example:

```text
Exception in thread "main" java.lang.NoClassDefFoundError: org/lwjgl/Version
	at LAYER SERVICE/sodium_service@0.8.14-beta.3+mc1.21.1/net.caffeinemc.mods.sodium.client.compatibility.checks.PreLaunchChecks…
```

You'll see this error less often on Fabric. When the author has marked a mod as client-only, Fabric skips it on the server and the server starts without it.

## Modpack server: turn the mod off in the Mods tab

On a modpack server, the dashboard reads the crash report for you. In the **Mods** tab, the mod that stopped the server is listed under **Your changes** with a red line: "Stopped the last start: it runs only in players' games".

![Mods tab with the Optimized fps modpack, under Your changes Falling Leaves 1.0 with the line Stopped the last start: it runs only in players' games and a Turn off button](https://cdn.eternyx.eu/d2ef1e92-64ab-4f14-96a3-d3dfbc35c16a.png "The Mods tab shows which mod stopped the start and why.")


1. Open the **Mods** tab.
2. Next to the mod under **Your changes**, click **Turn off**.
3. In the **Console** tab, click **Start**.


![Clicking Turn off next to Falling Leaves, the mod gets the label Off · turned off by you and a Turn back on button](https://cdn.eternyx.eu/315a664b-74a5-4969-a950-d938d5f81ccf.gif "A mod that's turned off stays on the server, it just isn't loaded.")

Turning a mod off doesn't delete it. The file gets the ending `.disabled` and the server doesn't load it. You turn it back on with **Turn back on**.

## Server without a modpack: uninstall the mod


1. In the **Mods** tab, find the mod from the console error and click **Uninstall** next to it.
2. In the **Console** tab, click **Start**.


If the server then crashes on another mod, repeat this with that one.

## Which mods are only for players

Client-only mods change what the player sees, hears or how they control the game. They have no business on the server:

- minimaps and world maps (JourneyMap and Xaero's Minimap also have a server part, but you can play without it)
- shaders and graphics performance mods (Sodium, Iris, Embeddium, Oculus)
- HUD, crosshair, tooltips and camera view (Better F3, Dynamic Crosshair, Better Third Person)
- visual effects and ambient sounds (Falling Leaves, Ambient Sounds)
- controls and menus (Mouse Tweaks, Mod Menu, Zoomify)

Not every one of them crashes the server. Mouse Tweaks turns itself off on a server, and Dynamic Crosshair or Better Third Person load and do nothing. Still, don't put them on the server, they give your players nothing there. Players can keep them in their own game.

## A modpack's server files and the files for players

A modpack usually comes in two forms. The files for players (what you install in the launcher) also contain client-only mods. The server files (server pack) leave them out. That's why a server usually has fewer mods than the players' game, and players can still join.

- Install the modpack with the Modpack installer in the **Modpacks** tab. The dashboard only puts the mods on the server that the author meant for the server. The Optimized fps modpack has 23 mods for players, and the dashboard put 7 of them on the server.
- Don't upload the `mods` folder from your game to the server. On Windows it's `%appdata%\.minecraft\mods`, on macOS `~/Library/Application Support/minecraft/mods`, and launchers like CurseForge or the Modrinth App have a separate folder for every profile. It contains client-only mods too.
- Adding mods to a modpack on the server? Only add mods that give players blocks, items or mechanics, not graphics or controls.

## How to avoid it

Install mods from the **Catalog** in the **Mods** tab. Most of the time the catalog doesn't even offer a client-only mod, and if you add one to the cart, the install window refuses it: "This is a client-only mod and cannot be installed on the server."

![Install window with the mod Sodium Extra Information and the yellow line This is a client-only mod and cannot be installed on the server, the Confirm install button is disabled](https://cdn.eternyx.eu/95cd4898-e7bf-422f-bb67-4adc139969e5.png "The catalog won't install a client-only mod on the server.")

## FAQ

### Do players have to uninstall the client-only mod?

No. The client-only mod belongs in their game and the server doesn't need it. You only turn it off or uninstall it on the server.

### The error says requires … which is missing or Currently, … is not installed.

That's not a client-only mod: the mod is missing another mod, or it's made for a different Minecraft version. See [Minecraft server won't start because of a mod](minecraft-server-wont-start-because-of-a-mod.md).

### After a restart the console no longer shows the error.

You'll find it in the log of the previous start or in the crash report in the `crash-reports` folder, see [How to download latest.log](how-to-download-latest-log-from-a-minecraft-server.md).

### I don't understand the error.

Open a support ticket. Alfred, the AI assistant, reads the crash report and the mod list and tells you which mod to turn off.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-pada-kvuli-klientskemu-modu) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-pada-kvoli-klientskemu-modu) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-stuerzt-wegen-eines-client-mods-ab) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-zawiesza-sie-z-powodu-moda-klienckiego) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-kliensoldali-mod-miatt-osszeomlik) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-plante-a-cause-d-un-mod-client)
