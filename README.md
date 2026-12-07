# Eternyx Docs

Practical guides to running a Minecraft server, from [Eternyx](https://eternyx.cz) Minecraft server hosting. They cover server setup, plugins, mods and modpacks, fixing common server errors, performance and lag, backups, and the Eternyx dashboard.

This repository holds the English version of the Eternyx wiki, 66 articles in all, each a plain Markdown file. The wiki is also published in Czech, Slovak, German, Polish, Hungarian and French on the Eternyx websites, linked at the bottom of every article.

## Eternyx Dashboard

- [How to upload your own world to a Minecraft server](eternyx-dashboard/how-to-upload-your-own-world-to-a-minecraft-server.md): Upload your singleplayer world or a world from another host to your Minecraft server: find the world folder, upload it as a ZIP or over SFTP, start.
- [How to download the world from a Minecraft server](eternyx-dashboard/how-to-download-the-world-from-a-minecraft-server.md): Download your Minecraft server's world to your computer: zip the world folder in the File browser or download a backup. Then play it in singleplayer.

## Plugins, mods, and modpacks

- [Get skins on a warez Minecraft server with SkinsRestorer](plugins-mods-and-modpacks/how-to-get-skins-on-a-warez-minecraft-server-with-skinsrestorer.md): On a warez server the official skin does not load. Install SkinsRestorer from Plugins, restart, and set a skin with /skin by username.
- [Add support for older and newer versions on a Minecraft server](plugins-mods-and-modpacks/how-to-add-support-for-older-and-newer-versions-on-a-minecraft-server.md): Install ViaVersion and, if needed, ViaBackwards and ViaRewind from the Plugins tab, restart, and confirm Via* names are green in Console.
- [EssentialsX: install and configure on a Minecraft server](plugins-mods-and-modpacks/essentialsx-install-and-configure-on-a-minecraft-server.md): Install EssentialsX from the plugin catalog in the Eternyx dashboard, let players use /home and /tpa, and set the language and more in config.yml.
- [Pre-generate your Minecraft world with Chunky](plugins-mods-and-modpacks/how-to-pre-generate-your-minecraft-world-with-chunky.md): Install Chunky, set the world, center, and radius, then pre-generate chunks before players join so exploration lag stays under control.
- [LuckPerms: set up permissions on a Minecraft server](plugins-mods-and-modpacks/luckperms.md): Install LuckPerms from the Plugins tab, build groups and permissions in the web editor or with commands, then wire MySQL and proxy for a network.
- [Dynmap: how to set up a web map for your Minecraft server](plugins-mods-and-modpacks/dynmap-how-to-set-up-a-web-map-for-your-minecraft-server.md): Upload Dynmap to your server, allocate it a port under Network, write it into configuration.txt and, after a restart, open a live map of your world in the browser.
- [TAB: a custom tab list and prefixes above heads on a Minecraft server](plugins-mods-and-modpacks/tab-plugin-tablist-and-nametags.md): Install the TAB plugin, show your server name, player count, ping and TPS in the tab list, add LuckPerms group prefixes and sort players by group.
- [Scoreboard: how to add one to your Minecraft server (TAB plugin)](plugins-mods-and-modpacks/tab-plugin-scoreboard.md): Turn on the TAB plugin's scoreboard on the right of the screen, give it your own title and lines with placeholders, and a separate scoreboard in the Nether.
- [How to make holograms on a Minecraft server with FancyHolograms](plugins-mods-and-modpacks/holograms-fancyholograms.md): Install FancyHolograms from the plugin catalog and build a spawn hologram with text, colours, an item or a block. Every command, with pictures from the game.
- [CoreProtect: find out who griefed your build and roll it back](plugins-mods-and-modpacks/coreprotect.md): Install CoreProtect, use the inspector to find out who griefed your build, look up their changes and undo them with a rollback. Plus restore, undo and purge.
- [How to add NPCs to a Minecraft server with FancyNPCs](plugins-mods-and-modpacks/npcs-fancynpcs.md): Install FancyNPCs from the catalog, put an NPC with a skin and a coloured name at spawn, and choose what happens when a player clicks it.
- [Multiverse-Core: multiple worlds on one Minecraft server](plugins-mods-and-modpacks/multiverse-core.md): Install Multiverse-Core from the plugin catalog, create more worlds including a nether, an end and a flat world, and move between them with /mv tp.
- [WorldEdit: install it and learn the basic commands on your Minecraft server](plugins-mods-and-modpacks/worldedit.md): Install WorldEdit from the plugin catalog and build in bulk: selecting with the wand, //set, //replace, //walls, copy and paste, undo, and how FAWE differs.
- [Spark: how to read the report and optimize your Minecraft server](plugins-mods-and-modpacks/how-to-optimize-a-minecraft-server-with-spark.md): Profile lag with Spark. From Paper 1.21 it is built in. Start the profiler during lag, then read TPS, MSPT, and the World tab.

## General guides

- [Find the world seed in Minecraft](general-guides/how-to-find-the-world-seed-in-minecraft.md): Read the seed of the running world in Console with /seed. The level-seed key only applies when creating a new world and does not change an existing world folder.
- [Ban and unban players on a Minecraft server](general-guides/how-to-ban-and-unban-players-in-minecraft.md): Ban and unban with /ban, /ban-ip, /pardon, /pardon-ip, and /banlist in Console. Temporary bans need LiteBans, not vanilla /ban alone.
- [How to set up a whitelist on a Minecraft server](general-guides/how-to-set-up-whitelist-on-a-minecraft-server.md): Turn on your Minecraft server's whitelist in the Eternyx dashboard, add players without commands and see what a player who isn't on the list gets.
- [Give a player OP on a Minecraft server](general-guides/how-to-give-a-player-op-on-a-minecraft-server.md): Grant OP from Console with op <name>, and remove it with deop. The list lives in ops.json. For several limited admins, prefer LuckPerms over raw OP.
- [Set and change the world border on a Minecraft server](general-guides/how-to-set-and-change-the-world-border-on-a-minecraft-server.md): Set the world border with simple commands: center, size, gradual shrink or grow, damage settings, and answers to common questions.
- [Minecraft server lagging, players disconnecting or high ping](general-guides/high-ping-and-disconnects-on-a-minecraft-server.md): Players keep disconnecting from your Minecraft server or have high ping? Find out whether it's their connection, the server or us, and what to do in each case.

## Server errors and how to fix them

- [Download latest.log and attach it to a ticket](server-errors-and-how-to-fix-them/how-to-download-latest-log-from-a-minecraft-server.md): Download logs/latest.log from File browser and attach it to a new Support ticket. A console screenshot alone is not enough to diagnose a crash.
- [Minecraft server won't start because of EULA](server-errors-and-how-to-fix-them/minecraft-server-wont-start-because-of-eula.md): Server stops on first start over EULA? Open eula.txt in File browser, set eula=true if you accept the terms, save, and start again.
- [Minecraft server won't start because of the wrong Java version](server-errors-and-how-to-fix-them/minecraft-server-wont-start-because-of-wrong-java-version.md): Seeing UnsupportedClassVersionError on start? Set the correct Java image in Eternyx Dashboard, save, then restart the Minecraft server.
- [Minecraft server won't start because of a plugin](server-errors-and-how-to-fix-them/minecraft-server-wont-start-because-of-a-plugin.md): Server fails after a plugin install or update? Find the bad plugin in the console and latest.log, then check version, dependencies, and remove it if needed.
- [Minecraft server crashes due to an incompatible world](server-errors-and-how-to-fix-them/minecraft-server-crashes-due-to-incompatible-world.md): Server dies while loading the world after a version change? Back up first, check core compatibility, and avoid unsafe downgrades.
- [Minecraft server crashes due to lack of memory](server-errors-and-how-to-fix-them/minecraft-server-crashes-due-to-lack-of-memory.md): Server crashing or restarting with OutOfMemoryError? Spot the RAM problem, trim load, and upgrade memory in Eternyx Dashboard when you need it.
- [Minecraft server shows Connection Refused](server-errors-and-how-to-fix-them/minecraft-server-shows-connection-refused.md): Cannot connect and see Connection Refused? Check that the server is running, verify IP and port, then read the console for startup failures.
- [Minecraft server won't start because of a mod: missing dependency or wrong version](server-errors-and-how-to-fix-them/minecraft-server-wont-start-because-of-a-mod.md): Your Fabric or NeoForge server won't start after adding a mod? Find the mod that's missing something in the console and fix it in the Mod installer.
- [Minecraft server crashes because of a client-only mod](server-errors-and-how-to-fix-them/minecraft-server-crashes-because-of-a-client-only-mod.md): Your modded server won't start and the console says invalid dist DEDICATED_SERVER? A client-only mod is on the server. Find it and turn it off.
- [Can't log in to a Minecraft server: Failed to verify username and Invalid session](server-errors-and-how-to-fix-them/minecraft-server-shows-failed-to-verify-username.md): A player can't join because of Failed to verify username, Invalid session or Authentication servers are down? What these messages mean and what to do.

## Server settings

- [Enable warez / offline mode on a Minecraft server](server-settings/how-to-enable-warez-offline-mode-on-a-minecraft-server.md): Stop the server, set online-mode=false, do a full start, then install AuthMe from the Plugins tab. On Vanilla switch to a plugin-capable fork first.
- [Enable or disable Locator Bar on a Minecraft server](server-settings/how-to-enable-or-disable-locator-bar-on-a-minecraft-server.md): From Java 1.21.6 you toggle Locator Bar with /gamerule. From 1.21.11 the name is locator_bar. There is no dashboard switch; hide-online-players is something else.
- [Add a datapack to a Minecraft server](server-settings/how-to-add-a-datapack-to-a-minecraft-server.md): Upload a zip that contains pack.mcmeta into world/datapacks, click Restart, then in Console run datapack list. For Minecraft 1.21.11 pack format is [94, 1].
- [Add a resource pack to a Minecraft server](server-settings/how-to-add-a-resource-pack-to-a-minecraft-server.md): Upload the zip to mc-packs.net, copy Download URL and SHA-1 HASH into the resource-pack lines in server.properties. Do not host the pack zip on Eternyx.
- [Set spawnpoint with a command on a Minecraft server](server-settings/how-to-set-spawnpoint-with-a-command-on-a-minecraft-server.md): In Console /setworldspawn x y z sets the world spawn, set respawn_radius to 0, and /spawnpoint sets a specific player spawn. Console has full OP rights.
- [Set a Minecraft server icon (server-icon.png)](server-settings/how-to-set-a-minecraft-server-icon.md): Prepare a 64×64 PNG named server-icon.png, upload it to the root in File browser next to server.properties, and restart. reload is not enough.
- [Set a flat world on a Minecraft server](server-settings/how-to-set-a-flat-world-on-a-minecraft-server.md): Stop the server, set level-type=flat in server.properties, rename or delete the world folder, then start again. Otherwise the old world stays.
- [Set up a Velocity proxy on a Minecraft server](server-settings/how-to-set-up-velocity-proxy-on-a-minecraft-server.md): Create a Velocity proxy, set modern forwarding, enter the Paper backend address, copy forwarding.secret, and give players only the proxy IP.
- [How to change the difficulty on a Minecraft server](server-settings/how-to-change-difficulty-on-a-minecraft-server.md): Change your Minecraft server's difficulty in Game settings and with /difficulty, so it applies at once and after a restart. What Peaceful to Hard changes.
- [Change the player slot count on a Minecraft server](server-settings/how-to-change-player-slots-on-a-minecraft-server.md): Change max-players in server.properties. Slot recommendations, proxy limits, and common mistakes are covered in this short Eternyx wiki guide.
- [How to reset the world on a Minecraft server](server-settings/how-to-reset-the-world-on-a-minecraft-server.md): Reset your Minecraft server's world with the same seed or a new one, regenerate only the Nether or the End, and see what changing the software does to it.
- [How to make a void world on a Minecraft server: 3 ways](server-settings/how-to-make-a-void-world-on-a-minecraft-server.md): An empty void world for a lobby, skyblock or minigames: with the VoidGen plugin, as an extra world in Multiverse-Core, or without plugins in server.properties.

## Features

- [Server console](features/server-console.md): Watch your server's live output and run commands from your browser. Start, restart or stop it, search the log and filter out chat or join messages.
- [Player management](features/player-management.md): See every player with their inventory, health and position, and handle items, teleports, kicks, bans, ops and the whitelist without a single command.
- [File browser and editor](features/file-browser.md): Manage every file on your Minecraft server in the dashboard: upload whole worlds, archive and extract, and edit plugin configs in a tabbed editor.
- [Backups](features/backups.md): A backup is a copy of your whole server you can go back to at any time. It's made while the server runs, takes seconds and doesn't use your plan's disk.
- [Scheduled tasks](features/scheduled-tasks.md): Schedules take care of regular backups, restarts and commands for you, even when you're away. Build one from a template in a few clicks.
- [Plugin installer](features/plugin-installer.md): Find, install and update plugins on your Minecraft server in one click, straight from Modrinth and Hangar, with no files to download or upload.
- [Mod installer](features/mod-installer.md): Find and install server mods for Fabric, Forge and NeoForge from Modrinth in one click, with no files to download or upload and voice chat ports set up for you.
- [Modpack installer](features/modpack-installer.md): Set up a Minecraft server with a whole modpack from CurseForge, Modrinth or FTB in a few clicks, or upload your launcher export. A backup comes first.
- [Activity log](features/activity-log.md): The activity log shows who did what on your server, when, and exactly what changed. See a file edit line by line and undo it in one click.
- [DDoS protection](features/ddos-protection.md): Every Eternyx server is protected against DDoS attacks around the clock at no extra cost. What's behind it, what it handles and what to do if you're hit.
- [Game settings](features/game-settings.md): Change your Minecraft server's most-used options with switches and sliders in Game settings, without editing server.properties by hand.
- [Change server software](features/change-server-software.md): Move your Minecraft server to another version or software, from Paper and Purpur to Fabric, Forge or a proxy, in minutes and without a new server.
- [Change Java version](features/change-java-version.md): Switch the Java your Minecraft server runs on in one click, without reinstalling or losing your world, and see first which plugins would stop working.
- [SFTP access](features/sftp-access.md): Open your Minecraft server's files in a program on your computer, like FileZilla or WinSCP. Great for big uploads such as a whole world or all your plugins.
- [Database management](features/database-management.md): Create a MySQL database for your Minecraft server's plugins in one click, with no database server of your own. Up to 5 databases on every server.
- [Network settings](features/network-settings.md): Give your Minecraft server another port in one click for Simple Voice Chat, Geyser or a web map, open for TCP and UDP, without contacting support.
- [Subusers](features/subusers.md): Let admins and friends into your server as subusers. Each signs in with their own account and gets only the permissions you choose, no password sharing.
- [Server list](features/server-list.md): See all your servers in one place, extend them or change their plan without contacting support, and check how many paid days each one has left.
- [Credit and payments](features/credit-and-payments.md): Credit is money on your account that pays for your servers, whether it comes from the affiliate program or from compensation. It's always used first.
- [Support tickets](features/support-tickets.md): Open a support ticket and get an answer to your server problem within seconds, day or night. Our AI assistant Alfred replies first and fixes most issues.
- [AI assistant: Alfred](features/ai-assistant-alfred.md): Alfred is our AI assistant for Minecraft servers. He looks at your server himself and fixes the problem instead of just telling you what to try.
- [Account settings](features/account-settings.md): Account settings bring your language, email and Discord notifications, security, billing details and purchases with invoices together in one place.

## How this repository is maintained

The articles are written and edited in the Eternyx content system and published here automatically, so changes made here directly would be overwritten. To report a mistake or suggest an article, [open an issue](https://github.com/eternyxhosting/docs/issues) or email podpora@eternyx.cz.

## About Eternyx

Eternyx is a Minecraft server hosting company run by SLENK Industries s. r. o. Its servers run on AMD Ryzen 9 hardware with NVMe storage in Prague. Every plan includes 15 backups with no expiry, DDoS protection and support 7 days a week.

## License

The text is licensed under [CC BY 4.0](LICENSE). You can share and adapt it for any purpose if you credit Eternyx and link to this repository. Screenshots and images are hosted by Eternyx and are not covered by the license.
