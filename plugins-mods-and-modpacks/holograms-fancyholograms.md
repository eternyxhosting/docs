# How to make holograms on a Minecraft server with FancyHolograms

A hologram is text, an item or a block that floats in the air wherever you put it. It's handy for a welcome message at spawn, the server rules, or labels next to portals and shops. The FancyHolograms plugin draws them with regular Minecraft entities, so your players don't need any mod or resource pack.

FancyHolograms runs on servers with Paper. If you're on Vanilla, switch the software first. This guide covers version 2.12, the one the catalog offers for Minecraft 26.1.

## Install it from the plugin catalog


1. Open your server and the **Plugins** tab.
2. Top right, click **Catalog**.
3. In the **Search plugins…** field, type `FancyHolograms`.
4. On the first **FancyHolograms** result, the one from **Modrinth**, click **Add to cart**.
5. In the cart at the bottom, click **Install**, then **Confirm install**.
6. In the **Console** tab, click **Restart**. The server only loads the plugin when it starts.


![FancyHolograms is searched in the catalog, added to the cart, and after confirming it shows up in the plugin list](https://cdn.eternyx.eu/9cde980c-6a29-4133-b6aa-f96b06155c9c.gif "Installing FancyHolograms from the plugin catalog.")

FancyHolograms doesn't need any other plugin. After the restart, the console prints `Successfully enabled FancyHolograms version 2.12.0`.

## Where to type the commands

The main command is `/hologram`, or `/holo` for short. In the game, an operator can use it. A hologram appears where you stand, so you create and move holograms only in the game. Lines, the background and removing work from the **Console** too, without the slash: `holo edit welcome background transparent`. `/holo help` lists every command.

## Create a hologram

Stand where the hologram should float and type:

```
/holo create text welcome
```

`text` is the hologram type and `welcome` is its name. You use the name in every command after this. It must be unique and can't contain a dot. Chat answers "Created the hologram" and the line "Edit this line with /hologram edit welcome" appears where you stand.

![On the spawn square floats the white text Edit this line with /hologram edit welcome, with Created the hologram in chat](https://cdn.eternyx.eu/9e9eb733-ae24-4edf-87c9-14f82a383aad.png "The new hologram with its default line.")

## Edit the lines

Lines are numbered from the top, starting at 1. The `setLine` command replaces one line:

```
/holo edit welcome setLine 1 <gold><bold>Welcome to Craftland
```

![The hologram shows Welcome to Craftland in bold gold, with Changed text for line 1 in chat](https://cdn.eternyx.eu/4e526324-8f67-4eab-bdc9-79862d240d6c.png "The first line with the server name.")

The `addLine` command adds a line at the bottom:

```
/holo edit welcome addLine <white>Read the rules with <yellow>/rules
/holo edit welcome addLine <green>Have fun!
/holo edit welcome addLine <red>Test
```

![Hologram with four lines: Welcome to Craftland, Read the rules with /rules, Have fun! and a red Test](https://cdn.eternyx.eu/b6ca6a08-544e-4145-a69d-e9ff961e9d1e.png "Each addLine adds a line at the end.")

The `removeLine` command removes a line by its number. Here, the last one, the `Test` line:

```
/holo edit welcome removeLine 4
```

![The hologram now has three lines, the Test line is gone](https://cdn.eternyx.eu/311a9c54-fc78-4cfe-8586-a5a63c2db721.png "Line 4 is gone.")

To put a new line between two existing ones, use `insertAfter` (after the line with that number) or `insertBefore` (before it). There's an example in the next section.

## Colours and formatting

FancyHolograms understands two formats, and you can even mix them:

- **MiniMessage tags** such as `<gold>`, `<bold>` or `<#ff5555>`. Gradients work too: `<gradient:green:aqua>text</gradient>`. A tag lasts until the end of the line or until you close it (`</bold>`).
- **& codes** from older plugins, for example `&a` (green), `&7` (grey) or `&l` (bold).

```
/holo edit welcome setLine 3 <gradient:green:aqua>Have fun!</gradient>
/holo edit welcome insertAfter 1 &7Survival &8| &a26.1
```

The first command colours the Have fun! line with a green to aqua gradient. The second inserts a new line written with & codes after the first line.

![Hologram with five lines: under the name the grey line Survival | 26.1, at the bottom Have fun! in a green to aqua gradient](https://cdn.eternyx.eu/235d2b42-db80-4a5c-9f90-3d8b1e89462b.png "MiniMessage and & codes in one hologram.")

| What | MiniMessage | & code |
| --- | --- | --- |
| colour | `<gold>`, `<green>`, `<gray>`, `<#ff5555>` | `&6`, `&a`, `&7` |
| bold | `<bold>` | `&l` |
| gradient | `<gradient:green:aqua>…</gradient>` | not possible |

## Size

```
/holo edit welcome scale 1.5
```

`1` is the default size, `1.5` is one and a half times as big, `0.5` is half the size. Chat answers "Changed scale to 1.5, 1.5, 1.5".

![The same hologram one and a half times bigger, with Changed scale to 1.5, 1.5, 1.5 in chat](https://cdn.eternyx.eu/f31e9be9-fbdf-4059-a9a7-ee7426c83d18.png "The hologram at scale 1.5.")

## Facing the player

By default (`center`), the hologram turns to face every player, wherever they stand. If you want it to hang like a sign on a wall and face one way only, set it to `fixed`:

```
/holo edit welcome billboard fixed
```

![The hologram seen at an angle from the side, the text turned straight towards the player](https://cdn.eternyx.eu/a5834c14-0ece-41c6-98c4-e2b9b7a1b13a.png "Default center: the text turns to the player even from the side.")

![The same side view, the text now at an angle, like a sign facing elsewhere](https://cdn.eternyx.eu/b16d7724-5e2b-41ea-85b4-308b9c219f23.png "With fixed, the text keeps facing one way.")

To switch back, use `/holo edit welcome billboard center`.

## Background and text shadow

By default there's a see-through dark box behind the text. These two commands hide it and give the text a shadow, so it stays readable without the background:

```
/holo edit welcome background transparent
/holo edit welcome textShadow true
```

![The hologram without the dark background, the letters have a shadow, with Changed background color and Changed text shadow in chat](https://cdn.eternyx.eu/90b41650-7908-43cc-84c4-a6e04ef79878.png "No background, with text shadow.")

## Players online

FancyHolograms doesn't know variables like the player count by itself. It can take them from the PlaceholderAPI plugin, though.


1. Install **PlaceholderAPI** from the catalog the same way as FancyHolograms, then click **Restart**.
2. In the **Console**, type `papi ecloud download Server`. PlaceholderAPI downloads the expansion with the server details.
3. Type `papi reload`. The console confirms with "Successfully registered external expansion: server".


Now add a line with the `%server_online%` variable to the hologram and set how many seconds apart the text refreshes:

```
/holo edit welcome addLine <gray>Players online: <white>%server_online%
/holo edit welcome updateTextInterval 1
```

![At the bottom of the hologram, the new line Players online: 1, with Changed the text update interval in chat](https://cdn.eternyx.eu/5469ecbb-f126-4632-ba6d-02d14467925d.png "Players online from PlaceholderAPI.")

Without `updateTextInterval`, the plugin fills in the variable only once, when you set the line, and the number doesn't change by itself after that. With `1`, the text refreshes every second.

## Move a hologram

Go to the new spot and type:

```
/holo edit welcome movehere
```

The hologram jumps to where you stand and chat prints its new coordinates, for example "Moved the hologram to -3.5/82.5/33.5". `/holo edit welcome position` does the same.

![The hologram floats to the left of the plinth, with Moved the hologram to and the coordinates in chat](https://cdn.eternyx.eu/5d16f753-51c4-4da4-b6bf-5a6777a567a7.png "The hologram moved with movehere.")

To send it to exact coordinates, use `moveTo` with the X, Y and Z axes:

```
/holo edit welcome moveTo 0.5 82.5 33.5
```

![The hologram is back above the plinth in the middle of the square](https://cdn.eternyx.eu/f72505fd-5dd9-46e2-88fc-e01f44b1ebb8.png "Back above the plinth.")

Both commands only work in the game.

## A hologram with an item or a block

Besides text, FancyHolograms can show an item or a block. Hold the item in your hand and type:

```
/holo create item sword
/holo edit sword item
```

The first command creates a hologram of type `item` called `sword`, the second puts the item you're holding into it.

A block hologram works the same way, but you give the block by name:

```
/holo create block gold
/holo edit gold block GOLD_BLOCK
```

Write the block name in English, in capitals and with underscores, the way Minecraft knows it: `GOLD_BLOCK`, `DIAMOND_BLOCK`, `OAK_LOG`.

![To the right of the plinth floats a diamond sword, to the left a gold block, above the plinth the welcome hologram](https://cdn.eternyx.eu/5c97a815-fbce-4787-ac3f-52cd6c7c7815.png "An item and a block as holograms.")

## List and remove

```
/holo list
```

lists every hologram with its coordinates and world.

![Chat with the list of holograms: sword, gold and welcome with their coordinates](https://cdn.eternyx.eu/351b16ed-1cd6-4bc7-ace8-8fb63b50cf32.png "The holograms on the server.")

> [!WARNING]
> The `remove` command deletes the hologram straight away, with no confirmation.

```
/holo remove gold
```

![The gold block is gone, with Removed the hologram in chat](https://cdn.eternyx.eu/0a0e6472-db42-43b0-8105-7881171d9e0d.png "The gold hologram is removed.")

## Where holograms are saved

Every change goes straight into the file `plugins/FancyHolograms/holograms.yml`. Open it in the **File browser** tab. Each hologram has its own section in it, with its location, lines and settings.

![The holograms.yml file open in the file editor, with the welcome and sword sections](https://cdn.eternyx.eu/cc58b12a-4c52-446d-9829-53d0cc4f9c6a.png "The holograms in holograms.yml.")

Only edit the file by hand while the server is stopped, because the plugin rewrites it on every hologram change. When the server starts, it loads the holograms with your edits. The `/fancyholograms reload` command doesn't reload them from the file: after it, the holograms are gone until the next restart.

## Command overview

| Command | What it does |
| --- | --- |
| `/holo create text <name>` | creates a text hologram where you stand |
| `/holo create item <name>` | creates an item hologram |
| `/holo create block <name>` | creates a block hologram |
| `/holo edit <name> setLine <number> <text>` | replaces a line |
| `/holo edit <name> addLine <text>` | adds a line at the end |
| `/holo edit <name> removeLine <number>` | removes a line |
| `/holo edit <name> insertAfter <number> <text>` | inserts a line after that line |
| `/holo edit <name> insertBefore <number> <text>` | inserts a line before that line |
| `/holo edit <name> scale <size>` | changes the size |
| `/holo edit <name> billboard <center\|fixed>` | turns the hologram to the player, or not |
| `/holo edit <name> background transparent` | hides the background |
| `/holo edit <name> textShadow true` | gives the text a shadow |
| `/holo edit <name> updateTextInterval <seconds>` | how often variables in the text refresh |
| `/holo edit <name> movehere` | brings the hologram to you |
| `/holo edit <name> moveTo <x> <y> <z>` | moves the hologram to coordinates |
| `/holo edit <name> item` | puts in the item from your hand |
| `/holo edit <name> block <BLOCK>` | sets the block |
| `/holo list` | lists every hologram |
| `/holo remove <name>` | removes the hologram |

## FAQ

### I type removeLine and chat answers "Wrong usage: /hologram help".

The line number is missing. Type `/holo edit welcome removeLine 3`, where `3` is the line you want to remove.

### The block doesn't change and chat says "Could not find block type".

The block name has to be in capitals, for example `GOLD_BLOCK`. In lower case (`chest`) the plugin doesn't find it.

### I type holo create in the console and get "You must be a sender to use this command".

A hologram appears where a player stands, so `create`, `movehere` and `moveTo` only work in the game. Lines, the background and removing work from the console too.

### The hologram shows %server_online% instead of the player count.

PlaceholderAPI or its Server expansion is missing. Install PlaceholderAPI from the catalog, restart the server and type `papi ecloud download Server` and `papi reload` in the console.

### Do I have to restart the server after changing a hologram?

No. Players see every change straight away, and the plugin saves it to `holograms.yml` right away too.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/hologramy-fancyholograms) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/hologramy-fancyholograms) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/hologramme-fancyholograms) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/hologramy-fancyholograms) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/hologramok-fancyholograms) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/hologrammes-fancyholograms)
