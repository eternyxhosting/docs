# Ban and unban players on a Minecraft server

A ban permanently blocks a player from the server. Minecraft has two types: ban by name (on premium by UUID) and ban by IP. You set both while the server is running with commands, or by hand in `banned-players.json` and `banned-ips.json`.

## Quick overview

1. Ban a player: `/ban <name> [reason]`
2. Ban an IP: `/ban-ip <ip or name>`
3. Unban a player: `/pardon <name>`
4. Unban an IP: `/pardon-ip <ip>`
5. List bans: `/banlist`

## 1. Open Console

The server must be running. Open the **Console** tab. Type commands in **Type a command and press Enter…**. Console has operator rights. In chat you need [OP](how-to-give-a-player-op-on-a-minecraft-server.md) for the same commands.

![Console banlist view](https://cdn.eternyx.eu/fef6e72a-ad1a-421f-ac0b-015507059a64.png)

## 2. Ban by name

The command bans by name. The banned player cannot join and sees the reason.

```
/ban <name> [reason]
```

Examples:

```
/ban Notch
/ban Steve testing
/ban Notch Grief at spawn
```

Without a reason the player sees `Banned by an operator`. The reason shows on connect. Write it clearly.

![Console ban command](https://cdn.eternyx.eu/b5b66319-32d2-4921-9eec-941395b1329a.png)

## 3. Ban by IP

An IP ban also holds after a name change. Use it when you want to block a network address.

```
/ban-ip <ip>
/ban-ip <name>
```

With a name, the server tries to ban that player's known IP. It is more reliable when the player is online.

## 4. Unban

```
/pardon <name>
/pardon-ip <ip>
/banlist
```

`pardon` lifts a name ban, `pardon-ip` an IP ban. Check both if the player still cannot join.

## 5. Files and temporary bans

Lists live in the root: `banned-players.json`, `banned-ips.json`. After a manual edit, restart or use the commands.

Vanilla `/ban` is permanent. For a timed ban you need a plugin such as LiteBans. Your software must support plugins. For moderators without full OP, grant rights with LuckPerms: [LuckPerms: set up permissions on a Minecraft server](../plugins-mods-and-modpacks/luckperms.md).

## Common problems

### The player returns with a new name

On premium the ban is tied to UUID. In offline / warez mode the name matters. A new name needs a new ban or an IP ban.

### After pardon they still cannot join

An IP ban remains, or whitelist blocks them. Check `/banlist` and [whitelist](how-to-set-up-whitelist-on-a-minecraft-server.md).

### No rights in chat

Give OP, or run the command on the **Console** tab.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/vseobecne-navody/jak-zabanovat-a-odbanovat-hrace-v-minecraftu) · [Slovenčina](https://eternyx.sk/wiki/vseobecne-navody/ako-zabanovat-a-odbanovat-hraca-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/allgemeine-anleitungen/spieler-auf-einem-minecraft-server-bannen-und-entbannen) · [Polski](https://eternyx.pl/wiki/ogolne-poradniki/banowanie-i-odbanowanie-gracza-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/altalanos-utmutatok/jatekos-kitiltasa-es-visszaengedese-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/guides-generaux/comment-bannir-et-debannir-un-joueur-sur-un-serveur-minecraft)
