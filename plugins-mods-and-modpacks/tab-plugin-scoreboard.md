# Scoreboard: how to add one to your Minecraft server (TAB plugin)

The scoreboard is the panel on the right of the screen that players see all the time, not just when they press Tab. The TAB plugin fills it with your own title and lines whose values update by themselves: ping, player count, TPS or the player's group. After the install the scoreboard is off; one line in `config.yml` turns it on.

## Install it from the plugin catalog

If TAB is already on your server, skip this part.


1. Open your server and the **Plugins** tab.
2. Click **Catalog** at the top right.
3. Type `TAB` into the **Search plugins…** field.
4. On the **TAB** result by NEZNAMY, click **Add to cart**.
5. In the cart at the bottom, click **Install**, then **Confirm install**.
6. In the **Console** tab, click **Restart**. The server only loads the plugin when it starts.


![TAB is searched for in the catalog, added to the cart and, once the install is confirmed, appears in the plugin list](https://cdn.eternyx.eu/0c320d79-8d1c-42d1-a412-0d4e8f461796.gif "Installing TAB from the plugin catalog.")

Install LuckPerms the same way: the line with the player's group and the permission for hiding the scoreboard further down need it.

## Turn on the scoreboard


1. Open the **File browser** tab.
2. Open the `plugins` folder, then `TAB`, and click `config.yml`.
3. Find the `scoreboard:` section and change `enabled: false` to `enabled: true`.
4. Click **Save** at the top right (or press Ctrl+S).
5. In the **Console** tab, type `tab reload`.


![File editor with plugins/TAB/config.yml, the line enabled: true in the scoreboard section highlighted](https://cdn.eternyx.eu/050a390f-bef1-4645-b620-82bfcf2e70dc.png "The scoreboard section of config.yml with the scoreboard turned on.")

The console confirms the reload with "[TAB] Successfully reloaded", and every player sees TAB's sample scoreboard straight away:

![Game with TAB's sample scoreboard on the right: title MyServer, date, Online, Current World, Staff, Rank, Ping and World, values aligned to the right edge](https://cdn.eternyx.eu/7f69398d-e251-4f48-8ed3-9730871ac156.png "TAB's sample scoreboard right after turning it on.")

The sample in `config.yml` has two scoreboards. `scoreboard-1.20.3+` goes to players on 1.20.3 or newer, `scoreboard` to players on an older version. The first one's lines contain `||`: the text before it sits on the left and the value after it on the right edge, as the picture shows.

## Your own title and lines

Scoreboards live in the `scoreboard` section under `scoreboards:`. Each one has a name, a `title` and `lines` (top to bottom). Delete the sample scoreboards and write your own instead:

```yaml
  scoreboards:
    main:
      title: "<gradient:#FFAA00:#FF5555><bold>SMP</bold></gradient>"
      lines:
        - "&7%date%"
        - ""
        - "&7Player: &f%player%"
        - "&7Rank: &e%group%"
        - "&7Ping: &a%ping% ms"
        - ""
        - "&7Online: &a%online%"
        - "&7TPS: &a%tps%"
```

Keep the indentation as in the example: `scoreboards:` is indented two spaces under `scoreboard:`. A `""` line is an empty line. Save the file and type `tab reload` in the console.

![Game with the SMP scoreboard on the right: date, Player Steve_Builder, Rank vip, Ping, Online and TPS](https://cdn.eternyx.eu/aa39b31c-2256-476a-9a16-3a8fb8ec2ff9.png "Your own scoreboard after tab reload.")

You can use these TAB placeholders in the lines:

| Placeholder | What it shows |
| --- | --- |
| `%player%` | the player's name |
| `%group%` | the player's primary group in LuckPerms |
| `%ping%` | the player's ping in milliseconds |
| `%online%` | number of players on the server |
| `%tps%` | the server's TPS (20 is full speed) |
| `%world%` | the world the player is in |
| `%date%` | today's date |

Colours go in as `&` codes (`&7` grey, `&a` green, `&e` yellow), as hex `&#55FFFF` or as MiniMessage tags like `<gradient:#FFAA00:#FF5555>…</gradient>`. To see what a placeholder returns for a player, type `tab parse KubaPvP %group%` in the console.

## A different scoreboard in the Nether

You can have several scoreboards. TAB goes down the list from the top and shows the player the first one whose `display-condition` is true. Put the scoreboard without a condition last; everyone else sees that one. Here, players in the Nether get their own scoreboard:

```yaml
  scoreboards:
    nether:
      display-condition: "%world%=world_nether"
      title: "<gradient:#FF5555:#AA0000><bold>NETHER</bold></gradient>"
      lines:
        - ""
        - "&7Player: &f%player%"
        - "&7Ping: &a%ping% ms"
        - ""
        - "&cWatch out for ghasts!"
    main:
      title: "<gradient:#FFAA00:#FF5555><bold>SMP</bold></gradient>"
      lines:
        - "&7%date%"
        - ""
        - "&7Player: &f%player%"
        - "&7Rank: &e%group%"
        - "&7Ping: &a%ping% ms"
        - ""
        - "&7Online: &a%online%"
        - "&7TPS: &a%tps%"
```

To find out which world a player is in, run `tab parse <player> %world%`. On a Paper server the Nether is called `world_nether`. As soon as a player gets to the Nether, the scoreboard switches:

![Player in the Nether with the NETHER scoreboard on the right: Player, Ping and Watch out for ghasts](https://cdn.eternyx.eu/579884a4-4963-41dd-9bb7-20cc344a629e.png "In the Nether the player sees the nether scoreboard.")

## Hiding the scoreboard

Players hide the scoreboard with `/sb` and bring it back with the same command. They need the `tab.scoreboard.toggle` permission for it. Without it the server replies "I'm sorry, but you do not have permission to perform this command." Give it to every player with [LuckPerms](luckperms.md) in the console:

```
lp group default permission set tab.scoreboard.toggle true
```

After `/sb` the game says "Scoreboard disabled" and the scoreboard disappears; after the next `/sb` it says "Scoreboard enabled". You can rename the command in `config.yml` at `toggle-command: /sb`.

![In-game chat with the message Scoreboard disabled after the /sb command, no scoreboard on the right any more](https://cdn.eternyx.eu/87424fc7-5eed-4d80-b984-192a139ad029.png "The /sb command hides the scoreboard.")

To hide another player's scoreboard from the console, type `tab scoreboard off KubaPvP`, and `tab scoreboard on KubaPvP` to show it again. The player gets the same message as if they had typed `/sb` themselves.

## Commands

| Command | What it does |
| --- | --- |
| `/sb` | the player hides or shows their scoreboard |
| `tab scoreboard off <player>` | hides the player's scoreboard |
| `tab scoreboard on <player>` | shows the player's scoreboard |
| `tab reload` | reloads `config.yml` after a change |
| `tab parse <player> <placeholder>` | shows what the placeholder returns for that player |

TAB can also change the tab list and the prefixes above players' heads, which we cover in a separate guide.

## FAQ

### I typed tab reload but the scoreboard didn't show up.

Check that the `scoreboard` section says `enabled: true` and that you saved the file. If the console says "Failed to reload, file config.yml has broken syntax" after the reload, the file has a YAML error. Just above that message the console shows the line number and a suggested fix.

### A player types /sb and the server says they don't have permission.

The player is missing the `tab.scoreboard.toggle` permission. Give it to the `default` group with `lp group default permission set tab.scoreboard.toggle true`.

### A player sees a different scoreboard than I expected.

TAB shows the first scoreboard from the top whose condition is true. A scoreboard without a `display-condition` applies to everyone, so put it last. Also check the world name with `tab parse <player> %world%`.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/tab-plugin-scoreboard) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/tab-plugin-scoreboard) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/tab-plugin-scoreboard) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/plugin-tab-scoreboard) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/tab-plugin-scoreboard) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/plugin-tab-scoreboard)
