# Minecraft server lagging, players disconnecting or high ping

Lag, high ping and disconnects have three possible causes: one player's connection, an overloaded server, or a problem on our side. Each one has a different fix, so first find out which it is.

| What you see | Where the cause is |
|---|---|
| Only one player lags or gets disconnected, everyone else plays normally | that player's connection |
| Everyone lags at once and `spark tps` in the Console shows less than 20 | the server |
| Everyone lags or gets disconnected at once, and `spark tps` shows 20 | the network or the machine your server runs on |

## Ping in the player list

In the game, hold the **Tab** key. The player list shows bars next to every name: the more green bars, the lower the ping. Five bars is fine. If one player has one bar and everyone else has five, the problem is that player's connection.

![Player list after pressing Tab: everyone has five green bars, Ondra_Miner only one](https://cdn.eternyx.eu/16a02f97-ecaf-4530-bdfe-29611771eb2a.png "Ondra_Miner has a slow connection; everyone else plays without problems.")

## When it's only one player

Lag for a single player comes from their internet connection, not the server. If their connection drops for about half a minute, the game disconnects them with **Connection Lost** and **Timed out** below it.

![Connection Lost screen with the text Timed out and the Back to Server List button](https://cdn.eternyx.eu/91b7dde2-7cf2-4272-9775-8f0737bd711d.png "The game got no data from the server for half a minute and closed the connection.")

What the player can try:

- Connect the computer with a cable instead of Wi-Fi.
- Stop downloads, streams and updates running on the same connection.
- Restart the router.
- Try another connection, such as a phone hotspot. If the lag goes away there, the problem is the home connection or the internet provider.

Neither the server settings nor a bigger plan change anything here.

## When the server lags

An overloaded server lags for everyone at once: broken blocks reappear, mobs jump around and commands respond late. The bars in the player list can stay full meanwhile, because the connection works.

Type `spark tps` in the Console. On Paper, spark is built in; on other software, install it first with the guide linked below. The server keeps up when the first line shows 20 TPS. In the picture, TPS is far below 20 and the processor is maxed out, so the server can't keep up.

![Console with the output of spark tps: TPS over the last 5 seconds around 3, CPU at 100 % and the CPU graph at the top](https://cdn.eternyx.eu/1c4fff54-bd26-45a3-9769-12041606a8f6.png "The server can't keep up: TPS far below 20 and the processor maxed out.")

If the server freezes completely, players stop receiving data, and after about half a minute the game disconnects all of them at once with the same **Timed out**. The Console then shows:

```text
The server has not responded for 10 seconds! Creating thread dump
```

What next:

- The profiler shows what slows your server down. The guide is [Optimize a Minecraft server with Spark](../plugins-mods-and-modpacks/how-to-optimize-a-minecraft-server-with-spark.md).
- Below the Console are the **Performance graphs**, and **Extended history** shows the processor and memory up to 24 hours back. They show when the lag started.
- If the server crashes mid-game, check the Console for what happened just before. If you see `OutOfMemoryError`, it ran out of memory. The fix is in [Minecraft server crashes due to lack of memory](../server-errors-and-how-to-fix-them/minecraft-server-crashes-due-to-lack-of-memory.md).

## When the problem is on our side

If everyone lags or gets disconnected at once, but `spark tps` shows 20 and the Console shows no errors, the cause may be the network or the machine your server runs on. Open a ticket under **Support** and tell us:

- when it started and whether it's still happening,
- whether all players are affected at once or only some,
- exactly what the game says when it disconnects.

## FAQ

### Will a bigger plan help?

Only when the server lags, meaning TPS is below 20 and the processor or memory is maxed out. A bigger plan doesn't improve your players' ping or their connection drops.

### A player can't join at all and the game says Connection refused.

That's a different problem: the server isn't running, or the player enters the address without the port. See [Minecraft server shows Connection Refused](../server-errors-and-how-to-fix-them/minecraft-server-shows-connection-refused.md).

### Why does my friend have high ping and I don't?

Ping is measured for each player separately, from their computer to the server. A friend with a slower connection or who lives farther away has higher ping, even when the server runs well.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/vseobecne-navody/vysoky-ping-a-odpojovani-z-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/vseobecne-navody/vysoky-ping-a-odpajanie-z-minecraft-servera) · [Deutsch](https://eternyx.de/wiki/allgemeine-anleitungen/hoher-ping-und-verbindungsabbrueche-auf-einem-minecraft-server) · [Polski](https://eternyx.pl/wiki/ogolne-poradniki/wysoki-ping-i-rozlaczenia-z-serwerem-minecraft) · [Magyar](https://eternyx.hu/wiki/altalanos-utmutatok/magas-ping-es-lecsatlakozasok-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/guides-generaux/ping-eleve-et-deconnexions-sur-un-serveur-minecraft)
