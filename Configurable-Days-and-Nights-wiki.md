Configurable Days and Nights is a Fabric mod that lets you set how long day and night last in Minecraft, separately, in minutes. This page covers installing it, changing the settings, and fixing common problems.

**On this page**

- [Which version do I need?](#which-version-do-i-need)
- [Install](#install)
- [Change the settings in singleplayer](#change-the-settings-in-singleplayer)
- [Change the settings on a server](#change-the-settings-on-a-server)
- [Presets](#presets)
- [Config file](#config-file)
- [How it works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [Uninstall](#uninstall)
- [FAQ](#faq)

## Which version do I need?

| Minecraft | Mod version | Settings screen location |
|---|---|---|
| 26.3 | 1.1.0 | Pause menu → World Options |
| 26.2 | 1.0.1 | Pause menu → Options → World Options |

Both need Fabric Loader 0.20.1 or newer and Java 25, which comes with the Minecraft launcher. Fabric API is not needed.

Download the jar from the [Releases page](https://github.com/ZeroPointGaming/Configurable-Days-and-Nights/releases).

## Install

**Singleplayer**

1. Install [Fabric Loader](https://fabricmc.net/use/) for your Minecraft version.
2. Put the mod's jar in your `mods` folder.
3. Start the game.

**Server**

1. Put the jar in the `mods` folder of your Fabric server.
2. Restart the server.

Players don't need the mod to join.

Until you change the settings, days last 40 minutes and nights last 10.

## Change the settings in singleplayer

You don't need commands or cheats turned on.

1. Open your world and press **Esc**.
2. Open **World Options**. On 26.2, click **Options** first.
3. Click **Day and Night Length...**
4. Pick a preset, or drag the **Day** and **Night** sliders.
5. Click **Done**. The change applies right away.

![The Day and Night Length settings screen](https://raw.githubusercontent.com/ZeroPointGaming/Configurable-Days-and-Nights/master/screenshots/settings-screen.png)

The sliders go from 1 minute to 24 hours, plus **Never ends**. For a value in between, such as 7.5 minutes, use the [config file](#config-file).

The settings apply to all your singleplayer worlds, not just the open one.

## Change the settings on a server

Use the `/daylength` command. It needs operator permission (level 2), the same as `/time`. In the server console, leave off the `/`.

| Command | What it does |
|---|---|
| `/daylength query` | Shows the current lengths |
| `/daylength preset <name>` | Switches to a [preset](#presets) |
| `/daylength set <dayMinutes> <nightMinutes>` | Sets your own lengths. `0` means never ends |

Examples:

| Goal | Command |
|---|---|
| 30-minute days and 5-minute nights | `/daylength set 30 5` |
| Days that never end | `/daylength preset endless_day` |
| Back to normal Minecraft timing | `/daylength preset vanilla` |

Changes apply right away and are saved to the config file, so they stay after a restart. The command also works in singleplayer worlds with commands turned on.

## Presets

| Preset | Day | Night |
|---|---|---|
| `vanilla` | 10 min | 10 min |
| `longer_days` | 40 min | 10 min |
| `long_both` | 40 min | 40 min |
| `short_nights` | 20 min | 5 min |
| `long_nights` | 10 min | 40 min |
| `endless_day` | never ends | 10 min |
| `endless_night` | 10 min | never ends |
| `custom` | your number | your number |

An endless day or night starts when the clock next reaches it. To get there now, use `/time set day` or `/time set night`.

## Config file

The file is `config/configurabledaysnights.json`, inside your game folder or server folder. The mod creates it the first time the game starts.

```json
{
  "preset": "custom",
  "dayMinutes": 40,
  "nightMinutes": 10,
  "_presets": "vanilla, longer_days, long_both, short_nights, long_nights, endless_day, endless_night, custom",
  "_help": "A preset other than custom overrides the two numbers. 0 minutes means never ends."
}
```

| Setting | Values | Notes |
|---|---|---|
| `preset` | Any name from the [preset table](#presets) | Must be `custom` for the two numbers below to be used |
| `dayMinutes` | `0.01` to `100000`, or `0` for never ends | Decimals are allowed |
| `nightMinutes` | `0.01` to `100000`, or `0` for never ends | Decimals are allowed |

The mod ignores `_presets` and `_help`. They are reminders for you.

You can edit the file while a world or server is running. The change applies within about 5 seconds of saving. In singleplayer, the game has to be unpaused.

## How it works

Minecraft's day cycle is 24,000 clock ticks: the first half is day and the second half is night. At normal speed, each half takes 10 minutes. The mod changes the speed of the Overworld clock at the start of each half, using the same clock speed that `/time rate` controls:

> speed = 10 ÷ minutes

A 40-minute day runs the clock at 0.25 speed, and a 5-minute night runs it at 2. The game sends this speed to every player, which is why the sky moves smoothly without the mod installed on their side.

- **Sunset and sunrise:** "day" and "night" are exact halves of the clock, so part of the sunset and sunrise falls in each.
- **Never ends:** the clock runs at 0.00001 speed, the slowest the game allows. Half a day would take about two years.
- **Server lag:** lengths assume the normal 20 ticks per second. If a server runs slower than that, days and nights take longer.

## Troubleshooting

**The Day and Night Length button is missing**

- The button only appears for the owner of a singleplayer world. On a server, use [`/daylength`](#change-the-settings-on-a-server).
- Check the [version table](#which-version-do-i-need). The menu is in a different place on 26.2, and version 1.0.0 doesn't have the screen.

**`/daylength` is an unknown command**

You need operator permission on a server, or commands turned on in singleplayer. If you have that, check that the jar is in the server's `mods` folder and that the server runs Fabric.

**My numbers in the config file are ignored**

Set `preset` to `custom`. Every other preset uses its own numbers.

**The lengths went back to 40 and 10**

The config file has a mistake in it, such as a missing comma, a misspelled preset or a number out of range. Look for a `Configurable Days and Nights: could not read` warning in `logs/latest.log`, which says what's wrong. Fix the file, or delete it and the mod makes a new one with the default settings.

**I can't find the config file**

Look in the `config` folder of the game folder you actually launch. Launchers with separate profiles or instances give each one its own folder.

**I used `/time rate` and the speed changed back**

The mod sets its own speed again at the next change between day and night, or when the settings change. Use `/daylength set` instead.

## Uninstall

Minecraft saves the clock speed with the world, so removing the mod leaves the last speed in place. After you remove the jar, run this once in each world that used the mod:

```
/time rate 1
```

## FAQ

**Does it work with sleeping?**
Yes. Sleeping skips the night as usual.

**Can each world have its own lengths?**
No. One config file covers every world in that game folder. Separate servers each have their own.

**Does it change the Nether or the End?**
No. Only the Overworld's day cycle changes.

**Do crops grow faster or slower?**
No. Only the clock changes speed, so a longer day gives crops more time to grow before night.

**Can I use it with Longer Days?**
Use one or the other, because both control the same clock. The `longer_days` preset gives the same timing as [Longer Days](https://github.com/ZeroPointGaming/Longer-Days).

**Is it available in other languages?**
The settings screen is in English only.

---

Found a bug or have an idea? [Open an issue](https://github.com/ZeroPointGaming/Configurable-Days-and-Nights/issues). Include your Minecraft version, the mod version and your `logs/latest.log`.

Made by [Zero Development Solutions](https://zerodevelopmentsolutions.com) / Justin Hedrick.
