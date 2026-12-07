# Minecraft server won't start because of a plugin

Plugins are a common reason a Minecraft server fails to start. Usually the plugin version does not match, a dependency is missing, or the config is wrong.

## How to spot it

Open **Console** or `logs/latest.log` and look for a specific plugin name next to the error. You often see `UnknownDependencyException` or a failure while loading a plugin. Download the log with [How to download latest.log](how-to-download-latest-log-from-a-minecraft-server.md).

## 1. Find the plugin named in the error

Check which plugin is mentioned next to the failure.

## 2. Check version and core

The plugin must support your Minecraft version and server core (Paper, Purpur, Spigot).

## 3. Check dependencies

The plugin may need Vault, ProtocolLib, or another library. Without it, it will not load, or it will misbehave. Read the plugin's official docs.

## 4. Update or remove it

Update the plugin to a matching build, or temporarily move it out of the `plugins` folder.

## 5. Restart and read the console

Click **Restart** and check the console again. A plain `reload` is not enough.

## When you do not know which plugin it is

Stop the server and temporarily disable plugins (move `.jar` files out of `plugins`). If the problem disappears, re-enable them one by one or in small groups until you find the culprit.

Before large changes, create a backup.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-se-nespousti-kvuli-problematickemu-pluginu) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-sa-nespusti-kvoli-pluginu) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-startet-nicht-wegen-eines-plugins) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-nie-startuje-z-powodu-pluginu) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-nem-indul-el-egy-plugin-miatt) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-ne-demarre-pas-a-cause-d-un-plugin)
