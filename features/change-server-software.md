# Change server software

You can **move your server to another Minecraft version or server software in a few minutes**, without ordering a new server.
Paper, Purpur, Folia, Fabric, Forge, NeoForge, Vanilla, proxies and more are on offer, each in dozens of versions. Updating the version or switching between related forks keeps your world and plugins where they are, and a switch that would wipe the server walks you through a backup first.

![Settings › Software: CURRENTLY INSTALLED Cobblemon Official Modpack (Fabric) 1.8.3 with Fabric 0.20.1 · Minecraft 1.21.1, and the options Install a different fork and Reinstall modpack](https://cdn.eternyx.eu/791ce051-7d15-4bbb-9717-2c5dfe93049c.png)

## How it works

### What happens to my world and plugins?
It depends on where you're switching to:

| Change | What happens |
|---|---|
| another version of the same software (Paper 1.21 → 26.1) | only `server.jar` is replaced; your world, plugins and settings stay |
| another fork of the same kind (Paper → Purpur) | only `server.jar` is replaced; your files stay |
| another kind (plugins → mods, Fabric → Forge, anything → Vanilla or a proxy) | **the whole server is wiped**, world and every file included |

When you switch to another kind, the dashboard warns you beforehand and explains why, for example "Paper can't load Fabric mods."

### Does the server restart?
Yes. The server stops during the change and players are disconnected. The dashboard sets the right Java version for you.

### Who can use it?
The server owner and [subusers](subusers.md) with the **Change software and reinstall** permission.

## Current software

At the top you see what's installed on the server: the software, the Minecraft version and, for a modpack, its name and version (**View modpack**).

## Different software or version

Click **Install a different fork**, pick the software (grouped by kind: plugin servers, modded servers, proxies, …) and then its version in the **Version** field. **Stable versions only** hides test builds.

If you're staying with the same kind, just click **Change software**. The note under the button explains what happens. If you pick an older version than the one you're running, the note warns you that an older version can't open a world saved by a newer one.

![Purpur picked on a Paper server: version 26.3, the Change software button and a note that switching between forks of the same kind only downloads a new server.jar and keeps your files](https://cdn.eternyx.eu/7d029ea9-c822-4071-8afe-b435525fb709.png)

## Switching to another kind of software

When you pick software of another kind, the dashboard takes you through three steps: **Back up** the server (or **Continue without a backup**), check **What gets deleted**, and type the server's name in the **Confirm** step. Until then, you can back out with the **Keep …** button (for example **Keep Fabric**).

![On a Fabric server, Install a different fork opens and Paper is picked: Switching to Paper deletes every file on Modded appears, with the Keep Fabric button and the steps Back up Modded, What gets deleted and Confirm](https://cdn.eternyx.eu/73486e2e-6aaa-4227-b516-fd7b6a05eba4.gif)

> [!WARNING]
> Switching to another kind of software deletes your world and every file on the server. The only way to get them back is a backup, so don't skip the **Back up** step.

## Reinstalling

On a modpack server you'll find **Reinstall modpack**: it reinstalls the modpack you last set up. It replaces the modpack's folders (mods, configs, libraries) and keeps your world; mods you added to those folders yourself are lost. With regular software you get **Download server.jar again** instead, which replaces only the server file and leaves everything else alone. That's handy if the server stopped working after you changed something. Modpacks themselves are installed in the [Modpack installer](modpack-installer.md).

## FAQ

### Can I update my server to a new Minecraft version without losing my world?
Yes. Pick the same software in a newer version. Only `server.jar` is replaced and your world stays. Make a [backup](backups.md) before you update, though: older plugins or mods may not work with the new version, and a world opened in a newer version can't go back to an older one.

### Can I switch from Paper to Fabric and keep my world?
Not directly: switching to another kind wipes the whole server. Download your world from a backup first and upload it again in the [File browser](file-browser.md) after the switch.

### Can I use my own server.jar?
Yes. Upload it in the File browser. Upload a custom server.jar to a Minecraft server walks you through it.

### Why don't my plugins work after changing the version?
The plugin or mod has no build for the new Minecraft version. Update it in the [Plugin installer](plugin-installer.md) or [Mod installer](mod-installer.md), or go back to the version you had.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/zmena-softwaru) · [Slovenčina](https://eternyx.sk/wiki/funkcie/zmena-softveru) · [Deutsch](https://eternyx.de/wiki/funktionen/software-wechseln) · [Polski](https://eternyx.pl/wiki/funkcje/zmiana-oprogramowania) · [Magyar](https://eternyx.hu/wiki/funkciok/szoftvercsere) · [Français](https://eternyx.fr/wiki/fonctionnalites/changer-de-logiciel)
