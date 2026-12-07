# Find the world seed in Minecraft

**Seed** is the number Minecraft uses to generate terrain, biomes, and structures. If you want the same world again, you need that exact value.

You read the seed of the running world with `/seed` on the **Console** tab. You do not need to join the game.

## Quick overview

1. Open the **Console** tab.
2. Type `/seed`.
3. Read the `Seed:` line.

## 1. Read the seed with /seed

`/seed` returns the seed of the world the server currently has loaded. On **Console** you have full rights. In chat you need [OP](how-to-give-a-player-op-on-a-minecraft-server.md) (level 2 or higher) for the same command.

The server must be running. Open **Console**. In **Type a command and press Enter…** type:

```
/seed
```

Console prints the current seed, for example:

`Seed: [7082103448327535274]`

That number is for the loaded world.

![Console seed command output](https://cdn.eternyx.eu/ea7f90c8-e7fc-427b-abf1-8fc9460187d3.png)

## 2. Alternative: seed from world files

If you have no Console and no OP, the seed is in the world. In the **root**, open the world folder (default `world`) and the file `level.dat`.

Open it in an NBT editor such as NBTExplorer. The seed is under **Data → RandomSeed**. On newer versions: **WorldGenSettings → seed**.

## 3. level-seed does not read an existing world

The `level-seed` key in `server.properties` does **not** read the seed of an existing world. It only applies when the server creates a new world. An existing `world` folder keeps the seed from when it was created.

Click **Stop**. In **File browser** open `server.properties` and set for example:

```properties
level-seed=12345
```

Save the file.

![server.properties level-seed editor](https://cdn.eternyx.eu/1539faa5-2754-4b06-a5b4-b76178d207dd.png)

That does not change the running world. `/seed` still returns the current world's seed. A new world from `level-seed` appears only when there is no existing world folder before the next **Start**. That is a different process, not a read.

You can also generate a world offline with that seed or compare structures in a tool such as Chunkbase.

## Common problems

### After changing level-seed the same world loads

The `world` folder still exists. The server loads it and ignores `level-seed`.

### No permission for /seed in chat

Run it on the **Console** tab, or get [OP](how-to-give-a-player-op-on-a-minecraft-server.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/vseobecne-navody/jak-zjistit-seed-v-minecraftu-na-serveru) · [Slovenčina](https://eternyx.sk/wiki/vseobecne-navody/ako-zistit-seed-sveta-v-minecraftu) · [Deutsch](https://eternyx.de/wiki/allgemeine-anleitungen/seed-der-minecraft-welt-herausfinden) · [Polski](https://eternyx.pl/wiki/ogolne-poradniki/poznanie-seeda-swiata-minecraft) · [Magyar](https://eternyx.hu/wiki/altalanos-utmutatok/minecraft-vilag-seedjenek-megismerese) · [Français](https://eternyx.fr/wiki/guides-generaux/comment-trouver-le-seed-du-monde-dans-minecraft)
