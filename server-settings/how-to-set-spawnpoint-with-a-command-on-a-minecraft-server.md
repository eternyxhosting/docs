# Set spawnpoint with a command on a Minecraft server

Spawnpoint is where a player appears the first time and after death if they have no bed. You set the world spawn with `/setworldspawn`. A personal player spawn uses `/spawnpoint`.

You do these steps on the **Console** tab. You do not need to join the game. Console has operator rights. In chat you need [OP](../general-guides/how-to-give-a-player-op-on-a-minecraft-server.md) for the same commands.

This is vanilla spawn. The EssentialsX Spawn module is different: [EssentialsX: install and configure on a Minecraft server](../plugins-mods-and-modpacks/essentialsx-install-and-configure-on-a-minecraft-server.md).

## 1. Open Console

The server must be running. Open the **Console** tab. Type the command in **Type a command and press Enter…**.

![Console ready for spawn commands](https://cdn.eternyx.eu/184d0df6-9ed8-4128-8ea9-c5fd33ca0f32.png)

## 2. Set the world spawn

Console has no player position. Always type `x y z` values:

```
/setworldspawn 0 64 0
```

Press Enter. New players and people without a bed spawn from that point.

![Console setworldspawn](https://cdn.eternyx.eu/184d0df6-9ed8-4128-8ea9-c5fd33ca0f32.png)

The same command without coordinates works only in game, at the place you stand.

## 3. Turn off the random radius

By default `respawn_radius` is 10. A player can appear up to 10 blocks away. For a lobby or platform set 0:

```
/gamerule respawn_radius 0
```

Older versions (before gamerule renames) still know `spawnRadius`. If Console reports `Incorrect argument for command`, use the name your version knows: on new builds `respawn_radius`, earlier `spawnRadius`.

The change applies immediately.

## 4. Personal spawnpoint

For one player:

```
/spawnpoint Notch 0 64 0
```

The player does not need to be online. On their next respawn (without a bed) they get that point.

## Common problems

### Players spawn somewhere else

They may have a bed set, or EssentialsX Spawn overrides vanilla. Also check `respawn_radius`.

### No rights in chat

Run it on the **Console** tab, or get OP.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-nastavit-spawnpoint-prikazem-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-nastavit-spawnpoint-prikazom-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/spawnpoint-auf-einem-minecraft-server-per-befehl-setzen) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/ustawianie-spawnpoint-komenda-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/spawnpoint-beallitasa-paranccsal-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-definir-le-spawnpoint-par-commande-sur-un-serveur-minecraft)
