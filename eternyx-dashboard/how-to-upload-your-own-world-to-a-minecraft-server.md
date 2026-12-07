# How to upload your own world to a Minecraft server

A singleplayer world or a world from another host moves to the server as one folder. You upload it to the server's root directory and name it `world`. On the next start the server loads it instead of its own world.

## Minecraft version

The server has to run the same Minecraft version as the world, or a newer one. The server converts an older world on its first start. A world from a newer version won't load and the server crashes, see [Minecraft server crashes due to an incompatible world](../server-errors-and-how-to-fix-them/minecraft-server-crashes-due-to-incompatible-world.md).

You'll find the version of your singleplayer world in the game under **Singleplayer**, on the third line below the world's name. You change the server's version under **Settings** › **Software**.

![Minecraft's Select World list with the world Kingdom, below it Kingdom (11/29/26, 1:18 PM) and Survival Mode, Commands, Version: 26.3](https://cdn.eternyx.eu/3cac8c61-6cd2-4f36-8a63-e68450dee785.png "The second line is the world's folder name, the third is the Minecraft version.")

## Where to find your singleplayer world

Each world is its own folder inside the `saves` folder of your game:

- **Windows:** `%APPDATA%\.minecraft\saves`. Paste the path into File Explorer's address bar and press Enter.
- **macOS:** `~/Library/Application Support/minecraft/saves`. In Finder, open it with Shift+Cmd+G.

The folder can have a different name than the world in the game. You see the folder name in the world list on the second line, before the date.

It's easier to open the folder straight from the game, and that works in any launcher. Under **Singleplayer**, select the world, click **Edit** and then **Open World Folder**.

![The Edit World screen with the buttons Reset Icon, Open World Folder, Make Backup, Open Backups Folder and Optimize World](https://cdn.eternyx.eu/ad5d7988-4c6f-4743-b424-0906e2f6a549.png "The Edit World screen opens the world folder, and Make Backup turns the world into a ZIP.")

## Upload the world in the File browser

Upload the world as a single ZIP. The game makes it for you: on the **Edit World** screen, click **Make Backup**. The game saves the ZIP, for example `2026-11-29_13-21-25_Kingdom.zip`, to the `backups` folder next to the `saves` folder. **Open Backups Folder** opens it.

> [!WARNING]
> Stop the server before you upload. It only loads the world when it starts, and a running server would keep saving to the `world` folder.


1. In the **Console** tab, click **Stop** and wait until the server is off.
2. Open the **File browser** and stay in the **Root directory**.
3. Click **Upload** › **Upload files** and pick the ZIP with your world.


![The File browser with the Upload menu open, Upload files highlighted](https://cdn.eternyx.eu/128b0772-d3c7-46c3-88a7-0c1817dcdd30.png "Upload the ZIP to the root directory, where the current world folder is too.")

Once the ZIP shows up in the list, extract it. Click the three dots on the right of the ZIP, choose **Extract** and confirm with **Extract**. A folder with your world appears next to the ZIP, for example `Kingdom`.

![The three-dot menu of the file 2026-11-29_13-21-25_Kingdom.zip with Extract highlighted](https://cdn.eternyx.eu/165e65d1-dde6-4e71-8597-bd3418fe363f.png "Extract is in the three-dot menu of the uploaded ZIP.")

Now swap the folders and start the server:


1. Click the three dots next to the `world` folder, choose **Rename** and type `world_old`.
2. Rename the extracted folder, for example `Kingdom`, to `world` the same way.
3. In the **Console** tab, click **Start**.


Keep the old world `world_old` until you've tried the new one, then you can delete it. Delete the uploaded ZIP too (three dots › **Delete**), it only takes up space on the server's disk.

## Big world: upload over SFTP

A big world is better uploaded over SFTP, for example with FileZilla. The program uploads the whole folder at once, no ZIP needed. How to connect is explained in the guide "How to connect to a Minecraft server over SFTP".

Stop the server first. Drag the world folder into the server's root directory, next to `server.properties`. Then rename it to `world` as in the previous section and start the server.

## What the world folder should look like

The server loads the `world` folder in the root directory. Directly inside it there must be the file `level.dat` and folders like `data`, `dimensions` and `players`.

![Contents of the world folder in the File browser: folders data, datapacks, dimensions, players and the files icon.png, level.dat, level.dat_old and session.lock](https://cdn.eternyx.eu/2ff234ae-7b03-4c30-ba34-855bbd7212c4.png "This is what the world folder looks like inside. The Nether and the End are in the dimensions folder.")

In Minecraft 26.3 the Nether and the End are inside the world, in the `dimensions` folder. That's the case on vanilla and on Paper, so you upload just one folder.

A common mistake is a folder inside a folder, for example `world/Kingdom/level.dat`. The server then doesn't find `level.dat` and creates a new world next to it. Stop the server, move your world up one level (three dots › **Move**) and delete the other folders in `world`.

## Moving from another host


1. At your old host, stop the server and download the `world` folder. If there are also `world_nether` and `world_the_end` folders, download them as well.
2. Here, set the same software and the same or a newer Minecraft version under **Settings** › **Software**.
3. Stop the server and upload all the downloaded folders to the root directory. Rename or delete the current `world` folder first.
4. In the **Console** tab, click **Start**.


Servers running Paper or Spigot in older versions, for example 1.21, have `world_nether` and `world_the_end` folders. Paper 26.3 converts them into the `world` folder on its first start. The console shows **World storage migration is required during startup** and the server waits 30 seconds before it carries on. That's normal, the start just takes longer. After the conversion the `world_nether` and `world_the_end` folders are gone.

## How to tell it worked

After the start the console shows `Preparing level "world"` and then `Done`. Join the server: you appear where you last stood in the world, with your builds around you. If you appear somewhere completely new, the server didn't find your world and created a new one. Check the name and the contents of the `world` folder.

## FAQ

### Do I keep my inventory and position?

Yes, if you join the server with the same account you played the world with. The game saves your character per account in the `players` folder inside the world.

### How big can my world be?

As big as fits on the server's disk. When you upload a ZIP, there has to be room for the ZIP and the extracted world, so delete the ZIP afterwards.

### Do I have to rename the folder to world?

No. The server loads the folder named on the `level-name` line of the `server.properties` file. With the server stopped, open it under **Settings** › **Game settings** with **Open server.properties**, change `level-name=world` to, for example, `level-name=Kingdom`, save the file and start the server.

### How do I get the world back onto my computer?

See the guide [How to download the world from a Minecraft server](how-to-download-the-world-from-a-minecraft-server.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/eternyx-dashboard/jak-nahrat-vlastni-svet-na-minecraft-server) · [Slovenčina](https://eternyx.sk/wiki/eternyx-dashboard/ako-nahrat-vlastny-svet-na-minecraft-server) · [Deutsch](https://eternyx.de/wiki/eternyx-dashboard/eigene-welt-auf-einen-minecraft-server-hochladen) · [Polski](https://eternyx.pl/wiki/eternyx-dashboard/wgrywanie-wlasnego-swiata-na-serwer-minecraft) · [Magyar](https://eternyx.hu/wiki/eternyx-dashboard/sajat-vilag-feltoltese-minecraft-szerverre) · [Français](https://eternyx.fr/wiki/eternyx-dashboard/comment-importer-ton-propre-monde-sur-un-serveur-minecraft)
