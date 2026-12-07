# Minecraft server crashes due to lack of memory

Too little RAM causes crashes, freezes, or automatic restarts. You see it more often on large worlds, modded servers, and setups with many plugins or players.

## How to spot it

In **Console** or `logs/latest.log`, look for:

```text
OutOfMemoryError
```

The server may stop responding and then restart.

## 1. Check RAM usage

In the dashboard, watch whether the server sits near its full allocated memory for long stretches.

## 2. Upgrade the package when RAM is not enough

If memory stays tight, [upgrade your package](https://eternyx.cz/cenik).

## 3. Trim plugins and mods

Remove plugins, mods, or modpacks you do not need. Watch for plugins that hold unusually high memory.

## 4. Restart and watch again

Click **Restart** and monitor RAM usage again. See [How to download latest.log from a Minecraft server](how-to-download-latest-log-from-a-minecraft-server.md).

## More RAM is not always the fix

Extra RAM will not fix every memory leak. If usage climbs until the process dies, a plugin or mod is often at fault. Before you upgrade, read the console and the changes you made right before the crash.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-pada-kvuli-nedostatku-pameti) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-pada-kvoli-nedostatku-pamati) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-stuerzt-wegen-speichermangel-ab) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-zawiesza-sie-z-powodu-braku-pamieci) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-keves-memoria-miatt-osszeomlik) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-plante-par-manque-de-memoire)
