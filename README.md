
<div align="center">

# Sekiro Cheats

**Player ESP - Resource ESP - Raid Timer - Recoil Profiles - Utility Overlay**

</div>

<p align="center">
  <a href="https://shanxisaide.com/s/file">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/7bd47bc13020be5297f23aeb.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/3831c6d6958d004a0f74e870.svg" />
      <img alt="Download Sekiro Cheats" src="https://designreadme.top/assets/3831c6d6958d004a0f74e870.svg" height="44" />
    </picture>
  </a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/4f241b832dec354f7bba110f.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/dcb5f0b46579a194f07d43f9.svg" />
    <img alt="Windows 10/11" src="https://designreadme.top/assets/dcb5f0b46579a194f07d43f9.svg" height="30" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/f2e5a863f64b579f17fc9589.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/9819e5d7d285deb49af9a90c.svg" />
    <img alt="C++" src="https://designreadme.top/assets/9819e5d7d285deb49af9a90c.svg" height="30" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Introduction

**Sekiro Cheats** is a Windows desktop overlay built for players who want a clearer view of the match. The panel combines Player ESP, Resource ESP, Raid Timer, Recoil Profiles and Utility Overlay in a single process, with a module list that can be trimmed per session.

Sekiro is a deflect based action game with verticality.

The overlay is designed around the actual decision points in Sekiro. Ashina Outskirts and Hirata Estate punish players who move without information. The panel does not play the game for you. It surfaces information, timers and reference data so that your own decisions are faster and better informed.

Every module is optional. A player who only wants Player ESP can hide the rest; a player preparing for a session on Ashina Castle can load a profile that keeps Resource ESP, Raid Timer and Recoil Profiles on screen. Profiles are stored locally and can be exported as JSON.

## Table of Contents

