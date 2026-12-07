# Activity log

The activity log shows **who did what on your server, when, and exactly what they changed**.
In one place you see file edits, console commands, backups, restarts and settings changes made by you, your subusers, your schedules and our support team over the last 60 days. For an edited file you see line by line what changed, and one click undoes the change.

![The Activity tab: the Everyone, You, Automatic, Files, Server, Backups and Settings and people filters, and below them today's events such as automatic save-all runs from a schedule, Files edited, Task created, Plugin added, Backup created, Restart and Start](https://cdn.eternyx.eu/0d6495ec-dced-40f4-8610-9477d3f8a85a.png)

## How it works

### What gets recorded?
Everything done on the server through the dashboard, Alfred or a schedule:

- **Files**: edits, uploads, new files, renames, deletions, archives
- **Server**: start, restart, stop, console commands, player actions, plugins and mods, modpacks, changing the software or Java version
- **Backups**: creating, restoring, downloading, locking and deleting
- **Settings and people**: game settings, ports, databases, subusers, the SFTP password, schedules and console privacy

What players do in the game isn't in the activity log; you'll find that in the [console](server-console.md).

### How long is activity kept?
60 days. Events older than that are deleted automatically.

### What time zone are the events in?
Your browser's local time (unlike the console, which uses UTC).

### Who can use it?
The server owner and [subusers](subusers.md) with the **View server activity** permission. They see what everyone on the server did.

## Event list

Events are listed newest first and grouped by day. Each one shows the time, the kind of action, who did it and what it was about. Repeated actions are grouped into one row, such as "114 commands" in the console, "2 saves" of files or "2 runs" of a schedule; click the row to open it.

Every action shows who did it: **You**, a subuser's name, **Automatic** (schedules and the system itself), **Alfred** or **Eternyx Support**.

## Filters

At the top you can filter by who did it (**Everyone**, **You**, **Automatic**) and by kind of action (**Files**, **Server**, **Backups**, **Settings and people**). You can combine them: with **You** and **Files** you see only your own file edits.

![Clicking the Files filter leaves only file edits, and the Files edited row opens to show the separate saves of bukkit.yml and spigot.yml](https://cdn.eternyx.eu/70c0e2b1-fe8a-4c5e-84d9-95e6e89f5a00.gif)

## File changes

Click a file edit to open a **Before** and **After** comparison, with removed lines in red and added lines in green. You can view it **Side by side** or **Stacked**.

![A change to bukkit.yml: the line monsters: 70 replaced with monsters: 50, with the Revert this change and Open file buttons at the top](https://cdn.eternyx.eu/55fb484e-bc61-4ae0-af6f-5ea0739dd834.png)

**Revert this change** puts the file back the way it was before this edit, and **Open file** opens it in the [file editor](file-browser.md#file-editor).

> [!TIP]
> If a plugin stops working after you edited its config, find the edit in Activity and revert it. There's no need to restore a whole [backup](backups.md) for one change.

## FAQ

### Can I find out which of my admins deleted a file?
Yes. The **Files** filter shows only file actions, and each one shows who did it.

### Can I undo a change to a file?
Yes, for file edits, with **Revert this change**. A deleted file can't be brought back this way; you can only restore it from a [backup](backups.md).

### Can a subuser see what I do?
Yes, if they have the **View server activity** permission. They see what everyone on the server did, including you and the other subusers.

### Why can't I see what a player built or broke?
The activity log shows what's done on the server through the dashboard, not what happens in the game. To track building and griefing, use a plugin such as CoreProtect.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/zaznam-aktivity) · [Slovenčina](https://eternyx.sk/wiki/funkcie/zaznam-aktivity) · [Deutsch](https://eternyx.de/wiki/funktionen/aktivitaetsprotokoll) · [Polski](https://eternyx.pl/wiki/funkcje/dziennik-aktywnosci) · [Magyar](https://eternyx.hu/wiki/funkciok/tevekenysegnaplo) · [Français](https://eternyx.fr/wiki/fonctionnalites/journal-d-activite)
