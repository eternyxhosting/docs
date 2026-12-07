# TAB: a custom tab list and prefixes above heads on a Minecraft server

TAB changes what players see when they press Tab: the text above and below the player list (header and footer), names with their group prefix, and the order they appear in. It can show the same prefix on the nametag above the player's head. You set it all up in the plugin's files and load your changes with `tab reload`, no restart needed.

TAB is a plugin, so it needs a server running Paper or other software that loads plugins. On Vanilla, switch your server software first.

## Install it from the plugin catalog


1. Open your server and the **Plugins** tab.
2. Click **Catalog** at the top right.
3. Type `TAB` into the **Search plugins…** field.
4. On the **TAB** result by NEZNAMY, click **Add to cart**.
5. In the cart at the bottom, click **Install**, then **Confirm install**.
6. In the **Console** tab, click **Restart**. The server only loads the plugin when it starts.


![TAB is searched for in the catalog, added to the cart and, once the install is confirmed, appears in the plugin list](https://cdn.eternyx.eu/f632eba2-091e-4dda-8e9e-ac716bfb3863.gif "Installing TAB from the plugin catalog.")

For group prefixes you also need LuckPerms, which you install the same way. The [LuckPerms](luckperms.md) guide explains how groups work.

## What TAB shows right after the install

After the restart, the tab list has a sample header and footer: "Server name", a welcome line, the player count, ping and memory use. Each player's ping is shown on the right.

![Tab list in game with TAB's sample header: Server name, Welcome, Online players, Ping and Used memory at the bottom, Ping next to each player](https://cdn.eternyx.eu/d1e11b45-fc7e-4ee7-afa0-8047ce7757ef.png "The tab list right after installing TAB, still with the sample text.")

## Editing TAB's files

TAB keeps its files in the `plugins/TAB` folder:

| File | What's in it |
| --- | --- |
| `config.yml` | header and footer, player order, nametags, scoreboard and other features |
| `groups.yml` | prefixes and suffixes per group |
| `users.yml` | prefixes and suffixes for single players |
| `animations.yml` | animations that cycle through text |
| `messages.yml` | the plugin's messages |


1. Open the **File browser** tab.
2. Open the `plugins` folder, then `TAB`.
3. Click `config.yml`. The file opens in the editor.
4. Edit the text and click **Save** at the top right (or press Ctrl+S).
5. In the **Console** tab, type `tab reload`.


![File editor with plugins/TAB/config.yml open, the header-footer section at the top, an arrow pointing at Save](https://cdn.eternyx.eu/c497fc4f-d8d2-4af4-968e-8874df12f6d9.png "config.yml opened from the File browser.")

TAB only reads its files at startup and on `tab reload`. The console confirms the reload with "[TAB] Successfully reloaded".

## Header and footer

The text above the player list lives in `config.yml`, in the `header-footer` section, design `default`. Each list item is one line in the tab list, and `""` is an empty line. Replace the sample text with something like this:

```yaml
    default:
      header:
        - ""
        - "<gradient:#FFAA00:#FF5555><bold>SMP</bold></gradient>"
        - "&7Welcome, &#55FFFF%player%&7!"
        - ""
      footer:
        - ""
        - "&7Online: &a%online%  &8|  &7Ping: &a%ping% ms  &8|  &7TPS: &a%tps%"
        - ""
```

Keep the indentation exactly as it is in the file: YAML uses the spaces to tell what belongs where. Type your server's name straight into the text. Values that change go in as placeholders, and TAB fills them in for each player:

| Placeholder | What it shows |
| --- | --- |
| `%player%` | name of the player looking at the tab list |
| `%online%` | number of players on the server |
| `%ping%` | the player's ping in milliseconds |
| `%tps%` | the server's TPS (20 is full speed) |
| `%world%` | the world the player is in |
| `%group%` | the player's primary group in LuckPerms |
| `%date%` | today's date |
| `%memory-used%`, `%memory-max%` | the server's used and available memory in MB |

To check that a placeholder works, type `tab parse KubaPvP %tps%` in the console. It prints what TAB would show the player KubaPvP.

After `tab reload`, the tab list looks like this:

![Tab list with the title SMP in an orange-to-red gradient, a welcome line and the footer Online 8, Ping 23 ms, TPS 20](https://cdn.eternyx.eu/4cb28355-7cd9-4cb8-a0ae-ccc55110c1bd.png "The new header and footer after tab reload.")

### Colours and formatting

TAB understands three notations, and you can mix them:

- `&` codes: `&a` green, `&7` grey, `&c` red, `&6` gold, `&l` bold, `&r` resets the formatting.
- Any colour as a hex value: `&#55FFFF` (aqua).
- MiniMessage tags: `<gradient:#FFAA00:#FF5555>text</gradient>` for a gradient, `<bold>text</bold>` for bold. They're turned on by `minimessage-support: true` in the `components` section, which is already on after the install.

## Group prefixes from LuckPerms

TAB takes a player's prefix and suffix from LuckPerms, so all you have to do is give your groups a prefix. The example creates the groups `admin` and `vip`, gives them a prefix and a weight, and puts players in them. Type these into the console one line at a time:

```
lp creategroup admin
lp creategroup vip
lp group admin parent add default
lp group vip parent add default
lp group admin meta setprefix 100 "&c[Admin] "
lp group vip meta setprefix 50 "&6[VIP] "
lp group admin setweight 100
lp group vip setweight 50
lp user KubaPvP parent add admin
lp user PixelKatka parent add vip
lp user DiamondDan parent add vip
```

The prefix shows up in the tab list straight away, no `tab reload` needed. The weight (`setweight`) decides the primary group: when a player is in several groups, TAB sorts them by the one with the highest weight.

TAB shows the LuckPerms prefix because of `groups.yml`. Its `_DEFAULT_` section, which applies to every group, already contains this after the install:

```yaml
_DEFAULT_:
  tabprefix: "%luckperms-prefix%"
  tagprefix: "%luckperms-prefix%"
  customtabname: "%player%"
  tabsuffix: "%luckperms-suffix%"
  tagsuffix: "%luckperms-suffix%"
```

Properties starting with `tab` apply to the tab list, the ones starting with `tag` to the nametag above the head. A group can have its own section in `groups.yml` that overrides `_DEFAULT_`. You don't have to write it by hand, a console command adds it:

```
tab group admin tabsuffix " &7(staff)"
```

The admin now has a grey "(staff)" after their name in the tab list, but not above their head. The change applies straight away, and `groups.yml` gets:

```yaml
admin:
  tabsuffix: ' &7(staff)'
```

![Tab list: Admin KubaPvP (staff) in red at the top, VIP DiamondDan and VIP PixelKatka in gold below, then the other players in alphabetical order](https://cdn.eternyx.eu/9b75de26-9350-4b76-b4e8-c30d50d7e98d.png "Group prefixes in the tab list, with the admin and VIPs at the top.")

Above the players' heads you see the same prefix, just without the "(staff)" suffix, which only applies to the tab list:

![Three players in game with nametags above their heads: Admin KubaPvP in red, VIP PixelKatka in gold and LunaCraft in white](https://cdn.eternyx.eu/e1d9696e-2ee7-4202-93d1-5cf3456948d4.png "The group prefix on the nametag above the head.")

The name takes the last colour of the prefix.

## Player order in the tab list

The order is set in `config.yml`, in the `scoreboard-teams` section:

```yaml
  sorting-types:
    - "GROUPS:owner,admin,mod,helper,builder,vip,default"
    - "PLACEHOLDER_A_TO_Z:%player%"
```

The first line sorts players by group, in the order the groups are listed. The second sorts players in the same group alphabetically. The group names have to match your LuckPerms groups. If yours are different, rewrite the list, for example `"GROUPS:admin,vip,default"`, save and type `tab reload`.

## Commands

TAB commands go into the console without a slash and in game with one (`/tab reload`). In game, operators can use them.

| Command | What it does |
| --- | --- |
| `tab reload` | reloads all of TAB's files |
| `tab parse <player> <placeholder>` | shows what the placeholder returns for that player |
| `tab group <group> <property> <value>` | sets, for example, `tabprefix` or `tagsuffix` for a group in `groups.yml` |
| `tab player <player> <property> <value>` | the same for a single player, saved in `users.yml` |
| `tab group <group> remove` | clears everything the group has in `groups.yml` |
| `tab player <player> remove` | clears everything the player has in `users.yml` |

TAB can also show a scoreboard on the side of the screen, which we cover in a separate guide.

## FAQ

### I edited config.yml but nothing changed in game.

TAB only loads the file on `tab reload` or a restart. Also check that you saved the file in the editor.

### After tab reload the console says "Failed to reload, file config.yml has broken syntax".

The file has a YAML error, usually an extra quote or wrong indentation. Until you fix it, TAB is off. Just above that message the console prints the line number and a suggested fix. Fix the error, save the file and run `tab reload` again.

### A player has the VIP prefix but isn't listed with the VIPs.

TAB sorts by the player's primary group, and that was still `default`. Give your groups a weight, for example `lp group vip setweight 50`. To see which group TAB sees for a player, run `tab parse <player> %group%`.

### The prefix shows in the tab list but not in chat.

TAB only changes the tab list and nametags, not chat. For prefixes in chat you need a chat plugin, see the prefix section of the [LuckPerms](luckperms.md) guide.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/tab-plugin-tablist-a-nametagy) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/tab-plugin-tablist-a-nametagy) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/tab-plugin-tablist-und-nametags) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/plugin-tab-tablista-i-nametagi) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/tab-plugin-tablista-es-nametag) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/plugin-tab-tablist-et-nametags)
