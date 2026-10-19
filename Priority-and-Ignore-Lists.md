![Priority / Ignore tab](https://raw.githubusercontent.com/MetalJacx/EQ-LUA/main/docs/images/puller-priority-ignore.png)

Both lists are on the **Priority / Ignore** tab and are saved **per zone**. Add names by typing
them and clicking **Add**, or with **Add Current Target**. Matching is by exact name, ignoring
capitalization.

## Priority Kill List

The Priority Kill List is for rare or named mobs that should be pulled ahead of whatever happens
to be closer.

- A priority mob still has to pass your level, faction, radius and arc filters. Being on the list
  only means it wins the pick when it's up and eligible.
- **Enabled** turns the list on. You can build a list before turning it on.

### Only pull priority mobs

With the list enabled, **Only pull priority mobs** makes Puller ignore everything that isn't on
this zone's list. If nothing on the list is up, or the list is empty, nothing gets pulled. Mobs
that aggro on their own are still fought. [Swarm Pull](Swarm-Pull) follows the same rule.

## Ignore list

Names on the Ignore list are never chosen as pull targets, in normal pulls or Swarm gathers.

- It only affects pulling. If an ignored mob aggroes anyway (an add, proximity aggro, or a Swarm
  Pull drag), it's fought like anything else.
- It's always active. To turn it off for a zone, empty that zone's list.
- If a name is on both lists, Ignore wins.
