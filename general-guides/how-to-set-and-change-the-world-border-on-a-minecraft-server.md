# Set and change the world border on a Minecraft server

The world border limits where players can travel. A sensible border keeps players in the active map, reduces saved world size, and helps performance.

## Quick overview

1. Join as OP, or use **Console**.
2. Set the center: `/worldborder center <x> <z>`
3. Set the size: `/worldborder set <diameter>`
4. Optionally shrink or grow it over time.

## 1. Set the center

First define the border center. The default is `0 0`.

```
/worldborder center <x> <z>
```

Example for center 100, 200:

```
/worldborder center 100 200
```

## 2. Set the size

Size is the diameter in blocks. A border of 10000 reaches 5000 blocks in every direction from the center.

```
/worldborder set <size>
```

Example for a 10,000-block diameter:

```
/worldborder set 10000
```

With a time in seconds, the border moves gradually:

```
/worldborder set <size> <time>
```

Example: expand to 20,000 blocks over one hour:

```
/worldborder set 20000 3600
```

## 3. Gradual shrink

A shrinking border is common on survival or PvP events where you push players toward the center.

```
/worldborder set 1000 7200
```

This shrinks the current border to a 1000-block diameter over two hours. Players outside take damage.

## 4. Damage outside the border

Distance from the border where damage starts:

```
/worldborder damage buffer <blocks>
```

Damage per second for each block beyond the border:

```
/worldborder damage amount <value>
```

Example for damage right at the edge (1 heart per second):

```
/worldborder damage buffer 0
/worldborder damage amount 0.5
```

## 5. Check the current world border

```
/worldborder get
```

The command returns the current diameter in blocks.

## Common problems

### The world border reset after a restart

A border set by commands is stored in world data. A restart should not wipe it. Confirm the server saves cleanly on shutdown and that the world folder is writable.

### Players cross the border without taking damage

Check `damage buffer`. A high value lets players walk past the edge without damage. For instant damage, set it to `0`.

### The command does nothing in the Nether or the End

The world border applies only to the world you are in when you run the command. For the Nether or the End, go to that world and run the command again.

## FAQ

### What size should I use?

For a normal survival server with dozens of players, a diameter of 10,000 to 20,000 blocks is usually enough. A larger map means more chunks and higher disk and performance cost.

### Different borders for Nether and End?

Yes. The border is per world. Travel there and run `/worldborder set` again.

### Does the world border affect performance?

The border itself does not. Map size does: more chunks means more load. A smaller border keeps the map smaller.

### Can I change the size anytime?

Yes, while the server is running, with no restart. The change applies immediately, or gradually if you set a time.

### What happens to players outside when you shrink?

They take damage based on `damage buffer` and `damage amount`. With a gradual shrink they have time to move inside.

### Does it work on modded servers?

Vanilla `/worldborder` works on Paper, Purpur, Spigot, and Fabric. On Forge, support depends on your mods.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/vseobecne-navody/jak-nastavit-a-zmenit-worldborder-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/vseobecne-navody/ako-nastavit-a-zmenit-worldborder-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/allgemeine-anleitungen/worldborder-auf-einem-minecraft-server-setzen-und-aendern) · [Polski](https://eternyx.pl/wiki/ogolne-poradniki/ustawianie-i-zmiana-worldbordera-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/altalanos-utmutatok/worldborder-beallitasa-es-modositasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/guides-generaux/definir-et-modifier-la-limite-du-monde-sur-un-serveur-minecraft)
