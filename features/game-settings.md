# Game settings

Game settings **let you change your server's most-used options with switches and sliders**, without editing `server.properties` by hand.
For view distance and player slots you see right away how much your plan can handle, you type the MOTD straight into a preview of the server list, colors and all, and any picture can become your server icon.

![Game settings for the Skyblock server: the Performance card (View distance, Simulation distance, Max players), Gameplay (Difficulty, Default game mode, World type, PvP, Allow flight) and Access (Whitelist, Online mode)](https://cdn.eternyx.eu/3f421479-24cd-4353-af18-5109495e7617.png)

> [!NOTE]
> Game settings are only available on Minecraft servers. You'll find them under **Settings** › **Game settings**.

## How it works

### When do changes take effect?
The server reads its settings when it starts. **Save** writes your changes and they apply at the next restart; **Save and restart** restarts the server right away. **Discard** throws away the changes you haven't saved. Difficulty is the exception: on a running server it applies the moment you save. When the server is off, there's no **Save and restart**, and everything applies the next time it starts.

### What happens to players?
Saving on its own doesn't affect them. **Save and restart** restarts the server, so players are disconnected for about 40 seconds.

### What if I don't have a server.properties yet?
The server creates the file the first time it starts. If you save your settings before then, the dashboard creates it for you.

### Who can use it?
The server owner and [subusers](subusers.md) with the **Game settings** permission.

## Performance

You set **View distance** (`view-distance`) and **Simulation distance** (`simulation-distance`) with sliders. Each one shows how much load it puts on the server and how many chunks that means per player. If the value is too high for your plan, the dashboard warns you, and the **Use …** button sets the recommended value.

![The Performance card: View distance and Simulation distance at 10 chunks, rated Heavy, each with Use 6, and below them Max players at 20 with a hint on how many players the plan handles comfortably](https://cdn.eternyx.eu/405f49a2-3030-4bc2-bbc7-1efee1d57aa2.png)

Next to **Max players** (`max-players`) you see how many players your plan handles comfortably.

> [!TIP]
> A view distance that's too high is the most common cause of lag and players getting disconnected. If your server stutters, lower the view distance first.

## Gameplay

- **Difficulty** (`difficulty`): Peaceful, Easy, Normal, Hard
- **Default game mode** (`gamemode`): Survival, Creative, Adventure
- **World type** (`level-type`): Normal, Flat, Large biomes, Amplified. It only applies when a new world is generated; your current world stays as it is.
- **PvP** (`pvp`): lets players damage each other
- **Allow flight** (`allow-flight`): turn it on if the server kicks players who use jetpacks or flying mods

## Access

- **Whitelist** (`white-list`): only players on the list can join. You manage the list in [Player management](player-management.md) or with the `/whitelist` command in the console.
- **Online mode** (`online-mode`): verifies players' accounts with Mojang.

> [!WARNING]
> Keep online mode on unless you run a proxy (Velocity, BungeeCord). Without it, anyone can join under someone else's name, even as an operator. When and how to turn it off is covered in [Enable warez / offline mode on a Minecraft server](../server-settings/how-to-enable-warez-offline-mode-on-a-minecraft-server.md).

## Message of the day and server icon

The **Message of the day** (`motd`) is the text under your server's name in the game's server list. Click the preview and type; the text looks exactly the way players will see it. Select some text to color or format it (bold, italic, underline, strikethrough) with the buttons under the preview or with Ctrl+B / I / U. Enter starts a second line.

![Skyblock 26.1 - Season 2 is typed into the MOTD preview, selected, colored gold and made bold, and a bar with 1 unsaved change and the buttons Discard, Save and Save and restart appears at the bottom](https://cdn.eternyx.eu/a3c87f90-2d90-41a7-8d59-645fc6779fdd.gif)

The **Server icon** (`server-icon.png`) appears next to your server in the list. Click **Choose image** and upload any picture; you can drag and zoom it, and the dashboard crops it to 64 × 64 for you.

## Other settings

For anything not listed here (the seed, the RCON port and so on), edit the `server.properties` file. The **Open server.properties** button in the top right opens it in the [file editor](file-browser.md#file-editor).

## In the game

Players see the new MOTD and icon in their server list once the server restarts. A new difficulty applies to everyone as soon as you save it on a running server; PvP and the other gameplay options apply after a restart.

## FAQ

### Can I change the number of player slots?
Yes, with **Max players**. Next to the field you see how many players your plan handles comfortably. You can set more slots than that, but the server may lag. See [Change the player slot count on a Minecraft server](../server-settings/how-to-change-player-slots-on-a-minecraft-server.md) for more.

### Can I use colors in the MOTD?
Yes. Select the text and pick a color under the preview, or type color codes with `§` (the **§** button shows them).

### Why didn't my change take effect?
The server hasn't loaded it yet. Restart it, or use **Save and restart** next time.

### Why does it warn me that the view distance is too heavy for my plan?
At that view distance the server has to keep a lot of chunks in memory for every player. Click **Use …** for the recommended value, or move to a [bigger plan](server-list.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/herni-nastaveni) · [Slovenčina](https://eternyx.sk/wiki/funkcie/herne-nastavenia) · [Deutsch](https://eternyx.de/wiki/funktionen/spieleinstellungen) · [Polski](https://eternyx.pl/wiki/funkcje/ustawienia-gry) · [Magyar](https://eternyx.hu/wiki/funkciok/jatekbeallitasok) · [Français](https://eternyx.fr/wiki/fonctionnalites/parametres-du-jeu)
