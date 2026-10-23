![Pull Method tab](https://raw.githubusercontent.com/MetalJacx/EQ-LUA/main/docs/images/puller-pull-method.png)

**Melee, Ranged, Spell or Item.** Puller moves into that method's range, tags the mob, and
confirms aggro before dragging it home or fighting it in place.

## Melee

- Melee stays under Puller's control for the whole fight. It closes distance, keeps you facing
  the mob, and moves to the **nearest** mob on your extended target list (XTarget) when the
  current one dies or can't be reached.
- **Melee range:** Puller moves you to about 65% of melee range but only counts you as out of
  range past about 90%. You end up in the middle of melee range instead of on its edge, so a mob
  shifting half a step doesn't put abilities like Flying Kick out of reach. Distances include
  height, which matches how the game checks range on slopes and stairs.

## Ranged, Spell and Item

- **Ranged** uses `/autofire`. **Spell** casts the named spell. **Item** clicks the named item
  when its timer is ready.
- **Engage Distance** sets how far away to tag from. Puller caps it at the spell's or ranged
  weapon's real range.
- **Spell** only casts when the spell is ready, so a pull spell on cooldown isn't spammed. If
  the spell isn't memorized, Puller says so in the console every 10 seconds.
- Once the fight starts, these styles hand control to your combat script.

## On Engage Command

On Engage Command runs whatever you put in it (for example `/assistme`) when a fight begins.

- **With Melee**, it runs each time your melee target changes, so your group follows the mob
  you're actually hitting.
- **With other pull methods**, it runs once for each new mob on XTarget. Runs are spaced a few
  seconds apart so they don't flood your combat script.
- **Several commands** can go in one line with MacroQuest's `/multiline`:

  ```text
  /multiline ; /assistme;/hidecorpse all
  ```

See [Combat Scripts](Combat-Scripts) for what to put here for E3Next, triune.lua and
KissAssist.

## On Fight End Command

On Fight End Command runs whatever you put in it once each time a fight ends, meaning nothing
is left attacking you. Use it for a loot command, telling your boxes to med, or a group tell. It
runs before [Wait for loot](Wait-for-Loot) starts, so a loot command it sends is what that wait
then sees. `/multiline` works here too. Leave it blank to do nothing.

The [Wait for Loot](Wait-for-Loot) settings are also on this tab, below On Fight End Command.
