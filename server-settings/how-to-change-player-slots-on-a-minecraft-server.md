# Change the player slot count on a Minecraft server

Player slots control how many players can join your Minecraft server at once. You set them in `server.properties`.

## Quick overview

1. Stop the server.
2. In **File browser**, open `server.properties`.
3. Set `max-players` to the number you want.
4. Save the file and click **Restart**.

## 1. Stop the server and open server.properties

In the panel, open the server and click **Stop**. Then open the **File browser** tab and open `server.properties` in the root.

## 2. Set max-players

Find the line `max-players=20` and change the number, for example:

```properties
max-players=50
```

Save the file. This works on Vanilla, Paper, Purpur, Spigot, and Fabric.

## 3. Restart the server

Return to **Console** and click **Restart**. A plain `reload` is not enough. Players who are already connected stay in the game.

## How many slots to set

Keep the slot count in line with server performance. Too high a limit on a weak machine lags everyone.

Rough guides:

- **Small friends server**: 5 to 20 slots
- **Medium public server**: 50 to 100 slots
- **Large public server**: 100 or more slots

Start lower and raise the number as load allows.

## Common problems

### The change did not apply

You need a full **Restart**. `reload` does not update `max-players`.

### The server shows a different slot count

On BungeeCord or Velocity, the proxy controls the visible slot count, not each backend. Look for `max_players` in the proxy `config.yml`.

### You want players above the limit

Players with OP or the `minecraft.maxplayers.bypass` permission can join over the limit. Set that permission in [LuckPerms](../plugins-mods-and-modpacks/luckperms.md).

## FAQ

### Is there a hard maximum?

Technically the number can be arbitrarily high. The practical limit is server performance.

### Does changing max-players affect performance?

The value alone does not. Performance depends on how many players are actually connected.

### Can I use different slot counts on BungeeCord?

Yes. Each backend can have its own `max-players`. The proxy still controls the overall connection limit.

### How do I lower slots without a restart?

You cannot with the stock setting. Standard `max-players` always needs a **Restart**.

### Does the multiplayer server list number change?

Yes. The "X/Y players" number on the server list follows `max-players`.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-zmenit-pocet-slotu-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-zmenit-pocet-slotov-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/slot-anzahl-auf-einem-minecraft-server-aendern) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/zmiana-liczby-slotow-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/slotok-szamanak-modositasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-changer-le-nombre-de-slots-sur-un-serveur-minecraft)
