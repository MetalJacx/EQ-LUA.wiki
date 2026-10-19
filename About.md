## Out of scope

Puller finds a mob, tags it, and drags it home or fights it. It is not a full combat script and
does not include:

- hazard avoidance
- recovery when you're cut off from the navmesh
- ladder climbing
- retracing your steps after getting lost
- pull coordination across multiple boxes
- spell loadouts or combat rotations

Navigation is a plain `/nav id|loc`. If there's no progress for a while, Puller tries once to get
unstuck and then skips that mob for a short time. There's no full stuck-recovery system.

## Credits

The pull logic and several conventions (heading math, unstuck moves, the start/stop thresholds of
the Resource Gate) were ported and adapted from a larger `triune.lua` plugin suite. Swarm Pull's
gather, fight and summon-abort design was adapted from that suite's `tac/swarm_pull.lua` plugin.
