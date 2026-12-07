# How to add NPCs to a Minecraft server with FancyNPCs

An NPC is a character that stands in one place on your server: a guide at spawn, a shopkeeper at a market stall or a guard by a portal. When a player clicks it, the NPC sends them a message, teleports them or runs a command for them. FancyNPCs sends NPCs to players as packets only, so in the world they aren't real entities.

In this guide you put a guide NPC at spawn that greets players and teleports them to the village when they click it, with a shopkeeper next to it. FancyNPCs runs on Paper servers. If you're on Vanilla, switch your server software first.

## Install from the plugin catalog


1. Open your server and the **Plugins** tab.
2. Top right, click **Catalog**.
3. In the **Search plugins…** field, type `FancyNpcs`.
4. On the **FancyNpcs** result from Modrinth, click **Add to cart**.
5. In the cart at the bottom, click **Install**, then **Confirm install**.
6. In the **Console** tab, click **Restart**. The server only loads the plugin when it starts.


![FancyNpcs is searched in the catalog, added to the cart and shows up in the plugin list after the install is confirmed](https://cdn.eternyx.eu/e570f564-0a81-4efb-aea2-6b90e0869836.gif "Installing FancyNPCs from the plugin catalog.")

FancyNPCs doesn't need any other plugin. After the restart, the Console prints `FancyNpcs (2.12.1) has been enabled.`

## Where to type the commands

Every command starts with `/npc`. Type them in the game, because the NPC appears where you stand. In the game you need to be an operator. Most commands also work in the **Console** (without the slash); only `create` needs coordinates there: `npc create guide --location 48 118 862 --world world`.

Every NPC has an internal name, such as `guide`. You use it in every other command. Players see a different name, set further down.

## Create an NPC

Stand where the NPC should stand and face the way it should look. Then type:

```
/npc create guide
```

The NPC appears exactly where you are, facing the same way as you. For now it has a default skin and its internal name above its head.

![A new NPC with a default skin and the name guide stands on the square by the village, the chat confirms NPC guide has been created.](https://cdn.eternyx.eu/24fdeb81-ca84-4a00-be17-18ec148f7cec.png "The NPC appears where you stand.")

## Skin from a player name

```
/npc skin guide Notch
```

The NPC gets the skin of the player with that name. The server downloads it itself, so this also works with online-mode turned off. The skin shows up after a few seconds.

![NPC guide with Notch's skin, the chat confirms the NPC is using the Notch skin](https://cdn.eternyx.eu/29b6e3a4-c913-46f7-951d-24fd5f342a68.png "The skin is loaded from the player name.")

Instead of a name you can give a link to a skin image (PNG). `@mirror` shows every player their own skin and `@none` goes back to the default skin. For slim arms, add `--slim` at the end.

## Coloured name above the head

```
/npc displayname guide <gold><bold>Server Guide
```

You write the name in MiniMessage format: colour and style go in angle brackets, such as `<gold>`, `<green>`, `<bold>` or `<italic>`. Above the NPC's head the old ampersand codes work too: `&6Server Guide` comes out gold as well.

![NPC with the name Server Guide in bold gold above its head](https://cdn.eternyx.eu/2c81e165-bdf1-4ecc-bddd-948dba446875.png "A name in MiniMessage format.")

To hide the name completely:

```
/npc displayname guide @none
```

![NPC with no name above its head, the chat confirms NPC guide is no longer showing display name.](https://cdn.eternyx.eu/7141b0b1-0429-4d95-921f-51474bbb9446.png "An NPC with no name above its head.")

## Turn to face the player

```
/npc turn_to_player guide true
```

The NPC turns its head towards any player closer than 5 blocks. Change the distance with `/npc turn_to_player_distance guide 10`, or turn it off with `false`.

![The player stands off to the side of the NPC and the NPC looks at them](https://cdn.eternyx.eu/c52cfd94-90b7-4b0a-956b-c499902dd4cb.png "The NPC turns to a player who comes close.")

## Glowing

```
/npc glowing guide gold
```

The NPC gets a coloured outline. The colours are the same as for teams (`red`, `aqua`, `green`, …). Turn the glow off with `disabled`.

![NPC with a gold outline](https://cdn.eternyx.eu/04746281-5879-4a30-84fa-f5c90b8fe257.png "A gold glow makes the NPC easy to spot.")

## Equipment: item in hand and armour

```
/npc equipment guide set mainhand book
/npc equipment guide set chest golden_chestplate
```

The slots are `mainhand`, `offhand`, `head`, `chest`, `legs` and `feet`, and you give the item by its Minecraft ID. Instead of an ID you can write `@hand` to give the NPC the item you're holding. `/npc equipment guide clear` takes everything off.

![The NPC holds a book and wears a golden chestplate](https://cdn.eternyx.eu/5224a260-1314-48d1-ae5d-63b062eae937.png "A book in hand and a golden chestplate.")

## A different kind of character: the shopkeeper

An NPC doesn't have to be a player. Stand at the stall and create the shopkeeper as a villager:

```
/npc create shop
/npc type shop villager
/npc displayname shop <green>Shopkeeper
```

The type can be almost any Minecraft mob: `villager`, `zombie`, `iron_golem`, `cat` and many more.

![Next to the guide, a villager with the green name Shopkeeper stands at a stall with barrels](https://cdn.eternyx.eu/c9309cdc-ad1d-484a-8eec-f6dfd6d190e8.png "The shopkeeper as a villager.")

## Move an NPC

Stand at the new spot and type:

```
/npc move_here guide
```

The NPC moves to where you are. To send it to exact coordinates, use `/npc move_to guide 48 118 862`; `/npc teleport guide` does the opposite and teleports you to the NPC.

![The guide stands a little to the side, at a new spot on the square](https://cdn.eternyx.eu/562fbb1b-6063-4511-8426-ef51887a0e60.png "The NPC moved to where you stood.")

## Actions when a player clicks

Actions decide what happens when a player clicks the NPC. On a right-click, the guide greets the player and teleports them to the village:

```
/npc action guide right_click add message <yellow>Welcome! I'll take you to the village.
/npc action guide right_click add console_command tp {player} 48 118 852
```

After `action` come the NPC's name and the trigger: `right_click`, `left_click` or `any_click` (either). The actions run in the order you added them. `/npc action guide right_click list` shows the list.

![Chat with the action list of NPC guide: 1. message and 2. console_command tp {player} 48 118 852](https://cdn.eternyx.eu/2e1a8e17-ea6c-4a28-98ba-9bf02bfb3f01.png "The guide's actions in the order they run.")

When the player right-clicks the guide, they see the yellow greeting in chat and find themselves in the village. This also works for players who aren't operators: `console_command` runs the command as the Console and replaces `{player}` with the name of the player who clicked.

![The player stands in the village, the chat shows the yellow message Welcome! I'll take you to the village.](https://cdn.eternyx.eu/0f2316a7-6e86-43b0-8867-fdecb0b1497e.png "After clicking the guide: a greeting and a teleport to the village.")

| Action | What it does |
| --- | --- |
| `message <text>` | sends the player a message (MiniMessage) |
| `console_command <command>` | runs the command as the Console, `{player}` is the player's name |
| `player_command <command>` | runs the command as the player, with their permissions |
| `play_sound <sound>` | plays a sound, such as `entity.experience_orb.pickup` |
| `wait <seconds>` | waits before the next action |
| `need_permission <permission>` | only runs the following actions if the player has the permission |

Remove one action with `/npc action guide right_click remove 1` (the number from the list), or all of them with `/npc action guide right_click clear`. To stop players clicking over and over, set `/npc interaction_cooldown guide 5s`.

## List and remove NPCs

```
/npc list
```

Lists every NPC on the server with its coordinates. `/npc nearby` shows only the ones around you.

![Chat with the NPC list: guide and shop with their coordinates in the world world](https://cdn.eternyx.eu/50433b98-bb58-4d0d-8541-5d4f15fa3a89.png "Every NPC on the server.")

```
/npc remove shop
```

The NPC disappears at once, along with all its actions. There is no undo; you'd have to create it again.

![Only the guide is left on the square, the chat confirms NPC shop has been removed.](https://cdn.eternyx.eu/3e7d8bf1-0bdc-4e67-8570-fc2d63a62db2.png "The shopkeeper is removed.")

## Where NPCs are saved

FancyNPCs saves every NPC in `plugins/FancyNpcs/npcs.yml`: type, name, skin, position, equipment and actions. The file is saved every 15 minutes and when the server stops; to save it right away, type `fancynpcs save` in the Console. Open it in the **Plugins** tab with the **Config** button next to FancyNpcs.

![The npcs.yml file in the dashboard editor with NPC guide: name, type, position, glow, skin and equipment](https://cdn.eternyx.eu/f53b0696-7ffc-43b1-8598-fcad5e749f9f.png "NPCs in the npcs.yml file.")

When you move or back up your server, the NPCs are in this file. The plugin's settings (save interval, default turning and visibility distance) are next to it in `config.yml`.

## Command overview

| Command | What it does |
| --- | --- |
| `/npc create <name>` | creates an NPC where you stand |
| `/npc skin <name> <player>` | skin from a player name, a link or `@mirror` |
| `/npc displayname <name> <text>` | name above the head (MiniMessage), `@none` hides it |
| `/npc turn_to_player <name> true` | the NPC turns to face players |
| `/npc glowing <name> <colour>` | glow, `disabled` turns it off |
| `/npc equipment <name> set <slot> <item>` | item in hand or armour |
| `/npc type <name> <type>` | turns the NPC into a different mob |
| `/npc move_here <name>` | moves the NPC to where you stand |
| `/npc action <name> <trigger> add <action> <value>` | adds a click action |
| `/npc info <name>` | shows every setting of the NPC |
| `/npc list` | lists every NPC |
| `/npc remove <name>` | removes the NPC |

## Common questions

### The NPC faces the wrong way.

Turn it with `/npc rotate guide 90 0`. The first number is the direction (0 south, 90 west, 180 north, -90 east), the second is the head's tilt.

### I click the NPC and nothing happens.

The NPC has no action for that trigger. Actions added for `right_click` don't run on a left-click. Check with `/npc action guide right_click list`, or use `any_click`.

### The NPC still has the default skin after the skin command.

The server downloads the skin from the internet, which takes a moment. Wait a few seconds and check that the player name exists. On servers with lots of NPCs, a MineSkin API key loads skins faster; put it in `mineskin_api_key` in `plugins/FancyNpcs/config.yml`.

### Do NPCs disappear after a server restart?

No. NPCs are saved in `plugins/FancyNpcs/npcs.yml` and appear in their place again after the server starts.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/npc-fancynpcs) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/npc-fancynpcs) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/npcs-fancynpcs) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/npc-fancynpcs) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/npc-fancynpcs) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/pnj-fancynpcs)
