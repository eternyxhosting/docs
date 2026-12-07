# Get skins on a warez Minecraft server with SkinsRestorer

On a warez server Mojang does not check accounts. The official account skin does not load, so players look like Steve or Alex. SkinsRestorer fetches a skin by username (or URL) even in offline mode.

The plugin matters when `online-mode=false`. Enable warez mode first: [How to enable warez / offline mode on a Minecraft server](../server-settings/how-to-enable-warez-offline-mode-on-a-minecraft-server.md). Then install SkinsRestorer.

Your server software must support plugins (Paper, Purpur, Spigot). On Vanilla, SkinsRestorer will not start.

## Quick overview

1. Open the **Plugins** tab and search for SkinsRestorer.
2. Click **Add to cart** for the SkinsRestorer card.
3. Click **Restart**. A plain `reload` will not load it.
4. In game type `/skin Notch` or `/skin set <name>`.

## 1. Search SkinsRestorer on Plugins

Open the server and the **Plugins** tab. In **Search plugins…**, type SkinsRestorer. Leave **Modrinth** and **Hangar** on. Pick the SkinsRestorer card from SRTeam, not a fork. Click **Add to cart**.

![SkinsRestorer search on the Plugins tab](https://cdn.eternyx.eu/e0daa601-2247-4224-ad0b-8e88e8d6b98c.png)

On Vanilla, switch to Paper first: How to change the Minecraft server type in Eternyx Dashboard.

For a manual upload, take it from [Modrinth](https://modrinth.com/plugin/skinsrestorer). Open **File browser**, the `plugins` folder, then **Upload**.

## 2. Confirm in the dialog

After **Add to cart**, confirm the dialog if the panel shows one. The installed file should be `SkinsRestorer.jar`.

![SkinsRestorer Add to cart confirmation dialog](https://cdn.eternyx.eu/e0daa601-2247-4224-ad0b-8e88e8d6b98c.png)

## 3. Restart the server

SkinsRestorer loads on start. Click **Restart**. The first start creates `plugins/SkinsRestorer/`.

![Restart after installing SkinsRestorer](https://cdn.eternyx.eu/45f3a9b1-173a-440d-a1f1-d0d879d6781e.png)

## 4. Set a skin

In game (or on **Console** without a slash):

```
/skin Notch
```

The player gets the official Notch account skin. Any existing Mojang username works the same way.

Custom skin from a PNG URL:

```
/skin url "https://i.imgur.com/example.png"
```

The URL must point straight at a `.png` file and be publicly reachable. Keep it in quotes.

Open the UI with `/skins`.

Players need `skinsrestorer.player`, staff need `skinsrestorer.admin`. In LuckPerms:

```
/lp group default permission set skinsrestorer.player true
```

## Common problems

### Players still see Steve

The server still has `online-mode=true`, or you skipped **Restart** after install. Follow the warez guide and restart. `reload` is not enough.

### /skin does nothing

Software must support plugins. On **Console** type `plugins`. SkinsRestorer must be green. Red or missing means it did not load. Read `logs/latest.log`.

### Only I see the new skin

Others must be on the same version as the server. After `/skin`, wait a few seconds. If nothing changes, try `/skin update`.

### I only want a skin from a URL, not a username

Use `/skin url` from step 4. The file must be PNG. SkinsRestorer does not load ZIP or `.mcpack`.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/pluginy-mody-a-modpacky/jak-ziskat-skin-na-warez-minecraft-serveru-pomoci-skinsrestoreru) · [Slovenčina](https://eternyx.sk/wiki/pluginy-mody-a-modpacky/ako-ziskat-skin-na-warez-minecraft-serveri-pomocou-skinsrestorer) · [Deutsch](https://eternyx.de/wiki/plugins-mods-und-modpacks/skin-auf-einem-warez-minecraft-server-mit-skinsrestorer-setzen) · [Polski](https://eternyx.pl/wiki/pluginy-mody-i-modpacki/ustawianie-skina-na-warez-serwerze-minecraft-ze-skinsrestorer) · [Magyar](https://eternyx.hu/wiki/pluginok-modok-es-modpackek/skin-beallitasa-warez-minecraft-szerveren-skinsrestorerrel) · [Français](https://eternyx.fr/wiki/plugins-mods-et-modpacks/comment-obtenir-des-skins-sur-un-serveur-minecraft-warez-avec-skinsrestorer)
