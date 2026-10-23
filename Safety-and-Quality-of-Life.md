## Idle behavior

- **Sit while idle:** sit and regenerate when there's nothing to pull.
- **Return to AP:** walk back to the camp or anchor point before sitting, instead of sitting
  wherever the last mob died.

## Force Engage

**Force Engage** (button or `/puller force`) is a manual override for a pull that's stuck. It
skips straight to fighting your current target, and ignores the
[Camp Safe Radius](Pull-Modes#camp-safe-radius).

## Line of sight

Being in range isn't enough. Puller also checks line of sight, moves in close or backs off to try
another angle when something blocks it, and switches to a different mob if the current one can't
be reached for too long. If there's no progress for a while, it tries once to get unstuck and then
skips that mob for a short time.

## Missing XTarget entries

XTarget sometimes fails to list a mob that's attacking you. When that happens, Puller checks
whether your current target is hitting back, and reads the attacker's name from the combat log.

## Zoning

The camp and hunt anchor are saved **per zone** (see [Pull Modes](Pull-Modes#zoning)). When you zone, Puller swaps in the camp and
anchor you saved for the new zone, if there is one, so coming back to a zone puts your old camp
back. Pulling still pauses when you zone while it's running, because zoning mid-pull is usually a
death, an evac or a port. Run `/puller start` to resume, or set a camp first if the zone doesn't
have one yet.

## Session stats

The line under the status line shows session stats since the script started, or since you
clicked **Reset**: XP (percent of a level per hour), AA per hour, kills, and plat. `/puller stats`
prints the same line.

- **Kills** are hostile mobs from your XTarget that died. A mob that despawns or runs off isn't
  counted.
- **Plat** is the change in the coin you're carrying, so buying, selling and banking count too.

## Debug mode

The **Debug** checkbox prints a status line to the console every couple of seconds, with the
state, the mob it's after, distance, line of sight, combat flags, XTarget and swarm counts, the
anchor, radius and arc in use, and your HP. Use it to see why Puller is or isn't doing something.
See [Troubleshooting](Troubleshooting).
