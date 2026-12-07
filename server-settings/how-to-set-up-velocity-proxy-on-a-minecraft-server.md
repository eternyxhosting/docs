# Set up a Velocity proxy on a Minecraft server

Velocity is a modern proxy. Players connect to one address. The proxy sends them to a lobby or a backend. It often replaces BungeeCord.

The backend stays a full Minecraft server (Paper, Purpur, Fabric) with its own world and plugins. Velocity does not run a world. It only forwards players. The world runs on the backend. Without at least one instance behind the proxy, players have nowhere to go.

## Velocity setup (quick overview)

1. In Eternyx Dashboard create a **Velocity** server if you do not have a proxy yet.
2. In `velocity.toml` set `player-info-forwarding-mode = "modern"`, and under `[servers]` enter the Paper backend address.
3. Copy the secret from `forwarding.secret`. Do not paste that value into this article.
4. On Paper set `online-mode=false` and enable the `proxies.velocity` block in `config/paper-global.yml`.
5. Players type **only the proxy IP**. Do not send them the backend address.

## 1. Do you need a proxy at all

Velocity makes sense when one of these is true:

- several game worlds as separate servers (lobby + survival + minigames)
- players should have one IP and switch modes inside
- backends run different Minecraft versions

A single Paper with one world does not need a proxy. Connect players straight to that server.

Start the backend first. Each one has its own plugins, world, and port. Velocity is only the entry.

If several services share the same machine, solve a second port here: How to add an extra port on a Minecraft server in Eternyx Dashboard.

## 2. Create a Velocity server

If you already have a proxy, skip the create wizard and go to `velocity.toml`.

For a new proxy, in the **Create server** wizard pick Minecraft, the **PROXY** package, and under **Software** pick **Velocity**. Leave a stable version, name it (for example `proxy`), and confirm. Then click **Start**. On first start Velocity creates `velocity.toml` and `forwarding.secret`.

On an existing server you can also switch the type to Velocity on the **Software** page (that overwrites the current fork, so take a backup first):

![Software page when choosing Velocity](https://cdn.eternyx.eu/cf39dc8e-9a06-4c6a-abbd-706ac899606a.png)

![Velocity card on Software](https://cdn.eternyx.eu/3a0111da-3cf9-47af-8ffe-0b73302654c4.png)

## 3. Set modern forwarding

Open the proxy and the **File browser** tab. In the root open `velocity.toml`.

![File browser root with velocity.toml](https://cdn.eternyx.eu/8f4065d1-9d06-43ce-87f5-046464543b77.png)

Find `player-info-forwarding-mode` and set:

```toml
player-info-forwarding-mode = "modern"
```

`modern` is the official Velocity forwarding for Minecraft 1.13+ clients. Save the file.

In the same file is the `[servers]` section. Each key is a backend name, the value is `host:port`:

```toml
[servers]
lobby = "game01.eternyx.cz:8040"
try = ["lobby"]
```

The `try` list is the first-attempt order. Save the file.

## 4. Forwarding secret and Paper

Open `forwarding.secret` in the proxy root and copy the value. Do not paste it into this article.

On the Paper backend:

1. Stop the server (**Stop**).
2. In `server.properties` set `online-mode=false`.
3. In `config/paper-global.yml` enable the `proxies.velocity` block and paste the same secret.

![Stop before editing online-mode](https://cdn.eternyx.eu/67fdc1db-ea17-479d-ad3c-1ff019a4eb65.png)

![online-mode false in server.properties](https://cdn.eternyx.eu/806ad75f-cf41-44a3-bd68-8161205ad720.png)

Then start the backend and the proxy. Players get only the proxy address (copy from the **IP ADDRESS** card):

![IP ADDRESS card for the proxy](https://cdn.eternyx.eu/b783f32a-c9be-4020-89c2-45dc342a6beb.png)

Also check Java on the proxy under **Settings** → **Docker images**. Velocity often needs Java 21: How to change the Java version on a Minecraft server in Eternyx Dashboard.

## Common problems

### Players go to the backend IP

Give only the proxy IP. Do not expose the backend port publicly.

### Unable to verify player details / invalid forwarding

The secret does not match, or Paper does not have `proxies.velocity` enabled. Copy the value from `forwarding.secret` again, save, and restart both servers.

### Proxy runs, but there is nowhere to go

The backend is down or the address in `[servers]` is wrong. Start Paper first and check the host:port pair.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-nastavit-velocity-proxy-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-nastavit-velocity-proxy-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/velocity-proxy-auf-einem-minecraft-server-einrichten) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/konfiguracja-proxy-velocity-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/velocity-proxy-beallitasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-configurer-un-proxy-velocity-sur-un-serveur-minecraft)
