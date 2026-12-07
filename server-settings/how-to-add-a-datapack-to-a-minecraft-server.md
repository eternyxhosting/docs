# Add a datapack to a Minecraft server

A datapack is game data, not a plugin. It lives in the world folder, not next to the jar. Vanilla and Paper read it the same way. Do not put it in `plugins/`; the server will not load it there.

On Vanilla a datapack works. A plugin does not. If you need plugins, change software: How to change the Minecraft server type in Eternyx Dashboard.

## Quick overview

1. In `server.properties` check `level-name`. The default Paper world is the `world/` folder.
2. Open **File browser** and the `world/datapacks` folder.
3. Click **Upload** and pick the zip. `pack.mcmeta` must be at the zip root, not in a nested folder.
4. Click **Restart**. Upload alone does not reload the folder.
5. On the **Console** tab type `datapack list`.

## 1. Check the world name

Open `server.properties` in the server root. Find `level-name`. If the value is `world`, the datapack belongs in `world/datapacks/`. If you renamed the world, the path changes. Do not use `world_nether/` or `world_the_end/` for this.

## 2. Open world/datapacks

Open the server and the **File browser** tab. Click the `world` folder, then `datapacks`. If `datapacks` is missing, you are in the wrong directory or the world does not exist yet. Create a folder with exactly that name.

![world/datapacks folder in File browser](https://cdn.eternyx.eu/28748c49-f4c5-4e66-bb85-41ccc5bc79cb.png)

## 3. Upload the zip

Click **Upload**. Upload a `.zip` file, not an unpacked folder. The web file manager does not always rebuild a folder tree from disk reliably.

![Upload datapack zip](https://cdn.eternyx.eu/b12854ac-0318-42a8-a10b-b470ab6c7ab0.png)

At the zip root there must be `pack.mcmeta`. Wrong: `MyPack/MyPack/pack.mcmeta`. After upload, `datapack list` shows a name like `file/name.zip`. Use quotes if the name has a space.

For Minecraft 1.21.11, `pack.mcmeta` should look like this:

```json
{
  "pack": {
    "description": "Test datapack",
    "min_format": [94, 1],
    "max_format": [94, 1]
  }
}
```

`pack_format` is an integer. The value 94.1 does not belong there. An old `pack_format` 48 from 1.21.0 will not pass on 1.21.11.

You can take a small ready pack from [Vanilla Tweaks](https://vanillatweaks.net/picker/datapacks/). Pick version and tweaks yourself. Do not drop a random zip from a forum or Discord here. Vanilla Tweaks forbids redistributing their packs unchanged, so we do not rehost them on the wiki.

## 4. Restart the server

After upload click **Restart**. `datapack list` right after upload will not see the new file. Console `reload` loads the folder, but not worldgen or experimental registries. On a public server choose **Restart**.

![Restart after uploading datapack](https://cdn.eternyx.eu/45f3a9b1-173a-440d-a1f1-d0d879d6781e.png)

A worldgen pack after restart only changes newly generated chunks. Old pieces of the world stay.

## 5. Check in Console

Open the **Console** tab. Type commands in **Type a command and press Enter…**, without a leading slash.

```
datapack list
```

Expected: `[vanilla]` and `[file/name.zip]`. Enable and disable:

```
datapack enable "file/minimal-1.21.11.zip"
datapack disable "file/minimal-1.21.11.zip"
```

In game as OP, the same with a slash.

## Common problems

### datapack list does not show the new zip

Missing **Restart** or `reload`. Upload alone does not rescan the folder.

### The server ignores the pack

`pack.mcmeta` is not at the zip root, or `min_format` / `max_format` do not match. A zip with an `assets/` folder is a resource pack, not a datapack.

### I uploaded into plugins

It does not belong there. Move the zip to `world/datapacks/`, then **Restart**.

### Worldgen is not visible in the old world

Only new chunks change. A restart on already generated terrain is not enough.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-pridat-datapack-na-minecraft-server) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-pridat-datapack-na-minecraft-server) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/datapack-auf-einen-minecraft-server-legen) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/dodawanie-datapacka-na-serwer-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/datapack-hozzaadasa-minecraft-szerverre) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-ajouter-un-datapack-sur-un-serveur-minecraft)
