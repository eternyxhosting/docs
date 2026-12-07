# Network settings

Network settings **let you give your server another port in one click**, without contacting support.
Plugins and mods like Simple Voice Chat, Geyser or web maps need extra ports. Every port is open for TCP and UDP right away, and for well-known plugins the dashboard can even allocate the port and set it up for you.

![Settings › Network: the Address section with the server address, and Ports with the primary port 25626 and port 25627 for Simple Voice Chat, each with Edit note, the extra port also with Set primary and a trash icon](https://cdn.eternyx.eu/2f6ae177-e126-4652-b187-26a423fc4c24.png)

## How it works

### What's an extra port for?
Players join your server through the **primary** port. It's part of the server address you see at the top under **Address**, for example `isidore.p.eternyx.cz:25584`. Some plugins and mods need a port of their own, though: voice chat, Geyser for Bedrock players, web maps (BlueMap, Dynmap) or voting plugins (NuVotifier).

### Do I need to open the port in a firewall?
No. Every port is forwarded to your server for both TCP and UDP; there's nothing else to set up.

### How many ports can I have?
That depends on your plan. When you reach the limit, you'll see "Your plan doesn't allow more ports."

### Who can use it?
The server owner and [subusers](subusers.md) with the **See ports** (view only) or **Change ports** permission.

## Allocating a port

Click **Allocate port**. The new port shows up in the list right away ("Port allocated successfully."). Then put the port number into the plugin's or mod's config and restart the server.

![Clicking Allocate port adds a new port to the list and the message Port allocated successfully. appears](https://cdn.eternyx.eu/25c6313c-7226-4344-b31d-b5ef72c0b5e0.gif)

> [!TIP]
> For Simple Voice Chat, Plasmo Voice, Geyser, BlueMap, Dynmap, squaremap, Pl3xMap, Plan, NuVotifier and Create Track Map, the dashboard can do this for you. When you install one in the [Plugin installer](plugin-installer.md), leave **Set up a port for …** ticked; for one that's already installed, click **Set up port** under it in your plugin list. The dashboard allocates a port, writes it into the plugin's config and labels the port with the plugin's name.

## Port note

**Edit note** lets you write down what a port is for, such as "Simple Voice Chat" or "BlueMap". A few months from now you'll still know which port belongs to what.

## Primary port and removing a port

**Set primary** makes an extra port the server's main port, the one players join on. Remove an extra port with the trash icon; the primary port can't be removed.

> [!WARNING]
> When you change the primary port, the address players type into Minecraft changes too, so send them the new one. A removed port stops working at once, and the plugin that used it can no longer be reached.

## FAQ

### Can I add a port for Geyser so Bedrock players can join?
Yes. Install Geyser in the Plugin installer and leave **Set up a port for Geyser** ticked: the dashboard allocates its port and sets it up. Bedrock players then connect to your server's address with that port.

### Can I pick a specific port number?
No. The port is assigned automatically from your server's free ports.

### What do I put in the plugin's config?
The number from the **Port** column. Inside the server the port has the same number as outside, so you can enter it in the plugin's config exactly as it appears in the list.

### Why can't I add another port?
Your plan doesn't allow any more ports. Remove a port you don't need, or move to a [bigger plan](server-list.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/nastaveni-site) · [Slovenčina](https://eternyx.sk/wiki/funkcie/nastavenia-siete) · [Deutsch](https://eternyx.de/wiki/funktionen/netzwerkeinstellungen) · [Polski](https://eternyx.pl/wiki/funkcje/ustawienia-sieci) · [Magyar](https://eternyx.hu/wiki/funkciok/halozati-beallitasok) · [Français](https://eternyx.fr/wiki/fonctionnalites/parametres-reseau)
