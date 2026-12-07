# AI assistant: Alfred

Alfred is our AI assistant for Minecraft servers who **looks at your server himself and fixes the problem** instead of just giving advice.
He reads your server's log, console, settings, crash reports and mods, finds the cause and suggests a fix that you confirm with one click and can undo at any time. He can bring a crashed server back up and keep an eye on it until it's running again, measure lag with spark, and remember what he's learned about you, so he never asks twice.

![Alfred's fix card with both steps done: Switch Java 21 → 25 with an Undo button, then Start the server](https://cdn.eternyx.eu/0d8e8da4-3332-4784-94cd-35329fc409b8.png)

## How it works

### Where do I find Alfred?
In **Support**. He answers every new ticket first, usually within seconds, day or night. On the Eternyx website he also answers questions before you buy (which plan to pick, what a server can handle).

### What does he look at on my server?
What an experienced admin would check: the log and console, crash reports, server settings, installed plugins and mods, the Java version and the load. Under his reply, **What I checked** shows where he looked.

### Does he change anything on his own?
No, he only looks. He suggests every change as a card with steps and only carries it out once you confirm. Before a risky change (restoring a backup, switching software) he backs up the server himself.

## What Alfred can do

- **Find the cause**: reads the log and crash reports and tells you what's crashing the server (a missing mod, the wrong Java version, a corrupted file, not enough memory)
- **Fix it in one click**: switch Java, edit a config, install a missing mod, update the software, unzip or delete files, restore a backup
- **Bring a crashed server back up**: starts it and watches it until it's running again; if it crashes again, he moves on to the next step
- **Measure lag**: runs a profile with spark and works out from the result what's slowing the server down
- **Set up the server for you**: open a port for a plugin, create a [schedule](scheduled-tasks.md), help you choose a plan

## One-click fixes

When Alfred finds a fix, he shows it as a card listing exactly what he'll do. Click **Apply …** and the steps run in the order shown, stopping if one fails. A finished step has an **Undo** button that reverts it.

> [!TIP]
> Under every reply Alfred asks **Did this solve it?** Click **Not yet** and he keeps looking.

## Memory

Alfred keeps short notes on your tickets (which servers you have, what you've already tried) so he doesn't have to ask you again. You can delete them in [account settings](account-settings.md), under **Security** › **Assistant Alfred's notes**.

## Handing over to a person

When Alfred is stuck, or when it's something only a person may handle (a refund, an invoice correction, a smaller plan in another line), he hands the ticket to our team. You can ask for that yourself at any time with **Talk to a person** at the top right of the ticket. There's more about tickets in [Support tickets](support-tickets.md).

## FAQ

### Can I trust Alfred not to break my server?
Yes. Alfred doesn't change anything without your confirmation: you see every change as a card first, and you can undo it. Before bigger changes he backs up the server himself.

### Does Alfred speak English?
Yes. He replies in the language you write to him in.

### Can I talk to a person straight away?
Yes, with **Talk to a person** in the ticket.

### Why can't Alfred see my server?
The ticket has no server linked to it, or you don't have access to that server. Tell him the name of the server you need help with.

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/ai-asistent-alfred) · [Slovenčina](https://eternyx.sk/wiki/funkcie/ai-asistent-alfred) · [Deutsch](https://eternyx.de/wiki/funktionen/ki-assistent-alfred) · [Polski](https://eternyx.pl/wiki/funkcje/asystent-ai-alfred) · [Magyar](https://eternyx.hu/wiki/funkciok/ai-asszisztens-alfred) · [Français](https://eternyx.fr/wiki/fonctionnalites/assistant-ia-alfred)
