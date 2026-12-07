# Enable warez / offline mode on a Minecraft server

Opening a server for offline (warez) players has practical reasons. You often test on offline accounts, or friends without a purchased Minecraft want to play. Here you enable offline mode and protect accounts with the AuthMe login plugin.

## Quick overview

1. Click **Stop**.
2. In `server.properties` set `online-mode=false`.
3. Click **Start**. A plain reload is not enough.
4. Install AuthMe on the **Plugins** tab.

For an offline account to join, the server must be in **offline mode**. Mojang then does not check accounts. An account without a purchased licence is enough.

## 1. Stop the server

Open the server and click **Stop**. Change `server.properties` only after that.

![Stop before editing online-mode](https://cdn.eternyx.eu/67fdc1db-ea17-479d-ad3c-1ff019a4eb65.png)

## 2. Open server.properties

Go to the **File browser** tab. In the **root**, open `server.properties`.

![File browser root with server.properties](https://cdn.eternyx.eu/8f4065d1-9d06-43ce-87f5-046464543b77.png)

## 3. Set online-mode=false

Find the `online-mode` line and set:

```properties
online-mode=false
```

Save the file. A screenshot may still show `online-mode=true`. That is the starting point. You type `false`.

![server.properties online-mode editor](https://cdn.eternyx.eu/806ad75f-cf41-44a3-bd68-8161205ad720.png)

## 4. Start the server

Click **Start**. The `online-mode` change applies only after a full start. Reload is not enough.

![Start after setting online-mode false](https://cdn.eternyx.eu/5e9efad9-7e1b-4724-90af-994b37dc7b55.png)

After start, offline accounts can join too.

## Why AuthMe is required

In offline mode Mojang does not check accounts. Anyone can connect under any name, even your admin name. Without a login plugin, rights and the world are open. **Do not run an offline server without an auth plugin.**

The fix is your own login with `/register` and `/login`. The player binds to a password, not a Mojang account.

Vanilla will not run that plugin. AuthMe is a plugin. Your server software must support plugins (Paper, Purpur, Spigot). On Fabric and Forge you need a login mod instead.

### Which fork do you have?

- **Vanilla:** Software must support plugins. Change the fork first: How to change the Minecraft server type in Eternyx Dashboard. Then return to the Paper section.
- **Paper / Purpur:** continue with the Paper section
- **Fabric / Forge** (modded server): continue with the Fabric / Forge section

## 5. Install AuthMe on Paper

Open the **Plugins** tab. In **Search plugins…**, type AuthMeReloaded. Enable **Modrinth** and **Hangar**. Pick the AuthMeReloaded card, not AuthMeVelocity. Click **Add to cart**.

![AuthMeReloaded search on Plugins](https://cdn.eternyx.eu/806445c7-4197-40a7-a953-30581dd9cbe5.png)

In the dialog leave the server version and confirm.

![AuthMe install confirmation dialog](https://cdn.eternyx.eu/806445c7-4197-40a7-a953-30581dd9cbe5.png)

AuthMe loads only on start. Click **Restart**. A plain `/reload` is not enough.

If the installer does not work, take the file from Modrinth or Hangar. Open **File browser**, the `plugins` folder, then **Upload**. The `.jar` belongs in `plugins/`, not in the root.

## 6. Fabric / Forge: Simple Login

1. Click **Stop**.
2. Download the [Simple Login](https://modrinth.com/plugin/simple-login) mod from Modrinth.
3. The file belongs in the `mods` folder.
4. Click **Start**.

## Using the auth system

On first connect, register:

```
/register <password> <password>
```

On later joins:

```
/login <password>
```

Skins on warez: [How to get skins on a warez Minecraft server with SkinsRestorer](../plugins-mods-and-modpacks/how-to-get-skins-on-a-warez-minecraft-server-with-skinsrestorer.md).

Proxy (`online-mode` on Velocity) is a different story: [How to set up a Velocity proxy on a Minecraft server](how-to-set-up-velocity-proxy-on-a-minecraft-server.md).

## Common problems

### After online-mode false an offline account still cannot join

Missing a full **Start**, or the file did not save. Check the `online-mode=false` line, then start again.

### Someone joined under my admin name

Without AuthMe that is expected risk. Install AuthMe and set a strong password.

### On Vanilla there is no plugins folder

Switch to Paper with the change-type guide, then install AuthMe.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-zapnout-warez-offline-rezim-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-zapnut-warez-offline-rezim-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/warez-bzw-offline-modus-auf-einem-minecraft-server-aktivieren) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/wlaczanie-trybu-warez-offline-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/warez-offline-mod-bekapcsolasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-activer-le-mode-warez-offline-sur-un-serveur-minecraft)
