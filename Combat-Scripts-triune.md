How to use Puller with triune.lua (and its tac add-ons). See
[Combat Scripts](Combat-Scripts) for the general rules.

- **Mode:** run triune in **Manual** mode (`/ac manual`). In that mode it fights mobs that are
  attacking you or your pet, plus XTarget mobs engaged with your side within its chase range, so
  On Engage can stay blank.
- **With Melee:** turn off triune's own sticking with `/ac manualstick off` so it doesn't chase
  mobs while Puller is moving you. Leave `/ac manualnav` off (its default).
- **Don't use triune's Puller or Assist modes** alongside Puller.
- **Group:** you can still put `/assistme` or another group command in On Engage for your other
  characters.
- `tac` is triune's add-on suite (HUDs, loot and similar). The rotation itself is in
  `triune.lua`.
