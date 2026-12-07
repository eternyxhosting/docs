# Scheduled tasks

Schedules **take care of regular backups, restarts and commands for you**, even when you're not around.
You build a schedule from a template in a few clicks. It then warns players before a restart with a countdown in the chat, cleans up its own old backups and shows how every run went, console output included.

![Schedules: the timeline for the next 24 hours at the top, below it the schedules Nightly restart, Weekly backup and Save the world with their next run and switch](https://cdn.eternyx.eu/08e1c623-0e11-4696-b00d-f4b9160e19f7.png)

## How it works

### Does the server need to be on?
It depends on the schedule. Schedules run on our end, so you don't need to be logged in. Its [rules](#rules) decide whether it runs only while the server is on, or only when nobody is playing. The **Start** step, on the other hand, only does something when the server is off.

### What happens to players?
During a **Restart** step, the server is down for about 40 seconds. After **Stop**, the server stays off until you start it again. Players don't notice backups or commands. Before a restart or a stop, a schedule can warn them with a countdown (see [In the game](#in-the-game)).

### How many schedules can I have?
Up to 20 per server, each with up to 12 steps. The shortest interval is 5 minutes. Backups made by schedules count toward the server's 15 [backup](backups.md) slots.

### Who can use it?
The server owner and [subusers](subusers.md) with **See schedules** (view only) or **Manage schedules** (create, change and run).

## Schedule list

At the top is the timeline: what runs in the next **24 hours** or **7 days**, or everything in the **Agenda** view. Below it are your schedules with their steps, recent runs and the time of the next run. The switch pauses a schedule without deleting it. The **⋯** menu has **Edit**, **Run now**, **Test run**, **Skip next run**, **Pause**, **Duplicate**, **Runs** and **Delete**.

## New schedule from a template

Click **New schedule** and pick a template. Before you save, you can change the time, the warning and every step:

- **Nightly restart**: warns players 5 minutes ahead, backs up the world and restarts the server at 04:00
- **Save the world**: sends `save-all` every 30 minutes while players are online
- **Weekly backup**: backs up the world every Sunday at 03:00 and keeps the last 4 backups
- **Morning start**: starts the server at 07:00 on weekdays
- **Restart when empty**: restarts the server every day at 05:00, but only when nobody is online
- **Blank**: you pick every step yourself

![Schedule editor filled in from the Nightly restart template: every day at 04:00, the steps Warn players, Back up and Restart, and the summary with the next run on the right](https://cdn.eternyx.eu/8d874dca-59a0-4b16-bb84-46a42040ef12.png)

On the right, the editor sums up the whole schedule in one sentence and shows the **Next run**. **Minute by minute** shows when each step happens during a run, and **Next runs** lists the upcoming dates. **Create schedule** saves it; saving alone doesn't start anything.

> [!TIP]
> Don't feel like building it yourself? Click **Ask Alfred** and describe what you want, for example "restart with a backup every night at 4". [Alfred](ai-assistant-alfred.md) suggests the schedule, and all you do is approve it.

## Automatic backups

The most common schedule is a regular backup. Add a **Back up** step and set how many backups to keep under **Keep the last**. When the schedule makes a new backup and goes over that number, it deletes its oldest one. It never touches any other backups, such as the ones you made by hand.

![Adding a Back up step to a blank schedule: the options Keep the last 3 backups, Lock these backups and the Backup slots on this server overview](https://cdn.eternyx.eu/fbd99d5c-213f-4ae9-995e-d5f648921688.gif)

- **Keep all**: the schedule never deletes anything. Once all 15 slots are full, its runs fail.
- **Lock these backups**: the schedule's backups are locked, so not even the schedule itself deletes them. You can unlock them on the Backups tab.
- **Name**: backups are named after the schedule, the date and the time, for example "Nightly restart 2026-12-08 04:00".

> [!TIP]
> A schedule with a **Back up** step never deletes a backup it didn't make. When there are no free slots left, the run ends with an error. You'll see it under Runs, or get a Discord message (see [Rules](#rules)).

## When it runs

Under **When**, use **Repeat** to choose how often the schedule runs:

- **Every few minutes** or **Every few hours**, optionally only between certain times and on certain days
- **Every day** at one or more times
- **Every week** on the days you pick
- **Every month** on a set date, on the last day of the month or on, say, the first Monday
- **Once**: the schedule turns itself off after it has run
- **Cron expression**, if you know cron

![Opening the Repeat menu with the options Every few minutes, Every few hours, Every day, Every week, Every month, Once and Cron expression](https://cdn.eternyx.eu/01272f63-569c-4c5e-b544-bb147e094b67.gif)

Times follow the **Time zone** you pick for the schedule and stay on local time when the clocks change for daylight saving.

## Steps

Under **What happens**, add the steps that run one after another. Drag them to change the order.

| Step | What it does |
|---|---|
| Warn players | a countdown in the chat, for example 5 min, 1 min and 10 s before a restart |
| Console command | anything you'd type in the console, such as `save-all` or `broadcast` |
| Back up | a backup of the server (see [Automatic backups](#automatic-backups)) |
| Restart | restarts the server; if it hangs, kills it after the time you set |
| Stop | stops the server, which stays off |
| Start | starts the server if it's off |
| Kill | shuts the server down at once without saving, only for a server that hangs |
| Wait | a pause between two steps, for example after `save-all` and before a backup |

## Rules

![Rules card: Run only when (The server is on), If a step fails (Stop the run / Keep going), Tell me (Never / When it fails / Every run) and Skip if the last run is still going](https://cdn.eternyx.eu/163aa541-6fba-4a19-8575-d3753c1e52d9.png)

- **Run only when**: **Always**, **The server is on**, **Nobody is online** or **Players are online**. If the condition isn't met, the run is skipped.
- **If a step fails**: **Stop the run** (safer, no restart without a backup) or **Keep going**.
- **Tell me**: a Discord message, if you've linked your Discord account in [account settings](account-settings.md).
- **Skip if the last run is still going**: keeps runs from piling up.

A run that starts up to 5 minutes late (after a restart on our side, for example) still goes ahead. Anything later is marked as missed.

## Test run and Run now

**Test run** runs a saved schedule once, right away, without the countdown. **Run now** runs it with the player warning: the countdown starts at once and the action follows when it ends. The scheduled run still happens as planned. **Skip next run** leaves out only the next upcoming run.

## Run history

The clock icon in the top right of Schedules opens **Runs**. It shows how many runs succeeded, failed or were skipped, and for each run who or what started it, how long it took and what the console replied. Runs are kept for 30 days.

![Runs: the summary of runs, failures and skipped runs, a list with skipped runs and a Run now run of Save the world, and the save-all console output on the right](https://cdn.eternyx.eu/fd0d6ced-d1ef-4dba-af7c-825b8a089fbe.png)

## In the game

The **Warn players** step sends players a countdown, for example "Server restarts in 5 minutes. Find a safe spot!". You choose the text and how it shows up: **Chat**, **Chat, no prefix**, **Title** in the middle of the screen, **Action bar** above the hotbar, or **Custom command**, such as `broadcast` from your plugin. The time in the message is written in the server owner's language.

## FAQ

### Can I set up automatic backups?
Yes, that's what most people use Schedules for. Take the **Weekly backup** template, or add a **Back up** step to your own schedule and set how many backups to keep.

### Can I restart the server every night?
Yes. The **Nightly restart** template warns players, backs up the world and restarts the server at 04:00. You can change the time.

### Can I run plugin commands?
Yes. The **Console command** step sends any command you'd type into the [console](server-console.md). You'll see the reply under Runs.

### Why didn't my schedule run?
Look in **Runs**. A run is skipped when the **Run only when** condition isn't met (the server was off, for example), when the previous run is still going, or when the schedule was paused.

### Why did the automatic backup fail?
There was no free backup slot left on the server. Delete old [backups](backups.md), or in the **Back up** step, replace **Keep all** with a number under **Keep the last**.

### Why can't I edit a schedule?
You don't have the **Manage schedules** permission. Ask the server owner to turn it on for you in [Subusers](subusers.md).

---

Part of the [Eternyx wiki](../README.md). Last updated 7 December 2026. License: [CC BY 4.0](../LICENSE).

Also in [Čeština](https://eternyx.cz/wiki/funkce/planovac-uloh) · [Slovenčina](https://eternyx.sk/wiki/funkcie/planovac-uloh) · [Deutsch](https://eternyx.de/wiki/funktionen/geplante-aufgaben) · [Polski](https://eternyx.pl/wiki/funkcje/harmonogram-zadan) · [Magyar](https://eternyx.hu/wiki/funkciok/feladatutemezo) · [Français](https://eternyx.fr/wiki/fonctionnalites/taches-planifiees)
