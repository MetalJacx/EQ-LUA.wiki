## Requirements

- [MacroQuest](https://www.macroquest.org/) with Lua scripting support.
- [MQ2Nav](https://www.macroquest.org/), with a navmesh loaded for your current zone. Pulling,
  dragging mobs home, and choosing which mob is closest all depend on it.
- Optional: a combat script or boxing framework to hand fights off to. See
  [Combat Scripts](Combat-Scripts).

## Installation

Put `puller.lua` in your MacroQuest `lua/` folder, then run:

```text
/lua run puller
```

The UI window opens automatically. Settings are saved per character to
`puller_<CharacterName>.lua` in your MacroQuest config folder and reload the next time you run
the script.

## Commands

| Command | What it does |
| --- | --- |
| `/puller start` (or `resume`) | Start pulling |
| `/puller stop` (or `pause`) | Stop pulling and cancel any movement in progress |
| `/puller status` | Print the current state to the console |
| `/puller help` | List all commands in the console |
| `/puller mode camp` / `/puller mode hunt` | Switch Pull Mode |
| `/puller setcamp` / `/puller clearcamp` | Set the camp to your position and facing, or clear it |
| `/puller setanchor` / `/puller clearanchor` | Set the Hunt anchor to your position and facing, or clear it (roam unrestricted) |
| `/puller radius <n>` | Set the Pull Radius (Camp, 10-1000) or Hunt Radius (0-1000, 0 = whole zone) for the current mode |
| `/puller style melee\|ranged\|spell\|item` | Set the pull method |
| `/puller engage <command>` | Set the On Engage Command (`engage clear` blanks it, `engage` alone shows it) |
| `/puller fightend <command>` | Set the On Fight End Command (`fightend clear` blanks it, `fightend` alone shows it) |
| `/puller ksguard on\|off` | Turn the KS guard on or off |
| `/puller stats` / `/puller stats reset` | Print the session stats, or start them over |
| `/puller addwp` / `/puller clearwp` | Add a waypoint at your position, or clear all waypoints |
| `/puller swarm on\|off` | Turn Swarm Pull on or off |
| `/puller swarm count <n>` | Set the Swarm Pull count (1-20) |
| `/puller lootwait on\|off` | Turn Wait for loot on or off |
| `/puller debug on\|off` | Turn Debug mode on or off |
| `/puller priority on\|off` | Turn the Priority Kill List on or off |
| `/puller priorityonly on\|off` | Turn "Only pull priority mobs" on or off |
| `/puller priority add\|remove [name]` | Add or remove a name on this zone's priority list |
| `/puller ignore add\|remove [name]` | Add or remove a name on this zone's Ignore list |
| `/puller priority list` / `/puller ignore` | Print this zone's list |
| `/puller show` / `hide` / `toggle` | Show or hide the Puller window (brings it back after closing it with the X) |
| `/puller force` (or `forceengage`) | Start fighting your current target immediately |
| `/pullerexit` | Exit the script |

Notes:

- **On/off commands:** leaving off `on`/`off` flips the setting.
- **List commands:** with no name, `add` and `remove` use your current target, which makes
  `/puller ignore add` a quick hotkey for skipping a mob. Names can contain spaces, for example
  `/puller priority add an eerie chest`.

Most of these also have a button or control in the UI window.

## How it works

Puller runs a simple state machine: **IDLE → TO_MOB → TO_CAMP → FIGHTING**, then back to IDLE
once nothing hostile is left.

- **Hunt mode** skips TO_CAMP and fights each mob where it was tagged.
- **[Swarm Pull](Swarm-Pull)** inserts a **GATHER** state after IDLE, which collects several mobs
  before the fight starts.

The status line at the top of the window shows the mode, the current state, the mob it's after
and whether pulling is active. It's gray while stopped, cyan while resting, yellow while travelling
or gathering, red while fighting and green while idle.

Under it is a line of session stats: XP, AA, kills and plat per hour. See
[Session stats](Safety-and-Quality-of-Life#session-stats).
