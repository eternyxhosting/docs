# CoreProtect: find out who griefed your build and roll it back

CoreProtect writes down what players do on your server: who placed or broke which block, who took what from a chest, what they said in chat and which commands they used. When someone wrecks your build (griefing), you find out who it was and undo only their changes with one command.

![House at spawn with a hole where the door was, broken windows and a hole in the roof, with a dirt pillar next to it](https://cdn.eternyx.eu/9c2a7ac2-ff9f-4b3b-94a1-50b50090c323.png "Someone wrecked the house at spawn. This guide shows who it was and how to get it back.")

CoreProtect only logs what happens after you install it. It records changes made by players and things that happen in the world, such as falling gravel. Blocks changed by console commands (`fill`, `setblock`) are not in the log.

## Install it from the plugin catalog

CoreProtect runs on Paper or Purpur servers.


1. Open your server and the **Plugins** tab.
2. Top right, click **Catalog**.
3. In the **Search plugins…** field, type `CoreProtect`.
4. On the **CoreProtect** result, click **Add to cart**.
5. In the cart at the bottom, click **Install**, then **Confirm install**.
6. In the green bar above the plugin list, click **Restart**. The server only loads the plugin when it starts.


![CoreProtect is searched for in the catalog, added to the cart and, after confirming, shows up in the plugin list](https://cdn.eternyx.eu/d73bae64-c527-4b63-81c2-4bee214e44b2.gif "Installing CoreProtect from the plugin catalog.")

After the restart, the console prints `CoreProtect Community Edition has been successfully enabled!`. The log is stored in `database.db` in the `plugins/CoreProtect` folder, so there is nothing else to set up.

## Who can use the commands

Every command starts with `/co`, and you type them in the game, because the radius `r:` counts from where you stand. They are open to operators and to players with the `coreprotect.*` permission. Everyone else gets "You do not have permission to do that."

## The inspector: who did what to a block

Stand next to the wrecked build and type:

```
/co i
```

CoreProtect answers "Inspector now enabled." While the inspector is on, you don't break blocks. Instead, CoreProtect prints the history of every block you click.

**Left-click** a block to see who placed it. The dirt pillar next to the house was built by Ondra_Miner:

![In-game chat: inspector enabled, followed by the entry saying Ondra_Miner placed dirt](https://cdn.eternyx.eu/b2be54d7-ad9b-4310-867e-a6b9accdbefb.png "Left-click on the dirt: who placed it.")

The start of the line says how long ago it happened (`/m` is minutes). A `+` means placed, a `-` means broken or taken out.

**Right-click** a block to see what was broken next to it, on the side you click. Where the door is missing, right-click the floor in the hole:

![View of the floor in the doorway hole, with the chat entry saying Ondra_Miner broke the oak door](https://cdn.eternyx.eu/55b7224b-2221-4fef-9134-f675b0cb3041.png "Right-clicking the floor shows who broke the door above it.")

**Right-click a chest** to see who took what out of it:

![Chest in the house, with Container Transactions in chat: Ondra_Miner removed 12 diamonds](https://cdn.eternyx.eu/7bea1953-b963-49e2-8648-c72fca1c8279.png "12 diamonds are missing from the chest. Ondra_Miner took them.")

Type `/co i` again to turn the inspector off.

## Search the log: /co lookup

Once you know who you're after, list everything they did:

```
/co lookup u:Ondra_Miner t:1d
```

This lists Ondra_Miner's changes from the last day, newest first. The coordinates are under each entry. A page holds four entries; `/co lookup 2` shows the next page.

![In-game chat with lookup results: Ondra_Miner placed dirt, coordinates under each line, page numbers at the bottom](https://cdn.eternyx.eu/71083e39-efe8-44bb-8ce3-39ededd1129b.png "Lookup results for one player.")

Filters narrow the search down. Combine them in any order:

| Filter | What it limits | Example |
| --- | --- | --- |
| `u:` | player, separate several names with commas | `u:Ondra_Miner` |
| `t:` | how far back (`w` weeks, `d` days, `h` hours, `m` minutes, `s` seconds) | `t:2h`, `t:3d` |
| `r:` | radius in blocks around you | `r:20` |
| `a:` | kind of action: `block`, `+block` (placed), `-block` (broken), `container`, `chat`, `command` | `a:-block` |
| `i:` | only these blocks | `i:dirt` |
| `e:` | leaves out these blocks or players | `e:LunaCraft` |

To see what a player took from chests, use the `a:container` filter:

```
/co lookup u:Ondra_Miner t:1d a:container
```

![In-game chat: Ondra_Miner removed x12 diamond, with the chest's coordinates](https://cdn.eternyx.eu/a5c6b4d8-94a5-4e94-b208-eae0cb160104.png "Everything the player took from or put into chests.")

By default CoreProtect also logs chat and commands. Find what a player wrote with `a:chat` and their commands with `a:command`.

## Roll back the damage: /co rollback

> [!WARNING]
> Always name the player with `u:`. Without it, the rollback undoes every player's changes in the radius, including people who were building there legitimately.

```
/co rollback u:Ondra_Miner t:1d r:20
```

This undoes everything Ondra_Miner did in the last day within 20 blocks of you. Broken blocks come back, placed blocks disappear, and the items they took from the chest go back into it. The flowers LunaCraft planted in front of the house stay where they are.

![In-game chat: Rollback completed for ondra_miner, time range 1 day, radius 20 blocks, modified 12 items and 19 blocks](https://cdn.eternyx.eu/575c798b-a57c-4414-8c1a-bf790c8db972.png "CoreProtect reports how many blocks and items it put back.")

![The same house from the same spot, repaired: the door, windows and roof are back and the dirt pillar is gone](https://cdn.eternyx.eu/0452c7a7-79fc-4104-aefb-034eddb47576.png "The house after the rollback.")

Without `t:` the rollback won't start. Without `r:` it uses a 10-block radius. The largest radius is 100 blocks; for the whole world, type `r:#global`.

To see the changes first, add `#preview` to the end of the command. Only you see them, and CoreProtect then asks whether to apply them (`/co apply`) or cancel (`/co cancel`).

## When a rollback goes wrong: /co restore and /co undo

```
/co restore u:Ondra_Miner t:1d r:20
```

The opposite of a rollback: it puts back the changes a rollback removed. Handy when you undid more than you meant to. The house is wrecked again:

![In-game chat: Restore completed for ondra_miner, with the house full of holes again in the background](https://cdn.eternyx.eu/439a9890-1321-4d01-97c7-3b8d107dff6e.png "Restore puts back what the rollback removed.")

```
/co undo
```

Reverses your last rollback or restore. After the restore in the previous step, it runs the rollback again and the house is repaired:

![In-game chat: Rollback completed for ondra_miner after the undo command, with the repaired house in the background](https://cdn.eternyx.eu/4086c31b-9119-42bf-8299-11b25dcf87f3.png "Undo reverses the last rollback or restore.")

## Delete old log entries: /co purge

The log takes up disk space and grows every day. The `purge` command deletes old entries.

> [!CAUTION]
> Purge deletes log entries for good. Changes from the deleted period can no longer be rolled back.

In the **Console**, type:

```
co purge t:30d
```

This deletes every entry older than 30 days and keeps the last 30 days. From the console you can delete entries older than 24 hours; in the game, only entries older than 30 days.

![Console: Data purge started, each table being processed, Data purge successful and the number of rows deleted](https://cdn.eternyx.eu/d6dd2d6f-e5fe-48c7-b465-3e0f3761d331.png "Purge in the console. A new server had nothing to delete.")

## What CoreProtect logs

The settings live in `config.yml`. In the **Plugins** tab, click **Config** next to CoreProtect and open `config.yml`. Each kind of log entry has its own line set to `true` (logged) or `false` (not logged). By default, chests (`item-transactions`), chat (`player-messages`) and commands (`player-commands`) are among the things logged.

![config.yml in the editor with the item-transactions, player-messages and player-commands lines highlighted, all set to true](https://cdn.eternyx.eu/b652099b-3b7b-4987-b123-87c186f365ff.png "What gets logged is set in config.yml.")

The same file holds the default radius for commands without `r:` (`default-radius: 10`) and the largest allowed radius (`max-radius: 100`). After a change, click **Save** and type `co reload` in the console. CoreProtect answers "Configuration successfully reloaded."

## All commands

| Command | What it does |
| --- | --- |
| `/co i` | turns the inspector on or off |
| `/co lookup u:<player> t:<time>` | lists a player's changes, short form `/co l` |
| `/co lookup <page>` | next page of results |
| `/co rollback u:<player> t:<time> r:<radius>` | undoes a player's changes |
| `/co restore u:<player> t:<time> r:<radius>` | puts back what a rollback removed |
| `/co undo` | reverses your last rollback or restore |
| `/co purge t:<time>` | deletes entries older than the given time |
| `/co reload` | reloads `config.yml` |
| `/co status` | plugin version and database status |
| `/co help` | list of commands |

## FAQ

### The rollback said "Modified 0 blocks".

The filters found nothing. Check the player's name, make `t:` longer, and stand closer to the build or raise the radius `r:`. Try the same filters with `/co lookup` first.

### Can I find out who wrecked something before CoreProtect was installed?

No. CoreProtect only logs from the moment it runs. Older changes aren't in the log, and a rollback can't undo them.

### The log shows a name with a hash, such as #gravity.

Those changes weren't made by a player but by the world itself. `#gravity` is falling gravel, for example.

### Can I run a rollback from the console?

Yes, without the slash and always with a player: `co rollback u:Ondra_Miner t:1d`. The console has no radius, so the rollback covers the whole world.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/coreprotect) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/coreprotect) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/coreprotect) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/coreprotect) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/coreprotect) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/coreprotect)
