# Minecraft server crashes due to an incompatible world

After a Minecraft version change, the server can fail while loading an existing world. Risk is higher when you jump between very different versions or use an incompatible server core.

## How to spot it

The server stops while loading the world. **Console** shows an error about the world, a chunk, world data, or a file format.

## 1. Stop the server and make a backup

Click **Stop**. Create a backup of the current world.

## 2. Find the last working version

Check which Minecraft version last loaded this world cleanly.

## 3. Check core compatibility

Confirm the core you use (Paper, Purpur, and similar) matches the world version.

## 4. Roll back to a working version

If the problem started after a version change, return to the previous working version and confirm the server starts again. Change the software type with How to change the Minecraft server type.

## Be careful with downgrades

Moving a world back to an older Minecraft version is not safe. Newer versions can write data older versions do not understand.

Always back up before a version change. If the world already works on a newer version, do not downgrade just to test without a backup.

## If the problem remains

Read `logs/latest.log` and focus on the first error during world load. That line usually says more than the final crash message. Download the log with [How to download latest.log](how-to-download-latest-log-from-a-minecraft-server.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-pada-kvuli-nekompatibilnimu-svetu) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-pada-kvoli-nekompatibilnemu-svetu) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-stuerzt-wegen-einer-inkompatiblen-welt-ab) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-zawiesza-sie-z-powodu-niekompatybilnego-swiata) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-inkompatibilis-vilag-miatt-osszeomlik) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-plante-a-cause-d-un-monde-incompatible)
