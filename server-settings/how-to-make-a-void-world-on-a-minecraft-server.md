# How to make a void world on a Minecraft server: 3 ways

A void world is empty: no ground, no water, just sky with the void below. It's what you want for a lobby, skyblock or minigames where you build everything yourself. On your server you can make one in three ways:

| Way | For which world | Plugin needed | What the player stands on after joining |
| --- | --- | --- | --- |
| 1. VoidGen plugin | main world | VoidGen | a single bedrock block |
| 2. Multiverse-Core | extra world next to the normal one | Multiverse-Core, with or without VoidGen | a bedrock block, or a 33 × 33 stone platform |
| 3. server.properties | main world | no | a 33 × 33 stone platform |

A player who steps off solid ground in a void world falls into the void and dies. So for each way you'll also find where players spawn and how to build them a platform.

## Before you start: back up

Ways 1 and 3 replace the main world with a new one. The world generator is only used when a world is created, so the server has to delete the old world.

> [!CAUTION]
> Deleting the `world` folder wipes the whole current world: the Overworld, the Nether and the End, and every player's inventory. Make a backup before you start.


1. Open your server and the **Backups** tab.
2. In the top right, click **New backup**.
3. Click **Create**.


Wait until the backup shows **Completed**. If you want the old world back, restore that backup in the **Backups** tab.

## 1. VoidGen plugin: a void main world

VoidGen is a small plugin that generates nothing instead of terrain. Use it when the whole main world should be void, for example for a lobby or skyblock. It runs on Paper and Purpur servers.


1. Open your server and the **Plugins** tab.
2. In the top right, click **Catalog**.
3. In the **Search plugins…** field, type `VoidGen`.
4. On the **VoidGen** result, click **Add to cart**.
5. In the cart at the bottom, click **Install**, then **Confirm install**.


