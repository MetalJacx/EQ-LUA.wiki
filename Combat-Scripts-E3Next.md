How to use Puller with E3Next. See [Combat Scripts](Combat-Scripts) for the general rules.

- **On Engage Command:** `/assistme` sends your E3 bots to assist on your current target. With
  Melee it runs each time your target changes, so the group stays on the mob you're hitting.
  Example with an extra command:

  ```text
  /multiline ; /assistme;/hidecorpse all
  ```

- **ClearXTargets instead:** you can use `/cleartargets stick` (or similar) instead. With Ranged,
  Spell or Item, Puller reads E3's ClearXTargets state and won't announce a mob that E3 is
  already stuck to.
- **Puller character:** make sure it isn't set to follow or chase another character in E3.
- **Autoloot:** if E3 autoloot is on, turn on [Wait for Loot](Wait-for-Loot) so Puller doesn't
  pull you away from the corpses.
