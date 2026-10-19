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
| `/puller setcamp` | Set the camp to your current position and facing (Camp mode) |
| `/puller clearcamp` | Clear the camp location |
| `/puller addwp` | Add a waypoint at your current position |
| `/puller clearwp` | Clear all waypoints |
| `/puller mode camp` / `/puller mode hunt` | Switch Pull Mode |
| `/puller status` | Print the current state to the console |
| `/puller force` (or `forceengage`) | Start fighting your current target immediately |
| `/pullerexit` | Exit the script |

Every command also has a button or control in the UI window.

## How it works

Puller runs a simple state machine: **IDLE → TO_MOB → TO_CAMP → FIGHTING**, then back to IDLE
once nothing hostile is left.

- **Hunt mode** skips TO_CAMP and fights each mob where it was tagged.
- **[Swarm Pull](Swarm-Pull)** inserts a **GATHER** state after IDLE, which collects several mobs
  before the fight starts.

The status line at the top of the window shows the mode, the current state, the mob it's after
and whether pulling is active. It's gray while stopped, cyan while resting, yellow while travelling
or gathering, red while fighting and green while idle.
