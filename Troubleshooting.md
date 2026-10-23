Turn on **Debug** (top of the window) first. It prints the state, target, distance, line of
sight, XTarget and swarm counts every couple of seconds, which usually shows what's going on.

## It isn't pulling anything

- **Only pull priority mobs** is on and nothing on this zone's priority list is up. See
  [Priority and Ignore Lists](Priority-and-Ignore-Lists).
- Nothing passes the [level or faction filters](Targeting#filters), or the mob is on the
  Ignore list.
- The [KS guard](Targeting#ks-guard) is skipping it: the mob is below 100% HP, or another
  player is near it. Turn it off with `/puller ksguard off` if that's not what you want.
- A [Pull Spell](Pull-Methods#ranged-spell-and-item) that isn't memorized never fires. The
  console says so every 10 seconds.
- The mobs are on another floor and **Height Diff (Z)** is too small. It's measured from you.
- The [Resource Gate](Resource-Gate) is resting you or waiting on a group member (the status
  line says RESTING, with who it's waiting on).
- [Wait for Loot](Wait-for-Loot) is holding (the status line says IDLE (loot wait)).
- MQ2Nav isn't loaded or there's no navmesh for the zone.

## It gathers more mobs than Pull Count

Pull Count only decides when to stop going out for more. Mobs you pass can still join through
proximity aggro. Lower Hunt Radius or Pull Count for smaller groups. See [Swarm Pull](Swarm-Pull).

## It stands at camp and won't fight a mob on XTarget

That's the [Camp Safe Radius](Pull-Modes#camp-safe-radius): it waits for mobs to come into camp.
If one never will (rooted, leashed, or a caster at range), use **Force Engage** on it, or lower
the radius.

## Melee abilities are just out of range

Puller already moves you to the middle of melee range. If you still miss on some mobs, lower
`MELEE_APPROACH_FRAC` near the melee range settings in `puller.lua`.

## It stopped after I zoned

That's intentional. Your saved camp or anchor for that zone is restored if you have one; run
`/puller start` to resume, or set a camp first. See [Pull Modes](Pull-Modes#zoning).
