# How to set up a whitelist on a Minecraft server

A whitelist lets only the players on your list join the server. It suits a server for friends, a community that takes applications, or a world you're still building and don't want anyone to see yet.

You set it up on the **Who can join** page of the **Players** tab. Changes there apply at once, with no server restart.

## Add players to the list

You can edit the list while the whitelist is off. So add yourself and the players who already play on the server first, and only then turn the whitelist on.


1. Open your server and the **Players** tab.
2. In the top right, click **Who can join**.
3. In the **Player name** field, type their name exactly as it is in the game, then click **Add**.


![Players tab with seven players online and the Who can join button in the top right](https://cdn.eternyx.eu/ae7e53e7-5e0b-4e28-9f5f-b94c60cc59fc.png "The Who can join button is in the top right of the Players tab.")

![PixelKatka is typed into the Player name field and appears on the list after clicking Add](https://cdn.eternyx.eu/b02b6ea4-4c90-49cb-8a51-4c499ae5287c.gif "The player is on the list as soon as you click Add.")

Removing someone is just as quick: hover over their row and click the remove icon on the right.

## Turn the whitelist on

On the **Who can join** page, switch on **Only listed players can join**. Below the switch you see how many players are on the list.

![The switch Only listed players can join turns on and 1 player is on the list appears below it](https://cdn.eternyx.eu/c5c3c055-8fb6-4e1b-a656-0531ace3365b.gif "The whitelist is on at once, without a restart.")

Players who are online right now stay in the game, even if they aren't on the list. They're stopped the next time they join. If someone has to leave right away, kick them on the Players tab with **Kick**.

![The whitelist with five players: MrRedstone, PixelKatka, Steve_Builder, KubaPvP and LunaCraft](https://cdn.eternyx.eu/fd89524f-374d-4dde-80de-2f00baef3319.png "Whitelist on, five players on the list.")

## What a player who isn't on the list sees

The game doesn't let them in and shows **You are not whitelisted on this server!** On Paper servers this line is in English whatever language the player's game uses.

![The Failed to connect to the server screen with the text You are not whitelisted on this server! and the Back to Server List button](https://cdn.eternyx.eu/63234b69-a65b-4c5f-86f8-25fafa011811.png "This is how the game turns away a player who isn't on the whitelist.")

> [!NOTE]
> Operators can join even when they aren't on the list. Anyone you gave [operator rights](how-to-give-a-player-op-on-a-minecraft-server.md) gets past the whitelist. You find the operators on the same page, on the **Operators** tab.

## The whitelist in the console and in the game

You can make the same changes with a command. In the Console tab, type it without a slash; in the game, with a slash. In the game only operators can use it.

| Command | What it does |
|---|---|
| `whitelist on` | turns the whitelist on |
| `whitelist off` | turns the whitelist off |
| `whitelist add <name>` | adds a player to the list |
| `whitelist remove <name>` | removes a player from the list |
| `whitelist list` | lists the players on the whitelist |
| `whitelist reload` | reads `whitelist.json` again after you edited it by hand |

![whitelist add Ondra_Miner is typed into the Console and the server answers Added Ondra_Miner to the whitelist](https://cdn.eternyx.eu/21790df8-dca1-4725-a6ff-9166f3c129d4.gif "In the Console, type the command without a slash.")

In the game, the answer appears in chat, in the game's language.

![In-game chat with the answer Added Ondra_Miner to the whitelist, other players standing around](https://cdn.eternyx.eu/22806598-c664-416b-b7ce-fbbe7f9c467a.png "The answer to /whitelist add Ondra_Miner in the game.")

## The switch in Game settings

You can also turn the whitelist on in **Settings** › **Game settings**, in the **Access** section. It's the same setting, `white-list` in the `server.properties` file. The server only reads it when it starts, though, so the change applies after a restart. That's why the **Who can join** page is quicker.

![The Whitelist white-list row with the switch on, in the Access section](https://cdn.eternyx.eu/879f8665-8e65-475c-8689-487054e18553.png "The Whitelist switch in Game settings applies after a restart.")

## The whitelist on a warez server

On a [warez (offline) server](../server-settings/how-to-enable-warez-offline-mode-on-a-minecraft-server.md) the server can't check names with Mojang, so it adds any name to the list, even a player who has never joined. Type the name exactly as the player uses it, with the same capital and small letters.

## FAQ

### Do I have to restart the server after changing the whitelist?

No. On the **Who can join** page, in the Console and in the game, changes apply at once. Only the switch in **Game settings** needs a restart.

### Does turning the whitelist on kick players who are online?

No. They stay in the game until they leave. If someone has to go right away, kick them on the Players tab.

### A player is on the list but can't join. Why?

Check that their name on the list is exactly right, capital and small letters included. On a warez server, `Steve_Builder` and `steve_builder` are two different players.

### I edited whitelist.json by hand and nothing changed.

The server keeps the list in memory. After you edit the file in the file browser, type `whitelist reload` in the Console.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/vseobecne-navody/jak-nastavit-whitelist-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/vseobecne-navody/ako-nastavit-whitelist-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/allgemeine-anleitungen/whitelist-auf-einem-minecraft-server-einrichten) · [Polski](https://eternyx.pl/wiki/ogolne-poradniki/ustawianie-whitelist-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/altalanos-utmutatok/whitelist-beallitasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/guides-generaux/comment-configurer-la-whitelist-sur-un-serveur-minecraft)
