# Set a flat world on a Minecraft server

You enable a flat world in `server.properties`. The change only applies to a newly created world. If the world folder already exists, the server loads it and ignores `level-type`.

## 1. Stop the server

Open the server and click **Stop**. Change `server.properties` and the world folder only after that.

![Stop before editing flat world settings](https://cdn.eternyx.eu/67fdc1db-ea17-479d-ad3c-1ff019a4eb65.png)

## 2. Open server.properties

Go to the **File browser** tab. In the **root**, open `server.properties`.

![File browser root with server.properties](https://cdn.eternyx.eu/8f4065d1-9d06-43ce-87f5-046464543b77.png)

## 3. Set level-type to flat

Find the `level-type` line and set:

```properties
level-type=flat
```

Save the file.

On the next start the server makes the default flat: bedrock, three dirt layers, and a grass layer.

![server.properties level-type flat](https://cdn.eternyx.eu/1a055b40-7e70-4cff-a56f-cdd36c060384.png)

## 4. Rename or delete the old world folder

In the **root** you will find the world folder. By default it is `world` (same as `level-name` in `server.properties`).

As long as `world` exists, the server loads the old map. Then `level-type=flat` does nothing.

Rename the folder to something like `world_backup` if you want to keep the old world. Or delete it.

Deleting wipes the whole map. You can restore only from a backup or the renamed folder.

![World folder in File browser](https://cdn.eternyx.eu/425c34b7-1caf-4679-b712-30cdb3ab8311.png)

## 5. Start the server

Click **Start**. The new flat world is created automatically.

![Start after setting flat world](https://cdn.eternyx.eu/5e9efad9-7e1b-4724-90af-994b37dc7b55.png)

## Custom layers

You set layers with `generator-settings`. The value is a single-line JSON, with no extra quotes around the whole value.

```properties
generator-settings={"layers":[{"block":"minecraft:bedrock","height":1},{"block":"minecraft:dirt","height":2},{"block":"minecraft:grass_block","height":1}],"biome":"minecraft:plains"}
```

Without structures:

```properties
generate-structures=false
```

For an empty world with no ground at all, only a platform under the spawn, see [How to make a void world on a Minecraft server](how-to-make-a-void-world-on-a-minecraft-server.md).

## Common problems

### After setting flat the old world loads

The `world` folder is still there. Rename or delete it, then start again.

### generator-settings does not work

Multi-line JSON or extra quotes. It must be one line, and after saving you need a new world (no old folder).

### I deleted the world by mistake

Restore from a backup. You can rename `world_backup` back to `world` if you abandon flat.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-nastavit-flat-svet-pres-server-properties) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-nastavit-flat-svet-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/flat-welt-auf-einem-minecraft-server-einrichten) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/ustawianie-plaskiego-swiata-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/flat-vilag-beallitasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-definir-un-monde-plat-sur-un-serveur-minecraft)
