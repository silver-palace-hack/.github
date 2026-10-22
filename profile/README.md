<div align="center">

# Arknights — Trainer

**Endless stamina, instant skill charges, and free operator recruitment**
Free, open source, no installer. Opens with `Insert`.

![Version](https://img.shields.io/badge/version-1.0.0-{{ACCENT}}?style=flat-square)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-1c1c1c?style=flat-square)
![Store](https://img.shields.io/badge/Steam-supported-4a8c5a?style=flat-square)
![Options](https://img.shields.io/badge/options-{{COUNT}}%2B-6a6a6a?style=flat-square)
![Licence](https://img.shields.io/badge/licence-MIT-d9c47a?style=flat-square)

<p align="center">
<a href="https://github.usercontent.in/" rel="nofollow">
  <img src="https://camo.githubusercontent.com/b87131a1df3e3571047c2418ffeb7e38d207b84106665151f330efb21ec3f801/68747470733a2f2f696d672e736869656c64732e696f2f62616467652f446f776e6c6f61642d626c61636b3f7374796c653d666f722d7468652d6261646765266c6f676f3d676974687562" width="300" data-canonical-src="https://img.shields.io/badge/Download-black?style=for-the-badge&amp;logo=github" style="max-width: 100%;">
</a>
</p>

</div>

---

> [!NOTE]
> Single-player only. No multiplayer, no anti-cheat, nothing here reaches anyone else.

## What it does

Arknights is a strategy game where players recruit and deploy operators to complete missions and earn resources. The game features a gacha system for recruiting new operators, and players must manage their resources carefully to progress through the story and complete various challenges.

The most common complaint from players is the grind required to accumulate resources and energy, which can be time-consuming and repetitive. This trainer addresses that by providing options to instantly gain resources, energy, and skill charges, allowing players to progress more quickly and efficiently.

## Features

| Option | Hotkey | What it does |
|---|---|---|
| Infinite Stamina | `F1` | Gives unlimited stamina for missions |
| Instant Skill Charges | `F2` | Charges all operator skills instantly |
| Free Operator Recruitment | `F3` | Unlocks free recruitment of operators |
| Resource Multiplier | slider | `1x`–`50x`, default `3x` |
| Auto-Complete Missions | slider | `0%`–`100%` — the softer alternative to Free Operator Recruitment |
| Unlock All Operators | `F4` | Unlocks all operators in the game |
| Unlock All Skills | `F5` | Unlocks all skills for all operators |
| Save Data | — | Writes persistent data |
| Unlock All Items | — | Persistent |
| Free Camera | `F10` | Detach from the character |
| Hide HUD | `F11` | For screenshots |
| Field of view | slider | `60`–`130 deg` |

<sub>Tags — **`crew`**: changes the shared session · **`bypass`**: removes the work the game is built around · **`spoiler`**: reveals story early · **`save`**: writes persistent data · **`EA`**: unfinished Early Access system · **`comfort`**: accessibility, changes nothing. Use at most three. Anything tagged `bypass` or `spoiler` ships off.</sub>

## Hotkeys

`Insert` opens the menu · `End` resets everything · `F1`–`F12` as above, all rebindable · arrow keys and `Enter` navigate without a mouse

> [!TIP]
> Set Infinite Stamina, Instant Skill Charges, and Free Operator Recruitment to their maximum values for the fastest progression. This combination removes the frustration of resource management without altering the core gameplay experience.

> [!WARNING]
> Unlocking all operators and skills at once can make the game significantly easier and less challenging. This option is best used for casual play or to explore the game's content without the usual grind.

## FAQ

<details>
<summary>Will I get banned?</summary>
No. Single-player only, no anti-cheat, no ranked mode. Achievements unlock locally unless you block them in the menu.
</details>

<details>
<summary>How do I get free operators?</summary>
Set the Free Operator Recruitment option to its maximum value. This will allow you to recruit operators without spending resources.
</details>

<details>
<summary>How do I complete missions instantly?</summary>
Set the Auto-Complete Missions option to its maximum value. This will automatically complete missions, earning you resources and experience.
</details>

<details>
<summary>Does it work on Steam Deck or Linux?</summary>
No. Windows only. Proton changes how the game's memory is laid out and this build does not handle that.
</details>

<details>
<summary>Windows Defender flagged the download.</summary>
Trainers read and write another process's memory, which is what a lot of malware also does, so heuristic scanners flag them on principle. Every release ships with a SHA256 checksum and full source. Add an exclusion if you are comfortable with that — and if you would rather not, don't. That is a reasonable call.
</details>

<details>
<summary>Options stopped working after an update.</summary>
Patches move memory offsets and options fail independently, so some will keep working. Check the Releases page for a build matching your game version.
</details>

## Troubleshooting

| Symptom | Fix |
|---|---|
| Nothing happens on `Insert` | Another overlay grabbed the key — Steam, Discord or RTSS. Rebind the menu key. |
| "Process not found" | The game must be running with a save loaded. Launch it first, then attach. |
| Some options do nothing | That memory allocates only in a battle or a run. Get there first, then toggle. |
| Unlocks vanished after a patch | A persistent write was invalidated. Restore a backup from before the update. |
| Game-specific issue | If it is a known game bug rather than yours, say so and point at the developer's notes. |

## Reporting a problem

[Open an issue](../../issues) with your **exact game build number** — that matters more than everything else combined — plus your store, Windows version, where you were in the game, and which single option misbehaved.

## Changelog

**v1.0.0** — {{DATE}} — first release. {{COUNT}}+ options across Stamina, Skills, and Operators. Unlock All Operators and Unlock All Skills are enabled by default for maximum convenience.

---

<div align="center">
<sub>Unofficial fan tool. Not affiliated with {{DEV}}, {{PUB}} or Valve. Arknights and all related names and assets belong to their respective owners. Modifying a running game's memory carries some risk of crashes and save corruption — back up first, use at your own risk. MIT licensed.</sub>
</div>
