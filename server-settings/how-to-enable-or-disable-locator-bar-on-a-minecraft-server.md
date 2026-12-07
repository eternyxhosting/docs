# Enable or disable Locator Bar on a Minecraft server

Locator Bar on the XP bar shows where other players stand. From Java Edition 1.21.6 it is on by default. You enable and disable it with a command on the **Console** tab. There is no dashboard switch for it.

## 1. Toggle Locator Bar in Console

The server must be running. Open the **Console** tab. Type one of the commands in **Type a command and press Enter…**.

From Minecraft 1.21.11 gamerules use `snake_case` names. Enable:

```
/gamerule locator_bar true
```

Disable:

```
/gamerule locator_bar false
```

Between 1.21.6 and 1.21.10 the old name `locatorBar` (no underscore) still applies. If Console reports `Incorrect argument for command`, use the name your version knows.

Press Enter. The change applies immediately for all players.

![Console locator_bar gamerule](https://cdn.eternyx.eu/c3d2f8af-ba40-4aef-822a-8a06c64bceab.png)

In chat you need [OP](../general-guides/how-to-give-a-player-op-on-a-minecraft-server.md) for the command. On the **Console** tab you have full rights, with or without a slash.

## Common problems

### The command reports no permission

You are not OP in chat. Run it on the **Console** tab, or get [OP](../general-guides/how-to-give-a-player-op-on-a-minecraft-server.md), then try again.

### Locator Bar still does not show after the command

The server must run Java Edition 1.21.6 or newer. Older versions do not know the gamerule. On 1.21.11+ use `locator_bar`, below that `locatorBar`.

### It is not under Settings

You do not set Locator Bar in the dashboard. The `hide-online-players` key in `server.properties` hides the player list, not Locator Bar.

## FAQ

### How do I set Locator Bar on Bedrock?

On Bedrock use the world menu **Settings**, under **Multiplayer** → **Locator Bar**. Not a command.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-zapnout-nebo-vypnout-locator-bar-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-zapnut-alebo-vypnut-locator-bar-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/locator-bar-auf-einem-minecraft-server-ein-oder-ausschalten) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/wlaczanie-lub-wylaczanie-locator-bar-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/locator-bar-be-vagy-kikapcsolasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-activer-ou-desactiver-la-locator-bar-sur-un-serveur-minecraft)
