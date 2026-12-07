# Pre-generate your Minecraft world with Chunky

Pre-generating your Minecraft world cuts load later: chunks exist before players explore them. This guide walks you through Chunky.

## Quick overview

1. Open the **Plugins** tab, search for Chunky, and click **Add to cart**.
2. Click **Restart**.
3. Select the world: `/chunky world world` (replace `world` with your world name).
4. Set the center: `/chunky center <X> <Z>`
5. Set the radius: `/chunky radius <value>`
6. Start: `/chunky start`

Run pre-generation before you open the server to players. The heavy work stays on you, not on them.

## Install Chunky

Your software must support plugins (Paper, Purpur, or Spigot). Open the **Plugins** tab, search for Chunky (**Search plugins…**), enable **Modrinth** and **Hangar**, and click **Add to cart**. Then click **Restart**.

On Fabric or Forge, Chunky is a mod. For a manual upload, open **File browser**, go to `plugins` (or `mods`), and click **Upload**.

## 1. Select the world

Tell Chunky which world to work on:

`/chunky world <world-name>`

If you never changed defaults, the main world is usually `world`:

`/chunky world world`

## 2. Set the center

Set the center of the area. Chunky uses only `X` and `Z` (height `Y` is ignored):

`/chunky center <X> <Z>`

Example: spawn at **X = 200** and **Z = -100**:

`/chunky center 200 -100`

## 3. Set the radius

The radius is the size of the area in blocks:

`/chunky radius <value>`

Example for **5000** blocks:

`/chunky radius 5000`

A larger radius takes longer and uses more disk space. Match it to your CPU and storage. Generation creates chunks ahead of time and temporarily loads CPU and disk. If the server struggles, pause with `/chunky pause` and continue later with `/chunky continue`.

## 4. Start pre-generation

When world, center, and radius look right, run:

`/chunky start`

Chunky generates in the background while the server keeps running. Load rises during the job. Start it before you open the server to players.

## Extra Chunky commands

- `/chunky pause` : pause pre-generation
- `/chunky continue` : resume pre-generation
- `/chunky cancel` : cancel pre-generation
- `/chunky progress` : show progress
- `/chunky quiet` : reduce chat spam
- `/chunky silent` : silence messages
- `/chunky reload` : reload the plugin config

## Common problems

### Progress does not show

The progress indicator can be missing even while the job runs. Check status with:

`/chunky progress`

### No tasks are running

Set a radius first, then start:

`/chunky start`

### Commands do nothing

Confirm the install, a full **Restart** after it, command syntax, and permissions (OP or the matching permission nodes).

### The server slows down

Generation loads the CPU. If players feel lag:

`/chunky pause`

and continue later.

### The task stopped

Read **Console**. Often you are out of RAM or disk space. After you fix it:

`/chunky continue`

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/jak-predgenerovat-vas-minecraft-svet-pomoci-chunky) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/ako-predgenerovat-minecraft-svet-pomocou-chunky) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/minecraft-welt-mit-chunky-vorab-generieren) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/wstepne-generowanie-swiata-minecraft-za-pomoca-chunky) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/minecraft-vilag-elore-generalasa-chunkyval) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/generer-a-l-avance-ton-monde-minecraft-avec-chunky)
