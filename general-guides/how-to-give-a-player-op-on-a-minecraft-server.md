# Give a player OP on a Minecraft server

OP (operator) is the highest permission level on a Minecraft server. A player with OP can use every admin command, bypass world protections, and change the server from in-game. You grant OP on the **Console** tab, or in game if you already have OP.

On **Console**, type without a slash. In game, use a slash.

## Quick overview

1. Open the **Console** tab.
2. Type `op <name>`. No restart needed.
3. To remove: `deop <name>`.

## 1. OP from Console

Console is the safest path. It works even when nobody has OP yet. That is also how you give yourself OP the first time.

```
op Notch
```

The server confirms: `Made Notch a server operator`. The player does not need to be online. OP goes into `ops.json` and applies right away or on their next join.

On a premium server the name must exist at Mojang. A made-up name is rejected.

Yourself from Console:

```
op YourName
```

![Console op command](https://cdn.eternyx.eu/6262d7f5-bd69-4634-ac4b-4c397a20591f.png)

## 2. OP in game

If you already have OP, in game:

```
/op Notch
```

It applies immediately. The player does not need to be logged in.

## 3. Remove OP

From Console:

```
deop Notch
```

From game:

```
/deop Notch
```

Remove it as soon as it is no longer needed. Every OP has access to every server command.

## 4. The ops.json file

All operators are in `ops.json` in the server root. You can edit it by hand, but commands are safer and need no restart.

```
[
  {
    "uuid": "069a79f4-44e9-4726-a5be-fca90e38aaf5",
    "name": "Notch",
    "level": 4,
    "bypassesPlayerLimit": false
  }
]
```

`level` is the OP level (1-4). The `op` command grants 4, the highest.

## OP vs a permissions plugin

OP gives absolute access to every command. With several admins and moderators who need limited rights, prefer LuckPerms: [LuckPerms: set up permissions on a Minecraft server](../plugins-mods-and-modpacks/luckperms.md). Keep OP only for the main admin you fully trust.

## Common problems

### They got OP, but commands still fail

EssentialsX or LuckPerms may override OP. Confirm they are in `ops.json`. In LuckPerms you often need `essentials.*` or a group with a star.

### How do I give myself OP when nobody has OP yet?

Only from Console, without a slash: `op <name>`. Console always has full rights.

### Can there be several OPs?

Yes, there is no hard limit. Every OP can use every command, so keep the list short.

### Does OP work on warez (offline)?

Yes. In offline mode the name matters, not the UUID. `ops.json` may hold different UUIDs than on premium. That is fine; the `op` command sets it for you.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/vseobecne-navody/jak-dat-hraci-op-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/vseobecne-navody/ako-dat-hracovi-op-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/allgemeine-anleitungen/spielern-op-auf-einem-minecraft-server-geben) · [Polski](https://eternyx.pl/wiki/ogolne-poradniki/nadawanie-op-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/altalanos-utmutatok/op-adasa-jatekosnak-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/guides-generaux/comment-donner-op-a-un-joueur-sur-un-serveur-minecraft)
