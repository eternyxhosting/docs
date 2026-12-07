# Can't log in to a Minecraft server: Failed to verify username and Invalid session

These messages mean that a player's Minecraft account could not be verified. A server with online mode turned on (every new server is set up that way) asks Mojang's authentication servers on every join whether the player has a genuine, signed-in account. If the check fails, the player can't get in. The cause is usually in the player's game or launcher, or at Mojang, not in your server's settings.

## Failed to log in: Invalid session

The game turns the player away before they even reach the server, with the message **Failed to log in: Invalid session (Try restarting your game and the launcher)**. Their sign-in in the launcher has expired or isn't valid. A player who hasn't bought Minecraft sees the same message.

![Failed to connect to the server screen with the text Failed to log in: Invalid session (Try restarting your game and the launcher) and a Back to Server List button](https://cdn.eternyx.eu/7644123c-23d8-4466-a4fe-ed6c364e2e3c.png "This is how the game turns away an account the authentication servers didn't accept.")

All you see in the server console is `<nick> lost connection: Disconnected`. There is nothing to fix on the server; the player has to:


1. Close Minecraft and the launcher and start them again, as the message itself suggests.
2. If that doesn't help, sign out of the launcher and sign back in with their Microsoft account.


## Failed to verify username!

With **Failed to verify username!** the server disconnects a player whose sign-in Mojang didn't confirm. In the console it comes with the line `Username '<nick>' tried to join with an invalid session`. Most often it's a player joining from a launcher without a bought copy of Minecraft.

For a player who owns the game, the fix is the same as for Invalid session: restart the game and the launcher, or sign in again in the launcher. A server in online mode doesn't let in players who haven't bought the game. Whether you want to run a warez server, and what that means, is covered in [Enable warez / offline mode on a Minecraft server](../server-settings/how-to-enable-warez-offline-mode-on-a-minecraft-server.md). On a warez server, anyone can then join under any name.

## Authentication servers are down

When the server can't reach Mojang's authentication servers, it disconnects everyone who is joining at that moment with **Authentication servers are down. Please try again later. Sorry!** The console shows `Couldn't verify username because servers are unavailable`. It affects all players at once, including those who own the game.

Wait a few minutes and join again. Once the authentication servers are reachable again, players get in without a restart or any change to the settings. Don't turn off online mode because of it: anyone could then join under someone else's name, and players would start over as new players without their items.

If the message lasts longer while other servers work, send us a ticket and attach the server's log. How to download it is described in [Download latest.log and attach it to a ticket](how-to-download-latest-log-from-a-minecraft-server.md).

The similar message **Failed to log in: The authentication servers are currently not reachable. Please try again.** means the player's own game can't reach the authentication servers. Here too, waiting and trying again helps, or checking that the player's internet connection works.

---

Part of the [Eternyx wiki](../README.md). Last updated 29 November 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-hlasi-failed-to-verify-username) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-hlasi-failed-to-verify-username) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-zeigt-failed-to-verify-username) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-zglasza-blad-failed-to-verify-username) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-failed-to-verify-username-hibat-jelez) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-affiche-failed-to-verify-username)
