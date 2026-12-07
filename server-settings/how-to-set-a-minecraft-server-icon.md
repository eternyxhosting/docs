# Set a Minecraft server icon (server-icon.png)

The Java server icon is the file `server-icon.png` in the root, next to `server.properties`. The client shows it on the multiplayer list. It does not appear in-game, at spawn, or in the MOTD. There is no icon key in `server.properties`.

The file must be PNG, exactly 64×64 pixels, named exactly `server-icon.png`. The official Java client rejects another size and draws no icon.

## Quick overview

1. Prepare a 64×64 PNG named `server-icon.png`.
2. In **File browser**, upload it to the root next to `server.properties`.
3. Click **Restart**. `reload` does not reload the icon.

## 1. Prepare the file

Save the image as PNG. Transparency is fine. Name it `server-icon.png`. A dot or underscore instead of the hyphen will not work. JPG, WebP, or a JPG with a `.png` extension will not pass.

If you do not have 64×64, use a server icon converter that outputs PNG 64×64.

## 2. Upload to the root

Open the **File browser** tab. Stay in the **root**. Click **Upload** and pick `server-icon.png`. The file must land next to `server.properties`, `eula.txt`, and `world/`. It does not belong in `plugins/` or `world/`.

![Upload server-icon.png in File browser](https://cdn.eternyx.eu/b12854ac-0318-42a8-a10b-b470ab6c7ab0.png)

## 3. Restart the server

The icon is read on start. Click **Restart**. `reload` will not reload it.

![Restart after uploading server icon](https://cdn.eternyx.eu/45f3a9b1-173a-440d-a1f1-d0d879d6781e.png)

After start you will see the icon on the Java multiplayer list. Some server-list sites also fetch it. Do not look for it in-game; the client does not draw it there. If the client caches, remove the server from the list and add it again.

## Common problems

### I have JPG or WebP

Save as PNG. Renaming the extension alone is not enough.

### The file is not 64×64

The official Java client ignores it. Convert, upload again, then **Restart**.

### The name is servericon.png, icon.png, or favicon.png

The name must be exactly `server-icon.png`. Rename it in **File browser**.

### It is in plugins or world

Move it to the root next to `server.properties`, then **Restart**.

### Nothing changed after upload

You skipped **Restart**. `reload` does not load the icon. Do not look for an `icon` or `favicon` key in `server.properties`.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-nastavit-ikonu-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-nastavit-ikonu-minecraft-servera) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/symbol-eines-minecraft-servers-setzen) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/ustawianie-ikony-serwera-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/minecraft-szerver-ikonjanak-beallitasa) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-definir-l-icone-d-un-serveur-minecraft)
