![Swarm Pull tab](https://raw.githubusercontent.com/MetalJacx/EQ-LUA/main/docs/images/puller-swarm-pull.png)

Swarm Pull gathers a set number of mobs onto XTarget **before** the fight starts, instead of
tagging and fighting one mob at a time.

## How a gather works

- **Pull Count:** how many mobs to gather before fighting.
- **Body pull by default:** Puller walks into range and lets EQ's own proximity aggro do the
  rest. It deals no damage, so nothing gets a chance to summon you mid-gather.
- **Tag Command:** optional, sent once per candidate when in range (for example `/attack on`),
  if you'd rather tag with damage and accept the summon risk.
- **Fights start close:** when a gather ends, melee starts on the nearest mob that's already
  attacking you, not on the candidate it was still walking toward.
- **Works in either mode:** Hunt fights the whole group in place. Camp drags the whole group
  home.

## Ending a gather early

- **Fight when summoned:** if you get summoned anyway, the gather ends immediately and Puller
  fights, or heads back to camp, with whatever has aggro, even if that's fewer than the count.
- **Stop gathering below HP %:** the same early exit, triggered when your own HP drops too low.
- **Nothing left:** if no more candidates can be found, it fights with what it has.

## Advanced

- **Pull Range:** how close to get to a candidate before waiting for it to aggro.
- **Aggro Wait:** how long to wait in range before giving up on a candidate.
- **Max Chase:** how long to chase one candidate before giving up on it.

## Things to know

- Pull Count only decides when to stop going out for more. Mobs you pass on the way can still
  join through proximity aggro, so you can end up with more than the count in a crowded area.
- With Hunt Radius 0 (whole zone), the next candidate can be far away. Lower Hunt Radius for
  tighter gathers.
- The [faction filter](Targeting#filters) and the [Ignore list](Priority-and-Ignore-Lists)
  apply to gather candidates too.
