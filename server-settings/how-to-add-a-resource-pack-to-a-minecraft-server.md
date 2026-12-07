# Add a resource pack to a Minecraft server

A resource pack sends players custom textures, sounds, or models on connect. The pack does not live on the server. Minecraft downloads the zip from a public URL.

The simplest path is to upload the zip to [MC-Packs](https://mc-packs.net/). The service hosts it for free and shows **Download URL** and **SHA-1 HASH** right away. Do not compute the hash yourself.

Do not host the zip on Eternyx. Keep it out of **File browser** and do not put it next to `server.jar`.

A datapack is different. You upload that into `world/datapacks`: [How to add a datapack to a Minecraft server](how-to-add-a-datapack-to-a-minecraft-server.md).

## Quick overview

1. Prepare a zip with `pack.mcmeta` and an `assets` folder.
2. Upload the zip to [mc-packs.net](https://mc-packs.net/).
3. Paste **Download URL** and **SHA-1 HASH** into `server.properties`.
4. Start the server.

## Prepare the pack

- one **.zip** file
- at the zip root a valid **pack.mcmeta**, next to the `assets` folder
- pack matches the server Minecraft version
- zip under 95 MB (MC-Packs limit)

## 1. Upload the zip to MC-Packs

Open [mc-packs.net](https://mc-packs.net/). Upload the zip. After upload the page shows **Download URL** and **SHA-1 HASH**. Leave it open. Those values go into `server.properties` as-is.

## 2. Stop the server

Open the server and click **Stop**. Change the pack lines only after that.

![Stop before editing resource-pack](https://cdn.eternyx.eu/67fdc1db-ea17-479d-ad3c-1ff019a4eb65.png)

## 3. Open server.properties

Go to the **File browser** tab. In the **root**, open `server.properties`.

![File browser root with server.properties](https://cdn.eternyx.eu/8f4065d1-9d06-43ce-87f5-046464543b77.png)

## 4. Paste Download URL and SHA-1 HASH

Find the pack lines and set the values from MC-Packs:

```properties
resource-pack=https://download.mc-packs.net/pack/TE-PACK.zip
resource-pack-sha1=valueFromMcPacks
require-resource-pack=true
```

- `resource-pack`: direct URL from MC-Packs (**Download URL**)
- `resource-pack-sha1`: **SHA-1 HASH** from MC-Packs. The client uses it to know it does not need to download again
- `require-resource-pack=true`: without the pack the player cannot join. If it should stay optional, leave `false`

Save the file.

![server.properties resource-pack lines](https://cdn.eternyx.eu/9e5f1312-189b-4808-ac55-d65b2186b359.png)

## 5. Start the server

Click **Start**. On the next connect the client loads the pack. In the Java client for that server, **Server Resource Packs** must be **Enabled** or **Prompt**.

![Start after setting resource pack](https://cdn.eternyx.eu/5e9efad9-7e1b-4724-90af-994b37dc7b55.png)

## Common problems

### The client does not load the pack

Wrong URL, a Discord/Drive link, or missing SHA-1. Use the **Download URL** from MC-Packs. Discord and Google Drive are bad hosts.

### The pack sits in File browser

The client will not download it from there. The `resource-pack` key must be a public URL.

### Is this the same as a datapack?

No. A resource pack is a URL. A datapack you upload into `world/datapacks`.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-pridat-resource-pack-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-pridat-resource-pack-na-minecraft-server) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/resource-pack-auf-einen-minecraft-server-legen) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/dodawanie-resource-packa-na-serwer-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/resource-pack-hozzaadasa-minecraft-szerverre) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-ajouter-un-resource-pack-sur-un-serveur-minecraft)
