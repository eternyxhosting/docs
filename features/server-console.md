# Server console

The console shows **your server's live output and lets you run commands, just as if you were sitting at the server itself**.
You can also start, restart and stop the server here, search the log (regex included) and filter out chat or players joining. Graphs show CPU, memory, disk and network usage for up to the last 24 hours.

![Console of the Skyblock server: Start, Restart and Stop buttons at the top, CPU, RAM, disk and the server address below them, and the live log with players chatting](https://cdn.eternyx.eu/203f75b8-bcf8-4d42-8798-1b481f73451e.png)

## How it works

### What does the console show?
Everything the server prints: startup, players joining and leaving, chat messages, messages from plugins or mods, and errors. When you open it, recent output from before loads too, and older lines load as you scroll up.

### What time zone are the timestamps in?
The server stamps each line itself, in UTC, so the times may not match your local time.

### Who can use it?
The server owner and [subusers](subusers.md) with these permissions:

| Permission | What it allows |
|---|---|
| See the console | watch the console output |
| Type commands | send commands (the owner can allow only some of them) |
| Start the server / Restart the server / Stop the server | the Start, Restart and Stop buttons |

In [Console privacy](subusers.md#console-privacy), you choose what subusers shouldn't see in the console, such as players' IP addresses or passwords.

## Start, restart and stop

The **Start**, **Restart** and **Stop** buttons are in the top right. Next to the server's name you see its status (**Running**, **Starting**, **Offline** and so on) and how long it's been up. If the server hangs while stopping, the **Stop** button turns into **Kill**, which shuts it down at once.

> [!WARNING]
> **Restart** and **Stop** disconnect every player, and a restart usually takes about 40 seconds. **Kill** shuts the server down without saving, so anything since the last save is lost. Only use it when the server isn't responding.

## Server overview

Below the buttons you see the current **CPU**, **RAM** and **DISK** usage next to your plan's limits, and the server's **IP Address**. Copy it with the icon on the right and send it to your players.

## Commands

Type a command into the **Type a command and press Enter...** field and press Enter. Leave out the leading slash. The server's reply shows up right in the console.

![The list command is typed into the console and the server replies that 8 of a max of 20 players are online, followed by their names](https://cdn.eternyx.eu/4e430790-eec9-40c2-be4f-4399060a7340.gif)

> [!TIP]
> Commands you run over and over, like `save-all` or a chat announcement, can run automatically as [scheduled tasks](scheduled-tasks.md).

## Find in console

The magnifying glass opens **Find in console**. Matches are highlighted, and the arrows jump between them. You can also match case or search with a regex.

![Find in console opens and the word joined is typed in: every line where a player joined the game lights up in the log](https://cdn.eternyx.eu/ef24767a-2208-4f8b-8240-9f6f6bca88cf.gif)

## Filters

**Filters** change only what you see in the console. Nothing changes on the server or for anyone else with access. In one click you can **Hide joins and leaves**, **Hide "Can't keep up!"**, **Hide chat** or **Hide IP addresses**. **Add filter** lets you write your own rule, from text or a regex, that hides a matching line, highlights it or hides just part of it.

![The Filters panel open with Hide joins and leaves, Hide Can't keep up!, Hide chat, Hide IP addresses and Add filter](https://cdn.eternyx.eu/bfa07162-9208-4ac3-a220-f7caf8f7cad7.png)

Next to the filters are the **Copy console output** and **Fullscreen** buttons.

## Performance graphs

Below the console, **Performance graphs** show CPU, RAM and network for the last 60 seconds. **Extended history** shows CPU, RAM, disk and network for any range from the last 5 minutes to the last 24 hours. Use it to find out when the lag started or when the server began running out of memory.

![The Extended history window with ranges from 5 min to 24 hours and graphs for CPU, RAM, disk and network](https://cdn.eternyx.eu/4d5b8750-d626-4fc6-a84a-1b40fe841d5d.png)

## FAQ

### Can I run commands without joining the game?
Yes. You can type any server command here, such as `op`, `whitelist add` or a plugin's commands.

### Can I share the console with my admins without them seeing players' IP addresses?
Yes. Add them as subusers and turn on [Console privacy](subusers.md#console-privacy) for them. It hides IP addresses and other private details.

### Why won't my server start?
Check the last lines in the console before it stopped. You'll usually find an error from a plugin or mod there, or a message about running out of memory. If you're stuck, open a [ticket](support-tickets.md). [Alfred](ai-assistant-alfred.md) reads the log for you and suggests a fix.

### Why does the console mention the EULA?
The server won't start until you accept Minecraft's license terms. The console shows an **Accept EULA** button, or you can accept them in `eula.txt` in the [file editor](file-browser.md#file-editor).

### Why can't I type commands?
You don't have the **Type commands** permission, or the owner only allowed you certain commands. You can still watch the console.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/konzole-serveru) · [Slovenčina](https://eternyx.sk/wiki/funkcie/konzola-servera) · [Deutsch](https://eternyx.de/wiki/funktionen/serverkonsole) · [Polski](https://eternyx.pl/wiki/funkcje/konsola-serwera) · [Magyar](https://eternyx.hu/wiki/funkciok/szerverkonzol) · [Français](https://eternyx.fr/wiki/fonctionnalites/console-du-serveur)
