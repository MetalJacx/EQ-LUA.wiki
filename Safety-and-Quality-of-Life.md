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

The camp and hunt anchor remember which zone they were set in. If you zone somewhere else while
pulling, Puller pauses instead of heading for coordinates from the old zone.

## Debug mode

The **Debug** checkbox prints a status line to the console every couple of seconds, with the
state, the mob it's after, distance, line of sight, combat flags, XTarget and swarm counts, the
anchor, radius and arc in use, and your HP. Use it to see why Puller is or isn't doing something.
See [Troubleshooting](Troubleshooting).
