# Backups

A backup is **a copy of your whole server that you can go back to at any time**.
Backups are made while the server keeps running, take only a few seconds for a typical world and don't use your plan's disk space. You can also download a single file from a backup without restoring the whole server.

![Backups page: backup limit 3 / 15 and three backups (Survival 26.3, the locked Spawn and Backup cmxd7us7) with the Browse, Download and Start restore buttons](https://cdn.eternyx.eu/66cc72c6-1bfa-419a-a85f-6bf9e66cc7a1.png)

> [!TIP]
> You can also back up automatically, every night for example. Set it up in [Schedules](scheduled-tasks.md); a schedule can also delete its own oldest backups to make room for new ones.

## How it works

### What's in a backup?
Everything on the server: worlds, plugins or mods, their configs, `server.properties`, logs and the server itself. A restore puts the whole server back the way it was when the backup was made.

### Does the server need to be stopped?
No. Backups are made while the server runs, and it doesn't stop for them. A restore does stop the server (see [Restore a backup](#restore-a-backup)).

### How many backups can I have?
Up to 15 per server, whatever your plan. You can make at most 10 backups an hour. Backups are stored off the server, so they don't take up space on its disk.

### Who can use them?
The server owner and [subusers](subusers.md) with the right permission:

| Permission | What it allows |
|---|---|
| See backups | see the list of backups |
| Create backups | make a new backup and lock it |
| Download backups | download and browse backups |
| Restore backups | restore the server from a backup |
| Delete backups | delete and unlock a backup |

## New backup

Click **New backup**, type a name if you like and confirm with **Create**. The backup shows up at the top of the list with its progress and soon changes to **Completed**. A backup without a name gets one automatically, such as "Backup cmxd7us7".

![Clicking New backup, typing the name Spawn v2, clicking Create, and the new backup at the top of the list at 0%](https://cdn.eternyx.eu/3b07180d-03aa-4dc4-97bb-d49212fbdeed.gif)

> [!TIP]
> Name a backup after the reason you're making it ("before the 26.3 update", "spawn finished"). When it's time to restore, you'll spot it at a glance.

## Locked backups

Lock any backup you can't afford to lose: tick **Lock backup (prevents deletion without unlocking)** when you create it, or click the lock icon next to a finished backup later. Nobody can delete a locked backup until it's unlocked, and a schedule's automatic cleanup leaves it alone too. It's the right choice for backups you want to keep for good, such as your world before a big change.

## Browse a backup

**Browse** opens a backup as folders and files, read-only. Nothing on your server changes. You can open folders, search the whole backup and download single files, or select several items and download them together with **Download as zip**.

![Opening the backup Survival 26.3 with Browse, opening the world folder and selecting players and level.dat; at the bottom, the bar with 2 items selected and the Download as zip button](https://cdn.eternyx.eu/07c1a3c9-911c-413e-a120-ae0e590ab3b0.gif)

> [!TIP]
> Only need one file back, like a plugin's config? Download it from the backup and upload it again in the [File browser](file-browser.md). The rest of the server stays as it is.

## Download a backup

**Download** gets the whole backup as one zip. The backup is packed while it downloads, so your browser can't show the total size at first. The zip opens on any computer, and you can play the world from it in singleplayer, for example.

## Restore a backup

**Start restore** puts the server back the way it was in the backup. The dialog shows which backup you're restoring. **Overwrite existing files (truncate)** is ticked by default: it first deletes every file on the server, so afterwards the server holds exactly what's in the backup. Untick it and the backup's files are copied over the current ones, while files that aren't in the backup are left alone.

![Restore backup dialog with the selected backup Survival 26.3, the Overwrite existing files (truncate) option and the Start restore button](https://cdn.eternyx.eu/4b3e1128-0456-4817-9af7-baacbee5b628.png)

> [!WARNING]
> A restore stops the server and disconnects all players. Everything that changed on the server since the backup was made gets overwritten. If you're not sure, make a new backup of the current state before you restore. When the restore is done, start the server in the [Console](server-console.md).

## Delete backups

Delete a backup with the trash icon and confirm. A deleted backup can't be brought back. A locked backup has to be unlocked first.

## FAQ

### Can I make backups automatically?
Yes. In [Schedules](scheduled-tasks.md), create a schedule with a backup step, for example every day at 04:00. The schedule keeps only as many of its latest backups as you choose and deletes the older ones itself.

### Can I restore just the world or a single file?
Yes, with **Browse**: download the world folder or the file from the backup and upload it to the server in the [File browser](file-browser.md). **Start restore** always restores the whole server.

### Can I download a backup to my computer?
Yes. **Download** gets the whole backup as a zip, and **Browse** lets you download just the files and folders you pick.

### Do backups take up space on the server's disk?
No. They're stored off the server and don't count toward your plan's SSD storage.

### Why can't I make a new backup?
Either all 15 slots are in use ("All backup slots are used. Delete an old backup first."), or you've made 10 backups in the last hour. Delete an old backup or wait a while.

### Why can't I delete a backup?
It's locked. Unlock it with the lock icon, then delete it.

### Why is the server off after a restore?
A restore stops the server so it can safely replace the files. Once it's done, start the server in the [Console](server-console.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/zalohy) · [Slovenčina](https://eternyx.sk/wiki/funkcie/zalohy) · [Deutsch](https://eternyx.de/wiki/funktionen/backups) · [Polski](https://eternyx.pl/wiki/funkcje/kopie-zapasowe) · [Magyar](https://eternyx.hu/wiki/funkciok/biztonsagi-mentesek) · [Français](https://eternyx.fr/wiki/fonctionnalites/sauvegardes)
