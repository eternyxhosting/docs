# Player management

Player management shows **every player with their inventory, health and position, and lets you manage them without typing a single command**.
You see who's online and when everyone last played, and you can look inside their inventory and Ender Chest, give and take items, teleport, kick or ban. The server doesn't need a plugin or mod for any of it.

![The Players tab: Who is here with the skins of the players online and their time in the game, and below it Everyone who joined with a player search](https://cdn.eternyx.eu/9646319d-037c-478a-8f48-7ddcd46b24a5.png)

> [!NOTE]
> The **Players** tab is available on Minecraft Java Edition servers.

## How it works

### Does the server need to be running?

Not just to look: the dashboard reads inventory, health, position and stats from each player's saved data, so you also see players who aren't online right now. Changes (items, teleports, game mode, kicks, bans and so on) are sent as commands, so the server has to be running and the player should be online.

### How up to date is the information?

The player's card always tells you how old the information is, for example **As of 3 minutes ago**. The server saves player data every few minutes. To see changes right away, click **Watch live**: while you watch, the dashboard reads the player straight from the server, and it stops by itself after 10 minutes of inactivity.

### Does it slow the server down?

Browsing puts no load on the server, since it only reads the saved data. **Watch live** polls the server at regular intervals, and only while you have the page open.

### Who can use it?

The server owner and [subusers](subusers.md) with these permissions:

| Permission | What it allows |
|---|---|
| See players | who's online and who has joined, bans, operators and the whitelist |
| See inventories | each player's inventory, Ender Chest, health, position and stats |
| Manage players | give and take items, teleport, change game mode, kick, ban, op and manage the whitelist |

## Who is online

At the top, **Who is here** shows the skins of everyone playing right now and how long they've been online. Below it, **Everyone who joined** lists every player and when they were last seen, with a search box. A crown next to a name marks an operator.

## Player card

Click a player to open their card with their armor, hotbar items, health, hunger, XP level, game mode, world and coordinates.

![Clicking KubaPvP in the list opens the player's card with their skin, armor, hotbar items, health and hunger](https://cdn.eternyx.eu/c1805fd9-dc94-4bdf-aa13-0fe5bffe19fc.gif)

Below the card are tabs:

- **Inventory**: the whole inventory; drag an item to move it
- **Ender chest**: what's in their Ender Chest
- **Give items**: pick an item and an amount to give the player (**Often given** items are at the top)
- **Stats**: time played, deaths, time since the last death, distance walked, jumps and when they first joined

![KubaPvP's card: diamond sword, bow, arrows, golden apples, steak, shield and ender pearls in the hotbar, full health and hunger, Survival mode and a position in the Overworld](https://cdn.eternyx.eu/b5a3b2c5-4827-4101-9c59-1523defa22ad.png)

Switch the game mode with the mode icons in the top right of the card.

## Player actions

At the top of the card are **Message** (a private message to the player) and **Teleport**. The **⋯** menu holds more actions:

![The player's ⋯ menu with Heal and feed, Clear inventory, Kill, Kick, Ban, Make operator and Remove from whitelist](https://cdn.eternyx.eu/0f209ec8-478a-4d12-9906-22d098831edf.png)

> [!WARNING]
> **Clear inventory…**, **Kill…** and **Ban…** can't be undone with a single click. Items from a cleared inventory are gone for good unless you have a [backup](backups.md) from before. That's why these actions ask for confirmation first.

## Who can join

The **Who can join** button opens an overview of who has access to the server:

- **Only listed players can join**: turns the whitelist on or off
- **Whitelist**: players who may join while the whitelist is on
- **Operators**: players with operator rights
- **Bans**: banned players and banned IP addresses

To put a player on the whitelist, type their name and click **Add**. On **Operators** the button is **Make operator**, and **Bans** has **Ban a player** and **Ban an IP address**. You can also whitelist a player straight from the Players tab with **Add a player** › **Add to whitelist**.

![Who can join: the Only listed players can join switch (off), the Whitelist, Operators and Bans tabs, and a whitelist with four players](https://cdn.eternyx.eu/428f839d-9f35-42af-b0e1-b49d4e93820f.png)

> [!WARNING]
> Once you turn the whitelist on, players who aren't on it can't join anymore. Add yourself and your players before you switch it on.

## In the game

Players only notice what affects them: they get a message, their inventory, game mode or position changes, or the server kicks them. They can't tell that you're looking at them in the dashboard.

## FAQ

### Can I give a player back items they lost?

Yes. On the **Give items** tab, pick the item and the amount. The server has to be running and the player should be online.

### Can I look into the inventory of a player who isn't online?

Yes. You see it as it was the last time they were on the server.

### Do I need a plugin for this?

No. Player management works on a plain server as well as with plugins or mods.

### How do I make a player an operator?

On their card, choose **Make operator** in the **⋯** menu, or add them under **Who can join** › **Operators**. There's more about operators in [Give a player OP on a Minecraft server](../general-guides/how-to-give-a-player-op-on-a-minecraft-server.md).

### Why can't I see players' inventories?

You don't have the **See inventories** permission. Ask the server owner to give it to you.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/sprava-hracu) · [Slovenčina](https://eternyx.sk/wiki/funkcie/sprava-hracov) · [Deutsch](https://eternyx.de/wiki/funktionen/spielerverwaltung) · [Polski](https://eternyx.pl/wiki/funkcje/zarzadzanie-graczami) · [Magyar](https://eternyx.hu/wiki/funkciok/jatekoskezeles) · [Français](https://eternyx.fr/wiki/fonctionnalites/gestion-des-joueurs)
