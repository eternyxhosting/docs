# Database management

In Database management you **create a MySQL database for your plugins in one click**, without running a database server of your own.
Plugins like LuckPerms, CoreProtect or economy plugins reach their data faster there and store it more safely than in files, and several servers can share one database, for example all the servers behind a proxy.

![Settings › Databases: two databases, sajdly4do_luckperms and sajdly4do_coreprotect, with their username, Remote %, host infra01.eternyx.cz:7894, creation date and the Reset password and delete buttons](https://cdn.eternyx.eu/42e01fb8-b1e1-482c-b6ac-77c28e977e3f.png)

## How it works

### What do I need a database for?
Only for plugins or mods that can use one (their config has an option like `storage-method: mysql`). Most plugins work fine without one and save their data in files. A database pays off for plugins with lots of data (CoreProtect, LuckPerms across several servers, economy plugins, statistics).

### What kind of database is it?
MySQL/MariaDB. It runs on our database server, not on your Minecraft server's disk, so it doesn't take up any of your plan's storage.

### How many databases can I have?
Up to 5 per server, on every plan. Once you reach the limit, you see "Your plan doesn't allow more databases."

### Who can use it?
The server owner and [subusers](subusers.md) with these permissions:

| Permission | What it allows |
|---|---|
| See databases | see the list of databases |
| See database passwords | see the passwords |
| Create and delete databases | create and delete databases and reset their passwords |

## Creating a database

Click **Create database**, enter a **Name** and confirm with **Create**. The password appears right after that, but only once, so copy it with **Copy password**.

![The Create database window with the Name field (essentials) and the Remote field (%)](https://cdn.eternyx.eu/0b30e2e5-48cc-4cc1-86f7-e82ee86084a7.png)

**Remote** sets where connections to the database may come from. `%` means from anywhere, which you need when you connect both from a plugin and from your computer. To restrict access, enter a specific IP address.

> [!TIP]
> Both the database name and the username start with your server's code (for example `sajdly4do_luckperms`). Always copy them into the plugin's config exactly as the list shows them.

## Connecting a plugin

The list has everything the plugin needs:

| In the plugin's config | Where to find it |
|---|---|
| host / address | **Host**, the part before the colon (`infra01.eternyx.cz`) |
| port | **Host**, the number after the colon (`7894`) |
| database | **Name** |
| username | **Username** |
| password | the password you got when you created the database or clicked **Reset password** |

Restart the server after you save the config.

## Password

The password is only shown once. If you lose it, click **Reset password**: you get a new one, and the old one stops working.

> [!WARNING]
> After a reset, the plugin can't connect to the database with the old password. Put the new password in its config right away and restart the server.

## Deleting a database

The trash icon deletes the database and all its data once you confirm. A deleted database can't be brought back, and the server's [backups](backups.md) don't include databases.

## FAQ

### Can I connect to the database from my computer?
Yes, for example with HeidiSQL, DBeaver or MySQL Workbench, as long as the database's **Remote** is `%` or your IP address.

### Can I use one database for several servers?
Yes. Enter the same details in the plugin's config on every server, for example so LuckPerms shares permissions between them.

### Are databases backed up with the server?
No. The server's [backups](backups.md) only contain the server's files. You can export the data from the database with a database client.

### Why don't I see the Create database button?
You don't have the **Create and delete databases** permission. Ask the server owner to give it to you.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/sprava-databazi) · [Slovenčina](https://eternyx.sk/wiki/funkcie/sprava-databaz) · [Deutsch](https://eternyx.de/wiki/funktionen/datenbankverwaltung) · [Polski](https://eternyx.pl/wiki/funkcje/zarzadzanie-bazami-danych) · [Magyar](https://eternyx.hu/wiki/funkciok/adatbazis-kezeles) · [Français](https://eternyx.fr/wiki/fonctionnalites/gestion-des-bases-de-donnees)
