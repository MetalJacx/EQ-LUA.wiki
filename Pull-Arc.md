![How the pull arc decides which mobs to pull](https://raw.githubusercontent.com/MetalJacx/EQ-LUA/main/docs/images/puller-pull-arc-diagram.png)

The pull arc limits pulls to a slice of your pull circle that points one way, like KissAssist's
`/setpullarc`. Use it when only one side of camp is safe to pull from, for example when your
camp is against a wall, at the mouth of a hallway, or next to a room you don't want to touch.

## How a mob is judged

A mob is only pulled if it's **inside both** the pull radius and the arc.

- **The arc points along the locked heading**, and **Arc Width** is the whole slice. A width of
  90 means 45° to each side of the heading.
- **It's measured from the camp or anchor**, not from you. Walking around doesn't move or turn
  the arc.
- **Height is ignored.** Only the flat direction from camp counts; **Height Diff (Z)** on the
  [Targeting](Targeting) tab still limits how far up or down to look.
- **It only decides what gets pulled.** A mob outside the arc that aggroes on you anyway (an add,
  a patrol walking through camp) is still fought.

## Choosing a width

| Arc Width | What you get | Good for |
| --- | --- | --- |
| 0 (or 360) | The arc is off: the full circle | Open areas |
| 180 | The front half | A camp with its back to a wall |
| 90 | A quarter | Pulling from one side of a room |
| 30 to 60 | A narrow lane | A hallway or a single doorway |

## Setting it up

1. Stand on your camp spot and **face the direction you want to pull from**.
2. Click **Set Camp Here** (or **Set Hunt Anchor Here**). This sets the spot and locks your
   facing as the heading in one step.
3. On the **Pull Arc** tab, set **Arc Width**.

To change only the direction later, you don't need to go back to camp:

1. On the Pull Arc tab, click **Re-aim**. The preview starts turning with you, and the yellow dot
   shows which way you're facing.
2. Turn to the new direction.
3. Click **Lock Heading**. The camp or anchor stays where it was.

![Pull Arc tab with the live preview](https://raw.githubusercontent.com/MetalJacx/EQ-LUA/main/docs/images/puller-pull-arc.png)

## Good to know

- **Camp and Hunt have separate settings.** Each mode has its own width and heading.
- **Hunt mode** only uses the arc when a hunt anchor is set and **Hunt Radius** is above 0. With
  no anchor there's nothing to point it from.
- **[Waypoint Patrol](Waypoint-Patrol) turns the arc off** while it's in use, since the search
  moves with you along the route.
- **Per zone:** the heading is saved with the camp or anchor for each zone, so it comes back when
  you return. Arc Width is the same in every zone.
- **The EQ map only shows the radius**, not the arc. To check what's in use, turn on
  **Debug**: each status line includes `arc=<width>@<heading>`.
