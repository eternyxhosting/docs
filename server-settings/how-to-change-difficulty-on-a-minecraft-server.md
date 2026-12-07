# How to change the difficulty on a Minecraft server

Difficulty decides whether hostile mobs attack players and whether players can starve to death. It applies to the whole server, to every player at once. A new Eternyx server starts on **Easy**.

## What each difficulty changes

| Difficulty | Value | Hostile mobs | Player with an empty hunger bar |
|---|---|---|---|
| **Peaceful** | `peaceful` | don't spawn, the ones in the world vanish at once | hunger doesn't drop |
| **Easy** | `easy` | yes | loses at most half their health |
| **Normal** | `normal` | yes | is left with half a heart |
| **Hard** | `hard` | yes | starves to death |

Animals such as cows or sheep stay on every difficulty.

## Change the difficulty

You set the difficulty in two places: in **Game settings**, so it survives a restart, and in the **Console**, so it applies right away.


1. Open your server and the **Settings** tab. **Game settings** opens.
2. Under **Gameplay**, next to **Difficulty**, click the new difficulty, for example **Hard**.
3. At the bottom, click **Save**. You don't need to restart for this.
4. Open the **Console** tab, type `difficulty hard` and press Enter.


![In Game settings, Hard is clicked next to Difficulty, then Save, and Saved appears at the top](https://cdn.eternyx.eu/4c2809cc-036d-448e-bff4-8dafa7943066.gif "The server uses the difficulty from Game settings the next time it starts.")

![difficulty hard is typed into the Console and the server answers The difficulty has been set to Hard](https://cdn.eternyx.eu/0748d623-7fa1-4e4e-9617-ca7dc9b088be.gif "The command in the Console changes the difficulty for every player at once.")

Instead of `hard` you can type `peaceful`, `easy` or `normal`. To see the server's current difficulty, type `difficulty` with no value.

> [!NOTE]
> Why two places: each server software remembers the difficulty differently. Paper saves it in the world, so the command lasts after a restart and Paper only uses the difficulty from Game settings for a new world. Vanilla reads the difficulty from Game settings at every start and forgets the command. Set both to the same value and the difficulty holds on any server.

## Change the difficulty in the game

An operator can also change the difficulty right in the game by typing `/difficulty hard` in chat. A player without [operator rights](../general-guides/how-to-give-a-player-op-on-a-minecraft-server.md) can't use the command. The answer comes in the game's language.

![In-game chat with the answer The difficulty has been set to Hard, other players standing around](https://cdn.eternyx.eu/2b2c09a9-db0b-46e4-af77-fae38e29269b.png "The answer to /difficulty hard in the English version of the game.")

In the game the change applies at once, just like in the Console. To keep it after a restart, set the same difficulty in Game settings too.

## Frequently asked questions

### After a restart the server is back on the old difficulty. Why?

The difficulty is set in only one of the two places. On Paper, change it with `difficulty` in the Console; on Vanilla, in **Game settings**. The safest is both, as in the steps above.

---

Part of the [Eternyx wiki](../README.md). Last updated 19 September 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/nastaveni-serveru/jak-zmenit-obtiznost-na-minecraft-serveru) · [Slovenčina](https://eternyx.sk/wiki/nastavenie-servera/ako-zmenit-obtiaznost-na-minecraft-serveri) · [Deutsch](https://eternyx.de/wiki/server-einstellungen/schwierigkeitsgrad-auf-einem-minecraft-server-aendern) · [Polski](https://eternyx.pl/wiki/ustawienia-serwera/zmiana-poziomu-trudnosci-na-serwerze-minecraft) · [Magyar](https://eternyx.hu/wiki/szerverbeallitasok/nehezsegi-szint-modositasa-minecraft-szerveren) · [Français](https://eternyx.fr/wiki/reglages-du-serveur/comment-changer-la-difficulte-sur-un-serveur-minecraft)
