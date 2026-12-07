# Multiverse-Core: multiple worlds on one Minecraft server

Multiverse-Core adds more worlds to your server. Players switch between them with a command, and each world has its own game mode, difficulty, PvP and spawn. It's handy for a separate resource world, a creative building world or a lobby.

Multiverse-Core runs on servers with Paper or Purpur. If your server runs Vanilla, switch its software to Paper first.

## Install from the plugin catalog


1. Open your server and the **Plugins** tab.
2. Click **Catalog** in the top right.
3. Type `Multiverse-Core` into the **Search plugins…** field.
4. On the **Multiverse-Core** result with the **Modrinth** label, click **Add to cart**.
5. In the cart at the bottom, click **Install** and then **Confirm install**.
6. In the **Console** tab, click **Restart**. The server loads the plugin only when it starts.


![Multiverse-Core is searched in the catalog, added to the cart and, after the install is confirmed, appears in the plugin list](https://cdn.eternyx.eu/37174c5a-0268-43e3-b78a-f4239d36c65e.gif "Installing Multiverse-Core from the plugin catalog.")

On start, Multiverse takes over the worlds the server already has (`world`, `world_nether` and `world_the_end`) by itself. There's nothing else to set up.

## Where to type the commands

All commands start with `mv`. In the **Console**, type them without a slash (`mv list`); in the game, with one (`/mv list`). In the game, operators can use them. The answers are the same in the game and in the console.

## Create a new world

```
mv create resources normal
```

The first word after `create` is the world's name, the second its environment: `normal` (a regular world), `nether` or `the_end`. Creating it takes a few seconds. Multiverse lists the new world's properties and ends with "World 'resources' created!".

![Open chat in the game: the command /mv create resources normal and Multiverse's answer with environment NORMAL, a random seed, world type NORMAL and the message World 'resources' created!](https://cdn.eternyx.eu/39604ab9-b77e-456c-bcb1-60b4fb504012.png "Multiverse lists the new world's properties.")

Create its nether and end the same way:

```
mv create resources_nether nether
mv create resources_the_end the_end
```

The `_nether` and `_the_end` endings matter. They tell Multiverse which world the nether and end belong to: a player who dies in `resources_nether` without a bed respawns in the `resources` world.

### A flat world for building

```
mv create creative normal --world-type flat --no-structures
```

`--world-type flat` creates a flat (superflat) world and `--no-structures` turns off villages and other structures. For a specific seed, add `--seed`, for example `--seed 12345`.

## List the worlds

```
mv list
```

Lists every world Multiverse manages, with each one's environment. A longer list is split into pages; `mv list --page 2` shows the next one.

![Chat in the game with the answer to /mv list: Multiverse World List, Page 1 of 2, with the worlds creative, event, lobby, resources, resources_nether, resources_the_end, world and world_nether](https://cdn.eternyx.eu/afae10a2-2044-4a2d-9572-fc82095cc640.png "The world list with each world's environment.")

## Move between worlds

```
mv tp resources
```

Takes you to the spawn of the `resources` world and answers "Teleported you to resources." To send another player, put their name before the world: `mv tp KubaPvP resources`. This works from the console too.

![After /mv tp resources the player stands on a wooded hill in the new world](https://cdn.eternyx.eu/24b07cbb-cc91-442f-a14e-d6885cedb584.png "Arriving in the resources world.")

![The player stands in the nether of the resources_nether world, surrounded by netherrack and lava](https://cdn.eternyx.eu/af82ee19-aa3c-45a6-a9e1-f2862247559e.png "After /mv tp resources_nether you're in the nether.")

![The player stands by the bedrock portal frame on the end stone island of the resources_the_end world, with endermen and obsidian pillars around and the Ender Dragon bar at the top](https://cdn.eternyx.eu/0c54e2c6-b42b-4969-8423-149a9e9a4b1c.png "After /mv tp resources_the_end you're in the End.")

To see who is in which world, use `mv who resources` for one world and `mv whoall` for all of them.

## World settings

Every world has its own settings. Change them with `mv modify <world> set <property> <value>`, for example for the creative world:

```
mv modify creative set gamemode creative
mv modify creative set difficulty peaceful
mv modify creative set pvp false
```

Multiverse confirms each change with "Successfully set … in world creative."

![Chat in the game with three confirmations: gamemode set to CREATIVE, difficulty to PEACEFUL and pvp to false in the world creative](https://cdn.eternyx.eu/14e741e5-59e9-4ebd-acf0-d7991059490e.png "Three properties of the creative world, set in chat.")

| Property | Values | What it sets |
| --- | --- | --- |
| `gamemode` | `survival`, `creative`, `adventure`, `spectator` | the players' game mode in the world |
| `difficulty` | `peaceful`, `easy`, `normal`, `hard` | difficulty |
| `pvp` | `true`, `false` | whether players can hurt each other |

`mv info creative` lists all of a world's settings. To put a property back to its default, use `mv modify creative reset pvp`.

A player gets the world's game mode when they enter the world. A player in survival in the main world is in creative mode after `/mv tp creative`.

![The player after arriving in the flat creative world: flat grass, a small oak plank house on the left, the hotbar without hearts or hunger and Teleported you to creative. in chat](https://cdn.eternyx.eu/509c383f-c4b6-47c9-a198-01a1918c9a50.png "In the creative world the player is in creative mode.")

## World spawn

Stand where players should start in the world and type:

```
mv setspawn
```

![The player stands in front of the house's door in the creative world, in chat Successfully set spawn in creative to 7.50, -60.00, 1.50, pitch:15.00, yaw:0.00!](https://cdn.eternyx.eu/4c35aaa4-a412-4f7f-9afc-fb20fb7743d1.png "The creative world's new spawn in front of the house's door.")

Multiverse saves the direction you're facing too. After that, `mv spawn` takes you back to the world's spawn from anywhere in it, with the message "Teleported you to 'creative' spawn!". In the console, give the spawn as coordinates: `mv setspawn creative:0,-60,0`.

## Import an existing world

A singleplayer world or a world from another server can be added as one more world. Unlike replacing the main world, you don't have to stop the server.


1. In the **File browser**, upload the world's zip to the **Root directory** and extract it. The guide [How to upload your own world to a Minecraft server](../eternyx-dashboard/how-to-upload-your-own-world-to-a-minecraft-server.md) shows each step.
2. Check that the world folder sits next to the `world` folder and that `level.dat` is directly inside it. The folder's name becomes the world's name, here `lobby`.
3. Type `mv import lobby normal` in the console. For a nether, type `nether` instead of `normal`; for an End, `the_end`.


![The File browser in the server's root directory, the uploaded lobby folder highlighted, the world folder further down](https://cdn.eternyx.eu/5ea8ae40-8063-4737-9cc4-268ccf4d2cc5.png "The uploaded lobby folder sits in the root directory next to world.")

Multiverse loads the world and answers "World 'lobby' imported!". The server converts an older world during the import.

![Chat in the game with the answers to /mv import lobby normal: Starting import of world 'lobby'... and World 'lobby' imported!](https://cdn.eternyx.eu/e455f5fb-615a-4416-b6f9-f9d882aefd26.png "Importing the lobby folder.")

## Where the worlds are on disk

During the import, the server moves the folder next to the other worlds. Each world has its own folder in `world/dimensions/minecraft` and takes up space on the server's disk.

![The File browser in world/dimensions/minecraft with the folders creative, event, lobby, overworld, resources, resources_nether, resources_the_end, the_end and the_nether](https://cdn.eternyx.eu/315ad0c7-5087-4261-bb4d-0b6c6f78b8b4.png "Each world has its own folder.")

## Remove and delete a world

```
mv remove event
```

Multiverse stops loading the world, but its folder stays on disk. You can bring it back at any time with `mv import event normal`. If there are players in the world, Multiverse answers "There are still 1 player(s) in the world!". Add `--remove-players` and the players are moved to the main world.

> [!CAUTION]
> `mv delete` deletes the world's folder for good. If you're not sure, make a backup first or just remove the world with `mv remove`.

```
mv delete event
```

Multiverse asks whether you're sure and shows a code. Confirm within 30 seconds with `mv confirm` and that code, for example `mv confirm 227`. It then answers "World 'event' deleted!".

![Chat in the game with the question Are you sure you want to delete world 'event'? and the prompt Run /mv confirm 227 to continue. This will expire in 30 seconds.](https://cdn.eternyx.eu/d4d138fc-2d2f-4771-a50d-e0d654aca6ac.png "Deleting needs the code within 30 seconds.")

## Which world players join

The server's main world is the one in `level-name` in `server.properties`, usually `world`. New players start at its spawn. A player who logs out in another world comes back where they left off.

To have every player start in one world on every join, for example a lobby, type in the console:

```
mv config enable-join-destination true
mv config join-destination lobby
```

If only players joining for the first time should start in the lobby, use `mv config first-spawn-override true` and `mv config first-spawn-location lobby` instead.

## Multiverse add-ons

The Multiverse authors publish more plugins that extend Multiverse-Core. You'll find them in the plugin catalog:

- **Multiverse-Portals**: portals that take players to another world or a specific place.
- **Multiverse-NetherPortals**: links nether and end portals to worlds by name, so each world can have its own nether and End.
- **Multiverse-Inventories**: separate inventories, health and experience for each world or group of worlds.

## Command overview

| Command | What it does |
| --- | --- |
| `mv create <world> <environment>` | creates a world (`normal`, `nether`, `the_end`) |
| `mv create <world> normal --world-type flat` | creates a flat world |
| `mv list` | lists every world |
| `mv tp <world>` | takes you to the world |
| `mv tp <player> <world>` | sends another player |
| `mv who <world>`, `mv whoall` | lists the players in one world or in all of them |
| `mv modify <world> set <property> <value>` | changes a world setting |
| `mv info <world>` | lists the world's settings |
| `mv setspawn` | sets the world's spawn where you stand |
| `mv spawn` | takes you to the world's spawn |
| `mv import <folder> <environment>` | adds an existing world |
| `mv remove <world>` | removes the world, the folder stays |
| `mv delete <world>` | deletes the world and its folder (confirmed with `mv confirm`) |

## FAQ

### In the game, /mv answers "I'm sorry, but you do not have permission to perform this command."

A player who isn't an operator can't use Multiverse's commands in the game. Type the command in the console, or make yourself an operator with `op <name>`.

### Does a player lose their items when they go to another world?

No. The inventory is the same in every world, so players take their items with them. Multiverse-Inventories adds separate inventories per world.

### After switching worlds, my game mode changed.

Multiverse gives every player the game mode of the world they enter. Change a world's game mode with `mv modify <world> set gamemode survival`.

### The import says the folder "does not seem to be a valid world".

Multiverse found no world in the folder. The folder has to be in the root directory next to `world`, with `level.dat` directly inside it, not in a subfolder. Check the name too: it has to be spelled exactly like the folder.

### The world can't be removed or deleted, Multiverse says "There are still 1 player(s) in the world!"

There are still players in the world. Add `--remove-players` to the command, for example `mv remove event --remove-players`, and the players are moved to the main world.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/multiverse-core) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/multiverse-core) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/multiverse-core) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/multiverse-core) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/multiverse-core) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/multiverse-core)
