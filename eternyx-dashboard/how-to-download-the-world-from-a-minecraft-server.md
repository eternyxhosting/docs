# How to download the world from a Minecraft server

On the server, the world lives in the `world` folder in the root directory. You download it as a ZIP from the File browser, or you download a whole backup of the server.

## Download the world from the File browser

The File browser downloads files, so put the `world` folder into a ZIP first.

> [!TIP]
> For a complete copy, stop the server first in the **Console** tab with **Stop**. A running server saves the world as it goes, so the ZIP might miss the latest changes.


1. Open the **File browser**.
2. Click the three dots on the right of the `world` folder and choose **Archive**.
3. Leave the format on **zip** and click **Archive**.


![The Archive files window with Archive "world"?, the zip format selected and the Archive button](https://cdn.eternyx.eu/681b25d5-7d4c-48e1-8b74-57861c3ed508.png "A ZIP opens on any computer without extra software.")

A file starting with `archive-`, with the date and the `.zip` extension, appears next to the folder. Click its three dots and choose **Download**.

![The three-dot menu of the file archive-2026-11-29T135056Z.zip with Download highlighted](https://cdn.eternyx.eu/4c7bf797-8e40-4a4d-832b-6de64af43eb4.png "You download the finished ZIP like any other file.")

The ZIP holds the whole `world` folder, Nether and End included. On servers running Paper or Spigot in older versions, for example 1.21, the Nether and the End are in their own `world_nether` and `world_the_end` folders. Archive and download them the same way.

Once the download is done, delete the ZIP on the server (three dots › **Delete**), it only takes up disk space.

You can also download a big world over SFTP, for example with FileZilla: drag the `world` folder from the right side to the left. How to connect is explained in the guide "How to connect to a Minecraft server over SFTP".

## Download a backup

In the **Backups** tab, **Download** gets a whole backup of the server as one ZIP. Inside it, the world is in the `server/world` folder.

## Open the world in singleplayer


1. Unzip the downloaded ZIP.
2. On Windows, click File Explorer's address bar, type `%APPDATA%\.minecraft\saves` and press Enter. Drag the `world` folder from the unzipped ZIP into the `saves` folder that opens. If there's already a `world` folder there, rename the new one first, for example after your server. On macOS, `saves` is in `~/Library/Application Support/minecraft/saves`. In Finder, open it with Shift+Cmd+G.
3. Start Minecraft and open **Singleplayer**. The world is in the list under its name.


![Windows File Explorer: the path to the saves folder is typed into the address bar, Enter opens the folder, and the world folder from the unzipped ZIP is dragged into it](https://cdn.eternyx.eu/35eff385-dceb-4e71-a3a6-ced104a344f5.gif "Type the path into the address bar, then drag the world folder into saves.")

The game needs the same Minecraft version as the server, or a newer one.

You can upload the world to a server again, another one too. See the guide [How to upload your own world to a Minecraft server](how-to-upload-your-own-world-to-a-minecraft-server.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/eternyx-dashboard/jak-stahnout-svet-z-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/eternyx-dashboard/ako-stiahnut-svet-z-minecraft-servera) · [Deutsch](https://eternyx.de/wiki/eternyx-dashboard/welt-von-einem-minecraft-server-herunterladen) · [Polski](https://eternyx.pl/wiki/eternyx-dashboard/pobieranie-swiata-z-serwera-minecraft) · [Magyar](https://eternyx.hu/wiki/eternyx-dashboard/vilag-letoltese-minecraft-szerverrol) · [Français](https://eternyx.fr/wiki/eternyx-dashboard/comment-telecharger-le-monde-d-un-serveur-minecraft)
