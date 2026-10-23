Pull Mode is chosen with the **Camp** and **Hunt** buttons at the top of the window.

## Camp

Camp drags every tagged mob back to one fixed spot.

- Set the spot with **Set Camp Here** or `/puller setcamp`. Your facing at that moment also
  becomes the [Pull Arc](Pull-Arc) direction.
- If no camp is set when you start, Puller uses your current position (or Waypoint 1 when
  patrolling).
- **Pull Radius** (up to 1000) and **Pull Height Diff (Z)** on the [Targeting](Targeting) tab
  set how far out it looks for mobs.

### Camp Safe Radius

Camp Safe Radius is on the Targeting tab in Camp mode, with a default of 30 (0 turns it off). It's
drawn as a green circle on the EQ map.

- **Holding at camp:** once a drag reaches camp, you stay on the camp spot. Melee only goes
  after mobs that have come within this distance of the camp point, so you don't run straight
  back out to the nearest mob on XTarget.
- **Delayed engage:** the On Engage Command waits until a mob is inside the radius, so your group
  isn't sent out after it either.
- **Force Engage** ignores the radius.
- If a mob never comes into camp (rooted, leashed, or a caster that stays at range), use
  **Force Engage** on it to break the wait.

## Hunt

Hunt fights each mob where it was tagged.

- **Set Hunt Anchor Here** keeps you within **Hunt Radius** of that point.
- **Hunt Radius 0** (or **Clear Anchor**) means unrestricted: the whole zone is searched.
- **Return to AP** walks you back to the anchor between pulls if one is set. Clear the anchor or
  untick Return to AP if you don't want that while roaming.

## Zoning

The camp and hunt anchor are saved **per zone**. When you zone, Puller swaps in the camp and
anchor you saved for the new zone, if there is one, so coming back to a zone puts your old camp
back. Pulling still pauses when you zone while it's running, because zoning mid-pull is usually a
death, an evac or a port. Run `/puller start` to resume, or set a camp first if the zone doesn't
have one yet.
