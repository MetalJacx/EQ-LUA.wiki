Puller is a standalone MacroQuest Lua script that finds a mob, tags it, and then either drags it
back to camp or fights it where it stands. It deliberately does **not** run spell, ability or
discipline rotations. It gets you into the fight and then hands combat to you or to your own
combat script, such as E3Next, triune.lua or KissAssist.

The script lives in the [EQ-LUA repository](https://github.com/MetalJacx/EQ-LUA)
(`Puller/puller.lua`). Use the sidebar to move between topics.

## Where to start

- **New to Puller:** [Getting Started](Getting-Started) covers requirements, installation,
  commands and how the script decides what to do.
- **Choosing how to pull:** [Pull Modes](Pull-Modes) (Camp or Hunt) and
  [Pull Methods](Pull-Methods) (Melee, Ranged, Spell or Item).
- **Running it with a bot program:** [Combat Scripts](Combat-Scripts), with setup pages for
  [E3Next](Combat-Scripts-E3Next), [triune.lua](Combat-Scripts-triune) and
  [KissAssist](Combat-Scripts-KissAssist).
- **Something isn't working:** [Troubleshooting](Troubleshooting).

## Features at a glance

| Topic | What it covers |
| --- | --- |
| [Pull Modes](Pull-Modes) | Camp vs Hunt, Camp Safe Radius |
| [Pull Methods](Pull-Methods) | Melee/Ranged/Spell/Item, melee range, On Engage and On Fight End commands |
| [Targeting](Targeting) | Radius, height, level and faction filters, KS guard, walking-distance picking, map circles |
| [Pull Arc](Pull-Arc) | Limit pulls to a cone in one direction |
| [Waypoint Patrol](Waypoint-Patrol) | Patrol routes with per-waypoint commands and delays |
| [Swarm Pull](Swarm-Pull) | Gather several mobs before the fight |
| [Priority and Ignore Lists](Priority-and-Ignore-Lists) | Per-zone named mobs to pull first, or never pull |
| [Wait for Loot](Wait-for-Loot) | Hold the next pull while looting |
| [Resource Gate](Resource-Gate) | Rest when your HP, Mana or Endurance, or a group member's, is low |
| [Safety and Quality of Life](Safety-and-Quality-of-Life) | Line of sight, per-zone camps, Force Engage, session stats, Debug mode |
