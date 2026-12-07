# SFTP access

With SFTP you **open your server's files in a program on your own computer**, like FileZilla or WinSCP.
It's handy for big transfers, such as uploading a whole world or downloading all your plugins at once, and for editing files in your favorite editor. The connection is encrypted, and everyone with SFTP access to the server has their own login.

![Settings › SFTP: Host, Port 2022, Username and the Password field with the Reset SFTP password button](https://cdn.eternyx.eu/38c0892f-9c95-4b35-b347-e4ae18abb788.png)

## How it works

### What do I need?
An SFTP client, for example FileZilla (Windows, macOS, Linux), WinSCP (Windows) or Cyberduck (macOS). For most file work you don't need SFTP at all, though: you can upload, edit and archive files right in the [File browser](file-browser.md).

### Does the server need to be running?
No, you can connect to a stopped server too. The one exception: while a backup of a stopped server is running, SFTP is unavailable until the backup finishes.

### Who can use it?
The server owner and [subusers](subusers.md) with the **SFTP access** permission. Each of them sees their own username and password on this page. If you take the permission away from a subuser, their open SFTP connections end right away.

## Login details

**Settings** › **SFTP** has everything you need to enter in your SFTP client:

| Field | What to enter in the client |
|---|---|
| **Host** | the server's address, for example `game01.eternyx.cz` |
| **Port** | `2022` |
| **Username** | your username for this server |
| **Password** | the password you get with the **Reset SFTP password** button |

In the client, choose the **SFTP** protocol (not FTP). For a step-by-step walkthrough, see the guide Connect to a Minecraft server over SFTP.

## Password

The dashboard won't show you your password again later. **Reset SFTP password** creates a new one and shows it **only once**, right after the reset. Copy it with **Copy** and save it in your client.

> [!WARNING]
> The reset happens as soon as you click, and the old password stops working. If you saved the password in FileZilla or another program, replace it there too.

## FAQ

### Can I upload a world over SFTP?
Yes. For big worlds it's often easier: the client uploads whole folders and picks up where it left off if the connection drops. Stop the server while you upload the world.

### Why can't I see my password?
The password only appears once, right after a reset. If you didn't save it, click **Reset SFTP password** to get a new one.

### Why won't FileZilla connect?
Check that you chose the SFTP protocol (not FTP) and port `2022`, and that the password isn't an old one. If you've reset it since, only the new one works.

### Can I give a friend SFTP access without sharing my password?
Yes. Add them as a [subuser](subusers.md) with the **SFTP access** permission. They get their own username and password, and you can take the access away at any time.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/pristup-pres-sftp) · [Slovenčina](https://eternyx.sk/wiki/funkcie/pristup-cez-sftp) · [Deutsch](https://eternyx.de/wiki/funktionen/sftp-zugang) · [Polski](https://eternyx.pl/wiki/funkcje/dostep-przez-sftp) · [Magyar](https://eternyx.hu/wiki/funkciok/sftp-hozzaferes) · [Français](https://eternyx.fr/wiki/fonctionnalites/acces-sftp)
