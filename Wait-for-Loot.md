Wait for Loot is off by default and lives at the bottom of the
[Pull Method](Pull-Methods) tab.

After a fight, Puller holds off on the next pull, on Return to AP, and on sitting while something
is looting: E3 autoloot, another script, or you. It works by watching the game's loot window,
because E3Next doesn't expose a "looting" state.

## How it decides

- **Before looting starts:** if NPC corpses are within **Corpse Radius** (default 50, 20 up or
  down, the same as E3's corpse search), it waits up to **Start Wait** (default 4 s) for looting
  to begin. With no corpses in range, it doesn't wait.
- **During looting:** it holds while the loot window is open, and for **Between Corpses**
  (default 5 s) after each close, while the looter moves to the next corpse.
- **Limits:** **Max Wait** (default 180 s) caps a single wait. Anything attacking you ends the
  wait immediately.

## What you'll see

- The status line reads **IDLE (loot wait)** while it's holding.
- `Looting finished -- resuming pulls.` prints in the console when it's done.

## Matching E3 autoloot

The defaults follow E3Next's autoloot timing: it starts about 2 seconds after a fight and spends
up to about 4 seconds per corpse. If you changed E3's corpse seek radius, set **Corpse Radius**
to match.
