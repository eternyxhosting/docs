# Download latest.log and attach it to a ticket

When the server crashes, a screenshot of the error is not enough for a ticket. Support needs the file `logs/latest.log`. It holds startup, plugin errors, and the stack trace.

**Console** shows live output. The file in `logs/` is the full record from the last start. Send the file to the ticket, not a retyped fragment.

## Quick overview

1. Open **File browser** and the `logs` folder.
2. Download `latest.log`.
3. In the dashboard **Support** menu, attach the file to a ticket.

## 1. Open the logs folder

Open the server and the **File browser** tab. In the **root**, click the `logs` folder. The current log is always named `latest.log`. Older days sit beside it as `2026-09-03-1.log.gz`. For the current issue, `latest.log` is enough.

![logs folder in File browser](https://cdn.eternyx.eu/6662c35a-bc38-4e8b-967f-7576ccf34aa8.png)

## 2. Download latest.log

Right-click `latest.log`, then **Download**. You can peek in the editor first, but the ticket gets the downloaded file, not a cropped screenshot.

![Download latest.log](https://cdn.eternyx.eu/5fae3a47-905e-4c62-a41d-080904f5446e.png)

The file can be large. Do not delete lines from it. Config passwords are usually not in the log, but if they are, redact them before sending.

![latest.log open in editor](https://cdn.eternyx.eu/c83d8dc0-ee49-4ad2-bea0-501a4015808f.png)

## 3. Attach the log to a ticket

In the left dashboard bar open **Support**. Click **New ticket**. Describe what happened, when the server died, and which software runs. Attach the downloaded `latest.log`. You do not need Discord or email for that.

![Support new ticket with log attached](https://cdn.eternyx.eu/092c13f0-bda5-4ecc-bec0-3bb36e8766b7.png)

For a startup crash this file is enough. For lag investigation also add a Spark report: [How to optimize a Minecraft server with Spark](../plugins-mods-and-modpacks/how-to-optimize-a-minecraft-server-with-spark.md).

## What to look for in the log

Open the file and search for `ERROR`, `Exception`, or a plugin name. Common lines:

- `UnsupportedClassVersionError`: wrong Java, see [Minecraft server won't start because of the wrong Java version](minecraft-server-wont-start-because-of-wrong-java-version.md)
- `You need to agree to the EULA`: [Minecraft server won't start because of EULA](minecraft-server-wont-start-because-of-eula.md)
- `UnknownDependencyException` or a plugin load failure: [Minecraft server won't start because of a plugin](minecraft-server-wont-start-because-of-a-plugin.md)
- `OutOfMemoryError`: [Minecraft server crashes due to lack of memory](minecraft-server-crashes-due-to-lack-of-memory.md)

## Common problems

### latest.log is empty or old

The server wrote nothing since the last start, or you are in the wrong folder. The log is created in `logs/` at the root, not in `world/logs`. After **Start**, wait until Paper prints a `Done` line.

### Should I send a console screenshot?

No. A screenshot cuts the stack trace. Send the full `latest.log` file.

### The log is tens of megabytes

Still send `latest.log`. If the ticket rejects it, say so and attach the end of the file (the last few thousand lines), where the crash is.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/jak-stahnout-latest-log-z-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/ako-stiahnut-latest-log-z-minecraft-servera) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/latest-log-herunterladen-und-an-ein-ticket-anhaengen) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/pobieranie-latest-log-i-dolaczanie-do-ticketa) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/latest-log-letoltese-es-csatolasa-tickethez) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/comment-telecharger-latest-log-depuis-un-serveur-minecraft)
