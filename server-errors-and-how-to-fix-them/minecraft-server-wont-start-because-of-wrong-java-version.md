# Minecraft server won't start because of the wrong Java version

The wrong Java version is a common reason a Minecraft server will not start. The classic symptom is `UnsupportedClassVersionError`: the software needs a newer Java than the process is starting with.

## How to spot it

In **Console**, look for:

```text
UnsupportedClassVersionError
```

If that error appears right at startup, check Java first. Other startup failures look different, for example an unaccepted [EULA](minecraft-server-wont-start-because-of-eula.md) or a [plugin](minecraft-server-wont-start-because-of-a-plugin.md).

## 1. Find which Java the server needs

The required version depends on the software and Minecraft version. Newer Minecraft usually wants newer Java. Follow the fork's requirements, not whatever Java happens to be installed.

> Confirm the exact Java version for your Minecraft version in the [Java version overview](https://mcjars.cz/java-download).

## 2. Open Docker images

In Eternyx Dashboard, open the server, then **Settings** and **Docker images**. The full walkthrough is in How to change the Java version on a Minecraft server in Eternyx Dashboard.

## 3. Pick the correct Java image

Choose the image the fork requires. Java that is too old will raise the same `UnsupportedClassVersionError` again. Paper 1.21 needs Java 21 or newer.

## 4. Restart the server

Go back to **Console** and click **Restart**. The new image applies only after a start. Confirm the error is gone.

## Common problems

### The error remains after the change

Read the first full error block in the console. What matters is the Java the process actually starts with. A different image in the list does nothing until the server uses it.

Pick the version the software requires, then click **Restart** again.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-se-nespousti-kvuli-spatne-verzi-java) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-sa-nespusti-kvoli-zlej-verzii-javy) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-startet-nicht-wegen-falscher-java-version) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-nie-startuje-z-powodu-zlej-wersji-java) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-nem-indul-el-rossz-java-verzio-miatt) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-ne-demarre-pas-a-cause-d-une-mauvaise-version-java)
