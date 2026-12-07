# Change Java version

You can **switch the Java your server runs on in one click**, without reinstalling and without losing your world.
Java 8, 11, 17, 21 and 25 are available, and before you switch, the dashboard warns you about any installed plugins or mods that would stop working on the Java you picked.

![Settings › Java version: Current Java 25 and the Available Java versions list with Java 8, 11, 17, 21 and 25, marked CURRENT](https://cdn.eternyx.eu/f6ef9d2b-21d5-4102-9dfa-14371ea3bf06.png)

> [!NOTE]
> You can change the Java version on Minecraft servers. You'll find it under **Settings** › **Java version**.

## How it works

### Which Java do I need?
It depends on the Minecraft version your server runs:

| Minecraft version | Java |
|---|---|
| 1.16.5 and older | Java 8 |
| 1.17 to 1.20.4 | Java 17 |
| 1.20.5 to 1.21.x | Java 21 |
| 26.1 and newer | Java 25 |

When you install a server or change its version, the dashboard sets the right Java for you. You only need to change it by hand in rare cases, for example when an older plugin or mod needs a different Java.

### Does anything get deleted?
No. Only the Java the server starts with changes. Your world, plugins, mods and settings stay.

### Does the server need to be stopped?
No. The new Java takes effect the next time the server starts, so restart the server after switching ("Java changed. Restart the server to use it."). If the server is off, it simply starts with the new Java next time.

### Who can change it?
The server owner and [subusers](subusers.md) with the **Java version** permission.

## Switching Java

Click a version in the **Available Java versions** list. If no plugin or mod has a problem with it, Java switches right away. Then restart the server in the [Console](server-console.md).

If some installed plugins or mods need a newer Java, the dashboard lists them and asks whether you want to **Switch anyway**.

![The Switch to Java 21? dialog listing the plugins Chunky and WorldEdit, which need Java 25 and will stop loading, with the buttons Cancel and Switch anyway](https://cdn.eternyx.eu/d380d99e-45bc-4bf1-bd03-c370f93c47eb.png)

> [!WARNING]
> A server set to an older Java than its Minecraft version needs won't start at all. If that happens, switch back to the original Java here and start the server again.

## In the game

Players won't notice a Java change. They're only disconnected for a moment while the server restarts.

## FAQ

### Can I change Java without reinstalling the server?
Yes. Switching Java doesn't delete anything; just restart the server afterwards.

### Why won't my server start after I changed Java?
The Java you picked is too old or too new for your Minecraft version, a plugin or a mod. The console usually tells you with a line containing "requires running the server with Java …" or `UnsupportedClassVersionError`. Pick the Java from the table above. See [Minecraft server won't start because of the wrong Java version](../server-errors-and-how-to-fix-them/minecraft-server-wont-start-because-of-wrong-java-version.md) for more.

### Why does a plugin say "Needs Java …"?
The plugin or mod needs a newer Java than the one your server runs on now. You'll see this in the [Plugin installer](plugin-installer.md) and [Mod installer](mod-installer.md) too. Switch to the Java it names.

### How do I change the Minecraft version?
Not here: you do that in [Change server software](change-server-software.md). The dashboard sets the Java for the new version for you.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/zmena-verze-javy) · [Slovenčina](https://eternyx.sk/wiki/funkcie/zmena-verzie-javy) · [Deutsch](https://eternyx.de/wiki/funktionen/java-version-aendern) · [Polski](https://eternyx.pl/wiki/funkcje/zmiana-wersji-javy) · [Magyar](https://eternyx.hu/wiki/funkciok/java-verzio-modositasa) · [Français](https://eternyx.fr/wiki/fonctionnalites/changer-de-version-de-java)
