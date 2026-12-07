# File browser and editor

With the file browser and editor you **manage every file on your server right in the dashboard, no FTP client needed**.
You can upload whole folders and big worlds by dragging them in, work on dozens of files at once in a single selection, pack and extract archives right on the server, and edit your plugin configs in a built-in editor with tabs and YAML and JSON syntax highlighting.

![The File browser in the server's main folder: the plugins, world and logs folders with files like banned-ips.json below them](https://cdn.eternyx.eu/b12ce60e-d40f-4999-9da9-6fc7c4f3fa0a.png)

## How it works

### Does the server need to be running or stopped?
It doesn't matter: you can work with files either way. When the server is stopped, the first load takes a few seconds longer ("Mounting your server's disk…").

### What's in it?
Everything on the server: the world (`world`), plugins or mods, configs, logs and the server itself (`server.jar`). Folders always come first, then files in alphabetical order. For each item you see its **Size** and when it was last **Modified**.

### How much space can I use?
As much SSD storage as your plan has (for example 10 GB on Villager). If a file doesn't fit, the upload stops with the error "Not enough free space on the server's disk. Free up space or upgrade the plan." [Server list](server-list.md#changing-the-plan) explains how to upgrade.

### Who can use it?
The server owner and [subusers](subusers.md) with these permissions:

| Permission | What it allows |
|---|---|
| See and download files | open the File browser, browse, download and read files in the editor |
| Edit and upload files | save changes in the editor, upload, create, rename, move, archive and extract |
| Delete files | delete |

Users don't see the buttons for anything they have no permission to do.

## Browsing folders

Click a folder to open it, or a file to open it in the [editor](#file-editor). The bar at the top shows which folder you're in; click **Root directory** or any folder in the path to go back to it. The arrow on the left takes you **Up one folder**.

![Opening the plugins folder, then LuckPerms, and going back to the root directory with the path at the top](https://cdn.eternyx.eu/2a06875c-53dd-4aec-9564-952411b9cc88.gif)

## Search

The **Search in this folder…** field filters the current folder by name; it doesn't look in subfolders. At the bottom you see how many items match, for example "6 of 24 items". To search every folder at once, use the [editor](#finding-files).

![yml is typed into the search and only bukkit.yml, commands.yml, help.yml, permissions.yml, spigot.yml and wepif.yml stay in the list](https://cdn.eternyx.eu/3c8e5a26-631a-4d16-8f21-073392c6337f.gif)

## File and folder actions

Hover over a row and click **⋯** on the right, or right-click the item. The menu has:

- **Edit file** / **Open file** / **Open folder**
- **Download** (files only, not folders)
- **Rename**
- **Move**: type the target folder as a path, for example `/backups/world`
- **Permissions**: the file's access rights as numbers (`0644`, `0755`); you normally don't need to touch them
- **Archive** and **Extract** (see [Archives](#archives))
- **Delete**

![The ⋯ menu open on the config.yml file of the LuckPerms plugin](https://cdn.eternyx.eu/c3ae2c00-45ea-413b-b23e-9881e63761a9.png)

## Selecting several items

The circle at the start of a row adds the item to your selection, and the circle in the header selects everything shown. A bar with actions for the whole selection appears at the bottom: **Download** (a single file only), **Rename**, **Move**, **Delete**, and under **⋯** also **Archive** and **Permissions**.

![Three files get selected and the 3 items selected bar appears at the bottom](https://cdn.eternyx.eu/102ec56e-00ee-4988-94c4-aa39a89386f6.gif)

> [!TIP]
> Shift + click (select a range) and Ctrl/⌘ + click work too. You'll find more shortcuts [below](#keyboard-shortcuts).

## Uploading

Click **Upload** and choose **Upload files** or **Upload folder** (a folder uploads with all its subfolders). Or just drag files or folders anywhere into the window. Uploads always go into the folder you have open.

![The Upload menu open with the Upload files and Upload folder options](https://cdn.eternyx.eu/9cf123de-381c-4392-95b0-fbf0c10a3727.png)

You can follow the progress in the **Upload center** in the left sidebar, where you can also cancel an upload. There's no file size limit beyond the free space on the disk, and a brief connection drop won't interrupt the upload.

## New file and new folder

The **New** button has **New file** and **New folder**. A new file opens in the editor right away and is created on the server when you save it. Type the name with its extension, for example `config.yml`.

## Archives

**Archive** packs the selected files and folders into one archive in the same folder (named `archive-` plus the date). You can choose **zip** (opens on any computer) or **tar.gz** (also keeps symbolic links). It's handy when you want to download a whole folder, such as your world, since you can only download single files.

![Archiving the plugins folder: the ⋯ menu, Archive, the format choice and the message "plugins" archived.](https://cdn.eternyx.eu/58596846-769e-4f55-91d1-0b17fd3e6cb5.gif)

**Extract** unpacks an archive into the folder it's in. It handles zip, 7z, rar, tar.gz, tar.bz2, tar.xz and tar.zst, and also a single compressed file like `latest.log.gz`.

## Deleting

**Delete** always asks you to confirm first. You can delete a file, a folder or a whole selection at once; folders are deleted with everything in them.

![The Delete files confirmation with the text Delete "contexts.json"? This cannot be undone.](https://cdn.eternyx.eu/bd6cf87a-9d55-430a-86ed-30a9246a40e1.png)

> [!WARNING]
> Deleted files can only be restored from a backup. Before you delete a world or a plugin's folder, check in [Backups](backups.md) that you have a recent one.

## File editor

Click a file, or choose **Edit file** in its **⋯** menu, to open it in the editor. The editor highlights YAML, JSON and `.properties`, keeps several files open in tabs, and shows the server's whole folder tree on the left. The arrow in the top left (**File browser**) takes you back to the browser.

![The File editor: the server's files on the left with plugins › WorldEdit open, the WorldEdit plugin's config.yml on the right](https://cdn.eternyx.eu/3df0831c-c388-49c4-8431-bf7038d53f22.png)

The editor opens text files: configs (`.yml`, `.yaml`, `.json`, `.properties`, `.toml`, `.cfg`, `.conf`, `.ini`), text files and logs. Plugins, mods, worlds, archives and very large files don't open in it; download or replace those in the browser.

You can edit files while the server is running. The server and plugins usually read their config only when they start, though, so a change takes effect after a server restart (or after the plugin's reload command, if it has one).

### Tabs

Every file you open gets its own tab, so you can switch between, say, the configs of two plugins. Close a tab with its × or with Ctrl/⌘ + W.

![In the tree on the left, plugins › LuckPerms opens and LuckPerms' config.yml opens in a second tab next to the Chunky plugin's config.yml](https://cdn.eternyx.eu/bb9ac6f8-2ea0-4864-ba55-44bbd3530a04.gif)

> [!TIP]
> The button next to the search hides the file list on the left, and you can drag its edge to change its width. The **+** button has **New file**, **New folder**, **Upload files** and **Upload folder**, just like the browser.

### Finding files

The field above the list in the editor searches by name in **every folder** on the server, not just the open one. It's handy when you don't know which folder a plugin keeps its `config.yml` in.

![config is typed into the search and the list shows every config.yml and config.json in the plugin folders](https://cdn.eternyx.eu/f1af40ce-e58a-4bbe-b638-a456483bba87.gif)

To search inside the open file, press Ctrl/⌘ + F.

### Editing and saving

As soon as you change something in a file, a yellow dot appears on its tab and in the tree: the file has unsaved changes. Save it with the **Save** button in the top right or with Ctrl/⌘ + S, and the dot goes away.

![The update-interval value in the Chunky plugin's config.yml changes from 1 to 5, a dot appears on the tab and disappears after a click on Save](https://cdn.eternyx.eu/573e6af3-aa47-4129-adac-98051258dd40.gif)

> [!WARNING]
> The editor saves the file even if there's a mistake in it, such as wrong indentation in YAML. The plugin may then fail to load on the next start. Before bigger changes, download the file or make a [backup](backups.md).

### Closing without saving

When you close a tab with unsaved changes, the editor asks whether you want to throw them away (**Discard changes**). It warns you the same way when you try to leave the editor for another page of the dashboard.

![The Discard unsaved changes? dialog with the Cancel and Discard changes buttons](https://cdn.eternyx.eu/bb4c0bbc-83c1-4a62-983f-106929e3385e.png)

If the server or a plugin changed the file in the meantime, the editor notices when you save and offers **Discard & reload** (loads the server's version) or **Save anyway** (your version overwrites it).

### The eula.txt file

`eula.txt` opens as a simple form instead of as text. The **Accept EULA** button accepts Minecraft's license terms, which the server won't start without.

![eula.txt open as a form with the Accept EULA and Decline EULA options and the View Minecraft EULA button](https://cdn.eternyx.eu/39697d8a-f24f-49b4-865e-5a65a5aac3ef.png)

### How files open

In your [account settings](account-settings.md), under **Preferences** › **File editor**, you choose how a file from the browser opens:

- **Workspace editor** (default): the editor with the tree and tabs that this article describes
- **Single-file tab**: the file in a new browser tab, without the file list
- **Single-file popup**: the file in a small window of its own, with just the editor

## Modpacks in the File browser

When the main folder has a `server-setup-config.yaml` file (or a zip that contains one), an **Install …** button with the modpack's name appears next to it (for a zip, **Extract** comes first). Installing replaces the mods and configs; the world stays. The [Modpack installer](modpack-installer.md) article covers the whole process.

If a CurseForge modpack needs mods the server isn't allowed to download itself, a **"… mods to add"** link appears next to the file and the `mods` folder. Click it, pick the modpack's folder in your launcher, and the dashboard uploads just the missing mods.

## Keyboard shortcuts

### In the browser

| Key | What it does |
|---|---|
| Enter | opens the file or folder |
| Backspace | up one folder |
| Ctrl/⌘ + F or `/` | search |
| Ctrl/⌘ + A | selects every item shown |
| Space | adds the item to the selection or removes it |
| ↑ / ↓ (with Shift) | move through the list (and select) |
| F2 | rename |
| Delete | delete (with confirmation) |
| Esc | clears the search or the selection |

### In the editor

| Key | What it does |
|---|---|
| Ctrl/⌘ + S | saves the file |
| Ctrl/⌘ + W | closes the tab |
| Ctrl/⌘ + F | searches in the file |
| Ctrl/⌘ + Z | undoes the last change |

## FAQ

### Can I upload my own world?
Yes. Drag the world folder into the window, or use **Upload** › **Upload folder**; it uploads with all its subfolders. The only size limit is the space on the server's disk.

### Can I edit server.properties?
Yes, like any other text file. The most common settings (player slots, difficulty, game mode) are easier to change in [Game settings](game-settings.md), though.

### Do I need an FTP client?
No, you can do everything in your browser. If you'd still like to use one, the server also supports [SFTP access](sftp-access.md).

### Can I download a whole folder?
Not directly; you can only download single files. Pack the folder with **Archive** first and download the archive.

### Can I open a plugin or a world in the editor?
No. Plugins (`.jar`) and world files aren't text. To replace a plugin, upload the new file or use the [Plugin installer](plugin-installer.md).

### Why do I see "Files are locked while the backup runs"?
The server is stopped and a backup is running, so the backup copies its disk directly. Wait for the backup to finish; the list then loads by itself.

### What if the files won't load?
Click **Try again**. If the error doesn't go away, contact [support](support-tickets.md) and include the error text.

### Why won't a file open in the editor?
Either it isn't text (a plugin, world or archive), or it's too big for the editor ("The file is too large for the editor (max. 8 MB)."). Download it, edit it on your computer and upload it again.

### Why didn't my change take effect?
The server or the plugin hasn't reloaded the file yet. Restart the server in the [Console](server-console.md), or use the plugin's reload command.

### Why can't I see the New, Upload or Delete buttons?
You don't have permission to edit or delete files on this server. Ask the server owner to give it to you.

### Why can't I save the file?
You don't have permission to edit files on this server. Ask the server owner to give it to you.

### What if the server's disk runs out of space?
Nothing more fits, and uploads stop with an error. Delete old logs, archives or worlds you no longer use, or move to a [bigger plan](server-list.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/prohlizec-souboru) · [Slovenčina](https://eternyx.sk/wiki/funkcie/prehliadac-suborov) · [Deutsch](https://eternyx.de/wiki/funktionen/dateibrowser) · [Polski](https://eternyx.pl/wiki/funkcje/przegladarka-plikow) · [Magyar](https://eternyx.hu/wiki/funkciok/fajlbongeszo) · [Français](https://eternyx.fr/wiki/fonctionnalites/explorateur-de-fichiers)
