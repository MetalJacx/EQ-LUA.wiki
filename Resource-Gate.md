![Resource Gate tab](https://raw.githubusercontent.com/MetalJacx/EQ-LUA/main/docs/images/puller-resource-gate.png)

The Resource Gate stops new pulls when HP, Mana or Endurance (whichever you turn on) is low, and
sits you down to recover.

- **Start %:** pulling pauses once a resource is at or below this.
- **Stop %:** pulling resumes once it's back above this.
- Each resource (HP, Mana, Endurance) has its own on/off and thresholds. Mana and Endurance are
  ignored on characters that don't have them.
- A real attack while resting stands you up and lets the fight happen. A brief flicker doesn't.