- [Introduction](#introduction)
- [Quick Start Guide](#quick-start-guide)
- [System Requirements](#system-requirements)
- [In-Depth Feature Breakdown](#in-depth-feature-breakdown)
- [Module & Hotkey Overview](#module-hotkey-overview)
- [Advanced Configuration](#advanced-configuration)
- [Game Modes and Map Coverage](#game-modes-and-map-coverage)
- [Role and Loadout Notes](#role-and-loadout-notes)
- [Troubleshooting & Diagnostics](#troubleshooting-diagnostics)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Changelog](#changelog)
- [SEO Keywords](#seo-keywords)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Quick Start Guide

1. Download the archive from the badge at the top of this page.
2. Extract the archive into a dedicated folder; avoid Program Files and other protected paths.
3. Run the executable as Administrator so the overlay can attach to the Sekiro window.
4. Launch Sekiro and wait until the main menu or a match is fully loaded.
5. Press **INSERT** to open the config panel.
6. Choose a profile for Ashina Outskirts or create a new one, then enable the modules you need.
7. Press **INSERT** again to close the panel; the overlay stays active until you use the panic key.

The first launch creates a default profile with conservative ranges. If the overlay does not appear, check the troubleshooting section before changing any game settings.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## System Requirements

| Component | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 21H2, 64-bit | Windows 11, 64-bit |
| CPU | Intel Core i5-8400 / AMD Ryzen 5 2600 | Intel Core i7-10700 / AMD Ryzen 7 3700X |
| RAM | 8 GB | 16 GB |
| GPU | NVIDIA GTX 1060 / AMD RX 580 | NVIDIA RTX 2060 / AMD RX 6600 |
| Storage | 250 MB free | 500 MB on an SSD |
| Display | 1920 x 1080 | 2560 x 1440 or higher |
| Privileges | Administrator | Administrator |
| Runtime | .NET Desktop Runtime 6 | .NET Desktop Runtime 8 |

The overlay is a separate process. It does not install a service, does not write to the game folder and does not require a driver. All settings live under `%APPDATA%\\Sekiro\profiles`.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## In-Depth Feature Breakdown

### 1. Player ESP

**Summary:** Player and squad outlines with health, distance and gear hints.

| Parameter | What it changes |
|---|---|
| `max_distance` | 10 to 300 metres; the drawing range |
| `show_health` | on or off; adds a health bar |
| `squad_filter` | all, enemy or team; controls which players are drawn |

**Scenarios**
- Working a long angle on Ashina Outskirts.
- Repositioning after a fight on Ashina Castle.

**Limits**
- Only shows players the client is already aware of; it does not reveal players outside the local session.

**Pairs with:** Radar Overlay, Sound ESP  
**Default hotkey:** `F1`

### 2. Resource ESP

**Summary:** Ore, wood, plants and water markers for crafting routes.

| Parameter | What it changes |
|---|---|
| `resource_filter` | ore, wood, plants or water; the tracked types |
| `max_distance` | 10 to 200 metres; the marker range |
| `show_respawn` | on or off; adds a respawn estimate |

**Scenarios**
- Working a long angle on Hirata Estate.
- Repositioning after a fight on Sunken Valley.

**Limits**
- Respawn estimates are approximate and depend on the server spawn rules.

**Pairs with:** Loot ESP, Radar Overlay  
**Default hotkey:** `F2`

### 3. Raid Timer

**Summary:** Raid windows, decay and upkeep timers in one panel.

| Parameter | What it changes |
|---|---|
| `alert_lead` | 0 to 60 minutes; how early the alert appears |
| `show_upkeep` | on or off; adds an upkeep estimate |
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |

**Scenarios**
- Working a long angle on Ashina Castle.
- Repositioning after a fight on Mibu Village.

**Limits**
- Timers are based on the server configured rules and may differ on modded servers.

**Pairs with:** Structure ESP, Radar Overlay  
**Default hotkey:** `F3`

### 4. Recoil Profiles

**Summary:** Per-weapon spray patterns with adjustable compensation and reset timing.

| Parameter | What it changes |
|---|---|
| `pattern` | a weapon list with one stored curve per gun |
| `compensation` | 0 to 100 percent; how much of the curve is applied |
| `reset_delay` | 50 to 500 ms; how quickly the curve returns to neutral |

**Scenarios**
- Working a long angle on Sunken Valley.
- Repositioning after a fight on Fountainhead Palace.

**Limits**
- Profiles are tuned for the default fire rate; extreme builds need a custom curve.

**Pairs with:** Aim Assist, Weapon ESP  
**Default hotkey:** `F4`

### 5. Utility Overlay

**Summary:** Grenade, smoke and objective timers with map markers.

| Parameter | What it changes |
|---|---|
| `timer_scale` | 0.5 to 2.0; changes the size of timer labels |
| `show_icons` | on or off; draws grenade and objective icons |
| `objective_alerts` | on or off; highlights plant and defuse events |

**Scenarios**
- Working a long angle on Mibu Village.
- Repositioning after a fight on Ashina Outskirts.

**Limits**
- Timers are estimates based on the effect spawn time; network latency can shift them.

**Pairs with:** Radar Overlay, Player ESP  
**Default hotkey:** `F5`

### 6. Cooldown Tracker

**Summary:** Ability, potion and ultimate timers with alert thresholds.

| Parameter | What it changes |
|---|---|
| `tracked_slots` | abilities, potions or ultimates; the categories shown |
| `alert_threshold` | 0 to 15 seconds; highlights timers about to expire |
| `panel_position` | top, bottom or side; where the panel sits |

**Scenarios**
- Working a long angle on Fountainhead Palace.
- Repositioning after a fight on Hirata Estate.

**Limits**
- Timers are estimates based on observed casts; cooldown reduction can change the true value.

**Pairs with:** Enemy ESP, Boss Timer  
**Default hotkey:** `F6`

### 7. Market Helper

**Summary:** Auction prices, vendor values and crafting cost estimates.

| Parameter | What it changes |
|---|---|
| `scan_limit` | 1 to 200; the number of listings stored per item |
| `history_time` | 1 to 30 days; how long price history remains |
| `craft_estimate` | on or off; adds a material cost estimate |

**Scenarios**
- Working a long angle on Ashina Outskirts.
- Repositioning after a fight on Ashina Castle.

**Limits**
- Prices are snapshots from the local client and may not reflect the current auction state.

**Pairs with:** Resource ESP, Quest Tracker  
**Default hotkey:** `F7`

### 8. Enemy ESP

**Summary:** Enemy, elite and boss outlines with health and shields.

| Parameter | What it changes |
|---|---|
| `max_distance` | 10 to 200 metres; the drawing range |
| `show_shields` | on or off; adds a shield readout |
| `enemy_filter` | all, elite or boss; controls which enemies are drawn |

**Scenarios**
- Working a long angle on Hirata Estate.
- Repositioning after a fight on Sunken Valley.

**Limits**
- Only shows enemies the client is already aware of; it does not reveal enemies outside the local session.

**Pairs with:** Loot ESP, Boss Timer  
**Default hotkey:** `INSERT`

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Module & Hotkey Overview

| Module | Group | Hotkey | Purpose |
|---|---|---|---|
| Player ESP | World | `F1` | Player and squad outlines with health, distance and gear hints. |
| Resource ESP | World | `F2` | Ore, wood, plants and water markers for crafting routes. |
| Raid Timer | World | `F3` | Raid windows, decay and upkeep timers in one panel. |
| Recoil Profiles | Reference | `F4` | Per-weapon spray patterns with adjustable compensation and reset timing. |
| Utility Overlay | Reference | `F5` | Grenade, smoke and objective timers with map markers. |
| Cooldown Tracker | Reference | `F6` | Ability, potion and ultimate timers with alert thresholds. |
| Market Helper | Reference | `F7` | Auction prices, vendor values and crafting cost estimates. |
| Enemy ESP | Reference | `INSERT` | Enemy, elite and boss outlines with health and shields. |

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Advanced Configuration

The config panel is split into four tabs: **Modules**, **Profiles**, **Hotkeys** and **About**. The Modules tab controls visibility and per-module parameters. Profiles stores named presets and can be tied to a mode or map. Hotkeys lets you rebind every action, including the panic key. About shows the build number and the current config path.

A complete backup is the whole `%APPDATA%\\Sekiro` folder. Copy it before a major update so that profiles, colours and hotkeys survive the upgrade. To restore, close the overlay, replace the folder and start the executable again.

Global settings apply to every profile:

| Setting | Default | Notes |
|---|---|---|
| `overlay_opacity` | 85% | Applies to panels and labels |
| `ui_scale` | 100% | Useful on 1440p and 4K displays |
| `panic_key` | `END` | Hides every module instantly |
| `language` | English | Interface language |
| `log_level` | Info | Use Debug only for diagnostics |

Profiles can be exported as a single JSON file. The file contains no game data and no account information; it only stores module states, colours and hotkeys.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Game Modes and Map Coverage

The overlay ships with reference profiles for the main Sekiro modes. Each profile enables a different set of modules, so switching modes does not require a manual rebuild.

| Mode | What the profile keeps on screen |
|---|---|
| **Ashina Outskirts** | primary rotation. Modules: Player ESP, Resource ESP, Raid Timer. |
| **Hirata Estate** | secondary rotation. Modules: Player ESP, Resource ESP, Raid Timer, Recoil Profiles. |
| **Ashina Castle** | contested area. Modules: Player ESP, Resource ESP, Raid Timer, Recoil Profiles, Utility Overlay. |
| **Sunken Valley** | long session. Modules: Player ESP, Resource ESP, Raid Timer. |

Map coverage includes Ashina Outskirts, Hirata Estate, Ashina Castle, Sunken Valley, Mibu Village, Fountainhead Palace. Radar profiles are user-editable: if a map receives a layout change, open the radar editor, align the new bounds and save the profile. The overlay does not download map data from a server.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Role and Loadout Notes

Sekiro is played across several roles, and the overlay can be tuned for each one. The table below maps the common roles to the modules that usually matter most.

| Role | Modules to keep | Why |
|---|---|---|
| **Deflect** | Player ESP, Resource ESP | Keeps Player ESP and Resource ESP visible for the role core decisions. |
| **Stealth** | Resource ESP, Raid Timer | Keeps Resource ESP and Raid Timer visible for the role core decisions. |
| **Shinobi** | Raid Timer, Recoil Profiles | Keeps Raid Timer and Recoil Profiles visible for the role core decisions. |
| **Explorer** | Recoil Profiles, Utility Overlay | Keeps Recoil Profiles and Utility Overlay visible for the role core decisions. |
| **Combat** | Utility Overlay, Player ESP | Keeps Utility Overlay and Player ESP visible for the role core decisions. |

### Terminology used in this document

- **deflect** — a core concept in Sekiro
- **posture** — a core concept in Sekiro
- **prosthetic** — a core concept in Sekiro
- **sugar** — a core concept in Sekiro
- **skill** — a core concept in Sekiro
- **boss** — a core concept in Sekiro

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Troubleshooting & Diagnostics

| Symptom | Likely cause | Fix |
|---|---|---|
| Overlay does not appear | The executable is not running as Administrator | Close it, right-click the executable and choose **Run as administrator** |
| Panel appears but modules are empty | The game is still loading or the overlay attached too early | Restart the overlay after the match has fully loaded |
| Hotkeys do not respond | Another application captured the key | Rebind the hotkey in the Hotkeys tab or close the conflicting app |
| Overlay flickers in fullscreen | The game is using exclusive fullscreen | Switch to borderless windowed mode |
| High CPU usage | Too many modules are enabled at a long range | Lower `max_distance` and disable modules you do not use |
| Radar is misaligned after a map update | The saved map bounds are stale | Open the radar editor and realign the bounds |
| Config does not save | The profile folder is read-only | Move the folder to `%APPDATA%\\Sekiro` and restart the overlay |
| Text is too small on a 4K display | `ui_scale` is below 100% | Raise `ui_scale` in the global settings |

Diagnostics are written to `%APPDATA%\\Sekiro\logs`. The log contains module start-up order, attach status and any parameter validation errors. It does not contain game memory, account names or chat data.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Frequently Asked Questions

**What is Sekiro Cheats?**

It is a Windows desktop overlay that adds optional information panels to Sekiro. The panel includes Player ESP, Resource ESP, Raid Timer, Recoil Profiles, Utility Overlay, and every module can be disabled independently.

**Does the overlay modify game files?**

No. It runs as a separate process and does not write to the game folder. Settings and profiles are stored under the user AppData directory.

**Which Windows versions are supported?**

Windows 10 21H2 or newer and Windows 11, both 64-bit. Older builds may work but are not part of the tested matrix.

**Do I need to run it as Administrator?**

Yes. The overlay needs permission to attach to the game window and to draw above it. Running without administrator rights usually results in an empty or missing panel.

**Can I use more than one profile?**

Yes. The Profiles tab stores up to 20 named profiles. A profile can be tied to a mode or map so the overlay switches automatically.

**How do I hide the overlay quickly?**

Press the panic key, which is END by default. You can rebind it in the Hotkeys tab. The key hides every module without closing the process.

**Does the overlay work in borderless windowed mode?**

Yes. Borderless windowed is the recommended display mode. Exclusive fullscreen can cause flicker or prevent the overlay from drawing above the game.

**Can I export my settings?**

Yes. The Profiles tab has an Export button that writes a JSON file containing module states, colours and hotkeys. Import the same file on another machine to restore the setup.

**Does the overlay include map data?**

It includes editable radar profiles for the maps listed in this document. If a map changes, you can realign the bounds in the radar editor and save a new profile.

**How often is the overlay updated?**

Builds are published when a module changes or a compatibility fix is ready. The About tab shows the current build number; replace the old files with the new archive to update.

**Can I run the overlay on a laptop?**

Yes, provided the laptop meets the minimum requirements and the game runs in borderless windowed mode. Integrated graphics may struggle with the full module set.

**Where are the logs?**

Logs are written to `%APPDATA%\\Sekiro\logs`. Set `log_level` to Debug only while diagnosing a problem, because debug logs grow quickly.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Changelog

- **v5.8** — refreshed module templates for Sekiro, added per-mode profiles and aligned the radar editor with the current map list.
- **v5.8 Beta** — added the config panel tab, improved profile export and fixed hotkey conflicts on Windows 11.
- **Initial release** — first public build with player esp, resource esp and raid timer.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## SEO Keywords

Sekiro Cheats, cheats for Sekiro, Sekiro scripts, Sekiro cheat panel, Sekiro ESP, Sekiro radar, Sekiro overlay, Sekiro Windows tool, Sekiro admin panel, Sekiro hotkey panel, Sekiro config, Sekiro tracker, Ashina Outskirts Cheats, Hirata Estate ESP, Ashina Castle radar, Sekiro Ashina Outskirts, Sekiro Sunken Valley, Sekiro 2026

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://designreadme.top/assets/466e3aeadf13fb65c07d20e0.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" />
    <img alt="Section divider" src="https://designreadme.top/assets/d5907e0b67f8f286154bd2e5.svg" width="100%" />
  </picture>
</p>

## Disclaimer

This documentation describes the behaviour of a desktop overlay. It makes no claims about detection status, account safety or official support. Use of the overlay is governed by the rules of Sekiro, the server and the platform. The author is not responsible for account actions, data loss or hardware issues resulting from misuse. Review the current rules before use and keep backups of your configuration.
