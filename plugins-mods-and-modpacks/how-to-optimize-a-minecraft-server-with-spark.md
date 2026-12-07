# Spark: how to read the report and optimize your Minecraft server

Spark shows where the server stalls in a tick. From Paper 1.21 Spark is part of the server. Do not put a separate jar in `plugins/`. On Fabric, Forge, and NeoForge download it, drop it into `mods/`, click **Restart**, then use the same console commands.

Profile only when the server is actually lagging. An empty server looks calm. You will not see the stall causes from that.

The Spark viewer UI stays in English. Labels below match that English viewer.

## Using Spark (quick overview)

1. Open the **Console** tab.
2. On Paper 1.21+ type `spark`. Do not look for `spark.jar` in `plugins/`.
3. When lag hits, run `spark profiler start --timeout 30`.
4. Open the link `https://spark.lucko.me/...`.
5. First check the **World** tab for entity counts.
6. Then read **TPS**, **MSPT**, **CPU (process)**, and the **Server thread** tree.
7. On Fabric, Forge, and NeoForge download the jar from the [Spark site](https://spark.lucko.me/download) or [Modrinth](https://modrinth.com/mod/spark), put it in `mods/`, then **Restart**.

The official Paper path is in the [Paper docs](https://docs.papermc.io/paper/profiling/).

## 1. Check Spark in Console

The server must be running. Open **Console**. Type commands in **Type a command and press Enter…**, without a leading slash.

Type `plugins`. `Server Plugins (0)` means there is no jar in `plugins/`. Spark still works: from Paper 1.21 it is built in. You do not need a separate `spark.jar`. Two Sparks fight over commands.

![Plugins tab showing no separate Spark jar](https://cdn.eternyx.eu/bc77a9bd-20fc-4d0e-b5c0-5066bdcaf887.png)

Type `spark` and `spark help`. You will see the version and command list. Help prints with a slash (`/spark tps`). Do not put a slash in Console.

![Console spark help](https://cdn.eternyx.eu/ed968d71-6dd5-4e79-902f-a7950219abfa.png)

Quick status without a report:

```
spark tps
```

## 2. Start the profiler during lag

Paper docs show `/spark profiler start --timeout 600`. That is 10 minutes. For a first sample, 30-60 seconds is enough, but only while lag is happening.

```
spark profiler start --timeout 30
```

Console says the profiler is running in the background and will finish after 30 seconds. Stop early with `spark profiler stop`.

![Console spark profiler start](https://cdn.eternyx.eu/ed968d71-6dd5-4e79-902f-a7950219abfa.png)

## 3. Open the report

When time is up, Console prints a link like `https://spark.lucko.me/...`. Open it in a browser. The report expires, so keep the link only while you analyse.

![Console spark report link](https://cdn.eternyx.eu/ed968d71-6dd5-4e79-902f-a7950219abfa.png)

## 4. Entity counts first

In the report click the **i** icon at the top and open the **World** tab. You will see how many entities the server holds and in which world. That is the fastest check for mobs, ground items, or an overloaded farm.

Look for a world or entity type where counts jump into hundreds or thousands. On the right you see regions and chunks with the highest counts. A chunk is 16×16 blocks; the coordinate is chunk number × 16.

![Spark viewer World tab with entity counts](https://cdn.eternyx.eu/497ec646-7e77-404a-ad8f-ce1ffcf2b6b8.png)

## 5. TPS, MSPT, CPU, and memory

In the report header read the numbers in this order.

**1. TPS.** A healthy server holds **20**. Below about **18** players feel lag.

**2. MSPT.** One tick is 50 ms. Median MSPT should stay under 50 ms. A high median means the tick is overloaded, even if average TPS briefly holds 20.

**3. CPU (process).** Load of the Minecraft process. **CPU (system)** is the whole machine. High system and low process means the game is not eating the tick; something else is.

**4. Memory (process).** Process memory. By itself it does not prove lag.

**5. Server thread.** Root of the tree. Here you see what eats the tick: entities, chunks, plugins.

![Spark viewer header with TPS and MSPT](https://cdn.eternyx.eu/7086749f-bfbb-46ca-a1c8-300fa6da0747.png)

## 6. Server thread tree

Expand the **Server thread** branch. Look for branches with a high percentage: entities, chunk loading, a specific plugin.

On an empty server almost everything sits in waiting (`recordTaskExecutionTimeWhileWaiting`), and `processPacketsAndTick` is a fraction of a percent. The server is calm. On a lagging server `processPacketsAndTick` is thick, with concrete eaters underneath.

![Spark viewer Server thread tree](https://cdn.eternyx.eu/95aaebd9-5c47-4b54-8619-7793b2fc7213.png)

## 7. Method list (Flat)

Switch to the **Flat** view. The list sorts methods that take the most time. If a plugin name keeps appearing at the top, disable it first and profile again.

![Spark viewer Flat view](https://cdn.eternyx.eu/0372830c-add6-466b-8c80-a8215a56078d.png)

## 8. What to do with the result

**Entities dominate the tree or World tab.** Cut mobs and ground items, lower `view-distance`, and limit the world with a [world border](../general-guides/how-to-set-and-change-the-world-border-on-a-minecraft-server.md). Do not generate new chunks during play. Pre-generate with [Chunky](how-to-pre-generate-your-minecraft-world-with-chunky.md).

**One plugin dominates the tree.** Disable it and profile again. If lag vanishes, look for a newer version or a replacement. Do not collect plugins "just in case".

**Memory spikes and stays full.** The server cannot keep up with cleanup. Raise RAM in the package or shrink world and plugins. Spark will not give exact gigabytes. It tells you the problem is memory.

**High CPU (system), low process.** Something else runs on the machine next to Minecraft. A new plugin will not fix that.

After every change, run a new profile under similar load. Compare median MSPT, not only TPS.

## 9. Fabric, Forge, and NeoForge

On Fabric, Forge, and NeoForge, Spark is not built in. Download the Fabric / Forge / NeoForge jar from [spark.lucko.me/download](https://spark.lucko.me/download) or Modrinth. The Spark site also states that Paper 1.21+ needs no separate plugin.

![Official Spark download page](https://cdn.eternyx.eu/a6196f15-ad33-40da-996e-15b90b54dea0.png)

On Modrinth open **Versions** and filter by Fabric or Forge.

![Spark versions on Modrinth](https://cdn.eternyx.eu/dbf43029-4402-4c6e-9226-cc6fd14b29e7.png)

Put the file in `mods/`. Restart the server. Console commands are the same: `spark`, `spark tps`, `spark profiler start --timeout 30`. You do not create a new server through Spark.

## Common problems

### The spark command does not exist

On Paper 1.21+ type `spark` without a slash and without `spark.jar`. On older Paper, Spigot, Fabric, or Forge the jar is missing from `plugins/` or `mods/`, or there was no restart after upload.

### Two Sparks at once

You dropped a separate jar into `plugins/`, and Paper already has Spark. Delete the extra `spark.jar` and restart. Otherwise commands duplicate and reports are useless.

### The report looks fine, but players still lag

You profiled an empty server. Repeat with the same player count and activity as during lag.

### The profiler runs too long

`--timeout 600` is 10 minutes. For a first sample use 30-60 s, or `spark profiler stop`.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/jak-optimalizovat-minecraft-server-pomoci-spark) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/ako-optimalizovat-minecraft-server-pomocou-spark) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/minecraft-server-mit-spark-optimieren) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/optymalizacja-serwera-minecraft-za-pomoca-spark) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/minecraft-szerver-optimalizalasa-sparkkal) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/comment-optimiser-un-serveur-minecraft-avec-spark)