![VoidGen is searched in the catalog and added to the cart; after confirming it shows up in the plugin list](https://cdn.eternyx.eu/b582a4ab-ce2d-4703-9d65-0982e5256ae1.gif "Installing VoidGen from the plugin catalog.")

Now tell the server to let VoidGen generate the main world. Do this with the server stopped.


1. In the **Console** tab, stop the server with **Stop** and wait until it's off.
2. Open the **File browser** tab and click the `bukkit.yml` file.
3. Add the three lines below at the end of the file and click **Save** in the top right.
4. In the file list, right-click the `world` folder, choose **Delete** and confirm.
5. Start the server with **Start**.


```yaml
worlds:
  world:
    generator: VoidGen
```

The second line is the world's name, the same as `level-name` in `server.properties`. Indent with spaces, not tabs.

![The file editor with bukkit.yml; the last lines are worlds, world and generator: VoidGen](https://cdn.eternyx.eu/36e145d2-9ad7-48c5-9eb5-3990c37e78d3.png "The end of bukkit.yml: VoidGen generates the main world, world.")

On start, the server creates a new, empty world. After joining, the player stands on a single bedrock block at 0 64 0.

![A player stands on a single bedrock block with nothing but sky and empty space around](https://cdn.eternyx.eu/e361fcda-1f8b-4c56-8620-7dee204229de.png "VoidGen leaves one bedrock block at spawn.")

One block isn't much to stand on. Build a platform around spawn, for example 5 × 5 grass blocks. Type in the Console:

```
fill -2 64 -2 2 64 2 minecraft:grass_block
```

![A player stands on a small grass platform in the middle of the empty world](https://cdn.eternyx.eu/b39429fb-6500-4407-a05b-36558007996a.png "The platform from the fill command, with spawn still in the middle.")

Only the main world is void. The Nether and the End stay normal.

## 2. Multiverse-Core: a void world next to the normal one

With the [Multiverse-Core](../plugins-mods-and-modpacks/multiverse-core.md) plugin you add a void world next to your normal one and don't delete anything. Players move between worlds with `/mv tp`. Good for a lobby or a minigame next to survival.

Install Multiverse-Core and VoidGen from the catalog as in the first way and restart the server. You don't need to touch `bukkit.yml`. Then type in the game (in the Console, without the slash):

```
/mv create skyblock normal --generator VoidGen
```

`skyblock` is the new world's name, `normal` its type (a regular world, not the Nether) and `--generator VoidGen` tells Multiverse to let VoidGen generate it. Multiverse lists the world's settings and ends with `World 'skyblock' created!`.

![Game chat after /mv create: Creating world skyblock with the following properties, Generator: VoidGen and World 'skyblock' created!](https://cdn.eternyx.eu/41bbe164-10c3-49c8-8986-2e92c045173e.png "Multiverse creates the world and lists its settings.")

Go to the new world with `/mv tp skyblock`. Spawn works like VoidGen in the main world: one bedrock block, and you build the platform around it with `fill`.

![A player in the skyblock world stands on a single bedrock block in the middle of nothing](https://cdn.eternyx.eu/8a45dfa8-1b3e-41ee-8a8c-4cd2bed1b9f2.png "The skyblock world after /mv tp skyblock.")

### Without VoidGen

Multiverse can make a void world on its own too, with the flat world settings from the third way:

```
/mv create lobby normal --world-type flat --generator-settings {"biome":"minecraft:the_void","layers":[{"block":"minecraft:air","height":1}],"features":true}
```

In that world, players spawn on a 33 × 33 stone platform.

![A player stands at the corner of a grey stone platform with only sky beyond its edge](https://cdn.eternyx.eu/70d70e2b-7059-4705-8701-f126b55e12eb.png "The lobby world without VoidGen: a stone platform and nothing else.")

How to keep working with worlds in Multiverse (settings, spawn, deleting) is in the [Multiverse-Core](../plugins-mods-and-modpacks/multiverse-core.md) guide.

## 3. server.properties: a void world without plugins

Without plugins, you make the main world void in `server.properties`, much like a [flat world](how-to-set-a-flat-world-on-a-minecraft-server.md).


1. In the **Console** tab, stop the server with **Stop** and wait until it's off.
2. Open the **File browser** tab and click the `server.properties` file.
3. Change these three lines and click **Save** in the top right.
4. In the file list, right-click the `world` folder, choose **Delete** and confirm.
5. Start the server with **Start**.


```properties
generate-structures=false
generator-settings={"biome":"minecraft:the_void","layers":[{"block":"minecraft:air","height":1}],"features":true}
level-type=flat
```

![The file editor with server.properties: line 21 generate-structures=false, line 22 generator-settings with the the_void biome, one layer of air and features true, line 29 level-type=flat](https://cdn.eternyx.eu/44ca635b-c409-4c1e-bc5c-e1716e139ee0.png "Lines 21, 22 and 29 after the change. After starting, the server adds backslashes before the colons; that's fine.")

A flat world with a single layer of air is empty. The important part is `"features":true` at the end: it turns on the only decoration of The Void biome, a 33 × 33 stone platform with a cobblestone block in the middle. The platform sits around 8 −61 8, and players spawn on it.

![A player stands at the corner of a large grey stone platform with only sky beyond its edge](https://cdn.eternyx.eu/1e12402b-ab8f-4de6-963a-cc4397ac3901.png "A void world from server.properties: a stone platform and nothing else.")

> [!WARNING]
> Without `"features":true` the world is completely empty, spawn included. Players appear in mid-air after joining, fall into the void and die. An empty `"layers":[]` list ends the same way.

The setting `{"biome":"minecraft:the_void","layers":[{"height":1,"block":"minecraft:bedrock"}]}`, often recommended for an empty world, doesn't make a void world: it gives you an endless bedrock floor at y −64.

## FAQ

### Players fall into the void when they join.

There's no block at spawn. Build a platform with `fill` (see the first way) and move spawn onto it with `setworldspawn` and the coordinates of the block above the platform, for example `setworldspawn 0 65 0`. More in [How to set the spawnpoint with a command](how-to-set-spawnpoint-with-a-command-on-a-minecraft-server.md).

### Players spawn next to the small platform.

The game spreads players up to 10 blocks around spawn. On a small platform, turn that off with `gamerule respawn_radius 0`.

### The server won't start after I edited server.properties.

The `generator-settings` value has to be valid JSON on one line. The old preset format, like `3;minecraft:air;127;decoration`, isn't accepted: the Console shows `Could not load invalidly configured property 'generator-settings'`.

### Do the Nether and the End change too?

No. The settings in `bukkit.yml` and `server.properties` only apply to the main world. The Nether and the End generate normally.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-vytvorit-void-svet-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-vytvorit-void-svet-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/void-welt-auf-einem-minecraft-server-erstellen) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/tworzenie-swiata-void-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/void-vilag-keszitese-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/creer-un-monde-void-sur-un-serveur-minecraft)
