Puller finds mobs and gets you into the fight. Your combat script runs the rotation. The handoff
is the **On Engage Command** box on the [Pull Method](Pull-Methods) tab: Puller runs whatever you
put there exactly as typed, and `/multiline` lets you send several commands at once. Some scripts
don't need a command at all, because they start fighting on their own once you're in combat.

## The one rule: only one thing moves you during a fight

- **Pull style Melee:** Puller keeps targeting, walking you to mobs and facing them for the whole
  fight. Turn off your combat script's own chase, stick and follow on the puller character.
- **Ranged, Spell or Item:** Puller stops controlling you once the fight starts, so your combat
  script can move you.
- **Pulling:** never run your combat script in a pulling or hunting role at the same time as
  Puller. Both would try to pick targets and move you.

## Setup by program

| Program | Mode to use | On Engage Command |
| --- | --- | --- |
| [E3Next](Combat-Scripts-E3Next) | Normal E3, puller character not following anyone | `/assistme` or `/cleartargets stick` |
| [triune.lua](Combat-Scripts-triune) | Manual mode, `/ac manualstick off` with Melee | Blank, or a group command |
| [KissAssist](Combat-Scripts-KissAssist) | Manual role | Blank or `/attack on` |
