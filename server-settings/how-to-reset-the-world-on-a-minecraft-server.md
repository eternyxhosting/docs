# How to reset the world on a Minecraft server

You reset the world by deleting its folder in the File browser. On the next start the server finds no world and generates a new one. Plugins, mods, settings, the whitelist and operators stay, because they live outside the world folder. Player inventories and positions are saved in the world, though, so everyone starts over at spawn with an empty inventory.

The whole reset takes a few minutes. If you want a flat world instead of a normal one, read [Set a flat world on a Minecraft server](how-to-set-a-flat-world-on-a-minecraft-server.md).

> [!CAUTION]
> A deleted world only comes back from a backup. Before you start, create a new backup in the **Backups** tab and wait until it is done.

## Reset the whole world

Do everything with the server stopped. A running server keeps saving the world and could create the deleted folder again.


1. In the **Console** tab, stop the server with **Stop** and wait until it is off.
2. Open the **File browser** tab.
3. Hover over the `world` folder, click the three dots on the right and choose **Delete**.
4. In the **Delete files** window, click **Delete**.
5. If there are also `world_nether` and `world_the_end` folders next to `world`, delete them the same way.
6. Start the server with **Start**.


![File browser with the menu of the world folder open and the Delete option highlighted](https://cdn.eternyx.eu/0a8bee36-1bbf-4d98-9e51-d55fc3b0e3d9.png "Delete the world folder from the menu behind the three dots.")

On start, the server generates a new world. Paper reports it in the console with the line `No existing world data, creating new world`.

## Same seed or a new one

The seed decides what the new world looks like. When the `level-seed` line in `server.properties` is empty, the new world gets a random seed and looks completely different. If you want the same map as at the beginning, just without the builds and changes players made, put the current world's seed there. The server only uses it when it creates a new world, so set it before you delete the folder.


1. In the **Console**, type `seed` and copy the number from the answer. More in [Find the world seed in Minecraft](../general-guides/how-to-find-the-world-seed-in-minecraft.md).
2. Stop the server.
3. In the **File browser**, open `server.properties`.
4. Paste the seed after the equals sign on the `level-seed=` line and click **Save** at the top right.
5. Delete the world folder and start the server as described above.


![The server.properties editor with the level-seed line highlighted and a seed filled in](https://cdn.eternyx.eu/73059bcc-3969-41cb-b621-8e19b0391d27.png "The server uses the seed from level-seed for the new world.")

For a new random world, leave `level-seed` empty. You can also put in a seed of your own, for example one you found online.

## Keep the old world

You don't have to delete the world. If you change the `level-name` line in `server.properties` to, say, `level-name=world2`, the server creates a new world in the `world2` folder on its next start. The original `world` folder stays on the server untouched, and you switch back to it by setting `level-name` to `world` again. The old world keeps using disk space, though.

## Reset only the Nether or the End

To reset the Nether or the End, delete only its own folder. The main world, inventories and the seed stay. The new dimension is generated from the same seed, so it has the same terrain as at the beginning.

Where the dimensions are depends on the Minecraft version. You can tell from the folders in the File browser:

| What you see on the server | Nether | End |
|---|---|---|
| a `dimensions` folder inside `world` (Minecraft 26.1 and newer) | `world/dimensions/minecraft/the_nether` | `world/dimensions/minecraft/the_end` |
| `world_nether` and `world_the_end` folders next to `world` (Paper up to 1.21) | `world_nether` | `world_the_end` |
| `DIM-1` and `DIM1` folders inside `world` (Vanilla and Fabric up to 1.21) | `world/DIM-1` | `world/DIM1` |

![File tree with the world/dimensions/minecraft folder and the the_nether and the_end folders highlighted](https://cdn.eternyx.eu/30a19e9e-3759-474f-9388-b0d2244a590a.png "From Minecraft 26.1, the Nether and the End sit inside the world folder.")


1. Stop the server.
2. In the **File browser**, delete the Nether or End folder from the table.
3. Start the server.


## What changing the software does to the world

Under **Settings** › **Software**, the world is only deleted when you switch to a different kind of software or install a modpack. The dashboard tells you beforehand in both cases.

| Action | What happens to the world |
|---|---|
| **Download server.jar again** | stays |
| **Install a different fork** with a newer version of the same software (for example Paper 1.21.11 → 26.3) | stays, Nether and End included |
| **Install a different fork** of the same kind (for example Paper → Purpur) | stays |
| **Install a different fork** of another kind (for example Purpur → Fabric) | the whole server is deleted, world included; the dashboard offers a backup first |
| installing a modpack in the **Modpacks** tab | the whole server is deleted, world included |
| **Reinstall modpack** | the dashboard warns first that it replaces the server's files, so back up the world before you confirm |

A world opened in a newer Minecraft version can't go back to an older one, so make a backup before an update too.

## FAQ

### I still have the old world after a restart.

Either the server was running when you deleted the folder, or you deleted a different folder from the one it uses. Check the `level-name` line in `server.properties`: the world folder has the same name. Stop the server, delete that folder and start the server.

### Do players lose their OP or their place on the whitelist?

No. Operators, the whitelist and bans are in files outside the world folder, and the reset doesn't touch them. Players only lose their items, position and progress in the world.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-resetovat-svet-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-resetovat-svet-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/minecraft-welt-auf-einem-server-zuruecksetzen) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/resetowanie-swiata-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/vilag-resetelese-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-reinitialiser-le-monde-d-un-serveur-minecraft)
