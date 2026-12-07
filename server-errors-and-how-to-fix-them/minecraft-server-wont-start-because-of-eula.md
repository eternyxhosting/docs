# Minecraft server won't start because of EULA

On first start, a Minecraft server stops if you have not accepted the Minecraft EULA.

## How to spot it

**Console** shows a message about an unaccepted EULA. The server exits.

## 1. Stop the server

Click **Stop**.

## 2. Open eula.txt

In **File browser**, open `eula.txt` in the server root.

## 3. Set eula=true

Find this line:

```text
eula=false
```

If you agree to the Minecraft EULA terms, change it to:

```text
eula=true
```

## 4. Save and start

Save the file. Return to **Console** and click **Start**.

## Important

Accepting the EULA confirms you agree to Mojang/Microsoft terms. If you do not agree, leave the value unchanged.

If the server still stops after `eula=true`, read the console. It may be a different problem later in startup, for example the [wrong Java version](minecraft-server-wont-start-because-of-wrong-java-version.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/chyby-serveru-a-jejich-reseni/minecraft-server-se-nespusti-kvuli-nepotvrzenemu-eula) · [Slovenčina](https://eternyx.sk/wiki/chyby-servera-a-ich-riesenie/minecraft-server-sa-nespusti-kvoli-eula) · [Deutsch](https://eternyx.de/wiki/serverfehler-und-ihre-losungen/minecraft-server-startet-nicht-wegen-der-eula) · [Polski](https://eternyx.pl/wiki/bledy-serwera-i-ich-rozwiazania/serwer-minecraft-nie-startuje-z-powodu-eula) · [Magyar](https://eternyx.hu/wiki/szerverhibak-es-megoldasaik/minecraft-szerver-nem-indul-el-az-eula-miatt) · [Français](https://eternyx.fr/wiki/erreurs-serveur-et-leurs-solutions/le-serveur-minecraft-ne-demarre-pas-a-cause-de-l-eula)
