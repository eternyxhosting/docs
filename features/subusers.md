# Subusers

Let your admins and friends **into your server as subusers, without giving them your password**.
Everyone signs in with their own account. Give them a ready-made role from Helper to Co-owner in one click, or pick their permissions one by one, down to the commands they're allowed to type in the console. You can hide player IPs and passwords from their console, and you can change or take away their access at any time.

![The Invite subuser dialog: the Email field, the roles Helper, Moderator, Manager and Co-owner, and the Hide private info in their console switch](https://cdn.eternyx.eu/6ddcc384-3b7b-496d-b99d-48d0d6082f0e.png)

> [!NOTE]
> Only the server owner can add and manage subusers. You'll find them under **Settings** › **Subusers**.

## How it works

### What does a subuser need?
Their own Eternyx account. You send the invite to the email they signed up with; if there's no account with that email, you can't invite them. Once invited, the server shows up in their server list.

### What can a subuser never do?
Pay for or extend the server, change its plan, delete it, or manage other subusers. Those stay with the owner.

### Do subusers cost extra?
No. Subusers are included in the price of your server.

## Inviting a subuser

Click **Invite subuser**, enter their **Email**, pick a role and click **Send invite**.

| Role | What they can do |
|---|---|
| **Helper** | watch the console and players, start and restart the server |
| **Moderator** | everything a Helper can, plus type console commands, manage players and stop the server |
| **Manager** | everything a Moderator can, plus files, plugins, backups, schedules and settings |
| **Co-owner** | everything except billing, deleting the server and managing subusers |

## Custom permissions

Switch to **Advanced** to pick permissions one by one. They're sorted into groups (**Console**, **Players**, **Power**, **Files and SFTP**, **Plugins and mods**, **Backups**, **Databases**, **Network**, **Server settings**, **Schedules**, **Activity**). Open a group to see what each permission lets them do.

![Switching to Advanced and opening the Files and SFTP group with the permissions See and download files, Edit and upload files, Delete files and SFTP access](https://cdn.eternyx.eu/bc903c7e-59db-40ec-b352-095c0500c589.gif)

> [!TIP]
> With **Type commands** you can limit what a subuser may type in the console: **Any command**, **Only these** (say `kick`, `ban` and `tp`) or **Any except these**. Handy for moderators who shouldn't get their hands on `op` or `stop`.

## Console privacy

**Hide private info in their console** (when you invite someone, or later under **Edit**) hides player IPs, passwords typed with `/login` and other sensitive details from the subuser's console. Instead they see a gray **hidden** tag, for example `203.0.113.42 → hidden`. Rules that hide a whole line remove the line from their console altogether. You, the owner, always see everything, and subusers can't switch the hiding off themselves.

The rules under **Settings** › **Console privacy** decide what gets hidden. They apply to every subuser who has the hiding switched on.

![Console privacy: the built-in rules IP addresses, Passwords in /login and /register, Email addresses, Tokens and webhook URLs and Commands other people run switched on, Chat messages and Coordinates switched off, and below them Your rules with the Add rule button](https://cdn.eternyx.eu/30c19eaa-192c-436d-923d-ef5928157f48.png)

### Built-in rules

| Rule | What it hides |
|---|---|
| **IP addresses** | players' IP addresses |
| **Passwords in /login and /register** | passwords from login plugins |
| **Email addresses** | email addresses |
| **Tokens and webhook URLs** | tokens and webhook links, from Discord for example |
| **Commands other people run** | lines like "Steve issued server command: /home" |
| **Chat messages** | whole chat lines |
| **Coordinates** | player coordinates |

Each rule has its own switch. Your changes apply once you click **Save** in the bar at the bottom.

### Custom rules

Click **Add rule**. Type the text to look for into **Find** (or switch to **Pattern (regex)**), choose under **Then** whether to hide only the matching text (**Hide the text**) or the whole line (**Hide the whole line**), and give the rule a name. **Test** shows you right away how many lines from your console the rule would catch.

![The Add rule dialog: Find discord.gg/ as Text, Then Hide the text, Test with the number of matching lines from your recent console, and the Name Discord](https://cdn.eternyx.eu/f2752612-5680-40bc-bf7b-480b96a3d0dc.png)

> [!TIP]
> Subusers only see the rule's **Name**, not what it looks for. Pick a name that tells them what's being hidden, like "Discord invites".

> [!WARNING]
> The rules only cover the live [console](server-console.md). A subuser with access to files, SFTP or backups can read the same details in the log files. The dashboard warns you when you give someone one of those permissions.

## Editing and removing

The subuser list shows each subuser's role, whether console privacy is on for them and when they were last active. The **⋯** menu next to a subuser has **Edit** (to change their permissions) and **Remove**. A removed subuser loses access right away, open SFTP connections included.

To see what your subusers do on the server, check the [Activity log](activity-log.md).

## FAQ

### Can I give a friend access to just the console?
Yes. The **Helper** role lets them watch the console and start the server. If they should also type commands, make them a **Moderator**, or switch to **Advanced** and tick only the **Console** group.

### Can I give an admin the console without player IPs?
Yes. Turn on **Hide private info in their console** when you invite them, and keep the **IP addresses** rule on in **Console privacy**.

### Can I invite someone who doesn't have an account?
No. They need to sign up for Eternyx first. Then send the invite to the email they used.

### Will a subuser see my payments?
No. Billing, extending and changing the plan are for the server owner only.

### Do I see the hidden details too?
Yes. The owner always sees everything in the console.

### How do I take away a subuser's access?
Click **⋯** › **Remove** next to them in the list. They lose access immediately.

### Why does a subuser see IP addresses in the log files?
Privacy rules only cover the console. If they shouldn't see the logs, don't give them access to files, SFTP or backup downloads.

### Why can't I see the Subusers and Console privacy tabs?
You're not the server owner. Only the owner manages them.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/subuzivatele) · [Slovenčina](https://eternyx.sk/wiki/funkcie/subpouzivatelia) · [Deutsch](https://eternyx.de/wiki/funktionen/unterbenutzer) · [Polski](https://eternyx.pl/wiki/funkcje/poduzytkownicy) · [Magyar](https://eternyx.hu/wiki/funkciok/alfelhasznalok) · [Français](https://eternyx.fr/wiki/fonctionnalites/sous-utilisateurs)
