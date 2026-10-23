![Targeting tab](https://raw.githubusercontent.com/MetalJacx/EQ-LUA/main/docs/images/puller-targeting.png)

## Search area

- **Pull Radius / Hunt Radius:** how far out from your camp or anchor to look for mobs. Both go
  up to 1000. In Hunt mode, a radius of **0 means the whole zone**.
- **Height Diff (Z):** how far up or down to look. This is measured from **you**, not from the
  camp or anchor. Raise it if you want mobs on other floors.

## Filters

- **Min/Max Level:** only pull mobs in this level range.
- **Faction consideration:** only pull mobs whose con tier is ticked (color-coded from worst to
  best). Con is read by sending `/consider` and capturing the chat reply, because `ConColor()`
  isn't reliable on every server. The faction filter applies to normal pulls and to
  [Swarm Pull](Swarm-Pull) gathering.
- **Lists:** the [Priority and Ignore Lists](Priority-and-Ignore-Lists) and the
  [Pull Arc](Pull-Arc) also narrow what gets picked.

## KS guard

**KS guard** is on by default. It keeps Puller off mobs someone else is already fighting:

- **Damaged mobs:** a mob below 100% HP is never picked.
- **Other players nearby:** a mob with a player who isn't in your group within **Other Player
  Radius** (default 40) is skipped. Set the radius to 0 to use the HP check only.
- **While walking over:** if the mob takes damage before you tag it, Puller drops it and picks
  another. After your own tag fires, damage is assumed to be yours.
- **Pulling only:** a mob that aggroes on you anyway is still fought.

EQ doesn't report who an arbitrary mob is fighting, so HP and nearby players are the signals
Puller has.

## How the next mob is chosen

Mobs are ranked by **walking distance** (MQ2Nav path length), not straight-line distance. A mob
on the other side of a wall that would need a long walk around loses to one that's farther in a
straight line but easy to reach. The scan stops as soon as no remaining mob can beat the shortest
walk it has found, so it stays cheap.

The scan looks at up to the 60 closest mobs, measured flat. In a crowded zone, distant mobs may
not be considered until closer ones are dead.

## Pull Wait

Pull Wait limits how often Puller rescans once the area is empty. This is mainly for camping a
named mob through a long respawn. It never delays reacting to a mob that attacks you, and never
delays picking a new mob right after the previous one was dropped.

## Map circles

**Show radius on EQ map** draws circles on the native EQ map (through MQ2Map's `/maploc`), pinned
to the camp or anchor point rather than to you. The pull radius is red. In Camp mode, the
[Camp Safe Radius](Pull-Modes#camp-safe-radius) is green.
