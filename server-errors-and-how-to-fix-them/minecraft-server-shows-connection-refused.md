# Minecraft server shows Connection Refused

A `Connection Refused` error means the client tried to connect, but nothing accepted the connection on that port. It is not a password or whitelist problem.

## Most common causes

- The Minecraft server is not running.
- You are using the wrong IP address or port.
- The server is listening on a different port.
- A firewall or network path blocks the connection.

## 1. Confirm the server is running

In Eternyx Dashboard the server must be running. Look for **Running** in the header. In **Console**, startup must finish without errors. Connection steps are in How to find your IP and connect to a Minecraft server.

## 2. Check IP and port

Compare the address in the client with the **IP ADDRESS** card on the **Console** tab. The port is already part of that address. A wrong port produces the same error as a stopped server.

## 3. Read the console for startup failures

**Console** must finish starting. If the process dies early, it never accepts connections. Common causes are the [wrong Java version](minecraft-server-wont-start-because-of-wrong-java-version.md), a [plugin](minecraft-server-wont-start-because-of-a-plugin.md), or [EULA](minecraft-server-wont-start-because-of-eula.md).

## 4. Firewall outside hosting

If the server is not on Eternyx, check the firewall and that the port is open. A closed firewall refuses the connection even when the process is running.

## 5. Connect only after a full start

Wait until the console finishes startup, then try again.

## Server is running, but the connection still fails

Read the latest errors in **Console**. If the server crashed during startup, the process ended before it could accept connections.

> If you connect through a domain, verify the DNS record and that it points at the correct server.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-se-neda-pripojit-connection-refused) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-hlasi-connection-refused) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-zeigt-connection-refused) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-zglasza-blad-connection-refused) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-connection-refused-hibat-jelez) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-affiche-connection-refused)
