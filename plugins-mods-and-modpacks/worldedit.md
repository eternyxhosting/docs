# WorldEdit: install it and learn the basic commands on your Minecraft server

WorldEdit changes thousands of blocks at once, right in the game. You mark an area with two corners, then one command fills it, swaps blocks inside it, builds walls around it or copies it somewhere else. In the game, all of its commands start with two slashes, for example `//set`.

WorldEdit runs on Paper or Purpur servers. If your server runs Vanilla, switch the software first.

## Install it from the plugin catalog


1. Open your server and the **Plugins** tab.
2. Click **Catalog** in the top right.
3. Type `WorldEdit` into the **Search plugins…** field.
4. On the **WorldEdit** result, click **Add to cart**.
5. In the cart at the bottom, click **Install**, then **Confirm install**.
6. In the **Console** tab, click **Restart**. The server only loads the plugin when it starts.


![The catalog search finds WorldEdit, it goes into the cart, and after confirming the install it shows up in the plugin list](https://cdn.eternyx.eu/80532a4b-d9f8-43ba-8052-77c3c097d05a.gif "Installing WorldEdit from the plugin catalog.")

## Who can use WorldEdit

Only an operator or a player with the `worldedit.*` permission can use WorldEdit. To make a player an operator, type `op <name>` in the **Console**; the guide [How to give a player OP](../general-guides/how-to-give-a-player-op-on-a-minecraft-server.md) covers it in detail. Without permission, the server doesn't even know WorldEdit's commands and answers `//wand` with "Unknown or incomplete command".

![In-game chat: a player who isn't an operator typed //wand and the server answered in red with Unknown or incomplete command](https://cdn.eternyx.eu/d3a92cfa-10d5-4614-942b-b4bad96ed12b.png "A player without permission doesn't see WorldEdit's commands.")

With [LuckPerms](luckperms.md), you can also allow WorldEdit for players who aren't operators:

```
lp user Steve_Builder permission set worldedit.* true
```

The permission works straight away; the player doesn't need to reconnect.

## Select an area with the wand

Every WorldEdit command works on a selection: a box between two corners. Type in chat:

```
//wand
```

You get a wooden axe, the wand. Chat tells you how it works: left click sets the first corner, right click the second.

![The player holds a wooden axe, chat shows Left click: select pos #1; Right click: select pos #2](https://cdn.eternyx.eu/a8b80fa7-d9f3-4c43-9f43-d339652426c7.png "After //wand you hold the selection wand.")

Left click the block in one corner of the area you want and right click the block in the opposite corner. WorldEdit confirms each corner with its coordinates; after the second, the number in brackets is how many blocks the selection holds.

![A meadow with no visible selection, chat shows First position set to (-366, 62, -300) and Second position set to (-358, 62, -294) (63)](https://cdn.eternyx.eu/0a6dba47-ff9c-4c1d-92de-1ada8b92c6b2.png "Both corners are set and the selection holds 63 blocks. You just can't see it in the game.")

WorldEdit doesn't mark the selection in the world, so you have to remember the corners. Only the WorldEditCUI client mod, which each player installs in their own game, draws an outline.

Without the wand, you set the corners with `//pos1` and `//pos2`. Each one takes the block you're standing in. For exact coordinates, type `//pos1 -357,62,-295`. `//size` shows the selection's dimensions and `//desel` clears it.

## Fill an area: //set

```
//set stone_bricks
```

The command replaces every block in the selection with one block. Blocks go by their Minecraft IDs, for example `stone_bricks` or `oak_planks`. In the previous picture, the selected area was grass; after `//set` it's paved with stone bricks:

![A rectangle of stone bricks in the meadow, chat shows Operation completed (63 blocks affected).](https://cdn.eternyx.eu/f6d3d41a-5628-430d-b0cd-7ce60342e29f.png "The selection from the previous picture, filled with stone bricks.")

`//set air`, on the other hand, clears everything in the selection.

## Walls around the selection: //walls

So far the selection is only one block tall. `//expand` stretches it, here by 4 blocks up, and `//walls` builds walls along its edges:

```
//expand 4 up
//walls stone_bricks
```

![Where the paving was, there are now five-block-high stone brick walls with no roof, chat shows Region expanded 252 blocks and 160 blocks have been changed.](https://cdn.eternyx.eu/5224c308-4f05-4135-9416-e98737e81c15.png "//walls only builds the sides; the inside stays empty.")

`//faces` also adds a floor and a ceiling, so you get a closed box.

## Undo and redo: //undo and //redo

```
//undo
```

`//undo` takes back the last change, and every further `//undo` the one before it. `//redo` brings back a change you undid.

![The walls are gone and only the paving is left, chat shows Undid 1 available edits.](https://cdn.eternyx.eu/b44d949f-e72e-4dd1-91b8-596abf086d5c.png "After //undo the walls are gone; the paving from //set stays.")

> [!TIP]
> Make a backup before a big edit. `//undo` only takes back WorldEdit's changes, not what players built or broke by hand.

## Swap blocks: //replace

`//replace` swaps only one kind of block in the selection and leaves everything else alone. This time the selection covers the whole little house, from the grass in front of it up to the roof:

```
//replace oak_planks bricks
```

![A little house of oak planks with logs at the corners and a flat roof](https://cdn.eternyx.eu/a638e158-0f69-40d8-ad23-c1b13f19b935.png "The house before the change.")

![The same house, the walls are now bricks while the logs, windows, door and roof stayed, chat shows 104 blocks have been replaced.](https://cdn.eternyx.eu/61ad9a87-8af0-498f-b7b0-15622feb307b.png "After //replace, the planks are bricks and everything else stayed.")

## Copy and paste: //copy and //paste


1. Select the build with the wand.
2. Stand in front of it and type `//copy`.
3. Walk to where the copy should go and type `//paste`.


The copy lands in the same position relative to you as the build was when you copied it. If you stood 5 blocks in front of the door, the copy's door ends up 5 blocks in front of you again.

![On the left the new copy of the brick house, on the right the original, chat shows The clipboard has been pasted at and 378 blocks affected](https://cdn.eternyx.eu/a02d920f-b93f-4008-8e88-f1cc8e8fc267.png "The copy of the house, pasted 12 blocks to the side.")

You can turn the copy before pasting it: `//rotate 90` rotates it by 90 degrees and chat answers "The clipboard copy has been rotated."

## Spheres and cylinders

Some commands need no selection and build a shape around the spot where you stand:

```
//hsphere glass 4
```

![A glass sphere sunk halfway into the meadow, chat shows 264 blocks have been created.](https://cdn.eternyx.eu/12636388-d410-4312-bf1a-d2802b332c8d.png "A hollow glass sphere with radius 4. The bottom half is underground.")

`//sphere` builds a solid sphere, `//cyl oak_planks 3 5` a solid cylinder with radius 3 and height 5, `//hcyl` a hollow cylinder.

## FastAsyncWorldEdit (FAWE)

FastAsyncWorldEdit is a modified version of WorldEdit made by a different team. It has the same commands and the same wand, so everything in this guide works the same way with it. According to its authors, it processes edits off the server's main thread, so even a big edit doesn't stall the server, and it adds more commands and brushes. It pays off mostly on servers where people build on a large scale.

Install either WorldEdit or FAWE, never both. With both on the server, it only loads FAWE at startup and writes the error "Ambiguous plugin name 'WorldEdit'" to the console. To switch from WorldEdit to FAWE:


1. In the **Plugins** tab, click **Uninstall** next to WorldEdit, then **Uninstall** again in the window.
2. Click **Catalog** and type `FastAsyncWorldEdit` into the **Search plugins…** field.
3. On the **FastAsyncWorldEdit** result, click **Add to cart**, then **Install** and **Confirm install**.
4. In the **Console** tab, click **Restart**.


![WorldEdit is uninstalled, the catalog search finds FastAsyncWorldEdit, and after the install it replaces WorldEdit in the plugin list](https://cdn.eternyx.eu/ab0fe2da-aff1-40c1-99db-4d0bbf705945.gif "Swapping WorldEdit for FAWE in the Plugins tab.")

Going back to WorldEdit works the same way in reverse. In the game, FAWE works exactly the same, but its chat answers start with "(FAWE)" and some are shorter: after `//set` it only says "Operation completed (63)." without "blocks affected".

![The same meadow as with WorldEdit, paved with stone bricks, chat shows (FAWE) Operation completed (63).](https://cdn.eternyx.eu/785a5ba3-f30c-4984-a048-4c48aa0b53c6.png "The same selection and //set on a server with FAWE. Only the chat answers differ.")

## Command overview

| Command | What it does |
| --- | --- |
| `//wand` | gives you the selection wand |
| `//pos1`, `//pos2` | sets the first or second corner where you stand |
| `//size` | shows the selection's dimensions and block count |
| `//desel` | clears the selection |
| `//expand 4 up` | stretches the selection 4 blocks up (`down`, `north`, …) |
| `//set <block>` | fills the selection with one block |
| `//replace <from> <to>` | swaps one kind of block for another in the selection |
| `//walls <block>` | builds walls along the edges of the selection |
| `//faces <block>` | builds walls, floor and ceiling |
| `//copy`, `//paste` | copies the selection and pastes it |
| `//rotate 90` | rotates the copied build |
| `//undo`, `//redo` | takes back the last change or brings it back |
| `//sphere <block> <radius>` | solid sphere around you (`//hsphere` hollow) |
| `//cyl <block> <radius> <height>` | solid cylinder (`//hcyl` hollow) |

## FAQ

### I type //wand and the server answers Unknown or incomplete command.

You're not an operator and don't have the `worldedit.*` permission. Without permission, the server hides WorldEdit's commands. Type `op <your name>` in the Console.

### Why can't I see what I selected?

WorldEdit doesn't show the selection in the world; it only confirms the corners in chat. The WorldEditCUI client mod draws an outline.

### I type //set and chat answers Make a region selection first.

You haven't set both corners. Left click and right click with the wand, or use `//pos1` and `//pos2`.

### The pasted copy isn't where I wanted it.

`//paste` places the copy based on where you stood when you used `//copy`. Type `//undo`, stand somewhere else and paste again.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/worldedit) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/worldedit) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/worldedit) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/worldedit) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/worldedit) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/worldedit)
