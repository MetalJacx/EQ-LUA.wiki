![Waypoints tab](https://raw.githubusercontent.com/MetalJacx/EQ-LUA/main/docs/images/puller-waypoints.png)

A waypoint patrol is a list of saved points that Puller walks in order while there's nothing to
pull. It scans for mobs along the way and works in either [Pull Mode](Pull-Modes).

## Route settings

- **Use Waypoints:** turns the patrol on.
- **Loop / Ping-pong:** loop goes 1 → 2 → 3 → 1. Ping-pong goes back and forth between the ends.
- **Scan Radius:** how far around you to look for mobs while patrolling. While patrolling, the
  camp or anchor circle isn't used.
- **Arrival Radius:** how close counts as reaching a waypoint.
- Each waypoint can be renamed, moved to your position (**Move Here**), reordered (**Up** /
  **Down**) or removed.

## Per-waypoint command and delay

Each waypoint has two optional settings:

- **Cmd** runs once when you arrive at that waypoint. Leave it blank to do nothing. `/multiline`
  works here too.
- **Delay (s)** is how long to wait at that waypoint before moving on. The default is 0, meaning
  no wait.

While waiting, Puller still pulls anything that shows up. If a pull interrupts the wait, the
command isn't run again when it comes back. It only runs again after you've left and arrived
again.
